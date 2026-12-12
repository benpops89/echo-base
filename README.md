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
└── docs/                # Design and implementation notes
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
| `llama_router` | llama.cpp router (Qwen4-35B-A3B)                   |
| `openwebui`  | Open WebUI chat                                      |
| `kestra`     | Kestra orchestration                                 |
| `echo`       | Echo                                                 |
| `makemkv`    | MakeMKV                                              |
| `handbrake`  | HandBrake transcoding                                |
| `readeck`    | Readeck read-later                                   |
| `fizzy`      | Fizzy issue tracking                                 |
| `jellyfin`   | Jellyfin media server                                |
| `unifi`      | UniFi network controller                             |
| `migrate`    | One-off container data migration (never in `coruscant.yml`) |

One role per tool, each tagged with its own name, so

```bash
mise run coruscant -- --tags readeck
```

converges one service. Host concerns (`storage`, `nvidia`) and the one-shot
`migrate` are the exceptions: they are not tools and are not tagged per service.

Two networks: `app` for every tool, and `caddy` for the proxy plus the eight
services it publishes. Databases are declared where the database lives — a tool
that needs one adds itself to `roles/postgres/defaults/main.yml` or
`roles/mongodb/defaults/main.yml`, because a role cannot register a schema with
another role at play time.

## Container data

Every managed container keeps its state on a ZFS pool, never in `$HOME`:

- `docker_data_root` (`/ssdpool/docker`) — databases, application state, model caches.
- `media_data_root` (`/hddpool`) — one dataset per media tool (`makemkv`,
  `handbrake`), plus the `media/` library that Jellyfin serves read-only.

`docker_data_root`, `media_data_root` and `docker_legacy_root` live in
`group_vars/all/main.yml`. `migrate-data.yml` (`mise run migrate`) moved the container
data onto those roots; it is a one-off, requires `-e migrate_confirm=yes`, and is
deliberately not imported by `coruscant.yml`.

Web-facing roles combine their own `caddy.*` labels with `caddy_common_labels` from
`group_vars/all/main.yml`, which is the only place the Cloudflare DNS challenge is
defined. No role carries the token, and none writes caddy labels by hand.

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

Secret scanning uses [gitleaks](https://github.com/gitleaks/gitleaks). Rules live
in `.gitleaks.toml`, which extends the default ruleset with a
`cloudflare-api-token` rule covering the space-separated Caddy form
(`cloudflare <token>`) that upstream does not match. To audit the entire history:

```bash
gitleaks git --redact .
```
