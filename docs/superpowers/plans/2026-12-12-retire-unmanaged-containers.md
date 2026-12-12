# Retire the Unmanaged Containers — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove nine containers that nothing manages, and the databases, volumes, directories and networks that exist only for them — in two commits, so the repo first records the removal and then forgets it.

**Architecture:** Same shape as the Ollama retirement (`feat(ai): one-shot removal…` then `chore(ai): drop the one-shot… now that it has run`). Stage 1 adds `retire.yml` and `roles/retire`: a declarative table of containers, databases, paths and networks, executed once with `state: absent`, ordered so **consumers die before their databases**. Stage 2 deletes that role and the configuration it orphaned. Nothing unmanaged is adopted on the way out; this phase only deletes.

**Tech Stack:** Ansible (community.docker, community.postgresql, community.mongodb), Docker, mise.

**Spec:** none. The design is the Decisions section below plus the phase-1 spec it follows (`2026-12-12-managed-platform-services-design.md`), which named this as phase 2.

## Decisions

- **Nine containers go:** `actual-server`, `conduit`, `continuwuity`, `fn`, `zot`, `librechat`, `librechat-rag`, `qdrant`, `fizzy-mcp`.
- **`fizzy` stays** (decided 2026-12-12). Only its MCP bridge goes, so `roles/collab` is untouched.
- **Databases that exist only for them:** postgres `librechat` (8.1 MB, empty in practice) and mongo `librechat` (2.4 MB across 28 collections — conversations, messages, users; deletion is accepted), `qdrant` entirely, and `meilisearch` entirely: its only consumer on the host was `librechat`.
- **Ordering is the safety property.** Containers are removed first, then their databases, then their directories, then their networks. A database cannot be dropped while a container still holds a connection to it, and a network cannot be removed while a container is attached.
- **Two commits, not one.** Stage 1 is undone by reverting one commit; a repository that never recorded the deletion leaves no record of why the tables were there.
- **Nothing is adopted.** `fn`/`zot` are a pair (the registry holds only `fn` and `lithe-functions` images) and both go; `conduit` and `continuwuity` are two Matrix homeservers and both go.

## Global Constraints

- Every removal is `state: absent`, so a second run changes nothing.
- Requires `-e retire_confirm=yes`; without it the play fails with a message naming the flag.
- Every run goes through `fnox exec --`.
- **Survivors must be untouched.** This set, and nothing outside it, is removed: `caddy`, `jellyfin`, `unifi`, `openwebui`, `llama-router`, `postgres`, `mongodb`, `kestra`, `readeck`, `makemkv`, `handbrake`, `echo`, `fizzy`.
- Networks are removed only if `docker network inspect` reports zero containers; the role asserts it rather than trusting the plan.
- Every commit passes `prek run --all-files`.

## Review Focus

- **A database dropped while a consumer still runs.** The ordering is not enough on its own if a survivor's environment points at it, so Task 3 asserts no surviving container mentions the name being dropped.
- **`fizzy` caught in the blast radius.** It is on the `collab` network next to the retired `continuwuity`, and its MCP bridge is in the delete list; the network it *shares* must survive while the orphan `fizzy` network does not.
- **A volume that outlives its container.** `fn`'s `/var/lib/docker` is a named volume; leaving it behind leaves 60 KB of nothing but a dangling volume for the next `docker volume ls` to make someone guess about.
- **A route that stops resolving before its container is gone.** `hoth`, `matrix`, `fn`, `zot`, `budget`, `librechat` should disappear from caddy's config as the containers do, not before.
- **The mongo connection pool.** `mongodb` is shared with `unifi`; dropping the `librechat` database must not touch `unifi`, `unifi_audit` or `unifi_stat`.
- **A stage-2 commit that removes more than stage 1 retired.** Deleting `roles/database`'s meilisearch block is safe; deleting the postgres block, which `kestra` and `readeck` still use, is not.

---

### Task 1: The retire role and its tables

**Files:**
- Create: `roles/retire/meta/main.yml`, `roles/retire/defaults/main.yml`, `roles/retire/tasks/main.yml`

**Interfaces:**
- Produces: `retired_containers`, `retired_databases`, `retired_paths`, `retired_networks`, `retire_confirm`, consumed by Tasks 2–4.

