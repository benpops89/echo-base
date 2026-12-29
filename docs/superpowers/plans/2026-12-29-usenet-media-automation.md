# Usenet Media Automation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a declarative NZBGet + HolyArrs Usenet pipeline that searches NZBGeek, downloads with NZBGet via TweakNews, and imports movies and TV with subtitles into Jellyfin's existing library folders.

**Architecture:** Two new per-container tool roles (`nzbget`, `holyarrs`) on the existing `app` and `caddy` networks, plus one new ZFS dataset `hddpool/downloads` shared by both containers at `/data/downloads`. NZBGet runs from a minimal templated `nzbget.conf`; HolyArrs runs from a templated `HOLYARRS_CONFIG_FILE` YAML plus an env/file-bootstrapped owner. Every credential comes from Proton Pass through `fnox`. Jellyfin is untouched.

**Tech Stack:** Ansible (`community.docker.docker_container`, `ansible.builtin.template`/`copy`/`assert`/`command`), ZFS, Caddy docker labels, fnox + Proton Pass, NZBGet 26.3 (linuxserver image), HolyArrs 1.4.22.

**Spec:** `docs/superpowers/specs/2026-12-29-usenet-media-automation-design.md`

## Global Constraints

- Every task in a role carries that role's tag (`['nzbget']` or `['holyarrs']`); both roles are added to `coruscant.yml` after `jellyfin` (order: `nzbget` then `holyarrs`).
- Images are pinned: `lscr.io/linuxserver/nzbget:v26.3-ls276` and `holyarrs/holyarrs:1.4.22`.
- Both containers run as `PUID: "1000"`, `PGID: "1000"`, `TZ: Europe/London`, on networks `app` and `caddy` (dict form `- name: app`), labels `{{ caddy_common_labels | combine(<role>_caddy_labels) }}`, no `published_ports`.
- Paths: `docker_data_root` = `/ssdpool/docker`, `media_data_root` = `/hddpool`. NZBGet mounts `{{ nzbget_downloads_path }}` at `/data/downloads`; HolyArrs mounts `{{ media_data_root }}` at `/data`. The library folders are `/data/media/movies` and `/data/media/tvshows` (kinds `movie` and `show`), matching Jellyfin's read-only mounts.
- NZBGet: web user `nzbget`, password `nzbget_password`; TweakNews `news.tweaknews.eu`, port `563`, encryption on, `nzbget_tweaknews_connections: 10`; `MainDir=/data/downloads`, `InterDir=/data/downloads/intermediate`, `WebDir=/app/nzbget/webui`, `ConfigTemplate=/app/nzbget/webui/nzbget.conf.template`, category `holyarrs`.
- HolyArrs: hostname `holyarrs.poppylabs.dev`, allowed host `holyarrs.poppylabs.dev`, trusted proxies `172.21.0.0/16`, `HOLYARRS_SAVE_PATH=/data/downloads`, owner name `ben`; NZBGeek source `https://api.nzbgeek.info` (HolyArrs appends `/api`), NZBGet downloader `http://nzbget:6789` with `allow_local_network: true`; subtitle sites Podnapisi and Gestdown only, languages `en` (movies only: `search_movies: true`, `search_shows: false`). No OpenSubtitles credentials in this plan.
- Secrets come only from `fnox`/Proton Pass: `NZBGET_PASSWORD` (`nzbget/password`), `TWEAKNEWS_USERNAME` (`tweaknews/username`), `TWEAKNEWS_PASSWORD` (`tweaknews/password`), `NZBGEEK_API_KEY` (`nzbgeek/API Key`), `HOLYARRS_OWNER_PASSWORD` (`holyarrs/password`). Both roles assert required secrets are non-empty before writing any config or starting a container. Never commit a value.
- Rendered config files are authoritative, owner `1000:1000`, mode `0600`, rendered before the container task. A template change after first start restarts the container (restart keeps the container ID). Probe tasks use `check_mode: false`; mutating tasks do not.
- Do not change `roles/jellyfin` or the `hddpool/media*` datasets.
- Every commit passes `prek run --all-files` and uses Conventional Commits with one scope. Stage only the files named by the task — the working tree may contain unrelated edits (`roles/jellyfin`, `roles/migrate`, `README.md`, `AGENTS.md`).
- All host commands assume `mise run coruscant` wraps `fnox`; `fnox check` must be healthy before any converge.

