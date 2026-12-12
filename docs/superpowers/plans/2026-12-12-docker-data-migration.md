# Docker Data Migration to the ZFS Pools — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move the ten remaining managed containers' data from `~/docker` on the root filesystem onto the ZFS pools, repoint the roles, and prove each service came back with its data.

**Architecture:** Two new dataset mounts (`/hddpool/makemkv`, `/hddpool/handbrake`) plus plain directories under the existing `/ssdpool/docker`. Roles keep their current seven-area shape and only swap path expressions for `docker_data_root` / `media_data_root`, both defined once in `group_vars/all/main.yml`. A standalone `migrate` role, invoked by `migrate-data.yml` and never imported by `coruscant.yml`, does the move: stop, copy, prove the copy identical. A normal converge after that recreates each container against its new bind.

**Tech Stack:** Ansible (community.docker, community.general), rsync, ZFS, mise tasks, prek/ansible-lint.

**Spec:** `docs/superpowers/specs/2026-12-12-docker-data-migration-design.md`

## Global Constraints

- New vars, exactly: `docker_data_root: /ssdpool/docker`, `media_data_root: /hddpool`, `docker_legacy_root: /home/ben/docker`, `comfyui_enabled: false`.
- New datasets, exactly: `hddpool/makemkv`, `hddpool/handbrake`, each `compression: "off"`, `recordsize: 1M`, `atime: "off"`.
- `hddpool/media` and its `tvshows`/`movies` children are NOT declared and NOT touched.
- Copy flags, exactly: `rsync -aHAX --numeric-ids`, source and destination both with a trailing slash.
- Ownership after copy, exactly: uid/gid `0` for postgres, mongodb, meilisearch, openwebui, kestra, readeck, campfire, makemkv, handbrake, llama-router; `1000` for n8n and fizzy.
- `migrate-data.yml` is never imported by `coruscant.yml`, and requires `-e migrate_confirm=yes`.
- Privilege escalation is per-task `become: true`. Never a play-level `become`: `ansible.cfg` disables it because sudo `-H` makes `ansible_facts['env']['HOME']` resolve to `/root`, which would silently relocate every data path.
- No path in any role may be derived from `HOME` after this plan.
- Every commit must pass `prek run --all-files` (gitleaks, `--syntax-check`, `ansible-lint --profile min`).
- ComfyUI is dead: gated off, not migrated, its data stays for cleanup.

## Review Focus

- **A converge run before the migration.** `mise run coruscant` against repointed roles starts postgres with an empty target directory, `initdb` succeeds, and the real cluster sits orphaned next to it. Order in Task 10 is load-bearing; Task 7's non-empty assert is the only automated catch.
- **A second run of `migrate-data.yml` after cutover.** The source is stale from the moment the converge starts, so a re-run copies stale data over live data. Task 7's still-legacy guard is what prevents it.
- **uid 1000 services (n8n, fizzy) after a root-owned copy.** A root rsync without `--numeric-ids` leaves the data readable but unwritable, and both services fail on start with a permission error rather than a missing file.
- **`handbrake` binds `makemkv`'s output.** Moving one without the other gives handbrake an empty `/storage`.
- **Container missing or already migrated.** The guard must skip cleanly (`docker inspect` returns non-zero) rather than fail the run — `comfyui` has no container at all, and a partially completed run is expected.
- **A pool or dataset that is not mounted.** Data lands on `/` and the run still reports success.

---

### Task 1: Define the shared roots

**Files:**
- Create: `group_vars/all/main.yml`
- Modify: `roles/ai/defaults/main.yml:1-14`

**Interfaces:**
- Produces: `docker_data_root`, `media_data_root`, `docker_legacy_root`, `comfyui_enabled`, consumed by every role in Tasks 3–6 and by `roles/migrate` in Tasks 7–9.

- [ ] **Step 1: Create `group_vars/all/main.yml`**

```yaml
---
# Where container data lives on the hosts. Pools are per-host hardware, but these
# two roots are the same everywhere, so they belong in group_vars rather than in
# one role's defaults (which is where docker_data_root used to live).
#
# Fast app state: databases, model caches, SQLite. Plain directories, one per tool.
docker_data_root: /ssdpool/docker

# Bulk media working space: one ZFS dataset per tool under the pool root.
media_data_root: /hddpool

# Where container data lived before the migration. A literal, never derived from
# HOME: ansible.cfg disables play-level become precisely because sudo -H hands
# tasks /root as HOME, which would make this resolve to /root/docker.
docker_legacy_root: /home/ben/docker
```

- [ ] **Step 2: Remove the duplicate root from the AI role**

In `roles/ai/defaults/main.yml`, delete these lines (the comment block plus the assignment):

```yaml
# Container data that needs fast disk lives on the SSD pool (ssdpool, mirror
# vdevs) rather than in $HOME. Services carve out a directory per container.
docker_data_root: /ssdpool/docker
```

Leave the `llama_router_data_root: "{{ docker_data_root }}/llama-router"` line: it now resolves from `group_vars`.

- [ ] **Step 3: Verify the var resolves from one place only**

Run: `ansible-inventory --host coruscant | grep -E 'docker_data_root|media_data_root|docker_legacy_root'`
Expected: three lines, each with the value above. No duplicates, no warnings.

- [ ] **Step 4: Commit**

```bash
git add group_vars/all/main.yml roles/ai/defaults/main.yml
git commit -m "feat(vars): define the pool roots once, in group_vars"
```

---

### Task 2: Declare the media datasets