- [ ] **Step 1: Write `defaults/main.yml`**

```yaml
---
# One-shot retirement tables. Stage 2 deletes this role once it has run; the
# commit that adds it is the record of what was removed and why.
retire_confirm: false

retired_containers:
  - actual-server      # Actual Budget, budget.poppylabs.dev
  - conduit            # Matrix homeserver, hoth.poppylabs.dev
  - continuwuity       # Matrix, matrix.poppylabs.dev (exited)
  - fn                 # Fn serverless, fn.poppylabs.dev
  - zot                # OCI registry: only ever held fn/lithe-functions images
  - librechat          # librechat.poppylabs.dev
  - librechat-rag      # its RAG API
  - qdrant             # vector store, only for librechat-rag
  - fizzy-mcp          # MCP bridge; fizzy itself stays

retired_volumes:
  - feb3223a0d5eed55b43d2082a8af83a4543cf1cff6e4c5927ed8c0eb92a657a1  # fn's /var/lib/docker

# Dropped after their consumers are gone, never before.
retired_databases:
  postgres:
    - name: librechat
      user: librechat
  mongo:
    - name: librechat
      user: librechat

retired_paths:
  - "{{ docker_legacy_root }}/actual"
  - "{{ docker_legacy_root }}/conduit"
  - "{{ docker_legacy_root }}/continuwuity"
  - "{{ docker_legacy_root }}/fn"
  - "{{ docker_legacy_root }}/zot"
  - "{{ docker_legacy_root }}/librechat"
  - "{{ docker_legacy_root }}/qdrant"

# Empty before this runs; Task 4 asserts that rather than assuming it.
retired_networks:
  - nginx
  - services
  - tasks
  - fizzy
  - compute
  - network
  - unifi
```

- [ ] **Step 2: Write `tasks/main.yml`, which is the ordering**

```yaml
---
- name: Refuse to run without explicit confirmation
  ansible.builtin.assert:
    that:
      - retire_confirm | bool
    fail_msg: >-
      This playbook deletes nine containers, two databases, seven directories and
      seven networks. Re-run with -e retire_confirm=yes once you have read
      docs/superpowers/plans/2026-12-12-retire-unmanaged-containers.md.

# Order is the safety property: consumers first, then what they used.
- name: Remove the retired containers
  ansible.builtin.include_tasks: containers.yml

- name: Drop the databases that only existed for them
  ansible.builtin.include_tasks: databases.yml

- name: Remove the retired directories
  ansible.builtin.include_tasks: paths.yml

- name: Remove the orphan networks
  ansible.builtin.include_tasks: networks.yml

- name: Report what survived
  ansible.builtin.debug:
    msg: >-
      Retired {{ retired_containers | length }} containers.
      Survivors: caddy, jellyfin, unifi, openwebui, llama-router, postgres,
      mongodb, kestra, readeck, makemkv, handbrake, echo, fizzy.
```

- [ ] **Step 3: Create the four include targets as stubs**

`include_tasks` targets that do not exist are a repo-wide `ansible-lint` failure (it
reports them as `load-failure`), which would fail the pre-commit hook on this commit.
Tasks 2–4 fill them.

```bash
for f in containers databases paths networks; do
  printf -- '---\n# Filled in by the plan, Task 2-4.\n' > "roles/retire/tasks/$f.yml"
done
ansible-lint --profile min
```

Expected: no findings.

- [ ] **Step 4: Commit**

```bash
git add roles/retire
git commit -m "feat(retire): add the one-shot retirement tables"
```

---

### Task 2: Remove the containers

**Files:**
- Create: `roles/retire/tasks/containers.yml`

**Interfaces:**
- Consumes: `retired_containers`, `retired_volumes`.

- [ ] **Step 1: Write the task file**

```yaml
---
- name: Remove the retired containers
  community.docker.docker_container:
    name: "{{ item }}"
    state: absent
  loop: "{{ retired_containers }}"

- name: Remove the volumes that only they used
  community.docker.docker_volume:
    name: "{{ item }}"
    state: absent
  loop: "{{ retired_volumes }}"

# `docker_container: state=absent` leaves the volumes it auto-created behind, so
# this is not cosmetic: a dangling volume is the next person's archaeology.
- name: Confirm they are gone
  ansible.builtin.command:
    cmd: "docker inspect {{ item }}"
  loop: "{{ retired_containers }}"
  register: retire_gone
  changed_when: false
  failed_when: false

- name: Assert every retired container is absent
  ansible.builtin.assert:
    that:
      - item.rc != 0
    fail_msg: >-
      {{ item.item }} still exists after the removal task. Stop and read
      `docker inspect {{ item.item }}` rather than continuing: the database step
      assumes nothing is holding a connection.
  loop: "{{ retire_gone.results }}"
  loop_control:
    label: "{{ item.item }}"
```