## Review Focus

1. **A missing or empty Proton Pass secret.** `nzbget_password`, `tweaknews_*`, `nzbgeek_api_key` or `holyarrs_owner_password` resolving to `''` must fail the converge at the assert before any config file is written or container started — pinned by the `-e ...=''` guard tests in Tasks 2 and 3.
2. **`hddpool/downloads` not being a mounted dataset** (fresh rebuild without `--tags storage`, or an unmounted dataset). The role must fail at the `findmnt` assert instead of creating a plain directory under `/hddpool` — pinned by the `-e <path>=/hddpool/not-a-mount` and `-e holyarrs_data_path=/tmp/not-mounted` guard tests.
3. **NZBGet's default credentials or wrong `WebDir` reaching the public hostname.** The public URL must reject `nzbget:tegbzn6789` and accept the fnox password, and `--printconfig` must show the TweakNews server and `/app/nzbget/webui` — pinned by the auth and printconfig checks in Task 2.
4. **A refused or missing HolyArrs config-file entry** (bad field name, wrong kind, URL rejected). The converge must fail on the SQLite state assertions rather than going green with a half-applied setup, and the owner must exist before anything is served — pinned by the `holyarrs.db` queries in Task 3.
5. **Drift between the rendered config files and reality.** A change made to `nzbget.conf` or `holyarrs.yaml` on the host/UI must be restored by the next converge, which restarts the container (same container ID) — pinned by the controlled drift tests in Tasks 2 and 3.

---

### Task 1: Storage dataset and playbook guard

**Files:**
- Modify: `host_vars/coruscant.yml`
- Modify: `coruscant.yml` (`container_data_roots` only)

**Interfaces:**
- Produces: mounted ZFS dataset `hddpool/downloads` at `/hddpool/downloads`, covered by the playbook guard. Later tasks mount it into both containers.

- [ ] **Step 1: Add the dataset to `host_vars/coruscant.yml`**

After the `hddpool/media/tvshows` entry, add:

```yaml
  # Usenet pipeline working space: NZBGet downloads here and HolyArrs imports
  # from /data/downloads into the library. Content is already compressed media,
  # so compression off and 1M records like the other media working datasets.
  - name: hddpool/downloads
    extra_zfs_properties:
      compression: "off"
      recordsize: 1M
      atime: "off"
```

- [ ] **Step 2: Add the guard entry to `coruscant.yml`**

In `container_data_roots`, add:

```yaml
      - { path: "{{ media_data_root }}/downloads", dataset: hddpool/downloads }
```

- [ ] **Step 3: Syntax check**

Run: `ansible-playbook --syntax-check coruscant.yml`
Expected: exit 0.

- [ ] **Step 4: Create the dataset and verify the mount**

Run: `mise run coruscant -- --tags storage`
Then: `ssh ben@10.0.1.200 'zfs list -H -o mounted,mountpoint hddpool/downloads'`
Expected: `yes /hddpool/downloads`.

- [ ] **Step 5: Commit**

```bash
git add host_vars/coruscant.yml coruscant.yml
git commit -m "feat(storage): add the downloads dataset"
```

---

### Task 2: NZBGet role

**Files:**
- Create: `roles/nzbget/meta/main.yml` (`---` + `dependencies: []`)
- Create: `roles/nzbget/defaults/main.yml`
- Create: `roles/nzbget/templates/nzbget.conf.j2`
- Create: `roles/nzbget/tasks/main.yml`
- Modify: `fnox.toml`, `group_vars/all/secrets.yml`
- Modify: `coruscant.yml` (add `- nzbget` after `- jellyfin` in `roles:`)

**Interfaces:**
- Consumes: `nzbget_password`, `tweaknews_username`, `tweaknews_password` from `group_vars/all/secrets.yml` (env `NZBGET_PASSWORD`, `TWEAKNEWS_USERNAME`, `TWEAKNEWS_PASSWORD` via `fnox`).
- Produces: container `nzbget`, published route `nzbget.poppylabs.dev` → `nzbget:6789`, rendered `/ssdpool/docker/nzbget/config/nzbget.conf`, and `/hddpool/downloads` owned 1000:1000. Task 3's HolyArrs downloader targets `http://nzbget:6789` with username `nzbget` and password from env `NZBGET_PASSWORD`.

