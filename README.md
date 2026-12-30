# Echo Base

Homelab infrastructure as code, named after the Rebel Alliance's hidden base on
Hoth. **Ansible** handles configuration management for the hosts; **OpenTofu**
(with the Terraform-compatible ecosystem) provisions the supporting cloud
resources. Toolchain versions and task shortcuts live in `mise.toml`.

## Hosts

| Host          | Purpose                     | Playbook       |
| ------------- | --------------------------- | -------------- |
| `coruscant`   | Storage and AI server       | `coruscant.yml` |
| `tungol`      | VPS for additional services | `tungol.yml`   |

Host addresses and connection details are defined in `inventory/hosts.yml`;
host-specific values live in `host_vars/`.

## Repository layout

```text
.
├── coruscant.yml        # Playbook: storage / AI server
├── tungol.yml           # Playbook: VPS
├── ansible.cfg          # Ansible defaults (inventory, roles path, become)
├── requirements.yml     # Ansible Galaxy roles and collections
├── inventory/           # Inventory and connection details
├── host_vars/           # Per-host variables
├── group_vars/          # Shared variables, including env-backed secret lookups
├── roles/               # Reusable Ansible roles
├── terraform/           # OpenTofu configuration and modules
├── mise.toml            # Tool versions and task shortcuts
├── prek.toml            # Git hooks: secret scanning, lint, format
├── fnox.toml            # Secret references resolved from Proton Pass
├── docs/                # Design and implementation notes
└── AGENTS.md            # Conventions for anyone (human or agent) changing this repo
```

## Roles

| Role | Purpose |
| ------------ | ---------------------------------------------------- |
| `storage`    | ZFS pools and datasets, config-driven per host       |
| `nvidia`     | NVIDIA drivers and container toolkit                 |
| `docker`     | Networks, data directories, the caddy label contract |
| `caddy`      | caddy-docker-proxy: HTTPS ingress for every site     |
| `postgres`   | PostgreSQL, and the schemas every tool asks for      |
| `mongodb`    | MongoDB, and the schemas every tool asks for         |
| `valkey`     | Valkey key-value store, and who owns which DB index  |
| `llama_router` | llama.cpp router (Qwen4-35B-A3B)                   |
| `openwebui`  | Open WebUI chat                                      |
| `kestra`     | Kestra orchestration                                 |
| `echo`       | Echo                                                 |
| `makemkv`    | MakeMKV                                              |
| `handbrake`  | HandBrake transcoding                                |
| `readeck`    | Readeck read-later                                   |
| `fizzy`      | Fizzy issue tracking                                 |
| `jellyfin`   | Jellyfin media server                                |
| `nzbget`     | NZBGet Usenet downloader                             |
| `holyarrs`   | Usenet search, import and subtitles (NZBGet, NZBGeek) |
| `immich`     | Immich photos and videos                             |
| `unifi`      | UniFi network controller                             |
| `migrate`    | One-off container data migration (never in `coruscant.yml`) |

One role per tool, each tagged with its own name, so

```bash
mise run coruscant -- --tags readeck
```

converges one service. Host concerns (`storage`, `nvidia`) and the one-shot
`migrate` are the exceptions: they are not tools and are not tagged per service.

Two networks: `app` for every tool, and `caddy` for the proxy plus the twelve
services it publishes. Databases are declared where the database lives — a tool
that needs one adds itself to `roles/postgres/defaults/main.yml` or
`roles/mongodb/defaults/main.yml`, because a role cannot register a schema with
another role at play time.

## Container data

Every managed container keeps its state on a ZFS pool, never in `$HOME`:

- `docker_data_root` (`/ssdpool/docker`) — databases, application state, model caches.
- `media_data_root` (`/hddpool`) — one dataset per media tool (`makemkv`,
  `handbrake`), plus the `media/` library that Jellyfin serves read-only.
- `hddpool/downloads` — NZBGet's working downloads (`/hddpool/downloads`), which
  HolyArrs imports into the library and then clears.