- [ ] **Step 2: Commit**

```bash
git add roles/retire/tasks/containers.yml
git commit -m "feat(retire): remove the retired containers and their volumes"
```

---

### Task 3: Drop the databases

**Files:**
- Create: `roles/retire/tasks/databases.yml`

**Interfaces:**
- Consumes: `retired_databases`.

- [ ] **Step 1: Assert no survivor still points at them**

The ordering only proves the *retired* containers are gone; a survivor configured against the same database would still be broken by the drop, so check the survivors' environments before touching anything.

```yaml
---
- name: List the surviving containers
  ansible.builtin.command:
    cmd: docker ps --format '{% raw %}{{.Names}}{% endraw %}'
  register: retire_survivors
  changed_when: false
  check_mode: false

- name: Read each survivor's environment
  ansible.builtin.command:
    cmd: >-
      docker inspect {{ item }} --format
      '{% raw %}{{range .Config.Env}}{{println .}}{{end}}{% endraw %}'
  loop: "{{ retire_survivors.stdout_lines | difference(retired_containers) }}"
  register: retire_survivor_env
  changed_when: false
  failed_when: false
  no_log: true

- name: Assert no survivor references a database about to be dropped
  ansible.builtin.assert:
    that:
      - item.stdout | lower is not search('librechat')
    fail_msg: >-
      {{ item.item }} still references librechat. Dropping the database would break
      a service that is being kept.
  loop: "{{ retire_survivor_env.results }}"
  loop_control:
    label: "{{ item.item }}"
```

- [ ] **Step 2: Drop the postgres databases and users**

```yaml
- name: Drop the retired postgres databases
  community.postgresql.postgresql_db:
    name: "{{ item.name }}"
    state: absent
    login_host: 127.0.0.1
    login_user: postgres
    login_password: "{{ postgres_password }}"
  loop: "{{ retired_databases.postgres }}"
  loop_control:
    label: "{{ item.name }}"

- name: Drop the retired postgres users
  community.postgresql.postgresql_user:
    name: "{{ item.user }}"
    state: absent
    login_host: 127.0.0.1
    login_user: postgres
    login_password: "{{ postgres_password }}"
  loop: "{{ retired_databases.postgres }}"
  loop_control:
    label: "{{ item.user }}"
```

- [ ] **Step 3: Drop the mongo databases and users**

Mongo has no "drop database" operation that removes the user with it, and the shared `mongod` also serves `unifi`, so name both explicitly.

```yaml
- name: Drop the retired mongo databases
  community.mongodb.mongodb_shell:
    login_user: admin
    login_password: "{{ mongo_initdb_root_password }}"
    db: "{{ item.name }}"
    eval: "db.dropDatabase()"
  loop: "{{ retired_databases.mongo }}"
  loop_control:
    label: "{{ item.name }}"

- name: Drop the retired mongo users
  community.mongodb.mongodb_user:
    login_user: admin
    login_password: "{{ mongo_initdb_root_password }}"
    login_database: admin
    # The users were created in `admin` with roles granted on their own databases
    # (see roles/database/tasks/mongo.yml), so that is where they are removed from.
    # Targeting the database name here would silently remove nothing.
    database: admin
    name: "{{ item.user }}"
    state: absent
  loop: "{{ retired_databases.mongo }}"
  loop_control:
    label: "{{ item.user }}"
```

- [ ] **Step 4: Verify the survivors' databases are untouched**

```bash
ssh ben@10.0.1.200 'docker exec postgres psql -U postgres -tAc "select datname from pg_database order by datname"'
ssh ben@10.0.1.200 'P=$(docker inspect mongodb --format "{% raw %}{{range .Config.Env}}{{println .}}{{end}}{% endraw %}" | grep MONGO_INITDB_ROOT_PASSWORD | cut -d= -f2-); docker exec mongodb mongosh --quiet -u admin -p "$P" admin --eval "db.adminCommand({listDatabases:1}).databases.map(d=>d.name).join(\",\")"'
```