- [ ] **Step 1: Add the fnox and secrets entries**

Append to `fnox.toml` `[secrets]`:

```toml
NZBGET_PASSWORD= { provider = "protonpass", value = "nzbget/password" }
TWEAKNEWS_USERNAME= { provider = "protonpass", value = "tweaknews/username" }
TWEAKNEWS_PASSWORD= { provider = "protonpass", value = "tweaknews/password" }
```

Append to `group_vars/all/secrets.yml`:

```yaml
# Usenet pipeline
nzbget_password: "{{ lookup('env', 'NZBGET_PASSWORD') }}"
tweaknews_username: "{{ lookup('env', 'TWEAKNEWS_USERNAME') }}"
tweaknews_password: "{{ lookup('env', 'TWEAKNEWS_PASSWORD') }}"
```

- [ ] **Step 2: Write `roles/nzbget/defaults/main.yml`**

```yaml
---
nzbget_image: lscr.io/linuxserver/nzbget:v26.3-ls276
nzbget_config_path: "{{ docker_data_root }}/nzbget/config"
nzbget_downloads_path: "{{ media_data_root }}/downloads"
nzbget_web_user: nzbget
nzbget_tweaknews_host: news.tweaknews.eu
nzbget_tweaknews_port: 563
# TweakNews allows up to 60 connections; its NZBGet guide suggests starting at 10.
nzbget_tweaknews_connections: 10

nzbget_caddy_labels:
  caddy: nzbget.poppylabs.dev
  caddy.reverse_proxy: nzbget:6789
```

- [ ] **Step 3: Write `roles/nzbget/templates/nzbget.conf.j2`**

Minimal config; omitted options use NZBGet's built-in defaults. `WebDir` and `ConfigTemplate` must be the LinuxServer image paths (`/app/nzbget/webui`).

```ini
# Minimal NZBGet config rendered by Ansible. Options omitted here use NZBGet's
# defaults. Changes made in the UI to options declared here are reverted by the
# next converge.
MainDir=/data/downloads
InterDir=/data/downloads/intermediate
WebDir=/app/nzbget/webui
ConfigTemplate=/app/nzbget/webui/nzbget.conf.template
ControlIP=0.0.0.0
ControlPort=6789
ControlUsername={{ nzbget_web_user }}
ControlPassword={{ nzbget_password }}

Server1.Active=yes
Server1.Name=Tweaknews
Server1.Level=0
Server1.Host={{ nzbget_tweaknews_host }}
Server1.Port={{ nzbget_tweaknews_port }}
Server1.Encryption=yes
Server1.Username={{ tweaknews_username }}
Server1.Password={{ tweaknews_password }}
Server1.Connections={{ nzbget_tweaknews_connections }}

Category1.Name=holyarrs
```

- [ ] **Step 4: Write `roles/nzbget/tasks/main.yml`**

All tasks tagged `['nzbget']`, in this order:

1. **Mountpoint check** (`check_mode: false`, `changed_when: false`, `failed_when: false`):
   `ansible.builtin.command: cmd: findmnt -n -o TARGET --target {{ nzbget_downloads_path }}`, register `nzbget_downloads_mount`.
2. **Assert mountpoint** (`ansible.builtin.assert`):
   `that: [nzbget_downloads_mount.stdout == nzbget_downloads_path]`; `fail_msg` names the path, the `findmnt` output, and instructs `mise run coruscant -- --tags storage`.
3. **Assert secrets** (`ansible.builtin.assert`, `no_log: true`):
   `that:` each of `nzbget_password | default('') | length > 0`, `tweaknews_username | default('') | length > 0`, `tweaknews_password | default('') | length > 0`; `fail_msg` points at Proton Pass and `fnox exec`.
4. **Directories** via `ansible.builtin.import_role: name: docker tasks_from: directory` with
   `docker_dir_paths: ["{{ nzbget_config_path }}", "{{ nzbget_downloads_path }}"]`, `docker_dir_owner: "1000"`, `docker_dir_group: "1000"`.