**Files:**
- Modify: `host_vars/coruscant.yml` (append to `storage_zfs_datasets`)

**Interfaces:**
- Produces: datasets `hddpool/makemkv` and `hddpool/handbrake` mounted at `/hddpool/makemkv` and `/hddpool/handbrake`, consumed by `roles/media` in Task 4 and asserted by `roles/migrate` in Task 7.

Pools and datasets are per-host by design (`roles/storage/defaults/main.yml` says so), which is why this lands in `host_vars/coruscant.yml`, not in the role.

- [ ] **Step 1: Append the two datasets**

After the existing `ssdpool/docker` entry in `host_vars/coruscant.yml`:

```yaml
  # Media working space. Video is already compressed, so zstd would spend CPU to
  # save nothing; a 1M record keeps a large sequential write to one record per
  # chunk instead of 128.
  - name: hddpool/makemkv
    extra_zfs_properties:
      compression: "off"
      recordsize: 1M
      atime: "off"
  - name: hddpool/handbrake
    extra_zfs_properties:
      compression: "off"
      recordsize: 1M
      atime: "off"
```

- [ ] **Step 2: Dry-run the storage role**

Run: `mise run coruscant -- --tags storage --check --diff`
Expected: two `zfs create` changes, no changes to the existing pools or `ssdpool/docker`.

- [ ] **Step 3: Create the datasets**

Run: `mise run coruscant -- --tags storage`
Expected: `changed` for the two datasets, `ok` for everything else.

- [ ] **Step 4: Verify they exist, are mounted, and carry the properties**

```bash
ssh ben@10.0.1.200 'zfs list -o name,mountpoint,compression,recordsize,atime hddpool/makemkv hddpool/handbrake; findmnt -n -o TARGET --target /hddpool/makemkv /hddpool/handbrake'
```
Expected: both datasets listed with `mountpoint /hddpool/<name>`, `off`, `1M`, `off`, and `findmnt` printing both paths.

- [ ] **Step 5: Confirm the media library was not touched**

```bash
ssh ben@10.0.1.200 'zfs list -o name hddpool/media hddpool/media/movies hddpool/media/tvshows; du -sh /hddpool/media'
```
Expected: three datasets still present, `du` still ~125 GB. The storage role must not have adopted or modified them.

- [ ] **Step 6: Commit**

```bash
git add host_vars/coruscant.yml
git commit -m "feat(storage): add hddpool datasets for makemkv and handbrake"
```

---

### Task 3: Repoint the SSD-pool roles

**Files:**
- Modify: `roles/database/tasks/postgres.yml`, `mongo.yml`, `meilisearch.yml`
- Modify: `roles/ai/tasks/openwebui.yml`
- Modify: `roles/automation/tasks/kestra.yml`, `n8n.yml`
- Modify: `roles/pkm/tasks/readeck.yml`
- Modify: `roles/collab/tasks/campfire.yml`, `fizzy.yml`

**Interfaces:**
- Consumes: `docker_data_root` from Task 1.
- Produces: containers whose binds live under `/ssdpool/docker/<tool>/`, which `roles/migrate` (Task 7) copies into and asserts against.

- [ ] **Step 1: Replace every `$HOME`-derived docker path**

In each file, replace the path expression on the left with the one on the right. The directory-creation task and every volume/bind in the same file must agree — a mismatch gives a container an empty mount.

| File | From | To |
| --- | --- | --- |
| `database/tasks/postgres.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/postgres/{{ item }}` | `{{ docker_data_root }}/postgres/{{ item }}` |
| `database/tasks/postgres.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/postgres/data:/var/lib/postgresql` | `{{ docker_data_root }}/postgres/data:/var/lib/postgresql` |
| `database/tasks/mongo.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/mongodb/{{ item }}` | `{{ docker_data_root }}/mongodb/{{ item }}` |
| `database/tasks/mongo.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/mongodb/data:/data/db` | `{{ docker_data_root }}/mongodb/data:/data/db` |
| `database/tasks/meilisearch.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/meilisearch/{{ item }}` | `{{ docker_data_root }}/meilisearch/{{ item }}` |
| `database/tasks/meilisearch.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/meilisearch/data:/meili_data` | `{{ docker_data_root }}/meilisearch/data:/meili_data` |
| `ai/tasks/openwebui.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/openwebui` (both places) | `{{ docker_data_root }}/openwebui` |
| `automation/tasks/kestra.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/kestra/{{ item }}` | `{{ docker_data_root }}/kestra/{{ item }}` |
| `automation/tasks/kestra.yml` | the three `…/docker/kestra/{storage,tmp,data}:` volumes | `{{ docker_data_root }}/kestra/{storage,tmp,data}:` |
| `automation/tasks/n8n.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/n8n/{{ item }}` | `{{ docker_data_root }}/n8n/{{ item }}` |
| `automation/tasks/n8n.yml` | `…/docker/n8n/data:/home/node/.n8n` | `{{ docker_data_root }}/n8n/data:/home/node/.n8n` |
| `pkm/tasks/readeck.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/readeck/{{ item }}` | `{{ docker_data_root }}/readeck/{{ item }}` |
| `pkm/tasks/readeck.yml` | `…/docker/readeck/data:/readeck` | `{{ docker_data_root }}/readeck/data:/readeck` |
| `collab/tasks/campfire.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/campfire/{{ item }}` | `{{ docker_data_root }}/campfire/{{ item }}` |
| `collab/tasks/campfire.yml` | `…/docker/campfire/data:/rails/storage` | `{{ docker_data_root }}/campfire/data:/rails/storage` |
| `collab/tasks/fizzy.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/fizzy/{{ item }}` | `{{ docker_data_root }}/fizzy/{{ item }}` |
| `collab/tasks/fizzy.yml` | `…/docker/fizzy/data:/rails/storage` | `{{ docker_data_root }}/fizzy/data:/rails/storage` |

