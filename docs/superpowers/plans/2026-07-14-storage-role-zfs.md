# Storage Role (ZFS) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `storage` role with a config-driven ZFS task that creates `hddpool` (raidz2) and `ssdpool` (striped mirrors / raid10) plus datasets, leaving disk serial placeholders for the user to fill in.

**Architecture:** Follow the repo's existing role pattern (`defaults/` + `tasks/` + `meta/`, `include_tasks` per sub-feature). `tasks/main.yml` installs ZFS packages and includes `tasks/zfs.yml`, which creates pools idempotently (guard via `zpool list`) from a `vdevs` schema, then datasets via `community.general.zfs`. Disks referenced by `/dev/disk/by-id/` serial paths.

**Tech Stack:** Ansible, community.general (already in `requirements.yml`), zfsutils-linux.

**Spec:** Conversation: two pools — hddpool raidz2 (mechanical), ssdpool raid10 (SSD); config-driven; serials filled in later by user.

## Global Constraints

- Match existing role conventions: `meta/main.yml` with `dependencies: []`, kebab/yaml style, `include_tasks` per feature.
- No hardcoded pools: everything driven by `storage_zfs_pools` / `storage_zfs_datasets` defaults, overridable per host.
- Disks must be referenced by `/dev/disk/by-id/` paths (serial-stable), placeholders to be filled in.
- Pool creation must be idempotent — skip pools that already exist.

## Review Focus

- `zpool create` command assembly: raid10 = multiple unnamed `mirror` vdevs; raidz2 = single `raidz2` vdev. Flat pools (no vdev type) must also work.
- Placeholder serial paths must be obvious and fail safely (create will fail if path doesn't exist — acceptable, they get filled in before first run).

## Tasks

### Task 1: Create the storage role skeleton

Files:
- `roles/storage/meta/main.yml` — `dependencies: []`
- `roles/storage/defaults/main.yml` — `storage_zfs_pools` (hddpool: one raidz2 vdev, 4 placeholder HDDs; ssdpool: two mirror vdevs, 4 placeholder SSDs) and `storage_zfs_datasets: []` with a commented example.
- `roles/storage/tasks/main.yml` — install `zfsutils-linux` + `linux-headers-generic`-equivalent (Ubuntu: `zfsutils-linux`), include `zfs.yml`.

- [ ] Write the three files
- [ ] `ansible-lint`/syntax check passes (`ansible-playbook --syntax-check coruscant.yml`)

### Task 2: Implement tasks/zfs.yml

Files:
- `roles/storage/tasks/zfs.yml`:
  1. `zpool list -H -o name` (registered, `changed_when: false`, `failed_when: false` for no-pool case)
  2. Create each pool in `storage_zfs_pools` not already present; command assembled from `pool.name` + each vdev (`type` optional + `members` joined by spaces); `-f` flag; `changed_when` tied to actual execution.
  3. Create datasets from `storage_zfs_datasets` with `community.general.zfs`, passing `extra_zfs_properties` (optional per dataset).
  4. Debug task listing disk serials (`lsblk -o NAME,SERIAL,SIZE,ROTA,MODEL`) tagged `['never', 'serials']` so the user can run `--tags serials` to get the by-id mapping when filling in placeholders.

- [ ] Write the file
- [ ] Syntax check passes

### Task 3: Wire the role into the playbook

Files:
- `coruscant.yml` — add `storage` as the first role (storage before services).

- [ ] Edit playbook
- [ ] `ansible-playbook --syntax-check coruscant.yml` passes
- [ ] Commit

### Task 4: Verification

- [ ] `ansible-playbook --syntax-check` for both playbooks passes
- [ ] Confirm placeholders are clearly marked for the user to fill in serials