5. **Render config** (`ansible.builtin.template`, `no_log: true`): `src: nzbget.conf.j2`, `dest: "{{ nzbget_config_path }}/nzbget.conf"`, `owner: "1000"`, `group: "1000"`, `mode: "0600"`, register `nzbget_config`.
6. **Run container** (`community.docker.docker_container`): `name: nzbget`, `image: "{{ nzbget_image }}"`, `state: started`, `restart_policy: always`, env `PUID: "1000"`, `PGID: "1000"`, `TZ: Europe/London`; volumes `"{{ nzbget_config_path }}:/config"`, `"{{ nzbget_downloads_path }}:/data/downloads"`; networks `[{name: app}, {name: caddy}]` (dict list form); labels `"{{ caddy_common_labels | combine(nzbget_caddy_labels) }}"`; no `published_ports`.
7. **Restart after config change** (`community.docker.docker_container`): `name: nzbget`, `image: "{{ nzbget_image }}"`, `state: started`, `restart: true`; `when: nzbget_config is changed and not ansible_check_mode`.
8. **Verify effective config** (`ansible.builtin.command`, `check_mode: false`, `changed_when: false`, `failed_when: false`, `no_log: true`, `retries: 5`, `delay: 2`, `until: nzbget_effective_config.rc == 0`):
   `cmd: docker exec nzbget /app/nzbget/nzbget -c /config/nzbget.conf --printconfig`, register `nzbget_effective_config`.
9. **Assert running config** (`ansible.builtin.assert`, `no_log: true`): all true in `nzbget_effective_config.stdout`:
   `'news.tweaknews.eu' in ...`, `'Server1.Host' in ...`, `'/data/downloads' in ...`, `'/app/nzbget/webui' in ...`.

- [ ] **Step 5: Add the role to the playbook**

In `coruscant.yml` `roles:`, insert `- nzbget` directly after `- jellyfin`.

- [ ] **Step 6: Lint, syntax and secret resolution**

Run: `fnox check` (expected healthy; if a `tweaknews/*` field fails, fix the Proton Pass field name), then `ansible-playbook --syntax-check coruscant.yml`, then `prek run --all-files`.
Expected: all pass.

- [ ] **Step 7: Guard tests (must fail before mutating)**

Run: `mise run coruscant -- --tags nzbget --check -e nzbget_password=''`
Expected: FAIL at `Assert the NZBGet secrets are present`.

Run: `mise run coruscant -- --tags nzbget --check -e nzbget_downloads_path=/hddpool/not-a-mount`
Expected: FAIL at `Assert the downloads folder is its own dataset`.

- [ ] **Step 8: Converge and verify on the host**

Run: `mise run coruscant -- --tags nzbget` (first run changes; a second run must report `changed=0`).

Verify:
- `ssh ben@10.0.1.200 'docker inspect -f "{{.State.Status}}" nzbget'` → `running`.
- `ssh ben@10.0.1.200 'stat -c "%U:%G %a" /ssdpool/docker/nzbget/config/nzbget.conf /hddpool/downloads'` → config `ben:ben 600`, downloads `ben:ben 755`.
- `ssh ben@10.0.1.200 'docker exec nzbget /app/nzbget/nzbget -c /config/nzbget.conf --printconfig | grep -E "Server1.Host|Server1.Port|MainDir|WebDir"'` → shows `news.tweaknews.eu`, `563`, `/data/downloads`, `/app/nzbget/webui`.
- Caddy live route set (the AGENTS.md Python one-liner) contains `nzbget.poppylabs.dev`.
- `curl -s -o /dev/null -w '%{http_code}\n' https://nzbget.poppylabs.dev/` → `401`.
- `curl -s -o /dev/null -w '%{http_code}\n' -u nzbget:tegbzn6789 https://nzbget.poppylabs.dev/` → `401`.
- `fnox exec -- bash -c 'curl -s -o /dev/null -w "%{http_code}\n" -u "nzbget:$NZBGET_PASSWORD" https://nzbget.poppylabs.dev/'` → `200`.
- Record container ID `ssh ben@10.0.1.200 'docker inspect -f "{{.Id}}" nzbget'`; run `mise run coruscant -- --tags nzbget` again → `changed=0`, same ID.

- [ ] **Step 9: Drift test**