- [ ] **Step 2: Add privilege escalation and ownership to every directory-creation task**

The pool roots are `root`-owned, unlike `$HOME`. Each `Create folder to store data` task gains, exactly:

```yaml
  become: true
  owner: "{{ service_uid }}"
  group: "{{ service_gid }}"
  mode: "0755"
```

with `service_uid`/`service_gid` set per file from the Global Constraints ownership list (`1000` for `n8n.yml` and `fizzy.yml`, `0` for the rest). Without this the container starts on a directory it cannot write.

- [ ] **Step 3: Assert no `HOME`-derived docker paths remain in these files**

Run: `rg "docker/(postgres|mongodb|meilisearch|openwebui|kestra|n8n|readeck|campfire|fizzy)" roles/database roles/ai roles/automation roles/pkm roles/collab -n`
Expected: matches only inside `{{ docker_data_root }}/...` expressions, and none referencing `ansible_facts['env']['HOME']`.

- [ ] **Step 4: Dry-run the converge and confirm it only moves binds**

Run: `mise run coruscant -- --check --diff --limit coruscant`
Expected: the nine containers' tasks report changed volume paths and nothing else. Do NOT apply — Task 10 applies this after the copy, because applying now starts postgres on an empty directory.

- [ ] **Step 5: Commit**

```bash
git add roles/database roles/ai roles/automation roles/pkm roles/collab
git commit -m "feat(roles): point app state at the SSD pool"
```

---

### Task 4: Repoint the media role

**Files:**
- Modify: `roles/media/tasks/mkv.yml`, `handbrake.yml`

**Interfaces:**
- Consumes: `media_data_root` from Task 1, datasets from Task 2.
- Produces: `makemkv` binds under `/hddpool/makemkv/`, `handbrake` binds under `/hddpool/handbrake/` plus its cross-mount of `makemkv`'s output.

`handbrake.yml` mounts `makemkv`'s output as `/storage`. Both files change together; handbrake alone would point at a directory that never gets created.

- [ ] **Step 1: Replace the paths**

| File | From | To |
| --- | --- | --- |
| `mkv.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/makemkv/{{ item }}` | `{{ media_data_root }}/makemkv/{{ item }}` |
| `mkv.yml` | `…/docker/makemkv/config:/config:rw` | `{{ media_data_root }}/makemkv/config:/config:rw` |
| `mkv.yml` | `…/docker/makemkv/output:/output:rw` | `{{ media_data_root }}/makemkv/output:/output:rw` |
| `handbrake.yml` | `{{ ansible_facts['env']['HOME'] }}/docker/handbrake/{{ item }}` | `{{ media_data_root }}/handbrake/{{ item }}` |
| `handbrake.yml` | `…/docker/handbrake/config:/config:rw` | `{{ media_data_root }}/handbrake/config:/config:rw` |
| `handbrake.yml` | `…/docker/handbrake/output:/output:rw` | `{{ media_data_root }}/handbrake/output:/output:rw` |
| `handbrake.yml` | `…/docker/makemkv/output:/storage:rw` | `{{ media_data_root }}/makemkv/output:/storage:rw` |

- [ ] **Step 2: Add `become: true`, `owner: "0"`, `group: "0"`, `mode: "0755"` to both directory-creation tasks**

Same reasoning as Task 3: `/hddpool/makemkv` and `/hddpool/handbrake` are dataset mountpoints owned by root.

- [ ] **Step 3: Assert the cross-mount survived the edit**

Run: `rg "makemkv/output|handbrake/output" roles/media -n`
Expected: `handbrake.yml` contains exactly one `{{ media_data_root }}/makemkv/output:/storage:rw` and one `{{ media_data_root }}/handbrake/output:/output:rw`; `mkv.yml` contains `{{ media_data_root }}/makemkv/output:/output:rw`.

- [ ] **Step 4: Dry-run**

Run: `mise run coruscant -- --check --diff`
Expected: two containers changed, bind sources under `/hddpool/`. Do not apply.

- [ ] **Step 5: Commit**

```bash
git add roles/media
git commit -m "feat(media): write working space to the hddpool datasets"
```

---

### Task 5: Gate ComfyUI off

**Files:**
- Modify: `roles/ai/defaults/main.yml`, `roles/ai/tasks/main.yml`

**Interfaces:**
- Produces: `comfyui_enabled: false` in `roles/ai/defaults/main.yml`; `comfyui.yml` unreachable unless set.

`comfyui.yml` builds a CUDA image and starts a container that does not currently exist. Left reachable, the converge in Task 10 attempts a first-ever build and, if it succeeds, adds a second GPU consumer next to `llama-router` on a 16 GB card.

- [ ] **Step 1: Add the switch to `roles/ai/defaults/main.yml`**

```yaml
# ComfyUI is retired: the container has not run and its models are unused. The
# task file still builds and starts it, so the include is gated rather than left
# reachable. Deleting comfyui.yml belongs to the per-tool role refactor.
comfyui_enabled: false
```

- [ ] **Step 2: Gate the include in `roles/ai/tasks/main.yml`**

Replace the final ComfyUI include with:

```yaml
- name: Include ComfyUI Tasks
  ansible.builtin.include_tasks: comfyui.yml
  when: comfyui_enabled | bool
  tags: ['comfyui']
```