Expected: postgres lists `kestra`, `postgres`, `readeck`, `template0`, `template1`, `test` and **no** `librechat`; mongo lists `admin`, `config`, `local`, `unifi`, `unifi_audit`, `unifi_stat` and **no** `librechat`.

- [ ] **Step 5: Commit**

```bash
git add roles/retire/tasks/databases.yml
git commit -m "feat(retire): drop the databases that only existed for them"
```

---

### Task 4: Remove the directories and networks

**Files:**
- Create: `roles/retire/tasks/paths.yml`, `roles/retire/tasks/networks.yml`

**Interfaces:**
- Consumes: `retired_paths`, `retired_networks`.

- [ ] **Step 1: Write `paths.yml`**

```yaml
---
- name: Remove the retired directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: absent
  loop: "{{ retired_paths }}"
  loop_control:
    label: "{{ item }}"
  become: true

# Their live data, on the pool — not the legacy directories, which are a separate
# cleanup question and may legitimately be gone.
- name: Stat the survivors' data directories
  ansible.builtin.stat:
    path: "{{ docker_data_root }}/{{ item }}"
  loop:
    - fizzy
    - jellyfin
    - unifi
    - caddy
  register: retire_survivor_dirs

- name: Assert nothing that survived lost its directory
  ansible.builtin.assert:
    that:
      - item.stat.exists
    fail_msg: >-
      {{ item.item }} lost its data directory but its container is still managed.
      A path in retired_paths belongs to a service that survived.
  loop: "{{ retire_survivor_dirs.results }}"
  loop_control:
    label: "{{ item.item }}"
```

- [ ] **Step 2: Write `networks.yml`, asserting emptiness rather than trusting the table**

```yaml
---
- name: Read the attached containers on each orphan network
  ansible.builtin.command:
    cmd: >-
      docker network inspect {{ item }} --format
      '{% raw %}{{range $k, $v := .Containers}}{{$v.Name}} {{end}}{% endraw %}'
  loop: "{{ retired_networks }}"
  register: retire_net_members
  changed_when: false
  failed_when: false
  check_mode: false

- name: Refuse to remove a network that still has containers
  ansible.builtin.assert:
    that:
      - item.stdout | trim | length == 0
    fail_msg: >-
      {{ item.item }} still has containers attached: {{ item.stdout }}. Leaving it
      in place is correct; find out why before removing it.
  loop: "{{ retire_net_members.results }}"
  loop_control:
    label: "{{ item.item }}"

- name: Remove the orphan networks
  community.docker.docker_network:
    name: "{{ item }}"
    state: absent
  loop: "{{ retired_networks }}"
```

- [ ] **Step 3: Commit**

```bash
git add roles/retire/tasks/paths.yml roles/retire/tasks/networks.yml
git commit -m "feat(retire): remove the retired directories and orphan networks"
```

---

### Task 5: The playbook, the mise task, and the run

**Files:**
- Create: `retire.yml`
- Modify: `mise.toml`

- [ ] **Step 1: Write `retire.yml`**

```yaml
---
# One-shot: deletes the containers nothing manages, then what only they used.
# Deliberately NOT imported by coruscant.yml, and deleted again in stage 2.
- name: Retire the unmanaged containers
  hosts: coruscant
  gather_facts: false
  roles:
    - retire
```

- [ ] **Step 2: Add the mise task**

```toml
[tasks.retire]
description = "Delete the retired containers, their databases and their networks (one-off)"
run = "fnox exec -- ansible-playbook retire.yml --ask-become-pass"
```

- [ ] **Step 3: Dry run, and read the whole list before applying**

```bash
fnox exec -- ansible-playbook retire.yml --become-password-file ~/.ansible/echo-base-become -e retire_confirm=yes --check --diff 2>&1 > /tmp/retire-check.log
grep -cE '"state": "absent"' /tmp/retire-check.log
grep -E "FAILED|fatal" /tmp/retire-check.log || echo "no failures"
```

Expected: no failures, and the changed items are exactly the nine containers, one volume, two databases, two users, seven directories and seven networks.