Run: `ssh ben@10.0.1.200 'sed -i "s/^Server1.Connections=10/Server1.Connections=11/" /ssdpool/docker/nzbget/config/nzbget.conf'`
Run: `mise run coruscant -- --tags nzbget`
Expected: template reports changed, container restarted with the **same container ID**, and `grep '^Server1.Connections=' ...` is back to `10`; a follow-up converge reports `changed=0`.

- [ ] **Step 10: Commit**

```bash
git add roles/nzbget fnox.toml group_vars/all/secrets.yml coruscant.yml
git commit -m "feat(nzbget): add the usenet downloader"
```

---

### Task 3: HolyArrs role

**Files:**
- Create: `roles/holyarrs/meta/main.yml` (`---` + `dependencies: []`)
- Create: `roles/holyarrs/defaults/main.yml`
- Create: `roles/holyarrs/templates/holyarrs.yaml.j2`
- Create: `roles/holyarrs/tasks/main.yml`
- Modify: `fnox.toml`, `group_vars/all/secrets.yml`
- Modify: `coruscant.yml` (add `- holyarrs` after `- nzbget` in `roles:`)

**Interfaces:**
- Consumes: container `nzbget` (`http://nzbget:6789`, user `nzbget`), plus `holyarrs_owner_password`, `nzbgeek_api_key`, `nzbget_password` from `group_vars/all/secrets.yml` (env `HOLYARRS_OWNER_PASSWORD`, `NZBGEEK_API_KEY`, `NZBGET_PASSWORD` via `fnox`).
- Produces: container `holyarrs`, route `holyarrs.poppylabs.dev` → `holyarrs:6262`, rendered `/ssdpool/docker/holyarrs/config-file/holyarrs.yaml` and `/ssdpool/docker/holyarrs/secrets/owner` (both 0600), and SQLite state in `/ssdpool/docker/holyarrs/config/holyarrs.db` (owner, 2 library folders, NZBGet downloader, NZBGeek source, 2 subtitle sites).

- [ ] **Step 1: Add the fnox and secrets entries**

Append to `fnox.toml` `[secrets]`:

```toml
NZBGEEK_API_KEY= { provider = "protonpass", value = "nzbgeek/API Key" }
HOLYARRS_OWNER_PASSWORD= { provider = "protonpass", value = "holyarrs/password" }
```

If `fnox check` rejects `nzbgeek/API Key` because of the space on Step 6, rename the Proton Pass field to `api_key` and change the value to `"nzbgeek/api_key"` (field names in Proton Pass are editable; the design left this open).

Append to `group_vars/all/secrets.yml`:

```yaml
nzbgeek_api_key: "{{ lookup('env', 'NZBGEEK_API_KEY') }}"
holyarrs_owner_password: "{{ lookup('env', 'HOLYARRS_OWNER_PASSWORD') }}"
```

- [ ] **Step 2: Write `roles/holyarrs/defaults/main.yml`**

```yaml
---
holyarrs_version: "1.4.22"
holyarrs_config_path: "{{ docker_data_root }}/holyarrs/config"
holyarrs_config_file_path: "{{ docker_data_root }}/holyarrs/config-file/holyarrs.yaml"
holyarrs_owner_password_file_path: "{{ docker_data_root }}/holyarrs/secrets/owner"
holyarrs_data_path: "{{ media_data_root }}"
holyarrs_owner_name: ben
holyarrs_publish: true
holyarrs_allowed_hosts: holyarrs.poppylabs.dev
# The Docker `caddy` network subnet on coruscant; update if the network is
# recreated with a different subnet.
holyarrs_trusted_proxies: "172.21.0.0/16"

holyarrs_caddy_labels:
  caddy: holyarrs.poppylabs.dev
  caddy.reverse_proxy: holyarrs:6262
```

- [ ] **Step 3: Write `roles/holyarrs/templates/holyarrs.yaml.j2`**

Field names confirmed against HolyArrs 1.4.22's `openapi.json` and config-file code (`library_folders[].kind` ∈ movie/show/music; `downloaders[].kind: nzbget`; `sources[].format: newznab`; `subtitle_sites[].kind`; `settings.subtitles`.