- [ ] **Step 3: Verify the include is skipped**

Run: `mise run coruscant -- --check --diff --tags comfyui`
Expected: play runs with the task skipped, and no `comfyui` build or container task appears in the output.

- [ ] **Step 4: Commit**

```bash
git add roles/ai/defaults/main.yml roles/ai/tasks/main.yml
git commit -m "feat(ai): gate the retired comfyui tasks behind a switch"
```

---

### Task 6: The migration role skeleton and its tables

**Files:**
- Create: `roles/migrate/meta/main.yml`
- Create: `roles/migrate/defaults/main.yml`
- Create: `roles/migrate/tasks/main.yml`

**Interfaces:**
- Produces: `docker_migrations` (list) and `migrate_services` (list, selected subset) consumed by Tasks 7–9; `migrate_confirm`, `migrate_cleanup_stale` as switches.

`meta/main.yml` is `{'---', 'dependencies: []'}` matching the other roles.

- [ ] **Step 1: Write `roles/migrate/defaults/main.yml`**

```yaml
---
# One entry per container whose data moves. `paths` are the exact bind sources,
# in the same shape the roles use after Task 3 so the guard and the target root
# always agree. uid/gid match what the container already runs as.
docker_migrations:
  - name: postgres
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/postgres/data"
        target: "{{ docker_data_root }}/postgres/data"
  - name: mongodb
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/mongodb/data"
        target: "{{ docker_data_root }}/mongodb/data"
  - name: meilisearch
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/meilisearch/data"
        target: "{{ docker_data_root }}/meilisearch/data"
  - name: openwebui
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/openwebui"
        target: "{{ docker_data_root }}/openwebui"
  - name: n8n
    uid: "1000"
    gid: "1000"
    paths:
      - legacy: "{{ docker_legacy_root }}/n8n/data"
        target: "{{ docker_data_root }}/n8n/data"
  - name: kestra
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/kestra/storage"
        target: "{{ docker_data_root }}/kestra/storage"
      - legacy: "{{ docker_legacy_root }}/kestra/data"
        target: "{{ docker_data_root }}/kestra/data"
      - legacy: "{{ docker_legacy_root }}/kestra/tmp"
        target: "{{ docker_data_root }}/kestra/tmp"
  - name: readeck
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/readeck/data"
        target: "{{ docker_data_root }}/readeck/data"
  - name: campfire
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/campfire/data"
        target: "{{ docker_data_root }}/campfire/data"
  - name: fizzy
    uid: "1000"
    gid: "1000"
    paths:
      - legacy: "{{ docker_legacy_root }}/fizzy/data"
        target: "{{ docker_data_root }}/fizzy/data"
  - name: makemkv
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/makemkv/config"
        target: "{{ media_data_root }}/makemkv/config"
      - legacy: "{{ docker_legacy_root }}/makemkv/output"
        target: "{{ media_data_root }}/makemkv/output"
  - name: handbrake
    uid: "0"
    gid: "0"
    paths:
      - legacy: "{{ docker_legacy_root }}/handbrake/config"
        target: "{{ media_data_root }}/handbrake/config"
      - legacy: "{{ docker_legacy_root }}/handbrake/output"
        target: "{{ media_data_root }}/handbrake/output"

# Services selected for this run. Empty means all of them; set it to migrate one,
# e.g. -e '{"migrate_services": ["postgres"]}'.
migrate_services: []

# Guard rails.
migrate_confirm: false
migrate_cleanup_stale: false
migrate_min_free_ssd_gib: 100
migrate_min_free_hdd_gib: 200

# Directories that are dead rather than migrated. Only removed when
# migrate_cleanup_stale is true.
migrate_stale_paths:
  - "{{ docker_legacy_root }}/ollama"      # 162 GB, replaced by llama.cpp
  - "{{ docker_legacy_root }}/comfyui"     # dead
  - "{{ docker_legacy_root }}/mongo"       # superseded by mongodb/
  - "{{ docker_legacy_root }}/fizzy.bkp"
```

- [ ] **Step 2: Write `roles/migrate/tasks/main.yml`**

Three dispatchers: migrate (default), verify, cleanup. Verify and cleanup carry `never` so a bare run cannot reach them.

```yaml
---
- name: Refuse to run without explicit confirmation
  ansible.builtin.assert:
    that:
      - migrate_confirm | bool
    fail_msg: >-
      This playbook copies container data to new locations. Re-run with
      -e migrate_confirm=yes once you have read the plan.

- name: Read free space on both pools
  ansible.builtin.command:
    cmd: "zfs list -Hp -o available {{ item }}"
  loop: [ssdpool, hddpool]
  register: migrate_pool_free
  changed_when: false
  tags: ['migrate']

- name: Find the mountpoint behind each root we write to
  ansible.builtin.command:
    cmd: "findmnt -n -o TARGET --target {{ item }}"
  loop:
    - "{{ docker_data_root }}"
    - "{{ media_data_root }}/makemkv"
    - "{{ media_data_root }}/handbrake"
  register: migrate_mount_check
  changed_when: false
  tags: ['migrate']

- name: Assert each root is its own mountpoint
  ansible.builtin.assert:
    that:
      - item.stdout == item.item
    fail_msg: >-
      {{ item.item }} is not a mountpoint (findmnt returned '{{ item.stdout }}').
      Do not run this with a pool unmounted: the data would land on /.
  loop: "{{ migrate_mount_check.results }}"
  tags: ['migrate']

- name: Assert headroom
  ansible.builtin.assert:
    that:
      - migrate_pool_free.results[0].stdout | int > (migrate_min_free_ssd_gib | int) * 1073741824
      - migrate_pool_free.results[1].stdout | int > (migrate_min_free_hdd_gib | int) * 1073741824
  tags: ['migrate']

- name: Migrate container data
  ansible.builtin.include_tasks: service.yml
  loop: "{{ migrate_services if (migrate_services | length > 0) else (docker_migrations | map(attribute='name') | list) }}"
  loop_control:
    loop_var: migrate_service
  tags: ['migrate']

- name: Verify the services came back with their data
  ansible.builtin.include_tasks: verify.yml
  tags: ['verify', 'never']

- name: Clean up the old directories
  ansible.builtin.include_tasks: cleanup.yml
  tags: ['cleanup', 'never']
```

