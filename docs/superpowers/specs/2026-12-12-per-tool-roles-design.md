# Per-Tool Roles — Design

**Date:** 2026-12-12
**Status:** Draft for approval
**Follows:** `2026-12-12-docker-data-migration-design.md` (data on the pools) and
`2026-12-12-managed-platform-services-design.md` (`roles/docker`, the caddy label
contract, caddy/jellyfin/unifi).

## Intent

The repo still groups services by *area* — `database`, `ai`, `automation`, `media`,
`pkm`, `collab` — and every area role is a five-line wrapper around
`include_tasks: <tool>.yml` plus its own copy of two boilerplate tasks. The result is
that a change to one service means running five, there is no `--tags readeck`, and the
network names encode a taxonomy rather than a topology.

This change finishes what the first review recommended: one role per tool, one network
for applications, one for ingress, and every role built on the base introduced for
caddy/jellyfin/unifi. It is the last structural change before the repo's shape matches
the way the host is actually operated.

## Goals

- One role per container, named after it, each carrying its own name as a tag, so
  `--tags readeck` does one thing.
- Six area networks collapse to two: `caddy` for ingress, `app` for everything else.
- No role carries its own `Create docker network` or `Create folder` task; all use
  `roles/docker`.
- No role carries the Cloudflare challenge inline; all merge `caddy_common_labels`.
- The published route set is unchanged: the same eight hostnames before and after.
- The area roles are deleted, not left as empty shells.

## Non-goals

- Backups, snapshots, or the rustic/R2 tool. Separate work, deliberately sequenced after
  this.
- `storage` and `nvidia`: host concerns, not services. They stay as they are.
- `migrate`: one-shot tooling, stays as it is.
- Kestra's storage backend (H2, now the only thing it has), Jellyfin GPU transcoding,
  unifi's password rotation. Each is its own decision.
- Renaming anything for taste. `llama_router` and `openwebui` keep the names the tags
  already use.

## Anti-goals

- **A dropped route.** Labels move between files here; a missed `combine` is a site that
  silently stops resolving. The route set is compared, as in the last phase.
- **A `--tags` that runs nothing.** Ansible skips untagged tasks when a tag is given — the
  exact failure that made `--tags media` a no-op earlier. Every tool role tags every task.
- **A container on both an old and a new network.** Half-migrated networking means two
  paths and no clear one.
- **Deleting an area role while another role still includes it.**
- **Losing `mongodb`'s loopback binding or `unifi`'s `1000:911`** in the split — both are
  single lines that were expensive to get right.

## What exists now

| Area role | Tools inside | Network(s) it creates |
| --- | --- | --- |
| `database` | postgres, mongodb | `database` |
| `ai` | llama_router, openwebui | `ai` |
| `automation` | kestra, echo | `automation` |
| `media` | makemkv, handbrake | `media` |
| `pkm` | readeck | `pkm` |
| `collab` | fizzy | `collab` |

What those networks are actually for, by membership today:

| Network | Containers | Does it connect anything? |
| --- | --- | --- |
| `ai` | llama-router, openwebui | yes — openwebui calls the router |
| `database` | mongodb, postgres, readeck, unifi | yes — readeck→postgres, unifi→mongodb |
| `media` | handbrake, makemkv | **no** — they share a host path, not a network |
| `automation` | echo, kestra | **no** — no communication |
| `pkm` | readeck | **no** — single member |
| `collab` | fizzy | **no** — single member |

Four of six exist to hold one container or a pair that never speak. That is the argument
for two networks, not six.

## Decisions

### One role per tool, flat names

`roles/database` → `postgres`, `mongodb`. `ai` → `llama_router`, `openwebui`.
`automation` → `kestra`, `echo`. `media` → `makemkv`, `handbrake`. `pkm` → `readeck`.
`collab` → `fizzy`.