```yaml
version: 1
library_folders:
  - path: /data/media/movies
    kind: movie
    label: Movies
  - path: /data/media/tvshows
    kind: show
    label: TV Shows
downloaders:
  - name: NZBGet
    kind: nzbget
    url: http://nzbget:6789
    username: nzbget
    secret: { from_env: NZBGET_PASSWORD }
    allow_local_network: true
sources:
  - name: NZBGeek
    format: newznab
    protocol: usenet
    url: https://api.nzbgeek.info
    api_key: { from_env: NZBGEEK_API_KEY }
    kinds: [movie, tv]
subtitle_sites:
  - name: Podnapisi
    kind: podnapisi
    enabled: true
  - name: Gestdown
    kind: gestdown
    enabled: true
settings:
  subtitles:
    search_movies: true
    search_shows: false
    languages:
      - language: en
        hearing_impaired: normal
        forced: false
        audio: always
```

If the app refuses a `subtitle_sites` entry for a missing URL, fetch that kind's `default_url` from `GET /api/v1/subtitle-sites/kinds` and add it as `url:` on the entry.

- [ ] **Step 4: Write `roles/holyarrs/tasks/main.yml`**

All tasks tagged `['holyarrs']`, in this order:

1. **Mountpoint check** (`check_mode: false`, `changed_when: false`, `failed_when: false`) looping over:
   `{{ holyarrs_data_path }}/downloads`, `{{ holyarrs_data_path }}/media/movies`, `{{ holyarrs_data_path }}/media/tvshows`;
   `cmd: findmnt -n -o TARGET --target {{ item }}`, register `holyarrs_mounts`.
2. **Assert mountpoints**: `that: [item.stdout == item.item]`; `fail_msg` names the path and instructs `mise run coruscant -- --tags storage` (and says the library datasets must be mounted).
3. **Write-access probe** (`check_mode: false`, `changed_when: false`, `failed_when: false`) looping over the same three paths: `cmd: test -w {{ item }}`, register `holyarrs_writable`.
4. **Assert writable**: `that: [item.rc == 0]`, `fail_msg` names the path and that uid 1000 must be able to write it.
5. **Assert secrets** (`no_log: true`): `holyarrs_owner_password`, `nzbgeek_api_key`, `nzbget_password` each non-empty (`| default('') | length > 0`); `fail_msg` points at Proton Pass and `fnox exec`.
6. **Directories** via `import_role: docker tasks_from: directory` with paths
   `{{ holyarrs_config_path }}`, `{{ docker_data_root }}/holyarrs/config-file`, `{{ docker_data_root }}/holyarrs/secrets`, `{{ holyarrs_data_path }}/downloads`; owner/group `1000`.
7. **Render config** (`ansible.builtin.template`): `src: holyarrs.yaml.j2`, `dest: "{{ holyarrs_config_file_path }}"`, `owner: "1000"`, `group: "1000"`, `mode: "0600"`, register `holyarrs_config`.
8. **Write owner password file** (`ansible.builtin.copy`, `no_log: true`): `content: "{{ holyarrs_owner_password }}\n"`, `dest: "{{ holyarrs_owner_password_file_path }}"`, owner/group `1000`, `mode: "0600"`, register `holyarrs_owner_file`.
9. **Run container** (`community.docker.docker_container`): `name: holyarrs`, `image: "holyarrs/holyarrs:{{ holyarrs_version }}"`, `state: started`, `restart_policy: always`; env:
   `PUID: "1000"`, `PGID: "1000"`, `TZ: Europe/London`,
   `HOLYARRS_ALLOWED_HOSTS: "{{ holyarrs_allowed_hosts }}"`,
   `HOLYARRS_TRUSTED_PROXIES: "{{ holyarrs_trusted_proxies }}"`,
   `HOLYARRS_SAVE_PATH: /data/downloads`,
   `HOLYARRS_CONFIG_FILE: /config-file/holyarrs.yaml`,
   `HOLYARRS_OWNER_NAME: "{{ holyarrs_owner_name }}"`,
   `HOLYARRS_OWNER_PASSWORD_FILE: /run/secrets/holyarrs_owner`,
   `NZBGEEK_API_KEY: "{{ nzbgeek_api_key }}"`,
   `NZBGET_PASSWORD: "{{ nzbget_password }}"`;
   volumes: `"{{ holyarrs_config_path }}:/config"`, `"{{ holyarrs_config_file_path }}:/config-file/holyarrs.yaml:ro"`, `"{{ holyarrs_owner_password_file_path }}:/run/secrets/holyarrs_owner:ro"`, `"{{ holyarrs_data_path }}:/data"`;
   networks `"{{ [{'name': 'app'}, {'name': 'caddy'}] if holyarrs_publish | bool else [{'name': 'app'}] }}"`;
   labels `"{{ caddy_common_labels | combine(holyarrs_caddy_labels) if holyarrs_publish | bool else {} }}"`; no `published_ports`.