The loop is a list of names, not of entries, so `--tags <service>` and
`migrate_services` can both select a single service. `service.yml` (Task 7) resolves the
name to its entry as its first task.

- [ ] **Step 3: Prove the mountpoint guard refuses a bad root**

`findmnt --target` walks up to the parent filesystem, so a naive comparison passes with a
pool unmounted. The `item.stdout == item.item` comparison is what catches it; prove it
fires by pointing one root at a path no filesystem is mounted on:

Run: `ansible-playbook migrate-data.yml -e migrate_confirm=yes -e docker_data_root=/ssdpool/nobody --check 2>&1 | tail -15`
Expected: `FAILED!` on "Assert each root is its own mountpoint" with
`/ssdpool/nobody is not a mountpoint (findmnt returned '/ssdpool')`.

- [ ] **Step 4: Verify the confirmation guard fires**

Run: `rg "migrate_confirm" roles/migrate -n`
Expected: twice — the `defaults/main.yml` entry and the assert in `tasks/main.yml`. (Task 9
Step 3 runs the playbook for real, once it exists.)

- [ ] **Step 5: Lint**

Run: `ansible-lint --profile min roles/migrate`
Expected: no findings.

- [ ] **Step 6: Commit**

```bash
git add roles/migrate
git commit -m "feat(migrate): add the data migration role and its tables"
```

---

### Task 7: Stop, copy, and prove the copy

**Files:**
- Create: `roles/migrate/tasks/service.yml`

**Interfaces:**
- Consumes: `migrate_entry` (a `docker_migrations` item), `docker_legacy_root`, `docker_data_root`, `media_data_root`.
- Produces: stopped containers with data copied to the target roots, proven identical to the source.

- [ ] **Step 1: Resolve the entry, then write the guard that makes a re-run safe**

```yaml
- name: "{{ migrate_service }}: resolve the migration entry"
  ansible.builtin.set_fact:
    migrate_entry: "{{ docker_migrations | selectattr('name', 'equalto', migrate_service) | first }}"

- name: "{{ migrate_service }}: read the container's current bind sources"
  ansible.builtin.command:
    cmd: >-
      docker inspect {{ migrate_service }}
      --format '{% raw %}{{range .Mounts}}{{.Source}} {{end}}{% endraw %}'
  register: migrate_current_binds
  changed_when: false
  failed_when: false

- name: "{{ migrate_service }}: refuse to copy over a live destination"
  ansible.builtin.assert:
    that:
      - (docker_legacy_root ~ '/' ~ migrate_service) in migrate_current_binds.stdout
    fail_msg: >-
      {{ migrate_service }} no longer mounts anything under {{ docker_legacy_root }}.
      It may already be migrated; copying the stale source would overwrite live data.
    quiet: true
  when: migrate_current_binds.rc == 0
```

The `when` is what makes a missing container (`comfyui`, or a cleaned-up service) skip instead of fail, and the assertion message names the exact hazard rather than a generic failure.

- [ ] **Step 2: Stop the container and disable its restart policy**

`docker stop` alone is not enough. Docker ignores a manual stop only until the daemon restarts, and `restart_policy: always` would then bring the container back on the old bind and write to the source after it was copied.

```yaml
- name: "{{ migrate_service }}: disable restart on daemon start"
  ansible.builtin.command:
    cmd: "docker update --restart=no {{ migrate_service }}"
  changed_when: false

- name: "{{ migrate_service }}: stop the container"
  community.docker.docker_container:
    name: "{{ migrate_service }}"
    state: stopped
```

Use `docker update` rather than the module's `restart_policy` parameter: the module would recreate the container to change the policy, which is a pointless recreate immediately before another one.

- [ ] **Step 3: Create the targets and copy**

```yaml
- name: "{{ migrate_service }}: create the target directories"
  ansible.builtin.file:
    path: "{{ item.target }}"
    state: directory
    owner: "{{ migrate_entry.uid }}"
    group: "{{ migrate_entry.gid }}"
    mode: "0755"
  loop: "{{ migrate_entry.paths }}"
  become: true

- name: "{{ migrate_service }}: copy the data"
  ansible.builtin.command:
    cmd: >-
      rsync -aHAX --numeric-ids --info=NAME
      {{ item.legacy }}/ {{ item.target }}/
  loop: "{{ migrate_entry.paths }}"
  register: migrate_copy
  changed_when: migrate_copy.stdout | length > 0
  become: true

- name: "{{ migrate_service }}: assert the target is not empty"
  ansible.builtin.assert:
    that:
      - item.stdout | length > 0
    fail_msg: >-
      {{ item.item.target }} is still empty after the copy. Do not start
      {{ migrate_service }} against it: an empty postgres path runs initdb and
      serves a fresh cluster while the real data sits orphaned beside it.
  loop: "{{ migrate_copy.results }}"
  when: migrate_copy.results | selectattr('stdout', 'defined') | list | length > 0
```