Final inventory, 17 roles: `storage`, `nvidia`, `docker`, `caddy`, `postgres`, `mongodb`,
`llama_router`, `openwebui`, `kestra`, `echo`, `makemkv`, `handbrake`, `readeck`,
`fizzy`, `jellyfin`, `unifi`, `migrate`.

Flat names, no prefixes: Ansible role nesting needs collections and FQCNs, and the
playbook's grouping comments already say which is which.

### Two networks

- **`app`** — every tool container. One rule, no judgement per service: if it has data,
  it can be reached by name.
- **`caddy`** — `caddy` plus every container that carries a caddy label, because
  caddy-docker-proxy routes to containers on its ingress network. That is eight tools:
  `openwebui`, `kestra`, `echo`, `makemkv`, `handbrake`, `readeck`, `fizzy`, `unifi`.
  `jellyfin` stays on `app` only: no label, no route, published on 8096.

Web-facing also joins `app`, so `openwebui` reaches `llama_router` and `unifi` reaches
`mongodb` without a third network. `roles/docker` defaults become
`docker_networks: [caddy, app]`. The six area networks are deleted after nothing is
attached.

### Database declarations stay with the database

`postgres_users` / `postgres_databases` live in `roles/postgres/defaults/main.yml`, and
`mongodb_users` in `roles/mongodb/defaults/main.yml`. A tool role cannot register a
database with another role — Ansible roles cannot merge vars at play time, the same
reason `caddy_common_labels` sits in `group_vars`. The trade-off: `readeck`'s database is
declared in `postgres`, not in `readeck`. That is the honest cost, and one file listing
every schema beats a per-role illusion of ownership.

**The standing convention:** a new tool role that needs a database updates
`roles/postgres/defaults/main.yml` (or `roles/mongodb/...`) with its user and database as
part of the same change. It does not try to declare it from its own role, and it does not
create the database by hand. Stated here so the next person does not rediscover it.

### Tags

Every tool role tags every task with its own name. `caddy`, `jellyfin`, `unifi` do the
same retroactively, so `--tags jellyfin` works like `--tags readeck`. `storage`,
`nvidia`, `docker` and `migrate` keep their existing tag schemes.

### Caddy labels

Each web-facing tool role gains a `<tool>_caddy_labels` dict and passes
`labels: "{{ caddy_common_labels | combine(<tool>_caddy_labels) }}"`. `echo` gains the
label its live container already carries but its task never did
(`echo.poppylabs.dev`) — that is a bug being fixed, not a new site.

## Risks

- **Every container is recreated once in pass two**, because a network change is a
  recreate. That is up to eight short per-site windows in role order, not one site-wide
  blip; `caddy` itself is not recreated.
- **The route set is pass two's acceptance test**: eight hostnames, compared as a set,
  with no allowable removals this time.
- **`--check` cannot prove "nothing changed"** — `docker_container` reports spurious
  `changed` for at least the llama-router task today, with no diff. Pass one is therefore
  proved by **container identity**: every running container's ID is captured before the
  split and compared after each task, and the only permissible difference is `echo`,
  which is recreated once because its live container carries a label and a network its
  task never declared.
- **`include_role` does not propagate tags.** Every include of `tasks/directory.yml`
  carries `apply:`, and the tag gate asks Ansible what it would run (`--list-tasks`)
  rather than counting task results, which `always`-tagged `pre_tasks` would inflate.
- **The six area networks stay declared for the whole of pass one.** They are what the
  tool roles still attach to, so a repo that dropped them early would not converge on a
  fresh host between pass one and pass two.

## Verification

- `diff` of caddy's hostnames before and after: identical, eight entries.
- `--tags <tool>` for each of the eleven tool roles runs that role and nothing else.
- `docker network ls` lists `caddy` and `app` and none of the six area networks.
- A second converge reports no changes.
- `mongodb` still binds `127.0.0.1:27017`; `unifi`'s config is still `1000:911`.