- [ ] **Step 4: Apply it**

```bash
fnox exec -- ansible-playbook retire.yml --become-password-file ~/.ansible/echo-base-become -e retire_confirm=yes
```

Expected: `failed=0`, and the "Retired 9 containers" message at the end.

- [ ] **Step 5: Verify the survivors**

```bash
for h in chat read kestra fizzy mkv handbrake unifi echo; do
  printf '%-10s ' "$h"; curl -s -o /dev/null -w '%{http_code}\n' --max-time 8 "https://$h.poppylabs.dev"
done
ssh ben@10.0.1.200 'docker ps --format "{{.Names}}" | sort | tr "\n" " "; echo; docker network ls --format "{{.Name}}" | sort | tr "\n" " "'
```

Expected: the same codes from the phase-1 check (200/302/303/307/404, and `fizzy` at 302); `docker ps` lists twelve containers and **no** retired ones; `docker network ls` lists `bridge`, `host`, `none`, `ai`, `automation`, `caddy`, `collab`, `database`, `media`, `pkm` and none of the seven removed.

- [ ] **Step 6: Commit**

```bash
git add retire.yml mise.toml
git commit -m "feat(retire): add the one-shot retirement playbook"
```

---

### Task 6: Stage 2 — drop the code

**Files:**
- Delete: `roles/retire/`, `retire.yml`
- Modify: `mise.toml`, `roles/database/defaults/main.yml`, `roles/database/tasks/main.yml`, `group_vars/all/secrets.yml`, `fnox.toml`, `README.md`

Create this commit only after Task 5's verification passed: deleting the role is what makes the removal unrecorded.

- [ ] **Step 1: Delete the one-shot**

```bash
git rm -r --quiet roles/retire retire.yml
```

and remove the `[tasks.retire]` block from `mise.toml`.

- [ ] **Step 2: Remove meilisearch**

Delete `roles/database/tasks/meilisearch.yml`, its `include_tasks` in `roles/database/tasks/main.yml`, and `meilisearch_version` from `roles/database/defaults/main.yml`.

- [ ] **Step 3: Remove librechat's database declarations**

In `roles/database/defaults/main.yml`, drop the `librechat` entries from `postgres_users`, `postgres_databases` and `mongodb_users`. The `test` database and user stay: they are not this change's business.

- [ ] **Step 4: Remove the secrets nothing reads**

`group_vars/all/secrets.yml`: `librechat_db_password`, `librechat_mongodb_password`, `librechat_creds_key`, `librechat_creds_iv`, `librechat_jwt_secret`, `librechat_jwt_refresh_secret`, `librechat_smtp_username`, `librechat_smtp_password`, `meili_master_key`.
`fnox.toml`: `LIBRECHAT_DB_PASSWORD`, `LIBRECHAT_MONGODB_PASSWORD`, `MEILI_MASTER_KEY`.

Leave `MEILI_MASTER_KEY`'s Proton Pass item alone — adding an entry back is cheaper than discovering a deleted vault item.

- [ ] **Step 5: Update the README**

Drop `Meilisearch` from the `database` row and remove any mention of the retired containers.

- [ ] **Step 6: Verify the tree is coherent**

```bash
grep -rn "meili\|librechat" roles/ group_vars/ fnox.toml mise.toml README.md || echo "clean"
prek run --all-files
```

Expected: `clean`, then four passing hooks.

- [ ] **Step 7: Commit and merge**

```bash
git add -A
git commit -m "chore(database): drop the meilisearch and librechat configuration now that they are retired"
git switch main && git merge --ff-only feat/retire-containers && git push origin main
```

---

## Self-review notes

- Deletions are all `state: absent`, so Task 5 Step 4 can be re-run safely before stage 2 lands.
- Ordering (containers → databases → paths → networks) is asserted, not just stated: Task 2 checks the containers are gone, Task 3 checks no survivor references the database, Task 4 checks network emptiness and that no survivor lost its directory.
- `fizzy` appears in three places as a survivor: not in `retired_containers`, asserted against in Task 3, and its directory checked in Task 4. Its orphan *network* is still removed, because the container is on `collab`.
- Stage 2 removes only configuration that stage 1 orphaned: meilisearch's block, librechat's three declaration sets, and nine secrets. `postgres`, `kestra` and `readeck` are untouched.