- [ ] **Step 4: Prove the copy is byte-identical**

```yaml
- name: "{{ migrate_service }}: verify the copy matches the source"
  ansible.builtin.command:
    cmd: >-
      rsync -aHAXn --numeric-ids --itemize-changes
      {{ item.legacy }}/ {{ item.target }}/
  loop: "{{ migrate_entry.paths }}"
  register: migrate_dryrun
  changed_when: false
  become: true

- name: "{{ migrate_service }}: assert the copy is identical"
  ansible.builtin.assert:
    that:
      - item.stdout | length == 0
    fail_msg: >-
      The copy does not match the source; rsync still reports changes at:
      {{ item.stdout }}
  loop: "{{ migrate_dryrun.results }}"
```

- [ ] **Step 5: Report what to do next**

```yaml
- name: "{{ migrate_service }}: report"
  ansible.builtin.debug:
    msg: >-
      {{ migrate_service }} stopped with data copied. Nothing is running against the
      old path. Next: mise run coruscant (recreates the container on the new bind),
      then mise run migrate -- -e migrate_confirm=yes --tags verify
```

- [ ] **Step 6: Verify an unknown service cannot slip through**

Services select by name against `docker_migrations`; anything absent (including
`llama-router`, already migrated) must fail loudly rather than copy the wrong thing.

Run: `ansible-playbook migrate-data.yml -e migrate_confirm=yes -e '{"migrate_services": ["llama-router"]}' --check 2>&1 | tail -15`
Expected: `FAILED!` with `No first item, sequence was empty` from the resolve task. That is
the intended refusal — record the exact message in the commit so the next reader knows it
is expected.

- [ ] **Step 7: Commit**

```bash
git add roles/migrate/tasks/service.yml
git commit -m "feat(migrate): stop, copy, and prove the copy identical"
```

---

### Task 8: Verify and cleanup

**Files:**
- Create: `roles/migrate/tasks/verify.yml`
- Create: `roles/migrate/tasks/cleanup.yml`

**Interfaces:**
- Consumes: `docker_migrations`, `migrate_stale_paths`, `migrate_cleanup_stale`, `migrate_services`.
- Produces: pass/fail per service; removed legacy directories on request.

- [ ] **Step 1: Write `verify.yml` — the uniform mount check first**

Every container must report mount sources under the new roots. This catches the failure that matters most: a container recreated against a path the role computed differently from the migration.

```yaml
---
- name: Read each container's mount sources
  ansible.builtin.command:
    cmd: >-
      docker inspect {{ item }}
      --format '{% raw %}{{range .Mounts}}{{.Source}} {{end}}{% endraw %}'
  loop: "{{ docker_migrations | map(attribute='name') | list }}"
  register: migrate_verify_binds
  changed_when: false

- name: Assert every container mounts from a pool
  ansible.builtin.assert:
    that:
      - item.stdout is search(docker_data_root) or item.stdout is search(media_data_root)
      - docker_legacy_root not in item.stdout
    fail_msg: >-
      {{ item.item }} still mounts {{ item.stdout }} — the converge has not
      repointed it, or the role disagrees with the migration table.
  loop: "{{ migrate_verify_binds.results }}"
```

- [ ] **Step 2: Add the app-level checks**

Each reads data back through the running service; none is "the container is up".

```yaml
- name: Postgres serves the readeck database
  ansible.builtin.command:
    cmd: >-
      docker exec postgres psql -U postgres -d readeck -tAc
      "select count(*) from pg_stat_user_tables"
  register: migrate_pg_tables
  changed_when: false

- name: Assert readeck's schema is present
  ansible.builtin.assert:
    that:
      - migrate_pg_tables.stdout | int >= 8

- name: Mongo lists its databases
  ansible.builtin.command:
    cmd: >-
      docker exec mongodb mongosh --quiet -u admin
      -p {{ mongo_initdb_root_password }} --eval
      "db.adminCommand({listDatabases:1}).databases.length"
  register: migrate_mongo_dbs
  changed_when: false
  no_log: true

- name: Assert the librechat database is still there
  ansible.builtin.assert:
    that:
      - migrate_mongo_dbs.stdout | trim | int >= 3

- name: Open WebUI's database is present and populated
  ansible.builtin.command:
    cmd: >-
      docker exec openwebui python -c
      "import sqlite3;print(sqlite3.connect('/app/backend/data/webui.db').execute('select count(*) from user').fetchone()[0])"
  register: migrate_webui_users
  changed_when: false

- name: Assert Open WebUI kept its users
  ansible.builtin.assert:
    that:
      - migrate_webui_users.stdout | int >= 1
```

`mongo_initdb_root_password` comes from `group_vars/all/secrets.yml`; `no_log: true` keeps it out of the output.

- [ ] **Step 3: Write `cleanup.yml` — two tiers, both allow-listed**

```yaml
---
- name: Remove the migrated source directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: absent
  loop: "{{ docker_migrations | map(attribute='name') | map('regex_replace', '^', docker_legacy_root ~ '/') | list }}"
  become: true
```

Per-service directories differ from service names (`postgres` moves `postgres/data`, not `postgres`), so remove by the parents the table actually names:

