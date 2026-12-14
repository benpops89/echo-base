# Immich — Design

**Date:** 2026-12-14
**Status:** Implemented and verified 2026-12-14 (plan:
`docs/superpowers/plans/2026-12-14-immich.md`). Verified on the host: four
`hddpool/immich*` datasets each report themselves from `findmnt`; Postgres runs the
vchord image with `shared_preload_libraries=vchord,vector` and readeck's data
intact; the caddy route set grew from eight hostnames to nine with
`photos.poppylabs.dev`; a full converge is `changed=0` with identical container
IDs; the CUDA variant was converged and reverted with llama-router's container ID
unchanged.
**Deviations:** Immich v3.4.2 has no TOTP 2FA — passkeys are the second factor and
can only be enrolled at the published origin, so the first publish is
password-only until that is done. An empty library is still allowed by one flag
until the first photo arrives, because the guard (correctly) ignores Immich's
`.immich` marker files.
**Depends on:** `2026-12-12-per-tool-roles-design.md` (the per-tool role shape this
follows) and the caddy label contract in `AGENTS.md`.

## Intent

Family photos and videos currently live on phones, roughly 0.5 TB, with no copy
that anyone controls. This replaces the phone-as-the-only-copy arrangement with a
self-hosted Immich: phones back up to `coruscant` automatically, the originals
land on the pool, and viewing, search and transcoding happen on hardware we own.

Immich is the first tool in this repo that needs two things the repo has never
had: a **key-value store** (its job queue is a valkey instance) and a **database
extension the shared image does not carry** (VectorChord, for face and CLIP
embeddings). Both are solved at the platform level rather than by running private
copies, because the next tool that needs either should not solve it again.

## Goals

- One `immich` role, tagged `immich`, that converges the whole service: server,
  machine learning, its database and its queue.
- **One Postgres server.** `roles/postgres` gets an image that carries VectorChord
  alongside pgvector, declares `immich` beside `readeck`, and creates the
  extensions Immich requires. No second cluster, no second role.
- **One valkey role**, shared, named `valkey`, owning the only key-value store on
  the host. Tools declare their use of it where it lives, the same way they do
  with postgres and mongodb.
- Photos on `hddpool` with the irreplaceable parts in their own datasets, the
  database on `ssdpool`, and the playbook's pool guard extended to cover the
  library.
- Machine learning: CUDA for the one-off initial backfill with llama-router
  stopped, CPU for steady state.
- `photos.poppylabs.dev` published through caddy, cert via the existing
  Cloudflare DNS challenge — but only after the owner account exists.

## Non-goals

- **Backups.** Offsite and snapshots remain the README's "biggest gap" and are
  their own project. This design only makes the library easy to back up later by
  keeping originals and derived assets in separate datasets.
- External libraries (read-only mounts of existing folders). Every photo arrives
  through the app; nothing exists on disk to adopt.
- Multi-user administration beyond creating an owner account, shared albums, or
  partner accounts. Those are UI decisions, not infrastructure.
- Migrating photos *off* Google/Apple Photos archives. If that becomes a task it
  is `immich-go`, run from a workstation, not a role.
- Replacing the storage library's organisation (Jellyfin's read-only mounts stay
  as they are).
- Per-tool ACL users in valkey. See "Isolation" below for why one password is the
  right bar.

## Anti-goals

- **A second Postgres.** Two clusters means two backup paths, two upgrade paths
  and one more thing to remember.
- **An image built in this repo** for the database, if an upstream image already
  has both extensions.
- **Losing the library.** An empty `library`/`upload` must fail the converge, not
  be silently recreated.
- **Coupling to llama-router.** Immich's converge must never stop or start
  another role's container; the GPU window is a documented operator sequence.
- **Data on `/`.** The playbook refuses to create container data outside a pool;
  the library must be declared in that list, and the role must check the datasets
  are actually mounted rather than accepting plain directories.
- **An unclaimed admin.** Immich's first-boot page gives admin to whoever loads
  it first. The site must not be world-reachable until the owner account and its
  2FA exist.