10. **Restart after config change** (`community.docker.docker_container`): `name: holyarrs`, `image: "holyarrs/holyarrs:{{ holyarrs_version }}"`, `state: started`, `restart: true`; `when: (holyarrs_config is changed or holyarrs_owner_file is changed) and not ansible_check_mode`.
11. **State probes** (`ansible.builtin.command`, `check_mode: false`, `changed_when: false`, `failed_when: false`, `retries: 10`, `delay: 2`, `until: rc == 0`), all reading the database read-only:
    `sqlite3 "file:{{ holyarrs_config_path }}/holyarrs.db?mode=ro" "<query>"` with these queries and assertions (each as its own command+assert pair, or one query returning counts):
    - Owner: `SELECT count(*) FROM users WHERE role='owner';` → assert trimmed output == `1`.
    - Library folders: `SELECT count(*) FROM library_folders WHERE (path, kind) IN (('/data/media/movies','movie'),('/data/media/tvshows','show'));` → assert `2`.
    - Downloader: `SELECT count(*) FROM downloaders WHERE name='NZBGet' AND adapter='nzbget' AND url='http://nzbget:6789' AND removed=0;` → assert `1`.
    - Source: `SELECT count(*) FROM sources WHERE name='NZBGeek' AND format='newznab' AND url='https://api.nzbgeek.info' AND state='enabled';` → assert `1`.
    - Subtitle sites: `SELECT count(*) FROM subtitle_sites WHERE name IN ('Podnapisi','Gestdown') AND state='enabled';` → assert `2`.
    These queries carry no secrets, so they run without `no_log`; each assertion's `fail_msg` names the query and the output so a partial apply is diagnosable.

- [ ] **Step 5: Add the role to the playbook**

In `coruscant.yml` `roles:`, insert `- holyarrs` directly after `- nzbget`.

- [ ] **Step 6: Lint, syntax and secret resolution**

Run: `fnox check` (expected healthy; if `nzbgeek/API Key` fails, rename the Proton Pass field to `api_key` and update `fnox.toml` as noted in Step 1), then `ansible-playbook --syntax-check coruscant.yml`, then `prek run --all-files`. Expected: all pass.

- [ ] **Step 7: Guard tests (must fail before mutating)**

Run: `mise run coruscant -- --tags holyarrs --check -e holyarrs_owner_password=''`
Expected: FAIL at `Assert the HolyArrs secrets are present`.

Run: `mise run coruscant -- --tags holyarrs --check -e holyarrs_data_path=/tmp/not-mounted`
Expected: FAIL at `Assert the HolyArrs paths are their own datasets` (or the exact assert name used).

- [ ] **Step 8: Converge and verify**

Run: `mise run coruscant -- --tags holyarrs` (first run changes; second run `changed=0`).

Verify:
- `ssh ben@10.0.1.200 'docker inspect -f "{{.State.Status}}" holyarrs'` → `running`.
- `ssh ben@10.0.1.200 'stat -c "%U:%G %a" /ssdpool/docker/holyarrs/config-file/holyarrs.yaml /ssdpool/docker/holyarrs/secrets/owner'` → both `ben:ben 600`.
- The SQLite queries in task step 4 return `1`, `2`, `1`, `1`, `2` via:
  `ssh ben@10.0.1.200 'sqlite3 "file:/ssdpool/docker/holyarrs/config/holyarrs.db?mode=ro" "<query>"'`.
- Caddy live route set contains both `nzbget.poppylabs.dev` and `holyarrs.poppylabs.dev`.
- `ssh ben@10.0.1.200 'docker logs holyarrs 2>&1 | grep "config file:"'` shows the applied entries and no `refused` lines (on a first boot with an empty config there will be added lines; on later boots with no changes there may be none).
- Record container ID `ssh ben@10.0.1.200 'docker inspect -f "{{.Id}}" holyarrs'`; run `mise run coruscant -- --tags holyarrs` again → `changed=0`, same ID.

