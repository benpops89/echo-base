# Per-Tool Roles, Phase 1: Caddy, Jellyfin, Unifi — Design

**Date:** 2026-12-12
**Status:** Draft for approval
**Follows:** `2026-12-12-docker-data-migration-design.md` (data is on the pools; the
migration role is merged).

## Intent

Three services run on `coruscant` every day and none of them is in this repo: the
reverse proxy that publishes everything else, the media server holding the library, and
the network controller. Eight more run from hand-made containers and are being deleted.

This change brings those three under `roles/` in the per-tool shape the repo has been
heading toward, and introduces the two pieces of shared machinery they need: a `docker`
base role that owns networks and data directories, and a single place that turns
"this service answers at this hostname" into caddy labels. Both exist so that phase 3 —
converting the nine services that already hardcode their labels — is a mechanical edit
per role rather than a redesign.

## Goals

- `roles/caddy`, `roles/jellyfin`, `roles/unifi` each manage one container, its data,
  and its published ports.
- `roles/docker` owns the network set and the per-service data directory convention, so
  a tool role no longer carries its own `Create docker network` and `Create folder`
  boilerplate.
- One definition of the Cloudflare DNS challenge and resolvers, in
  `roles/docker/defaults/main.yml`, templated from `cloudflare_api_token` (Proton Pass
  via fnox). No literal token in the repo, and none in a container label.
- The live site list is identical before and after this change. Recreating caddy must
  not lose a route.
- `jellyfin`'s media datasets become declared, so a rebuild recreates them.
- `unifi` can reach `mongodb` and has a mongo user the repo creates.

## Non-goals

- Deleting the other eight containers (`actual-server`, `conduit`, `fn`, `zot`,
  `qdrant`, `librechat`, `librechat-rag`, `fizzy-mcp`). Phase 2.
- Rotating the Cloudflare token. Needed, but it belongs with the phase-2 deletions that
  remove the literals.
- Converting the nine roles that already hardcode `caddy.*` labels (`ai`, `automation`,
  `media`, `pkm`, `collab`). They keep working unchanged; phase 3 moves them onto the
  shared labels.
- Network consolidation. The base role creates the networks that exist; merging the six
  area networks into one is a later, separate change.
- Installing the Docker engine. `geerlingguy.docker` sits unused in `requirements.yml`;
  the host was built by hand. Out of scope here, and it is not something to discover
  mid-change.
- Proxying Jellyfin. It has no DNS record and no caddy labels today; publishing 8096 is
  kept as-is. A `media.poppylabs.dev` site is a follow-up once a record exists.
- Orphan networks (`nginx`, `services`, `tasks`, `fizzy`, `unifi`, `compute`). Phase 2,
  with the containers they outlived.

`network` is the exception: it is a plain bridge on `172.30.0.0/16` with **only `unifi`
attached**, so it cannot be providing L2 adjacency to anything. Unifi keeps its published
ports and its inform beacon via host port bindings, as today. The role drops it, and the
phase-2 cleanup can delete the network.

## Anti-goals

- A caddy that comes up with fewer routes than it had. Caddy's config is generated from
  container labels; a role that omits one label silently drops a domain, and the only
  symptom is a site that stops resolving hours later.
- A token in a role file, a label literal, or a default. If it is not
  `{{ cloudflare_api_token }}`, it is wrong.
- Recreating caddy while the thing it proxies is mid-deploy, with no way to tell whether
  the outage is the proxy or the service.
- Making `unifi` depend on a mongo user that only exists because someone once ran a
  shell command.

## What exists today

| Container | Image | Networks | Published | Data |
| --- | --- | --- | --- | --- |
| `caddy` | `caddy-docker-proxy:2.7.6-alpine`, cmd `caddy docker-proxy` | `caddy` | 80, 443 | `~/docker/caddy` (12K) |
| `jellyfin` | `lscr.io/linuxserver/jellyfin:10.10.3` | default `bridge` | 8096 | `~/docker/jellyfin` (95M) + `hddpool/media/{movies,tvshows}` |
| `unifi` | `linuxserver/unifi-network-application:9.0.114` | `caddy`, `database`, `network` | 8080/tcp, 3478/udp, 10001/udp | `~/docker/unifi/config` (58M) |