- **Publishing a photo library without 2FA.** The internet-facing login is the
  only gate on every original we own.

## Constraints found

- **Immich is not one container.** `immich-server`, `immich-machine-learning`,
  and a valkey instance. (Its own Postgres is replaced by ours.)
- **It demands VectorChord.** Immich v3.4.2 accepts `vchord >=0.3 <2`; without it
  it refuses to boot (`No vector extension found`). pgvector alone will not do.
- **It also needs contrib extensions**: `uuid-ossp`, `unaccent`, `cube`,
  `earthdistance`, `pg_trgm`, created by its first migration.
- **The ML device is chosen by the image tag, not an env var.** There is no
  `MACHINE_LEARNING_DEVICE` in v3; `-cuda` selects the CUDA build. Switching
  CPU↔GPU is therefore an image tag plus `device_requests`, which is a role
  variable.
- **The GPU already has an owner.** The RTX 4060 Ti (16 GB) shows 10.6 GB used by
  llama-router at `llama_ctx_size: 65536`.
- **Immich writes to `/data` as root** (no `USER` in the server image), and to
  `/cache` as root; the valkey image runs as uid 999 and expects `/data` writable
  by 999.
- `photos.poppylabs.dev` already resolves to 10.0.1.200 via the wildcard, so no
  terraform or Cloudflare change is needed.
- `hddpool` has 21.5 TB available; 0.5 TB of originals plus thumbnails and
  transcodes is comfortable.
- **`mise run coruscant` does not wrap `fnox`**, so it resolves every secret to
  `''` — contrary to `AGENTS.md`. `mise run migrate` already wraps it correctly.
- **`roles/llama_router` tags every task `llama`**, not its own name, so
  `--tags llama_router` matches nothing and exits successfully.

## Approaches

### The database: how one Postgres carries VectorChord

1. **Swap the shared image to `tensorchord/vchord-postgres:pg18-v1.1.1`
   (chosen).** Verified against the published image config: it is the official
   `postgres:18.3` (bookworm) image plus VectorChord 1.1.1 and pgvector 0.8.2, it
   sets the same `PGDATA=/var/lib/postgresql/18/docker` our role already mounts,
   and its `CMD` preloads `shared_preload_libraries=vchord,vector`. Contrib
   extensions come from the base image. Cost: a one-time postgres restart
   (readeck down for seconds), and the repo's image provenance is now
   "upstream rebuild of the official image" rather than Docker Official.
2. **Keep `pgvector/pgvector` and build a derived image in this repo** that
   installs the `postgresql-18-vchord_1.1.1-1_amd64.deb` release. Full control of
   the base and both extensions, and self-documenting, at the cost of a build step
   in the role, a Dockerfile to maintain, and an untested build path in a repo
   that has no image builds today.
3. **Run Immich's own postgres image as a second cluster.** Rejected by you, and
   it is the reason this section exists.

### Machine learning

1. **CUDA for the backfill, CPU afterwards (chosen).** The image tag is a role
   variable, so the switch is a converge, not a code change. The initial 0.5 TB
   pass finishes in minutes; steady state (a trickle of new phone uploads) costs
   the 24 cores some background time and takes no VRAM from llama-router.
2. **CUDA always.** Fastest, but 2–4 GB of ML VRAM on top of llama-router's
   10.6 GB will force a smaller context or fail a chat while jobs run.
3. **CPU always.** Simplest, but the first backfill becomes a day of processed
   photos instead of an evening.

### The queue

1. **A shared `valkey` role, declared consumers (chosen).** Matches how postgres
   and mongodb already work: the store lives in one role, and a tool using it adds
   itself to that role's defaults. Immich gets its own DB index, not just its own
   keyspace, so a second user later cannot collide with the job queue.
2. Immich running its own valkey container. Fewer moving parts today, but the
   next tool that needs a queue starts a second one, which is the pattern you
   asked to avoid for databases.

## Design

