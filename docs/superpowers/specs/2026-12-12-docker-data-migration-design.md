# Docker Data Migration to the ZFS Pools — Design

**Date:** 2026-12-12
**Status:** Draft for approval
**Builds on:** `2026-12-07-ai-role-llama-cpp-router-design.md`, which deferred this
work explicitly ("Moving `openwebui`/`comfyui` data to the SSD pool … `docker_data_root`
makes it a later one-line move per service").

## Intent

Container state lives in `~/docker` on `nvme0n1p2` (`/`, ext4, 914 GB, 367 GB used),
shared with the operating system. `llama-router` is the only service already on a pool.
Everything else — ~2 GB of app state, plus 65 GB of media working space — is
on the root filesystem, where it competes with the OS and is unprotected.

This change moves each managed container's data onto the pools, repoints the roles at
the new paths, and proves every service came back with its data intact. **Restructuring
the roles into per-tool roles is a separate, later change.** This one keeps the current
seven area roles and only swaps path expressions, so the migration can be reviewed and
reversed on its own.

## Goals

- Every managed container's data lives on a pool: app state on `/ssdpool/docker/<tool>`,
  media working space on `/hddpool/<tool>`, one dataset per media tool.
- `docker_data_root` and `media_data_root` are defined once (not in `roles/ai`), and
  every role references them.
- The new datasets exist in `storage_zfs_datasets`, so a rebuild from scratch recreates
  the layout the roles expect.
- Each of the 12 managed services is confirmed running **with its data**, by a per-service
  check, not by "the container is up".
- `migrate-data.yml` exists in the repo, is idempotent, and is never part of
  `coruscant.yml`.

## Non-goals

- Per-tool roles, the network consolidation, the `docker` base role, tag coverage.
  All later.
- The 11 running containers with no definition in this repo: `jellyfin`, `librechat`,
  `librechat-rag`, `unifi`, `actual-server`, `conduit`, `zot`, `qdrant`, `fn`,
  `fizzy-mcp`, `caddy`. Their data moves when they get roles. `hddpool/media` and its
  `tvshows`/`movies` children go with `jellyfin` — agreed 2026-12-12: left undeclared
  until Jellyfin is a role here.
- Deleting anything. `~/docker/ollama` (162 GB), `~/docker/comfyui` (7.7 GB, dead),
  `~/docker/mongo` (62 MB, superseded by `mongodb`), `~/docker/fizzy.bkp` (8.5 MB) and
  every migrated source directory stay on disk until an explicit `cleanup` run.
- Postgres/Mongo recordsize tuning. Noted as a follow-up, not applied here: the
  databases total 138 MB and none of them is a bottleneck yet.

## Anti-goals

- A service that comes back up on an **empty** directory. If postgres starts against an
  empty path it runs `initdb`, serves a fresh cluster, and the real data sits orphaned
  beside it. The sequence below makes that impossible; any change to it must too.
- A migration that can run by accident. It requires an explicit confirmation flag.
- Deleting the source before the service has been verified on the destination.
- Data written to a pool that is not mounted. `/hddpool` unmounted means 65 GB of
  media lands on `/`.

## What the host actually looks like

Confirmed against the running host, not just the repo:

| Service | Current bind | Size | Runs as |
| --- | --- | --- | --- |
| `postgres` | `~/docker/postgres/data` → `/var/lib/postgresql` | 87 MB | root |
| `mongodb` | `~/docker/mongodb/data` → `/data/db` | 51 MB | root |
| `meilisearch` | `~/docker/meilisearch/data` → `/meili_data` | 7.2 MB | root |
| `openwebui` | `~/docker/openwebui` → `/app/backend/data` | 1.8 GB | root |
| `n8n` | `~/docker/n8n/data` → `/home/node/.n8n` | 1.6 MB | 1000 |
| `kestra` | `~/docker/kestra/{storage,data,tmp}` | 1.5 MB | root |
| `readeck` | `~/docker/readeck/data` → `/readeck` | 16 KB | root |
| `campfire` | `~/docker/campfire/data` → `/rails/storage` | 328 KB | root |
| `fizzy` | `~/docker/fizzy/data` → `/rails/storage` | 17 MB | 1000 |
| `makemkv` | `~/docker/makemkv/{config,output}` | 28 GB | root |
| `handbrake` | `~/docker/handbrake/{config,output}` + makemkv output | 37 GB | root |
| `comfyui` | `~/docker/comfyui/{models,…}` | 7.7 GB | root — **dead, not migrated** |
| `llama-router` | `/ssdpool/docker/llama-router/{cache,config}` | 34 GB | **already migrated** |

Notes that shape the plan:

- **`comfyui` is dead and is being retired.** The container has not run, the models are
  unused, and its task file nevertheless builds `comfyui:main` and starts it with
  `state: started`, so a plain converge would resurrect it as a second GPU consumer beside
  `llama-router` on a 16 GB card. It is **not** migrated: the 7.7 GB is stale data headed
  for cleanup. The include gains `when: comfyui_enabled | default(false)` in this change so
  step 3 cannot start it; deleting the task file belongs to the role refactor.
- **Postgres 18's `PGDATA` is `/var/lib/postgresql/18/docker`**, so the cluster sits at
  `~/docker/postgres/data/18/docker`. The bind target stays `/var/lib/postgresql`; do not
  "fix" it to `/var/lib/postgresql/data`.
- **`~/docker/postgres` reports 16 KB from the host and 87 MB from inside the container**
  because `18/docker` is `root`-owned and mode `700`. Sizes must be measured in-container
  or as root, or the copy gets verified against the wrong number.
- **The databases are nearly empty.** `kestra` has 0 tables and its container sets no
  database env at all — it runs on embedded H2, so the provisioned `kestra` database is
  currently decoration. `librechat` has 2 tables and 0 rows; `readeck` has 8 tables and is
  the only real consumer. Postgres is not the risk here; volume ownership is.
- **`handbrake` mounts `makemkv`'s output** (`→ /storage`). Both output paths move
  together or neither does.
- **`/hddpool/media` and its `tvshows`/`movies` children are already datasets** (created
  out of band; `findmnt` reports sources `hddpool/media/tvshows` and
  `hddpool/media/movies`, holding ~125 GB of library). They belong to Jellyfin, which has
  no definition in this repo, so they stay unmanaged and undeclared. The media *working*
  space this change manages goes directly under the pool root instead, as
  `hddpool/makemkv` and `hddpool/handbrake`. Nothing is nested under the library, and the
  migration never writes into `hddpool/media`.

## Approaches considered

1. **Repoint in roles, move by hand over SSH.** No new code, lowest risk for a
   one-time job, but nothing is written down and `tungol` gets the same work again from
   memory.
2. **A one-shot `migrate-data.yml` in the repo, never imported by `coruscant.yml`.**
   Per-service copy with guards, dry-run friendly, audit-able, reusable. ~100 lines.
   **Chosen.**
3. **Idempotent migration baked into each service role.** Convenient, but a normal
   converge could then move live data mid-run, and the daisy-chain stays forever.

## Decisions

### Layout

- `docker_data_root: /ssdpool/docker` (moved out of `roles/ai/defaults`, into
  `group_vars/all/main.yml`), one directory per tool: `/ssdpool/docker/postgres`, etc.
  Plain directories, not per-service datasets — `llama-router` already works this way and
  12 more datasets buys nothing today. Revisit if a service needs its own snapshot policy.
- `media_data_root: /hddpool`, with `makemkv/{config,output}` and
  `handbrake/{config,output}` under it. Each tool's root is its own dataset, so the pool
  root holds only datasets: `/hddpool/makemkv`, `/hddpool/handbrake`. Config is small but
  keeping a tool's data in one tree is worth more than the bytes it saves.
- `comfyui`'s models are **not** moved: the tool is dead (see below), so 7.7 GB is left
  where it is for cleanup rather than copied to the SSD for nothing.

### Datasets added to `storage_zfs_datasets`

- `hddpool/makemkv` and `hddpool/handbrake`, `compression: off`, `recordsize: 1M`,
  `atime: off`.

No `media` dataset is declared. The existing `hddpool/media` library belongs to Jellyfin,
which this repo does not manage; declaring it would claim ownership of 125 GB of film the
playbook has no business touching, and a rebuild from scratch would then create empty
`tvshows`/`movies` datasets that look managed but hold nothing.

Those properties are chosen for video, not defaults: the payload is large sequential
MKVs and MP4s that are already compressed, so zstd spends CPU to save nothing, and a 1 MB
record size keeps the write path to one record per file chunk instead of 128.

Datasets only; the migration creates `config/` and `output/` inside them.

Headroom, measured: `ssdpool` has **1.7 TB free of 1.8 TB** and `hddpool` **21.6 TB free of
21.6 TB**. A copy (never a move) peaks at ~2 GB more on `ssdpool` and ~65 GB on `hddpool`, Both
pools have room by three orders of magnitude, so the migration runs in one pass; the
free-space assert below exists to protect the next host, not this one.

Both new media datasets are empty, so there is no populated-directory problem — but worth
knowing for later: a directory that already holds data cannot be turned into a dataset in
place. ZFS refuses to mount over it and leaves the dataset created but unmounted, which
would sail past a `zfs create` and then fail the mountpoint assert.

### Sequence

1. `mise run coruscant --tags storage` — create the new datasets.
2. `mise run migrate -- -e migrate_confirm=yes` — per service, in this order:
   1. **Pre-flight, container still running:** capture the counts the verify step will
      compare against, via `docker exec` inside the container (so no host database
      credentials and no dependency on the service listening on the host).
   2. **Guard:** assert the container's *current* bind is still the legacy path. If a
      service already points at the pool — a second run, a partially completed run —
      stop and say so. This is what makes a re-run safe after cutover: copying the stale
      source over a live destination would destroy every write since the migration.
   3. **Stop** the container and set `restart_policy: no`.
   4. **Copy** with `rsync -aHAX --numeric-ids` from the legacy path to the pool path.
      Source untouched, container left stopped.
3. `mise run coruscant` — the roles now point at pool paths, so `docker_container`
   recreates each container against the new bind and starts it, and restores
   `restart_policy: always` from the role definition.
4. `mise run migrate -- -e migrate_confirm=yes --tags verify` — per-service assertions
   (below).
5. Days later, `--tags cleanup` — see the allow-list under safety mechanics.

Leaving containers stopped between steps 2 and 3 is deliberate: restarting on the old
bind would let the service write to the source after the copy, and those writes would be
silently lost when step 3 repoints it. Downtime is the length of the copy — seconds for
everything except `makemkv` and `handbrake` — the two 30 GB+ copies.

**Partial converge.** Step 3 is a whole-playbook run, and a task failure aborts the play
for that host, so a failure in `ai` would leave `pkm` and `collab` stopped with their data
already copied. Recovery is to fix the failure and re-run `mise run coruscant`; every role
is idempotent and the pre-flight guard keeps step 2 out of the way. To keep `ai` from
being the thing that fails, ComfyUI's task file is gated behind `comfyui_enabled`
(default `false`) so it cannot start at all.

### Verification per service

Nothing here is "container is up"; each check reads the data back.

**Layer 1 — the copy is byte-identical (run while stopped, in step 2).** After each
service's copy, re-run the same rsync in dry-run mode:

```
rsync -aHAXn --numeric-ids --itemize-changes <legacy>/ <target>/
```

Empty output means the destination is an exact match for the live source. This replaces
capturing pre-move row counts: it compares against the source itself, at the only moment
the comparison is meaningful (before the converge, while nothing is writing), and it works
identically for every service instead of one bespoke query each. It must run *before* step
3 — postgres and the SQLite-backed services write on start, so a file-level comparison
later would always report differences.

**Layer 2 — the service is serving its data (run after the converge, in step 4).**

| Service | Check |
| --- | --- |
| `postgres` | `pg_stat_user_tables` non-empty for `readeck`; `readeck` database present |
| `mongodb` | `adminCommand({listDatabases:1})` includes `librechat` |
| `meilisearch` | `/health` returns `available` |
| `openwebui` | `webui.db` present; user table has rows |
| `n8n` | `database.sqlite`/config present under `.n8n` |
| `kestra` | H2 file present; flows load (tutorial flows stay disabled) |
| `readeck` | container log has no DB error; `bookmark` table reachable |
| `campfire`, `fizzy` | `storage/` database present |
| `makemkv`, `handbrake` | `config` present, `output` writable |
| `comfyui` | not migrated — dead; gate the include so it cannot start |
| `llama-router` | unchanged; already on the pool |
| all ten | `docker inspect` reports mount sources under the new roots |

The uniform `docker inspect` check catches the failure that matters most: a container
recreated against a path the role computed differently from the migration.

### Safety mechanics

- **Mountpoints.** `migrate-data.yml` asserts `/ssdpool/docker`, `/hddpool/makemkv` and
  `/hddpool/handbrake` are each their own mountpoint before copying anything. Asserting
  the two tool datasets rather than `/hddpool` is deliberate: it catches a dataset that
  was created but never mounted, and `/hddpool` unmounted would put 65 GB of media on `/`.
- **Headroom.** It also asserts free bytes on both pools exceed the pending copy by a
  wide margin, so a full pool fails the run instead of ENOSPC-ing halfway through a copy.
- **Confirmation.** It requires `-e migrate_confirm=yes`; without it, a `fail` message
  names the flag.
- **Re-run guard.** Per service, as step 2.2 above: copy only while the container's bind
  is still legacy.
- **No auto-restart.** `restart_policy: no` while a service is stopped. `docker stop` alone
  is not enough: Docker ignores a manual stop until the daemon restarts, so a reboot or a
  Docker upgrade mid-migration would bring all twelve back on their old binds and write
  into the source after it was copied.
- **Legacy root as a literal.** `docker_legacy_root: /home/ben/docker` lives in
  `group_vars/all/main.yml` next to the new roots. They cannot be HOME-derived: `ansible.cfg` disables play-level `become` precisely
  because `become` hands tasks `/root` as HOME (Ansible runs sudo with `-H`), so the
  source would silently resolve to `/root/docker`. Privilege escalation stays per-task for
  the reads of root-owned `mode: 700` data and the writes into root-owned pool roots.
- **Invocation.** A `migrate` task in `mise.toml` mirrors the other playbook tasks
  (`coruscant`, `tungol`) so the run gets `--ask-become-pass` and cannot be typed wrong.
- **Check mode** runs `rsync --dry-run --itemize-changes` and reports the copy size.
- **Cleanup allow-list.** `--tags cleanup` removes only the ten migrated source
  directories, named explicitly; it refuses on any other path under `~/docker`. Stale
  directories — `ollama`, `comfyui`, `mongo`, `fizzy.bkp` — are a second explicit list
  behind `-e cleanup_stale=yes`, because they are data removal rather than relocation and
  nobody should get 170 GB of deletion by running the obvious command. Eleven unmanaged
  containers keep live data in the same tree, so a delete-everything pass would be
  unrecoverable.
- **Rollback** is `docker start <name>` plus reverting the two vars: the source directory
  was only copied from, never moved. Valid until step 3 runs and the container is
  recreated against the pool.

### Role changes (path expressions only)

| Role | Replaces | With |
| --- | --- | --- |
| `database` | `~/docker/{postgres,mongodb,meilisearch}` | `{{ docker_data_root }}/…` |
| `ai` | `~/docker/openwebui`, `docker_data_root` | `{{ docker_data_root }}/openwebui`; `docker_data_root` default moves to `group_vars/all`; comfyui include gated off |
| `automation` | `~/docker/{kestra,n8n}` | `{{ docker_data_root }}/…` |
| `pkm` | `~/docker/readeck` | `{{ docker_data_root }}/…` |
| `collab` | `~/docker/{campfire,fizzy}` | `{{ docker_data_root }}/…` |
| `media` | `~/docker/{makemkv,handbrake}` | `{{ media_data_root }}/…` (plus makemkv's
  output path inside `handbrake.yml`, which moves with it) |
| `storage` | dataset list | `hddpool/{makemkv,handbrake}` datasets |

Directory-creation tasks gain `become: true, owner/group/mode` since the pool roots are
`root`-owned, unlike `$HOME`. Ownership must match what each container already runs as —
`root` for most, `1000` for `n8n` and `fizzy` — or the service starts on an unreadable
mount.

## Resolved during review

- **ComfyUI is dead** (2026-12-12). Not migrated, not started: gated behind
  `comfyui_enabled: false`, its 7.7 GB added to the stale cleanup list, task file deleted
  in the role refactor.
- **Cleanup is two-tier.** Migrated sources go on a plain `--tags cleanup`; the stale
  directories need `-e cleanup_stale=yes` as well.
- **`hddpool/media` and Jellyfin** stay undeclared until Jellyfin is a role here.

## Left to the builder

- Exact rsync flags and `changed_when` parsing for `--info`/`--out-format`.
- Whether `cleanup` deletes or renames old directories to `<path>.pre-migration`.
- File organisation of `migrate-data.yml`: one `tasks/migrate/<service>.yml` per service
  under a small role, or inline `include_tasks` in the playbook.