Facts that constrain the design:

- Caddy runs with `CADDY_INGRESS_NETWORKS=caddy` and `restart: unless-stopped`, the only
  service in either category. Its `/data` is mounted but **`/config` is not**, so the
  autosaved config lives in the container layer and dies with it.
- Unifi's site is not a plain `host:port`: `caddy.reverse_proxy=https://unifi:8443`,
  `caddy.reverse_proxy.transport=http`, and
  `caddy.reverse_proxy.transport.tls_insecure_skip_verify=` (empty value). Any label
  generator must carry scheme, transport and skip-verify.
- Unifi's `MONGO_USER=unifi` was created out-of-band: `mongodb_users` in
  `roles/database/defaults/main.yml` lists only `librechat`. Mongo holds
  `unifi`, `unifi_audit` and `unifi_stat` because of it.
- Jellyfin runs with `PUID/PGID=1000` and `NVIDIA_DRIVER_CAPABILITIES`, so its
  transcoding goes through the GPU; the `nvidia` role already runs before the apps.
- `hddpool/media`, `hddpool/media/movies` and `hddpool/media/tvshows` are datasets on
  the host but absent from `storage_zfs_datasets`; the media migration left them
  undeclared deliberately, pending this role.
- Caddy's config still lists `matrix.poppylabs.dev` and `echo.poppylabs.dev` for
  containers that no longer carry those labels. Stale entries, not routes the new roles
  must reproduce.

## Decisions

### Their data comes across first

All three still keep their data in `~/docker`, so pointing the new roles at the pools
without a copy would start them empty: a factory-fresh Unifi controller with every
device re-adoption to do, a Jellyfin with no library, a Caddy that has lost its ACME
account and re-issues ten certificates at first boot.

They are added to `docker_migrations`, so the existing, hardened copy machinery does the
work — stop, copy, prove identical — and `--tags verify` covers them from then on:

| Service | legacy | target | what the role mounts |
| --- | --- | --- | --- |
| `caddy` | `~/docker/caddy` | `{{ docker_data_root }}/caddy/data` | `.../caddy/data` |
| `jellyfin` | `~/docker/jellyfin` | `{{ docker_data_root }}/jellyfin` | `.../jellyfin/config` |
| `unifi` | `~/docker/unifi/config` | `{{ docker_data_root }}/unifi/config` | `.../unifi/config` |

Caddy's target is `.../caddy/data`, not `.../caddy`: the old bind was
`~/docker/caddy:/data`, so its contents *are* the `/data` directory, and the new role
mounts `/data` and `/config` as siblings under one parent.

**Every target is also a bind source in its role**, because `--tags verify` asserts each
container mounts the target it was migrated to. Jellyfin therefore mounts
`{{ docker_data_root }}/jellyfin` as `/config` rather than nesting a `config` directory
inside it.

Order is therefore migrate → converge → verify, as in the media migration. Caddy is
stopped for the duration of the copy, which is 12K, so the whole-site outage is seconds;
jellyfin (95M) and unifi (58M) are under a minute each and nothing else depends on them.

### The `docker` base role

Owns exactly two things:

- `docker_networks` (default: `[caddy]`), created with `community.docker.docker_network`.
  Existing roles keep creating their own area networks until phase 3; this does not
  fight them, it just stops the new ones repeating the boilerplate.
- `tasks/directory.yml`, included with `docker_dir_path`, `docker_dir_owner`,
  `docker_dir_group`: creates a directory under `docker_data_root` with `become: true`,
  mode `0755`. It replaces the eight hand-written copies **in phase 3**; this change uses
  it only in the three new roles, so no existing role is edited.

It also owns the label contract:

```yaml
# roles/docker/defaults/main.yml
caddy_common_labels:
  caddy.tls.dns: "cloudflare {{ cloudflare_api_token }}"
  caddy.tls.resolvers: 1.1.1.1
```