### `roles/valkey` (new)

Shared key-value store, in `coruscant.yml` right after `mongodb`.

- `valkey_image: valkey/valkey:9.2.2` (verified tag; the image runs `/data` as
  999:999 and starts `valkey-server`).
- `valkey_data_path: "{{ docker_data_root }}/valkey"`, owner `999`, group `999`.
  Mounted at `/data` with append-only persistence on, so a restart does not drop a
  queue mid-job.
- `--requirepass` from `valkey_password` (fnox `valkey/password`,
  `group_vars/all/secrets.yml`), asserted non-empty before the container starts —
  the same guard as openwebui and mongodb, because a blank password would
  silently accept anything on `app`.
- One container on the `app` network. Not published on the host: nothing outside
  Docker needs it, unlike postgres whose modules connect over 127.0.0.1.
- `valkey_clients`, the equivalent of `postgres_databases`, in its defaults:

  ```yaml
  valkey_clients:
    - name: immich
      dbindex: 0
  ```

  Unlike the postgres lists this drives no creation: valkey has 16 indexes and
  they need no provisioning. It drives one assert — the indexes are unique — so
  the list is not dead config, and it records who owns which index. **Isolation
  is one shared password plus a separate index: that is collision avoidance, not
  a security boundary, and the role comment says so.** A tool needing a real
  boundary would have to grow ACL users, which is a different design.
  `immich` therefore keeps its own `immich_redis_dbindex: 0` default and the
  assert checks the two agree rather than the number being typed twice with no
  cross-check.

### `roles/postgres` (changed)

- `postgres_version` becomes `postgres_image:
  "tensorchord/vchord-postgres:pg18-v1.1.1"`, pinned like every other image in the
  repo and still overridable, with the previous pin recorded in a comment beside
  it so a failed swap is one `-e` away from the old image.