- `hddpool/immich` — Immich's `/data`: the `library/` and `upload/` originals in
  their own datasets, alongside `backups/` and the regenerable thumbnails and
  transcodes in the parent. The split exists so a backup job can take the three
  irreplaceable datasets and skip the rest.

`docker_data_root`, `media_data_root` and `docker_legacy_root` live in
`group_vars/all/main.yml`. `migrate-data.yml` (`mise run migrate`) moved the container
data onto those roots; it is a one-off, requires `-e migrate_confirm=yes`, and is
deliberately not imported by `coruscant.yml`.

Web-facing roles combine their own `caddy.*` labels with `caddy_common_labels` from
`group_vars/all/main.yml`, which is the only place the Cloudflare DNS challenge is
defined. No role carries the token, and none writes caddy labels by hand.

## Deploying Immich

Four converges, in this order, because each depends on the one before:

1. `mise run coruscant -- --tags storage` — the four `hddpool/immich` datasets.
2. `mise run coruscant -- --tags postgres` — the vchord image, and Immich's
   database and extensions. Readeck restarts with it. If the preload fails, revert
   with `-e postgres_image=pgvector/pgvector:0.8.1-pg18-trixie`.
3. `mise run coruscant -- --tags valkey` — the job queue.
4. `mise run coruscant -- --tags immich -e immich_allow_empty_data=true -e
   immich_publish=false -e immich_bootstrap_access=true`, create the owner account
   through `ssh -N -L 2283:127.0.0.1:2283`, then converge again with
   `-e immich_publish=true` to publish. `host_vars/coruscant.yml` carries
   `immich_allow_empty_data: true` until the first phone backup lands; flip it to
   false afterwards, otherwise the guard cannot protect the originals. Publishing
   also refuses while the database has no administrator, so the route cannot go
   live ahead of an owner account.

**Second factor.** Immich v3 has no TOTP 2FA. Passkeys are the second factor, and
because WebAuthn is origin-bound they can only be enrolled at
`https://photos.poppylabs.dev` after the route exists: enable them in Admin →
System Settings → Auth, then Account Settings → Passkeys. Until that is done the
login is password-only.

**The GPU window.** llama-router holds 10.6 of the 16 GB. For the one-off backfill:
`docker stop llama-router`, then `--tags immich -e immich_ml_variant=-cuda`, let
the queue drain, then `--tags immich` (CPU) and `docker start llama-router`. No
role starts or stops another role's container.

## Deploying media automation

NZBGet downloads from TweakNews and HolyArrs searches NZBGeek and imports into
Jellyfin's folders. The pipeline is declarative: NZBGet's server/paths and
HolyArrs's folders, downloader, indexer, subtitle sites and owner password come
from rendered config files, not UI setup.

1. **Proton Pass entries** (vault `System`, consumed through `fnox`):
   `nzbget/password`, `tweaknews/username`, `tweaknews/password`,
   `nzbgeek/API Key`, `holyarrs/password` (the HolyArrs owner password). Run
   `fnox check` first.
2. `mise run coruscant -- --tags storage` — creates `hddpool/downloads` and
   mounts it.
3. `mise run coruscant -- --tags nzbget` — writes
   `/ssdpool/docker/nzbget/config/nzbget.conf` (TweakNews at
   `news.tweaknews.eu:563`, `MainDir=/data/downloads`, web user `ben`) and
   publishes `https://nzbget.poppylabs.dev`.
4. `mise run coruscant -- --tags holyarrs` — creates the owner `ben` from the
   password file, writes `holyarrs.yaml`, and publishes
   `https://holyarrs.poppylabs.dev`. Sign in as `ben` (NZBGet also signs in as
   `ben`); NZBGeek and NZBGet should
   show Working. The folder check warns "Each import makes a full copy" — that is
   expected because `downloads`, `movies` and `tvshows` are separate ZFS datasets.
5. **Add titles in HolyArrs** (titles and people are not part of the config file;
   add one movie and one show, run a search and let a download finish). Verify the
   file lands under `/hddpool/media/movies` or `/hddpool/media/tvshows`, a
   `*.en.srt` subtitle sits beside it, Jellyfin shows it with metadata after its
   scan, and the working copy is gone from `/hddpool/downloads`.