- [ ] **Step 9: Drift test**

Run: `ssh ben@10.0.1.200 'sed -i "s/label: Movies/label: Films/" /ssdpool/docker/holyarrs/config-file/holyarrs.yaml'`
Run: `mise run coruscant -- --tags holyarrs`
Expected: template changed, container restarted with the **same ID**, file restored to `label: Movies`, SQLite stays consistent; follow-up converge `changed=0`.

- [ ] **Step 10: Commit**

```bash
git add roles/holyarrs fnox.toml group_vars/all/secrets.yml coruscant.yml
git commit -m "feat(holyarrs): automate usenet search, import and subtitles"
```

---

### Task 4: Documentation and end-to-end verification

**Files:**
- Modify: `README.md`
- Modify: `AGENTS.md`
- Modify: `docs/superpowers/specs/2026-12-29-usenet-media-automation-design.md` (status line)

**Interfaces:**
- Consumes: everything from Tasks 1–3. No new runtime interfaces.

- [ ] **Step 1: Update `README.md`**

- Role table: add `nzbget` — Usenet downloader; `holyarrs` — Usenet search, import and subtitles.
- "Container data": add `hddpool/downloads` — NZBGet's working downloads, imported into the library by HolyArrs.
- Add a "Deploying media automation" section (after the Immich section) with the runbook:
  1. Proton Pass entries: `nzbget/password`, `tweaknews/username`, `tweaknews/password`, `nzbgeek/API Key`, `holyarrs/password`; `fnox check` healthy.
  2. `mise run coruscant -- --tags storage` — creates `hddpool/downloads`.
  3. `mise run coruscant -- --tags nzbget` — writes `nzbget.conf` and publishes `nzbget.poppylabs.dev`; sign in as `nzbget` with the Proton Pass password.
  4. `mise run coruscant -- --tags holyarrs` — bootstraps the owner, writes `holyarrs.yaml`, publishes `holyarrs.poppylabs.dev`; sign in as `ben`. Confirm NZBGeek and NZBGet show Working in HolyArrs; expect the "Each import makes a full copy" folder warning because `downloads`, `movies` and `tvshows` are separate ZFS datasets.
  5. Add titles in HolyArrs; verify the imported file, subtitle `.en.srt`, and Jellyfin metadata; keep `hddpool/downloads` free of leftover working copies.
  6. Copy `/ssdpool/docker/holyarrs/config/holyarrs.key` somewhere safe (Proton Pass) and take a backup in HolyArrs → Settings → Backups.
  - Notes: NZBGeek is the indexer; TweakNews is the Usenet provider. The rendered `nzbget.conf` and `holyarrs.yaml` are authoritative — changes made in the UIs to declared settings are reverted on the next converge/start. Titles and people are not in the config file; back them up with HolyArrs's backups.
- Update published-hostname counts to include the two new routes (from ten to twelve where the README counts them).

- [ ] **Step 2: Update `AGENTS.md`**

Add one convention under Roles or Secrets: credential-bearing config templates are rendered from `fnox` values, owned `0600`; the rendered NZBGet and HolyArrs config files are authoritative and re-applied on converge/start.

- [ ] **Step 3: Lint**

Run: `prek run --all-files`
Expected: pass.

- [ ] **Step 4: End-to-end verification (operator, after converge)**

- In HolyArrs (as owner `ben`), add one movie and one show, run a search, and let one download complete.
- Verify on coruscant: the finished film/series folder exists under `/hddpool/media/movies` or `/hddpool/media/tvshows`, the subtitle file (`*.en.srt`) sits beside it, and the working copy is gone from `/hddpool/downloads`.
- Verify in Jellyfin: the title is listed with metadata after its library scan and has the subtitle available.
- Confirm `/ssdpool/docker/holyarrs/config/holyarrs.key` exists; copy it to Proton Pass and take/download a HolyArrs backup.

- [ ] **Step 5: Record the outcome and commit**

Update the design doc's `Status:` line to name the implementation plan and verification outcome (as the Immich design doc does), then:

```bash
git add README.md AGENTS.md docs/superpowers/specs/2026-12-29-usenet-media-automation-design.md
git commit -m "docs(readme): document media automation"
```