- **Read-only probes before the container task** (`check_mode: false`), so a swap
  that cannot work fails before postgres is stopped:
  - `SHOW data_directory` inside the running container equals
    `/var/lib/postgresql/18/docker` (the image's own `PGDATA`);
  - `pg_available_extensions` in the *new* image can only be checked after it
    starts, so the post-start probe is a `psql -c "select name, default_version
    from pg_available_extensions where name in ('vchord','vector')"` with an
    assert, and `SHOW shared_preload_libraries` contains `vchord`. If either
    fails the operator reverts the pin; the failure is loud and the reminder is in
    the README.
- **Password hygiene, mirroring mongodb** (`6dfa405`): a non-empty-password assert
  over `postgres_users`, and `update_password: "{{ postgres_update_password |
  default('on_create') }}"` on the user task. This closes an existing hazard — the
  module default rewrites passwords on every run, so a converge under a missing
  `fnox` entry would set readeck's live password to `''` on the very run that
  swaps the image. Rotation stays possible with
  `-e postgres_update_password=always`.
- `postgres_users` gains `immich` with `immich_db_password`; `postgres_databases`
  gains:

  ```yaml
  - name: immich
    owner: immich
    comment: Database for immich
    encoding: UTF-8
    extensions:
      - vchord
      - cube
      - earthdistance
      - pg_trgm
      - unaccent
      - uuid-ossp
  ```

  The role's existing `subelements('extensions')` loop already creates these as
  the superuser, so the Immich user needs no elevated rights of its own. Its
  migrations run `CREATE EXTENSION IF NOT EXISTS` for the same list and are
  satisfied by what already exists.
- The container keeps its data directory and its published `5432`. The swap is
  image-only; the cluster is not re-initialised.

### `roles/immich` (new)

Two containers, one role, every task tagged `immich`.

- `immich_version: v3.4.2`; `immich_ml_variant: ""` (empty = CPU image, `-cuda`
  = GPU image). Images `ghcr.io/immich-app/immich-server:{{ immich_version }}` and
  `ghcr.io/immich-app/immich-machine-learning:{{ immich_version }}{{ immich_ml_variant }}`.
- `immich_data_path: "{{ media_data_root }}/immich"` (mounted whole at `/data`),
  `immich_model_cache_path: "{{ docker_data_root }}/immich/model-cache"`
  (mounted at `/cache` on the **machine-learning container only**; the server's
  own caches live under `/data`). Owner `0:0` for both directories: the server and
  ML images both run as root.
- **Mountpoint assertion, before any directory is created** (the
  `roles/llama_router` pattern: `findmnt -n -o TARGET`, `check_mode: false`): each
  of `hddpool/immich` and its children must report itself as the mountpoint. A
  plain directory passing the playbook-level guard (which only asks "is the
  nearest existing parent zfs?") is exactly how the datasets would silently become
  ordinary folders. `docker/tasks/directory.yml` then creates directories *inside*
  mounted datasets, which is correct.
- Datasets, declared in `host_vars/coruscant.yml`, so a later backup job can take
  originals and skip derived assets:

  | Dataset | Contents | Backed up later |
  | --- | --- | --- |
  | `hddpool/immich` | `/data` root, incl. `thumbs/`, `encoded-video/`, `profile/` | no |
  | `hddpool/immich/library` | originals after the storage template moves them | **yes** |
  | `hddpool/immich/upload` | originals awaiting that move | **yes** |
  | `hddpool/immich/backups` | Immich's nightly database dumps | **yes** |

  All four inherit `compression=off`, `recordsize=1M`, `atime=off` from the
  parent: photos and video are already compressed. Because the children are
  mounted on the host under the parent, one bind mount of `/data` exposes them.
- `immich-server`: networks `app` **and** `caddy`; `labels: "{{ caddy_common_labels
  | combine(immich_caddy_labels) }}"` with
  `immich_caddy_labels: {caddy: photos.poppylabs.dev, caddy.reverse_proxy:
  immich-server:2283}`. Environment: `TZ`, `DB_HOSTNAME=postgres`,
  `DB_USERNAME=immich`, `DB_DATABASE_NAME=immich`,
  `DB_PASSWORD={{ immich_db_password }}`, `REDIS_HOSTNAME=valkey`,
  `REDIS_PASSWORD={{ valkey_password }}`, `REDIS_DBINDEX={{ immich_redis_dbindex }}`,
  `IMMICH_MACHINE_LEARNING_URL=http://immich-machine-learning:3003`. No published
  ports; caddy reaches it over the `caddy` network.
- `immich_publish: true` gates the caddy label and the `caddy` network **reduced
  to the label**: publishing is the desired state, and the bootstrap run sets it
  `false` (see below) so the unclaimed-admin page is never reachable.
- Hardware transcoding (NVENC) is enabled for video: `device_requests` for the
  nvidia driver plus `NVIDIA_VISIBLE_DEVICES=all`, gated on
  `immich_hw_transcoding` (default `true`). Independent of `immich_ml_variant` by
  design: it costs ~0.4 GB and only while a video is transcoded, whereas ML holds
  VRAM across jobs. **My call**, and the first thing to turn off if the GPU ever
  shows contention.
- `immich-machine-learning`: network `app` only, `device_requests` for the nvidia
  driver **only when `immich_ml_variant` is `-cuda`**. `MACHINE_LEARNING_MODEL_TTL`
  left at its default so models unload after five idle minutes and hold no VRAM.
- Empty-data guard, the jellyfin/caddy pattern: `immich_allow_empty_data: false`
  by default; count entries in `library` and `upload` and refuse to start when
  both are empty (a missing directory counts as empty). The bootstrap run passes
  `-e immich_allow_empty_data=true`; every later converge that finds the library
  empty fails.
- `coruscant.yml`: role after `jellyfin`, and
  `{ path: "{{ media_data_root }}/immich", pool: hddpool }` added to
  `container_data_roots` so the unmounted-pool guard covers the library.

### `mise.toml` and `roles/llama_router` (two small fixes, own commits)

- `coruscant` and `tungol` tasks become `fnox exec -- ansible-playbook ...`, as
  `migrate` already does and `AGENTS.md` already requires. Without it every
  `*_password` is `''`, which is the exact hazard `roles/postgres` is being
  taught to assert against. Every documented invocation keeps working; the
  change is that it now has secrets.
- `roles/llama_router` tasks retag from `llama` to `llama_router`, so the tag
  matches the role name as `AGENTS.md` requires. Until this lands, the runbook
  uses `docker start llama-router` and never the silent no-op.

### First deploy (numbered, replaces "just converge")

`fnox check` healthy first. Each step is a separate converge on purpose: the
storage part creates the datasets, the postgres part does the image swap and the
schema, and only the last one can fail without touching readeck.

1. `mise run coruscant -- --tags storage` — creates the four `hddpool/immich`
   datasets and mounts them.
2. `mise run coruscant -- --tags postgres` — swaps the image, restarts
   `postgres`, creates the `immich` user/database and the six extensions. Verify
   `readeck` still serves a page and its password did not move (the `on_create`
   change is what makes this true).
3. `mise run coruscant -- --tags valkey` — starts the queue.
4. `mise run coruscant -- --tags immich -e immich_allow_empty_data=true -e
   immich_publish=false` — first boot with no reachable route, CPU ML.
5. Create the owner account at `http://10.0.1.200:2283` over SSH port-forward,
   enable 2FA, then converge step 4 again without `immich_publish=false` so
   `photos.poppylabs.dev` goes live.
6. Point phones at the site; backups begin.
7. **GPU window:** `docker stop llama-router`; converge
   `--tags immich -e immich_ml_variant=-cuda`; let the initial backup and job
   queue drain; converge `--tags immich` (CPU) and `docker start llama-router`.

Nothing in step 7 is managed state: no role starts or stops another role's
container, and a converge of `immich` alone never touches llama-router.

### Verification, per `AGENTS.md`

- **Container identity** before and after each converge: `postgres` and
  `readeck` change IDs only during step 2, deliberately; `valkey`,
  `immich-server`, `immich-machine-learning` start once and then report
  `changed=0` on a second converge of the same variables.
- `postgres` reaches ready after the image swap, `pg_available_extensions` shows
  `vchord`, and `readeck` serves a page with its existing credentials.
- **Route set by set**: `photos.poppylabs.dev` appears in caddy's live config
  alongside the existing eight — and does *not* appear before step 5.
- **On the host**: each `hddpool/immich*` path reports itself from `findmnt`
  (not a plain directory on the parent); `/data` ownership `0:0`; an upload
  appears in `upload/` and then in `library/` under the storage template;
  `vchord` installed in the `immich` database.
- `docker stop`/`start` of llama-router leaves its container ID unchanged, and
  `nvidia-smi` shows the 10.6 GB back afterwards.
- A probe that mutates nothing carries `check_mode: false`, per the repo's rule.

### Documentation

`AGENTS.md` gains the two conventions this establishes: a tool that needs a
key-value store edits `roles/valkey/defaults/main.yml` (indexes are collision
avoidance, not isolation), and the shared postgres image is the VectorChord build
— a new extension belongs in the image, not in a second cluster.
`README.md` gains `valkey` and `immich` in the role table, the `hddpool/immich`
datasets, the bootstrap sequence and the GPU window runbook, and the note that the
postgres pin is revertible.

## Left to the builder

- Exact dataset property values, if `recordsize=1M` proves wrong for the
  thumbnail workload.
- Whether `valkey` needs a memory cap or eviction policy for a single queue
  consumer (probably not; add `maxmemory` only if measured).
- Whether `MACHINE_LEARNING_WORKERS` should exceed the default 1 during the CUDA
  backfill (each worker keeps its own models in memory).
- Whether Immich's built-in nightly database backup is enough until the offsite
  project lands, or the postgres role should dump `immich` itself.
- Where the storage template is enabled (UI, documented as a post-install step,
  versus an `IMMICH_CONFIG_FILE` the role owns).