6. **Keep the master key and back up** — copy
   `/ssdpool/docker/holyarrs/config/holyarrs.key` somewhere safe (Proton Pass),
   then use HolyArrs → Settings → Backups to take and download a backup. The key is
   not included in backups.

NZBGeek is the indexer; TweakNews is the Usenet provider. The rendered
`nzbget.conf` and `holyarrs.yaml` are authoritative: options declared there that
are changed in the UIs are reverted on the next converge/start, and the container
is restarted (same container ID) when a template changes.

## Future work

Known gaps, roughly in the order they are worth doing. Nothing here is a
commitment; it is the list of things we know are missing rather than things we
have forgotten.

### Backups — the biggest gap

There are **no ZFS snapshots and no backup tooling** anywhere in this repo or on
the host: `zfs list -t snapshot` is empty and neither sanoid, restic nor borg is
installed. Thirteen containers keep their state on the pools, and ZFS mirrors
protect that against a disk failing. Nothing protects it against a bad converge,
a dropped database or a wrong `rsync` — all of which have happened during
development.

- **Offsite, to Cloudflare R2**, via a UI over rustic. R2 credentials already
  exist in `fnox.toml` (`TF_VAR_cloudflare_r2_token`, `..._account_id`), so no new
  account is needed. Covers the irreplaceable state: `postgres`, `mongodb`,
  `unifi`, `kestra`, `readeck`, `fizzy`.
- **Snapshots as the cheap half**, independent of the above: sanoid on
  `ssdpool/docker` and the `hddpool` datasets turns "restore from last night" into
  "roll back five minutes" and is the thing that makes a risky change safe to
  make. Snapshots are not backups — same disks — and the two are worth having
  separately.
- A **restore path that has been tested**. A backup nobody has restored from is a
  hypothesis.

### Security follow-ups

- **Rotate the Cloudflare API token.** It was printed in a chat transcript on
  2026-12-12 while unifi's mongo credential was being moved into Proton Pass. It
  also lives in every web-facing container's labels by necessity — that is how
  caddy-docker-proxy works — so rotation is cheap and worth doing once.
- **Rotate unifi's mongo password.** Same transcript, same date, deliberately
  deferred. `mongodb_user` no longer updates passwords on every run, so this needs
  one run with `-e mongodb_update_password=always` after changing the vault value.
- **The Docker engine is unmanaged.** `geerlingguy.docker` sits in
  `requirements.yml` and no playbook uses it; the engine was installed by hand.
  Fine until the host is rebuilt.

### Service follow-ups

- **Kestra's storage backend.** It runs on embedded H2 inside its container, with
  its data directory on the pool — which works, but the postgres provisioning that
  existed for it was never wired up and has been removed. Decide: H2 and own it, or
  postgres and configure it.
- **Jellyfin has no GPU.** It runs under `runc` with no device requests, so
  transcoding is CPU and its `NVIDIA_DRIVER_CAPABILITIES` env is vestigial. Worth
  revisiting deliberately, with a test: a second workload on the card that
  `llama-router` already occupies.
- **`nvidia` overwrites `/etc/apt/sources.list` wholesale.** A template of the
  whole file is a blunt instrument; drop-in files under
  `/etc/apt/sources.list.d/` would not fight anything else that manages apt.
- **A `test` database in postgres** that nobody can attribute. Harmless, but it is
  the kind of thing that should have a known parent or not exist.

### Operational visibility

- **Nothing watches the host.** During the refactor a crash-looping container
  answered `502` at the proxy and was found by hand, and a route that pointed at a
  container name which never resolved (`fn.poppylabs.dev` → `fnserver:8080`, now
  retired with the rest of that service) had been failing for months before anyone
  noticed. Uptime checks on the twelve published hostnames, plus container-health
  and pool-capacity alerts, would have caught all three.
- **No CI.** `prek` hooks run locally — `--syntax-check`, `ansible-lint`,
  `gitleaks`, `tofu fmt` — and that is the whole safety net. A workflow running
  the same four checks on push would cost nothing.