```yaml
- name: Remove the migrated source directories
  ansible.builtin.file:
    path: "{{ item.legacy }}"
    state: absent
  loop: "{{ docker_migrations | map(attribute='paths') | flatten }}"
  become: true
```

Then the stale tier, only on request:

```yaml
- name: Remove the dead directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: absent
  loop: "{{ migrate_stale_paths }}"
  become: true
  when: migrate_cleanup_stale | bool

- name: Say what was left alone
  ansible.builtin.debug:
    msg: >-
      Stale directories kept: {{ migrate_stale_paths }}.
      Re-run with -e migrate_cleanup_stale=yes to remove them.
  when: not (migrate_cleanup_stale | bool)
```

Refusing on anything else is by construction: every path removed comes from the table or the stale list, so there is no delete-everything loop to get wrong.

- [ ] **Step 4: Lint and dry-run**

Run: `ansible-lint --profile min roles/migrate && ansible-playbook migrate-data.yml -e migrate_confirm=yes --check --tags verify 2>&1 | tail -20`
Expected: lint clean; the verify tasks fail on the mount assertion (services have not been migrated yet), which proves the check actually reads them.

- [ ] **Step 5: Commit**

```bash
git add roles/migrate/tasks/verify.yml roles/migrate/tasks/cleanup.yml
git commit -m "feat(migrate): verify each service kept its data, and clean up in two tiers"
```

---

### Task 9: The playbook and the mise task

**Files:**
- Create: `migrate-data.yml`
- Modify: `mise.toml`

**Interfaces:**
- Produces: `mise run migrate`, the invocation documented in the spec's sequence.

- [ ] **Step 1: Write `migrate-data.yml`**

Deliberately not imported by `coruscant.yml`, and no play-level `become`.

```yaml
---
- name: Copy container data onto the ZFS pools
  hosts: coruscant
  gather_facts: false
  roles:
    - migrate
```

`gather_facts: false` because every path is a literal or a group_var; gathering would only add a HOME-bearing fact set to the run.

- [ ] **Step 2: Add the mise task**

After `[tasks.tungol]` in `mise.toml`:

```toml
[tasks.migrate]
description = "Copy container data onto the ZFS pools (see docs/superpowers/specs/2026-12-12-docker-data-migration-design.md)"
run = "ansible-playbook migrate-data.yml --ask-become-pass"
```

- [ ] **Step 3: Verify the guard, the tags, and that coruscant.yml is untouched**

```bash
ansible-playbook migrate-data.yml --syntax-check
mise run migrate 2>&1 | tail -15
rg "migrate" coruscant.yml
```
Expected: syntax check passes; the bare run stops at the confirmation assert; `rg` finds nothing, proving `coruscant.yml` never imports the migration.

- [ ] **Step 4: Verify `never`-tagged cleanup cannot run by default**

Run: `ansible-playbook migrate-data.yml -e migrate_confirm=yes --check 2>&1 | rg -c "cleanup"`
Expected: `0` — the cleanup tasks are skipped without `--tags cleanup`, even in check mode.

- [ ] **Step 5: Commit**

```bash
git add migrate-data.yml mise.toml
git commit -m "feat(migrate): add the migration playbook and mise task"
```

---

### Task 10: Run the migration

This task changes the host. Everything before it is reversible; this is the part that stops services.

**Files:** none — this is execution against `coruscant`.

**Interfaces:**
- Consumes: everything from Tasks 1–9.

- [ ] **Step 1: Confirm the preconditions**

```bash
mise run coruscant -- --check --diff 2>&1 | tail -40
ssh ben@10.0.1.200 'findmnt -n -o TARGET --target /ssdpool/docker /hddpool/makemkv /hddpool/handbrake'
```
Expected: the dry run shows only the ten volume-path changes plus the two media containers; all three paths print, meaning the datasets are mounted.

- [ ] **Step 2: Copy the data (services stop here and stay stopped)**

```bash
mise run migrate -- -e migrate_confirm=yes
```
Expected: for each of the eleven services, `stopped`, `copy the data` reporting names, `assert the target is not empty` passing, `assert the copy is identical` passing, and the "Next:" message. Any failure stops the run with services left stopped — fix and re-run; the guard makes that safe.

- [ ] **Step 3: Confirm the containers are down and the data is on the pools**

```bash
ssh ben@10.0.1.200 'docker ps --format "{{.Names}}" | sort; echo ---; du -sh /ssdpool/docker/* /hddpool/makemkv /hddpool/handbrake'
```
Expected: `docker ps` lists only the eleven unmanaged containers (jellyfin, caddy, librechat, …) — no postgres, mongodb, meilisearch, openwebui, n8n, kestra, readeck, campfire, fizzy, makemkv, handbrake. `du` shows the sizes from the spec (~2 GB total on the SSD pool, 28 G and 37 G on hddpool).

- [ ] **Step 4: Converge, which repoints and restarts everything**

```bash
mise run coruscant
```
Expected: the ten containers recreated with new bind sources and started. If a later role fails, the play stops; fix and re-run `mise run coruscant` — every role is idempotent.

- [ ] **Step 5: Verify each service came back with its data**

```bash
mise run migrate -- -e migrate_confirm=yes --tags verify
```
Expected: no assertion failures. Every container's mount sources are under `/ssdpool/docker` or `/hddpool`; postgres reports ≥8 readeck tables; mongo lists ≥3 databases; Open WebUI has ≥1 user.

- [ ] **Step 6: Prove the re-run guard refuses after cutover**

The most dangerous invocation is the obvious one: running the playbook again. The source
is stale from the moment the converge started, so it must refuse.