`cloudflare_api_token` already resolves from `group_vars/all/secrets.yml`. This is the
only definition in the repo after phase 3.

### The label contract

A tool role that is web-facing sets two values and combines them with the shared labels.
No macro, no filter plugin: `combine` on plain dicts, which is what the existing
`labels:` blocks already take.

```yaml
# roles/unifi/defaults/main.yml
unifi_caddy_labels:
  caddy: unifi.poppylabs.dev
  caddy.reverse_proxy: https://unifi:8443
  caddy.reverse_proxy.transport: http
  caddy.reverse_proxy.transport.tls_insecure_skip_verify: ""
```

```yaml
labels: "{{ caddy_common_labels | combine(unifi_caddy_labels) }}"
```

A role that is not web-facing (`jellyfin`) has no `*_caddy_labels` var and passes none.

### The three roles

**`caddy`** — image `caddy-docker-proxy:2.7.6-alpine`, `command: caddy docker-proxy`,
`CADDY_INGRESS_NETWORKS=caddy`, publishes 80/tcp, 443/tcp and 443/udp (the current
container omits UDP; add it), `restart_policy: always`, mounts the docker socket and
both `{{ docker_data_root }}/caddy/data` and `/config` (closing the existing gap), joins
`caddy`.

**`jellyfin`** — image unchanged, `PUID/PGID 1000`, `TZ`, publishes 8096, joins `caddy`
(it is on the default bridge today, which is how it ended up outside every managed
network). **No GPU.** The container runs under `runc` with no device requests, no
`/dev/dri` and no `nvidia-smi`, so transcoding is CPU today and `NVIDIA_DRIVER_CAPABILITIES`
in its env is vestigial. Adding GPU passthrough is a separate decision: it would put a
second consumer next to `llama-router` on a 16 GB card, and that deserves a test rather
than an incidental addition.
Mounts `{{ docker_data_root }}/jellyfin/config` → `/config`, plus
`{{ jellyfin_media_root }}/movies` → `/data/movies:ro` and
`{{ jellyfin_media_root }}/tvshows` → `/data/tvshows:ro`, where
`jellyfin_media_root: "{{ media_data_root }}/media"` keeps the pool layout in one
place instead of spelling `hddpool/media/movies` inline.