### Structure that is deliberately deferred

- **`migrate` is a permanent one-shot.** It has run, but it stays because the next
  host needs the same move and the guards are what make it safe. If that stops
  being true, delete it.
- **`tungol` is a stub.** Its playbook pings the VPS and does nothing else; the
  host is in the inventory and not managed.

## Infrastructure

OpenTofu configurations live in `terraform/` and use a remote state backend.

| Module          | Purpose                                                            |
| --------------- | ------------------------------------------------------------------ |
| `modules/ses/`  | SMTP email via AWS SES, with DNS records managed through Cloudflare |

## Getting started

### Prerequisites

- [mise](https://mise.jdx.dev/) for toolchain management: this repo pins OpenTofu,
  gitleaks, ansible-lint and prek; `ansible-core` is expected from your global
  mise config, since it is shared across projects
- [fnox](https://fnox.jdx.dev/) with the Proton Pass provider, configured via
  `fnox.toml`, to inject secrets into your shell on entering the project directory
- AWS CLI authenticated via the SSO profile `terraform` (exported by `mise.toml`)
- An Ansible control node on the same network as the managed hosts

### Setup

```bash
mise install                                # install pinned tool versions
ansible-galaxy install -r requirements.yml  # install roles and collections
prek install --hook-type pre-commit         # enable commit checks
prek install --hook-type pre-push           # enable push checks
```

### Common tasks

| Command              | Description                                     |
| -------------------- | ----------------------------------------------- |
| `mise run coruscant` | Run the `coruscant` playbook (prompts for sudo) |
| `mise run tungol`    | Run the `tungol` playbook (prompts for sudo)    |
| `mise run login`     | Authenticate the AWS CLI with the SSO profile   |
| `mise run init`      | Initialise OpenTofu in `terraform/`             |
| `mise run plan`      | Plan infrastructure changes                     |
| `mise run apply`     | Apply infrastructure changes                    |
| `mise run migrate`   | Copy container data onto the ZFS pools (one-off, stops services) |

## Secrets

Secret material is never committed. All credentials live in a Proton Pass vault
and are pulled in with [fnox](https://fnox.jdx.dev/):

- `fnox.toml` sets `default_provider = "protonpass"` and maps each environment
  variable to an entry in the Proton Pass vault (for example
  `CLOUDFLARE_API_TOKEN = { value = "cloudflare/api_token" }`; existing entries
  still name the provider explicitly, new ones can omit it).
- When you enter the project directory, fnox resolves those references and exports
  them as environment variables, so nothing needs to be exported by hand.
- Ansible reads them through `lookup('env', ...)` templates in
  `group_vars/all/secrets.yml`; OpenTofu reads the `TF_VAR_*` variables directly.
  Committed configuration therefore contains references only, never values.
- `.gitignore` excludes state files, plan files, local overrides, and the
  Terraform lock information file.

## Checks

Git hooks are managed by [prek](https://prek.j178.dev/) and defined in
`prek.toml`:

| Hook         | Check                                                    |
| ------------ | -------------------------------------------------------- |
| pre-commit   | gitleaks scan of the staged diff                          |
| pre-commit   | `ansible-playbook --syntax-check` for each playbook       |
| pre-commit   | `ansible-lint --profile min`                              |
| pre-commit   | `tofu fmt -check -recursive terraform`                    |
| pre-push     | gitleaks scan of the full history                         |

Run them across the repository at any time:

```bash
prek run --all-files
```

They check that the code is well-formed, not that the host agrees with it. There
is no CI, and `--check` is not a reliable "nothing changed" signal (see
`AGENTS.md`); acceptance for a change is observing the host.

Secret scanning uses [gitleaks](https://github.com/gitleaks/gitleaks). Rules live
in `.gitleaks.toml`, which extends the default ruleset with a
`cloudflare-api-token` rule covering the space-separated Caddy form
(`cloudflare <token>`) that upstream does not match. To audit the entire history:

```bash
gitleaks git --redact .
```
