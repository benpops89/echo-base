# AGENTS.md

Conventions and structural notes for anyone — human or agent — changing this
repository. The README says *what* the repo contains; this says *how* to change it
without breaking the host.

Echo Base manages two machines: `coruscant` (storage and AI, 13 containers) and
`tungol` (a VPS, currently a stub). Ansible converges `coruscant` from this repo;
OpenTofu provisions the cloud pieces. Nothing here is deployed by a pipeline —
a person runs it, and the host is the source of truth for what actually exists.

## The shape

```
coruscant.yml                  playbook, an ordered list of roles
├─ host roles                  storage (ZFS), nvidia (drivers)
├─ platform roles              docker (networks, data dirs, labels), caddy (ingress)
└─ tool roles                  one per container, in play order

migrate-data.yml               one-shot, never imported by coruscant.yml
```

**Three kinds of role, and the distinction matters:**

| Kind | Roles | Contains |
| --- | --- | --- |
| Host | `storage`, `nvidia` | machine concerns, not containers |
| Platform | `docker`, `caddy` | what every other role needs |
| Tool | one per container | exactly one container and its data |
| One-shot | `migrate` | a job that has run; delete it when it stops being useful |

A tool role is named after its container and tagged with its own name, so
`mise run coruscant -- --tags readeck` converges one service.

**Two networks.** `app` carries every tool; `caddy` carries the proxy and the
twelve services it publishes. There is no per-area network and no reason to add
one — a service that talks to another reaches it by name on `app`.

**Data never lives in `$HOME`.** `docker_data_root` (`/ssdpool/docker`) holds
application state as plain directories under one dataset; `media_data_root`
(`/hddpool`) holds one dataset per media tool plus the library Jellyfin reads
read-only. Datasets are declared in `host_vars/coruscant.yml`, not in a role.

The playbook's pool guard (`container_data_roots` in `coruscant.yml`) asks the
*dataset*, not the path: an absent dataset is allowed (the storage role has not
created it yet), a dataset present but not mounted at its path is refused before
any role creates a directory. A path on `/` whose dataset is missing is
indistinguishable from a first build and is what the storage role's own converge
is for.

## Conventions

### Commits

Conventional Commits, **one scope, always** — the repo has never used multi-scope
and should not start. Types in use: `feat`, `fix`, `chore`, `docs`, `refactor`.

Scopes are role names (`feat(ai)`, `refactor(pkm)`), infrastructure areas
(`fix(ansible)`, `chore(fnox)`), or documents (`docs(readme)`). Avoid inventing a
scope for a directory: `roles` is not one, `ansible` is.

Every commit must pass `prek run --all-files`. Prefer commits where each one
parses on its own — splitting a change commonly produces an intermediate commit
that references a role that does not exist yet.

### Roles

- **One container per tool role.** No role manages two services.
- **Every task carries the role's tag.** `--tags <tool>` must run the whole role.
- **Use `import_role`, not `include_role`, when the included tasks need the
  caller's tags.** Tags do not propagate through a dynamic include, and
  `apply:` is rejected outright for `include_role` on ansible-core 2.22
  ("conflicting action statements"). `import_role` inherits them — but it cannot
  take a `loop`, so pass a list instead (`docker_dir_paths`) or use one import per
  case.
- **No `docker_network_name`.** Name networks literally in the role. That variable
  was a per-area default and area roles are gone.
- **Data directories come from the base role:**

  ```yaml
  - name: Create the readeck data directory
    ansible.builtin.import_role:
      name: docker
      tasks_from: directory
    vars:
      docker_dir_path: "{{ docker_data_root }}/readeck/data"
      docker_dir_owner: "0"
      docker_dir_group: "0"
    tags: ['readeck']
  ```

  `docker_dir_paths` takes a list. The task name inside `directory.yml` is static
  on purpose: templating it with the loop variable fails under `--check`.
- **Directory ownership must match the process that writes into it.** `mongod`
  runs as 999 and chowns its own dbpath; `fizzy` runs as 1000; caddy, jellyfin and
  unifi's config use 1000 (unifi's config group is 911). Root-owned directories
  produce SQLite "readonly database" crashes and endless `changed` reports.
- **Guard the data you must not lose.** `caddy`, `jellyfin`, `unifi` and `immich`
  refuse to start when their data directory is empty, with an
  `*_allow_empty_data` escape hatch for a genuinely new host. A converge against an
  empty directory is a factory reset: re-issued certificates, a library gone, a
  network to re-adopt. `host_vars` carries the flag for a bootstrapped-but-empty
  library so a plain converge stays green, and flipping it back after the first
  backup is a visible diff.
- **Rendered app configs are authoritative.** Credential-bearing templates
  (`nzbget.conf`, `holyarrs.yaml`) render from `fnox` values at converge time,
  are owned `1000:1000` mode `0600`, override UI edits to the options they
  declare, and restart their container (same container ID) when they change.

### Caddy

Web-facing roles never write `caddy.tls.*` themselves. Declare the site and
combine:

```yaml
# roles/openwebui/defaults/main.yml
openwebui_caddy_labels:
  caddy: chat.poppylabs.dev
  caddy.reverse_proxy: openwebui:8080
```

```yaml
labels: "{{ caddy_common_labels | combine(openwebui_caddy_labels) }}"
```