**`unifi`** — image unchanged, `MONGO_*` env from role defaults with
`unifi_mongodb_password` from fnox, publishes 8080/tcp, 3478/udp, 10001/udp, joins
`caddy` and `database` (so the `mongodb` name resolves without touching the database
role's networks), data at `{{ docker_data_root }}/unifi/config`, labels as above.

### Storage

`hddpool/media`, `hddpool/media/movies` and `hddpool/media/tvshows` are already
datasets; this change declares them in `host_vars/coruscant.yml` so a rebuild recreates
them, which is the commitment the media migration deliberately deferred to this role.
Jellyfin mounts `movies` and `tvshows` **read-only** — it does not write to the library,
and a misconfigured metadata scan should not be able to. The container-side paths are
kept exactly as they are today (`/data/movies`, `/data/tvshows`), because Jellyfin stores
absolute paths per library and a changed mount point shows every title as missing until
someone re-points it in the UI. Matches live, so no re-pointing is needed; only the
`rw` → `ro` changes, and it is the one visible difference in this role.

`unifi_mongodb_password` is added to `group_vars/all/secrets.yml` and to
`mongodb_users` in the database role, so the user Unifi expects is created by the repo.

The role set is read from the live controller rather than guessed, because
`mongodb_user` with `state: present` *rewrites* an existing user's roles and a narrower
list would reduce a working controller's privileges:

```
unifi.dbOwner, unifi_audit.dbOwner, unifi_stat.dbOwner
```

The password is the open question: see below. Whichever way it goes, `database` runs
before `unifi` in the play, so the mongo user and the container's `MONGO_PASS` change in
the same converge.

### Playbook order

```yaml
roles:
  - storage
  - nvidia
  - docker        # networks + label contract
  - caddy         # before the apps: everything else's ingress
  - database
  - ai
  - automation
  - media
  - pkm
  - collab
  - jellyfin
  - unifi
```

## Verification

- **No route lost.** `/config` is not mounted today, so the baseline has to be read from
  inside the container: `docker exec caddy cat /config/caddy/autosave.json`, captured
  *before* the converge (the recreate destroys that layer). Compare the hostname sets
  after. Two removals are expected and nothing else is: `comfyui.poppylabs.dev` and
  `matrix.poppylabs.dev`, neither of which any running container carries. Everything
  else — including `echo.poppylabs.dev`, which the live `echo` container does carry even
  though its role task does not — must survive.
- `jellyfin` responds on `:8096` and can read `/data/movies`.
- `unifi` logs show it connected to mongo; `mongosh` lists the `unifi` databases.
- Every caddy-proxied hostname in the captured set returns a TLS handshake (not
  necessarily 200).
- `git grep` for a token-shaped `cloudflare <32+ chars>` in the repo returns nothing.
- `ansible-playbook coruscant.yml --check` is clean, and a second converge reports no
  changes for the three new roles.

## Left to the builder

- Whether `roles/docker` takes `tasks/directory.yml` as an include or a small action
  plugin. Include.
- Caddy's data directory layout: keeping `/data` and `/config` as siblings under
  `docker_data_root/caddy` rather than mirroring the container's XDG split.
- Whether `unifi`'s UDP ports need `published_ports` with a UDP protocol string, and
  whether 8443 should be published at all (it is not today; caddy reaches it over the
  `caddy` network).

## Unifi's mongo password

It lives in Proton Pass with the other mongo credentials — item `mongo`, field
`unifi_password`, following `mongo/librechat_password`. `fnox.toml` gains:

```toml
UNIFI_MONGODB_PASSWORD = { provider = "protonpass", value = "mongo/unifi_password" }
```

and that is wired already: `group_vars/all/secrets.yml` resolves it,
`roles/database/defaults/main.yml` declares the user, and
`roles/database/tasks/mongo.yml` asserts every declared mongo user's password is
non-empty before the user loop runs. Verified: the vaulted value matches the
controller's current `MONGO_PASS`, so the first converge rewrites the same password
rather than a different one.

**Rotation is deferred** (2026-12-12): the value was printed in a chat transcript while
it was being moved into the vault, but rotating it is a follow-up, not part of this
change. Nothing in the roles depends on it — the vaulted value already matches what the
controller uses. Rotating later is a Proton Pass edit plus one converge, because
`database` runs before `unifi` and updates both sides.

## MongoDB should not be published on every interface

`mongodb` maps `27017:27017`, so the database is reachable from anything that can route
to the host, while every consumer of it is on a Docker network and none needs the host
port. This change narrows it to `127.0.0.1:27017:27017`.

That is an edit to `roles/database/tasks/mongo.yml`, outside the three roles, and it is
here because it is the same problem as the token in the labels: an exposure that only
exists because nobody had to write it down.

## Not breaking the three

These are the only services on the host whose outage is felt, so the order matters more
than the code:

- **Copy in two runs, not one.** `jellyfin` and `unifi` first — caddy keeps serving the
  other thirteen sites throughout, and neither is proxied. Then `caddy` alone: 12K, so
  seconds. Then the converge. A single run would hold the proxy down for the duration of
  the biggest copy for no reason.
- **Capture the route baseline before stopping anything.** It is the only record of what
  the proxy is currently publishing, and `/config` lives in the container layer that the
  recreate destroys.
- **Nothing is deleted.** The three are added to `docker_migrations` only; their legacy
  directories stay until an explicit `--tags cleanup`, which refuses to delete a source
  whose container is not already mounting the target.
- **Rollback is real until that cleanup.** `~/docker/{caddy,jellyfin,unifi}` are intact,
  and reverting the role commits plus a converge rebuilds the old containers against
  them. After cleanup, the only copy is the one on the pool.
- **`jellyfin`'s library is read-only**, agreed: it never writes to `movies` or
  `tvshows`, and `rw` was inherited from a hand-made container rather than chosen.