Run: `mise run migrate -- -e migrate_confirm=yes 2>&1 | tail -15`
Expected: `FAILED!` on "refuse to copy over a live destination" for the first service,
with its message naming the reason. Nothing is stopped or copied. This is the one command
NOT to force past.

- [ ] **Step 7: Spot-check the two that would fail quietly**

```bash
ssh ben@10.0.1.200 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8081/health; docker logs --tail 20 n8n; docker logs --tail 20 fizzy'
```
Expected: `200` from llama-router; n8n and fizzy logs show a clean start with no `EACCES`/`SQLITE_CANTOPEN` — the uid-1000 pair is the one a root-owned copy breaks.

- [ ] **Step 8: Reclaim the root filesystem**

```bash
ssh ben@10.0.1.200 'df -h /; du -sh /home/ben/docker'
```
Expected: `/` used drops by ~67 GB (65 GB of media plus ~2 GB of state). The old directories still occupy the space until cleanup.

- [ ] **Step 9: Commit nothing**

Execution leaves the tree unchanged; if the run needed a fix, commit that fix on its own task.

---

### Task 11: Cleanup, once you are satisfied

**Files:** none.

- [ ] **Step 1: Remove the migrated sources only**

```bash
mise run migrate -- -e migrate_confirm=yes --tags cleanup
```
Expected: each migrated legacy path removed; the debug message lists the stale directories it kept.

- [ ] **Step 2: Confirm the unmanaged services were untouched**

```bash
ssh ben@10.0.1.200 'ls /home/ben/docker'
```
Expected: no postgres, mongodb, meilisearch, openwebui, n8n, kestra, readeck, campfire, fizzy, makemkv, handbrake — and all eleven unmanaged directories (jellyfin, caddy, conduit, unifi, actual, zot, qdrant, fn, librechat, continuwuity) still present.

- [ ] **Step 3: Reclaim the dead space, deliberately**

```bash
mise run migrate -- -e migrate_confirm=yes --tags cleanup -e migrate_cleanup_stale=yes
```
Expected: `ollama` (162 GB), `comfyui` (7.7 GB), `mongo`, `fizzy.bkp` removed. `/` used drops by a further ~170 GB.

- [ ] **Step 4: Update the README**

Add the two datasets and the `migrate` task to the tables in `README.md`, and replace the `Roles` table's `ai` row's ComfyUI mention if it has one.

```bash
git add README.md
git commit -m "docs: record the pool layout and the migrate task"
```

---

## Self-review notes

- Spec coverage: datasets (2), roots (1), role paths (3, 4), ComfyUI gate (5), guards and
  the two tables (6), copy and proof (7), verification and cleanup tiers (8), sequence and
  invocation (9), execution (10), cleanup (11).
- Uniform names across tasks: `docker_migrations`, `migrate_services`, `migrate_confirm`, `migrate_cleanup_stale`, `migrate_stale_paths`, `migrate_entry`, `migrate_service`.
- `llama-router` is deliberately absent from `docker_migrations`: it is already migrated,
  and the guard would refuse it.
- Review Focus items each have a check: converge-before-migrate (7 empty-target assert,
  10 Step 1), re-run after cutover (10 Step 6), uid 1000 (10 Step 7 logs), makemkv/handbrake
  cross-mount (4 Step 3), unknown or missing service (7 Step 6), unmounted pool (6 Step 3).

---

## Execution corrections (2026-12-12)

This plan was executed and the host migrated. Read this before following any code
block above: five of them are wrong in ways that mattered, and each was found
during execution or in the final review. The ledger with the full reasoning is
`.superpowers/sdd/2026-12-12-docker-data-migration/progress.md`.

1. **Task 7 Step 2 — stopping.** `community.docker.docker_container` with
   `state: stopped` **recreated openwebui without its data mount**: the module
   enforces the whole desired configuration even when stopping, and its default
   `volumes: []` means "no volumes". The implementation uses
   `command: docker stop <name>`. Do not "simplify" it back.
2. **Task 7 Step 3 — the non-empty assert.** Comparing entry counts, not
   "non-empty": `kestra/data` and `kestra/storage` are legitimately empty. And the
   source is counted **after** the stop — n8n deletes `crash.journal` on a clean
   shutdown, so a pre-stop baseline never matches.
3. **Task 8 Step 3 — cleanup.** Scope was not enough. `--tags cleanup` originally
   deleted every legacy path in the table, so a cleanup after a scoped migration
   (or between the copy and the converge) destroyed the only complete copy of the
   services it had been told to skip. It now proves the container mounts the
   **target** and that the target holds files, per service, before deleting.
   The plan's duplicated first `Remove the migrated source directories` block,
   with the `regex_replace` path list, was never implemented.
4. **Any command probe under `--check` needs `check_mode: false`.** Ansible skips
   `command` in check mode, so the probe returns empty stdout and its assert
   compares `''`. This was already broken in `roles/ai/tasks/llama.yml` and made
   every dry run fail. Mutating commands must NOT carry it.
5. **Secrets.** `mise run migrate` now wraps `fnox exec --`. Without it every
   `*_password` resolves to `''` and `postgresql_user` sets **empty passwords** on
   the real databases.
6. **ComfyUI** is dead, not merely unstarted: gated in Task 5, never migrated, and
   its 7.7 GB belongs to cleanup.
7. **verify.yml** gained a per-service "has files under its new paths" check and
   media write probes; the mongodb check tests for the `librechat` database by
   name, because a count of `>= 3` also passes on an empty cluster
   (`admin`, `config`, `local`).