`caddy_common_labels` lives in `group_vars/all/main.yml` because a role default is
only visible while that role runs, and tool roles are the ones that need to merge
it. It is the only place the Cloudflare challenge exists; the token comes from
`fnox` and never appears as a literal.

Not every upstream is `host:port`: unifi needs `https://unifi:8443` plus
`caddy.reverse_proxy.transport: http` and an empty
`tls_insecure_skip_verify`. Support the shape, do not flatten it.

### Databases

**A tool that needs a database edits `roles/postgres/defaults/main.yml` or
`roles/mongodb/defaults/main.yml`.** It does not declare a schema from its own
role. Ansible does not merge role vars at play time, so a tool role cannot
register itself; the declaration lives with the database and one file lists every
schema.

`mongodb_user` defaults to `update_password: always`, which re-sets the password
and reports `changed` forever. The role sets `on_create`. **After changing a
password in the vault, run once with `-e mongodb_update_password=always`** or the
new value is silently ignored for the existing user.

`postgresql_user` spells the same thing `no_password_changes`; the role maps
`postgres_update_password` onto it, with the same rotation escape hatch. Both
roles assert that every user's password resolved to something non-empty first,
because the superuser secret being present is what lets an empty user password
through to a live `ALTER ROLE`.

**The shared postgres image is the VectorChord build**
(`tensorchord/vchord-postgres`, which is the official `postgres:18` image plus
vchord and pgvector, both preloaded). A tool that needs an extension adds it to
its entry's `extensions` list and the role creates it as the superuser. An
extension the image does not carry means changing the image, never a second
cluster — and a new extension that depends on another (`vchord` needs `vector`)
must be listed after it, because `postgresql_ext` cannot `CASCADE`.

**A tool that needs a key-value store edits `roles/valkey/defaults/main.yml`.**
Valkey has one password and sixteen numbered databases, so an index is collision
avoidance, not isolation: the list records the allocation and the role asserts the
indexes are unique. Nothing is provisioned per client.

### Secrets

- Values live in Proton Pass, referenced from `fnox.toml` as `<item>/<field>`.
  Ansible reads them via `lookup('env', ...)` in `group_vars/all/secrets.yml`.
- **Run playbooks as `fnox exec -- ansible-playbook ...`.** Without it every
  `*_password` resolves to `''`, and `postgresql_user` will happily set an empty
  password on a live database. The `mise run coruscant`, `mise run tungol` and
  `mise run migrate` tasks all wrap `fnox`; a bare `ansible-playbook` does not, and
  the postgres and mongo roles assert against it.
- `fnox check` must be healthy before running anything; an unresolvable entry
  breaks every command.
- Never commit a value. `gitleaks` runs on the staged diff, and
  `.gitleaks.toml` adds a rule for the space-separated `cloudflare <token>` form
  that upstream misses.

### Privilege escalation

Per-task `become: true`, never play-level. `ansible.cfg` explains why: a
play-level `become` makes HOME resolve to `/root` for every task, and anything
that interpolates it moves with it.

## Verifying a change

`prek` proves the code is well-formed. It does not prove the host agrees.

- **`--check` is not a "nothing changed" signal.** `docker_container` reports
  spurious `changed` with no diff (the llama-router task does today). To prove a
  refactor was inert, compare **container identity**:

  ```bash
  ssh ben@10.0.1.200 'for c in $(docker ps --format "{{.Names}}"); do
    printf "%s %s\n" "$c" "$(docker inspect "$c" --format "{{.Id}}" | cut -c1-12)"
  done' | sort
  ```

  A recreated container has a new ID. Anything else is a guess dressed as a test.
- **Prove routes by set, not by eye.** The twelve published hostnames come from
  caddy's live config:

  ```bash
  ssh ben@10.0.1.200 'docker exec caddy wget -qO- http://127.0.0.1:2019/config/ 2>/dev/null' \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("\n".join(sorted({h for r in d["apps"]["http"]["servers"]["srv0"]["routes"] if "match" in r for m in r["match"] for h in m.get("host",[])})))'
  ```

  A missing label is a dead site and nothing else reports it.
- **`command` tasks are skipped under `--check`**, so a read-only probe needs
  `check_mode: false` or its assert compares `''`. A probe that mutates must not
  have it.
- Check the host afterwards, not just the recap. Two of the worst bugs of the
  refactor — a root-owned data directory crashing `fizzy`, and a crash-looping
  container behind a `502` — were invisible in a green play.

## Adding a tool

1. `roles/<tool>/` with `meta` (`dependencies: []`), `defaults`, `tasks/main.yml`.
2. Data directory via `import_role: docker tasks_from=directory`.
3. Refuse to start on empty data if losing it would hurt.
4. Literal networks: `app`, plus `caddy` if it has a label.
5. `<tool>_caddy_labels` if it is web-facing, combined with `caddy_common_labels`.
6. A database? Edit `roles/postgres` or `roles/mongodb` defaults. A queue or
   other key-value state? Edit `roles/valkey` defaults.
7. Every task tagged `['<tool>']`; add the role to `coruscant.yml` in a sensible
   position — platform before tools, `caddy` early because everything after it is
   a site.
8. Converge, then verify on the host: container running, route present, data
   where you expect, ownership right, and a second converge reporting `changed=0`.
