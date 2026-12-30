# Usenet media automation — Design

**Date:** 2026-12-29
**Status:** Implemented 2026-12-29 (plan:
`docs/superpowers/plans/2026-12-29-usenet-media-automation.md`). Verified on the
host: `hddpool/downloads` is mounted; NZBGet runs from the rendered
`nzbget.conf` (`0600`) with TweakNews in its effective config and the public
hostname rejects unauthenticated and default credentials; HolyArrs created the
owner `ben`, applied all six config-file entries with no refusals, holds the
NZBGeek source, NZBGet downloader, two library folders and Podnapisi/Gestdown
subtitle sites, and only reports the expected cross-dataset copy warnings;
`nzbget.poppylabs.dev` and `holyarrs.poppylabs.dev` are in caddy's route set; a
second converge is `changed=0` with unchanged container IDs, and drift edits to
both rendered configs were restored by the next converge. Operator end-to-end
verification (adding a title, download, subtitle, Jellyfin metadata) is pending.
**Deviations:** The first NZBGet implementation declared only `MainDir` and
`InterDir` and trusted omitted options to use sensible defaults. NZBGet's
compiled defaults instead pointed `DestDir`, `NzbDir`, `QueueDir`, `TempDir`,
`ScriptDir`, `LogFile` and `LockFile` at `~/downloads` (which resolves to
`/root/downloads` in the container, unwritable by uid 1000) and set `Unpack=no`
and `CertCheck=no`. The role now declares every path (`/data/downloads/*`, log
and lock under `/config`) plus `Unpack=yes`, `CertCheck=yes` with the image's
`CertStore`, and the cleanup/naming options the shipped template enables; it
creates the work directories and log file owned 1000 and runs the
`--printconfig` probe as uid 1000 (the earlier root-run probe had created a
root-owned `intermediate` directory). The assertions now require every path,
no `/root` reference, no `[ERROR]` line, and the unpack/certificate options;
TweakNews tested successfully with certificate verification level 2.
`ArticleCache=500`, `WriteBuffer=1024` and `ParBuffer=250` clear NZBGet's
performance warnings; `CursesNzbName=no` and `AppendCategoryDir=no` drop two
irrelevant Info notices (the server runs in log mode and has one category).
NZBGet's web username was changed from the image default (`nzbget`) to `ben` via
a shared `nzbget_web_user` in `group_vars/all/main.yml`, used by both the NZBGet
config and HolyArrs's downloader entry. `QueueDir` moved to `/config/queue` on
the SSD pool (and `ContinuePartial=yes` enabled): NZBGet 26.3's `StatMeter::Save`
holds the volume-stats mutex across an fsync of `queue/stats`, which stalled
`status`/`servervolumes` for tens of seconds while HolyArrs copied an import on
the busy HDD pool; the state files were migrated while the container was stopped.
`NzbDir`, `TempDir` and `ScriptDir` stay under `/data/downloads` because the
queue state references NZBGet's incoming path.
**Depends on:** `2026-12-12-per-tool-roles-design.md` (the per-tool role shape)
and the caddy label contract in `AGENTS.md`. Uses the existing
`hddpool/media/movies` and `hddpool/media/tvshows` datasets and Jellyfin's
read-only mounts.

## Intent

Replace the manual download step with an automated pipeline: HolyArrs searches
NZBGeek (a Newznab indexer), hands releases to NZBGet (a Usenet downloader), and
imports completed files into the existing Jellyfin library folders with
metadata; HolyArrs also fetches subtitles for movies. Disc rips continue on the
existing `makemkv` → `handbrake` path and stay out of this pipeline.

## Goals

- Two new tool roles, `nzbget` and `holyarrs`, tagged with their own names and
  published through caddy at `nzbget.poppylabs.dev` and
  `holyarrs.poppylabs.dev`.
- One new ZFS dataset, `hddpool/downloads`, for NZBGet's working files, declared
  in `host_vars/coruscant.yml` and covered by the playbook's
  `container_data_roots` guard.
- Both containers run as 1000:1000, and NZBGet's `/data/downloads` is the same
  path HolyArrs sees for the download folder, so no path mapping is needed.
- **Configuration is in the repo, not hand-entered afterwards.** NZBGet's server,
  paths and credentials come from a templated `nzbget.conf`; HolyArrs's owner,
  library folders, downloader, indexer, subtitle settings and secrets come from
  a templated YAML config file plus env/files. Rebuilding the host from the repo
  and a Proton Pass vault reproduces the pipeline.
- All credentials come from Proton Pass via `fnox`: NZBGet web auth, NZBGeek API
  key, TweakNews username/password, HolyArrs owner password.
- Subtitles for movies in HolyArrs's settings (languages and sites); no Bazarr.

## Non-goals

- Prowlarr / Jackett: one Newznab indexer is read directly by HolyArrs.
- Radarr, Sonarr, Bazarr, Seerr/Overseerr: no separate library manager, request
  UI, or subtitle service.
- Any change to Jellyfin, its mounts, or the `hddpool/media/*` datasets.
  Jellyfin keeps its read-only views and picks up new files on its normal
  library scan.
- Merging the media datasets to make imports hardlink/move across them (see
  Constraints).
- Disc rips, music, or requests from other people. (Music can be turned on later
  as a HolyArrs setting, not a new role.)
- HolyArrs **titles and people** in the config file — upstream explicitly does
  not manage them from the file ("use a backup"); adding movies/shows stays in
  the UI. Backups of the media library or of HolyArrs's state remain the repo's
  separate backup gap; keeping the master key and taking the first backup are
  runbook steps.

## Anti-goals

- **Publishing HolyArrs without an owner.** With the declarative setup the owner
  is created from env/files before the app answers any request, so there is no
  window where the first visitor could claim it.
- **Running NZBGet with its image's default `nzbget` / `tegbzn6789` credentials**
  or with an unconfigured server.
- **A second indexer manager or a second subtitle service** for one of each.
- **Ansible and the UI both owning the same setting.** The templated files are
  authoritative: a change made in the UI to a declared option is undone at the
  next converge/start. Settings the template doesn't name stay UI-owned and
  survive.
- **Copying or rotating the library's dataset layout** to chase atomic moves.
- **Committing any credential**, including writing secrets into templates: the
  templates reference variables whose values come from `fnox` at run time.

## Constraints found

- **HolyArrs is young and very active.** v1.4.22 was published 2026-12-29 (the
  day of this design); ~4.4k stars, AGPL-3.0, one maintainer. One container
  (`holyarrs/holyarrs`), port 6262, `PUID`/`PGID`, `/config` on local disk
  (SQLite databases, settings, logs, backups, `holyarrs.key` master key), `/data`
  for downloads and library. No shell in the image; `docker exec holyarrs
  /holyarrs doctor`, `reset-owner`, `check-config` and `restore` are the
  supported commands.
- **HolyArrs is built for declarative setups.** `HOLYARRS_CONFIG_FILE` points at
  a `version: 1` YAML file with `library_folders`, `downloaders`, `sources`,
  `media_servers`, `subtitle_sites`, `alerts`, `pick_rules`, `outside_lists` and
  many `settings` blocks; it is applied before the app serves at **every start**,
  adds missing entries, changes differing ones, and logs each change with
  `config file:`. Secrets can be `{from_env: NAME}` or `{from_file: /path}`.
  `HOLYARRS_OWNER_NAME` + `HOLYARRS_OWNER_PASSWORD_FILE` create the owner before
  any request is answered (no wizard, no takeover window). "People, their roles
  and your Library titles are not set up from the file."
- It reads Newznab directly and supports NZBGet as a downloader (address plus
  username/password). It imports a finished Usenet download by moving when the
  downloader and library are on one filesystem and by copying otherwise; after a
  copy it clears the finished job and its files from NZBGet.
- **ZFS datasets are separate filesystems.** On coruscant `/hddpool/media`,
  `/hddpool/media/movies` and `/hddpool/media/tvshows` are three mounted
  datasets, each its own filesystem. A downloads folder can share a filesystem
  with at most one of them; from a standalone `hddpool/downloads` it shares
  neither, so imports into both library folders are **copies**, and HolyArrs's
  folder check will show "Each import makes a full copy". **My call:** accept the
  copy. `hddpool` has 21.5 TB free, one download runs at a time, and a local
  disk-to-disk copy of one film is cheap; the alternative is merging datasets and
  migrating the library, which is a different project. Peak extra space is the
  largest in-flight download.
- **Reverse proxy needs two env vars.** HolyArrs requires
  `HOLYARRS_ALLOWED_HOSTS` with the public hostname and
  `HOLYARRS_TRUSTED_PROXIES` with the proxy's address/network. On coruscant the
  `caddy` Docker network is `172.21.0.0/16` (Caddy's container IP is dynamic), so
  the role pins the subnet as a variable with a comment. Without trusted proxies
  the Secure cookie and real client addresses do not work.
- **NZBGet is a maintained fork.** `nzbgetcom/nzbget` continues the original
  project; LinuxServer's `lscr.io/linuxserver/nzbget:v26.3-ls276` exists (published
  2026-12-12). Port 6789. The image only copies its default template to
  `/config/nzbget.conf` when that file is absent, then starts NZBGet with
  `-c /config/nzbget.conf`; `NZBGET_USER` / `NZBGET_PASS` are just passed as
  `-o ControlUsername=... -o ControlPassword=...`. NZBGet uses built-in defaults
  for options omitted from the config file, so a **minimal** templated config
  works. There is no config-file rewrite loop as long as Ansible owns the file.
  The image's template sets `WebDir` to the packaged web UI; a hand-written
  minimal config must set that path itself.
- **TweakNews settings** (from TweakNews support): server `news.tweaknews.eu`,
  port `563` with TLS enabled (port 119 plain), account username/password, up to
  60 connections (their NZBGet guide suggests starting at 10).
- **NZBGeek is an indexer, not a Usenet provider.** NZBGet still needs the
  TweakNews server entry; NZBGeek's Newznab address (`https://api.nzbgeek.info`)
  and API key go in HolyArrs.
- **Host facts (verified on coruscant):** `/hddpool/media/movies` and
  `/hddpool/media/tvshows` exist, owned `ben:ben` (1000:1000) mode 755 — writable
  by uid 1000; `/hddpool` has 21.5 TB available; `sqlite3` is installed on the
  host; `*.poppylabs.dev` resolves via the existing wildcard, so no terraform or
  Cloudflare change is needed.

## Approaches

1. **HolyArrs + NZBGet, NZBGeek connected directly (chosen).** Two tool roles;
   HolyArrs searches NZBGeek over Newznab, sends NZBs to NZBGet, imports into the
   Jellyfin folders, and fetches movie subtitles from its built-in sites. No
   Prowlarr or Bazarr for one indexer and one subtitle need. Both apps accept
   config files, so the whole pipeline is declared in Ansible except titles and
   people. Trade-off: a young single-maintainer app owns the library workflow,
   and the config-file schema is upstream's to change.
2. **NZBGet + Prowlarr + Radarr + Sonarr + Bazarr.** Five roles, mature and
   swappable, with room for request UIs and more indexers. Trade-off: far more
   work and moving parts; Prowlarr and Bazarr are overhead for one indexer and one
   subtitle need.
3. **HolyArrs + NZBGet with Jellyfin's Open Subtitles plugin for subtitles.**
   Would also cover the disc rips, but duplicates HolyArrs's own subtitle support
   and puts the config in Jellyfin's state outside Ansible. Not chosen.

## Design

### Storage and playbook (changed)

- `host_vars/coruscant.yml`: declare `hddpool/downloads` beside the
  `hddpool/media*` datasets. One dataset, not two: it is one shared working area
  that NZBGet downloads into and HolyArrs imports from. Properties match the
  media working datasets (content is already compressed media):

  ```yaml
  - name: hddpool/downloads
    extra_zfs_properties:
      compression: "off"
      recordsize: 1M
      atime: "off"
  ```

- `coruscant.yml`: add
  `{ path: "{{ media_data_root }}/downloads", dataset: hddpool/downloads }` to
  `container_data_roots` so the unmounted-dataset guard covers it. Put `nzbget`
  and `holyarrs` in the roles list after `jellyfin` (tools last; caddy is already
  earlier).
- No `storage` role change: datasets are data-driven from `host_vars`.

### Secrets (`fnox.toml`, `group_vars/all/secrets.yml`)

Everything is read from Proton Pass (vault `System`) and referenced by item/field:

| fnox / env name | Proton Pass value | Used by |
| --- | --- | --- |
| `NZBGET_PASSWORD` | `nzbget/password` | `nzbget.conf` control password; HolyArrs downloader secret |
| `TWEAKNEWS_USERNAME` | `tweaknews/username` | `nzbget.conf` `Server1.Username` |
| `TWEAKNEWS_PASSWORD` | `tweaknews/password` | `nzbget.conf` `Server1.Password` |
| `NZBGEEK_API_KEY` | `nzbgeek/API Key` (or rename the field `api_key` for a simpler reference) | holyarrs.yaml source `api_key` |
| `HOLYARRS_OWNER_PASSWORD` | `holyarrs/password` (**new entry**) | HolyArrs owner bootstrap file |

Optional, only if OpenSubtitles is enabled: `OPENSUBTITLES_API_KEY`,
`OPENSUBTITLES_USERNAME`, `OPENSUBTITLES_PASSWORD` (`opensubtitles/*`), passed
to HolyArrs as env for a `subtitle_sites` entry. `group_vars/all/secrets.yml`
adds one `lookup('env', ...)` per name. Non-secret values (TweakNews host/port,
NZBGeek URL, HolyArrs owner name) live in role defaults. Both roles assert their
required secrets are non-empty before rendering templates, the
openwebui/mongodb/immich pattern.

### `roles/nzbget` (new)

Every task carries the `nzbget` tag.

- Defaults:
  - `nzbget_image: lscr.io/linuxserver/nzbget:v26.3-ls276` — pinned; a comment
    names the `nzbgetcom/nzbget` fork and the date the tag was verified.
  - `nzbget_config_path: "{{ docker_data_root }}/nzbget/config"` mounted at
    `/config`, owner 1000:1000; holds the templated `nzbget.conf` and runtime
    state.
  - `nzbget_downloads_path: "{{ media_data_root }}/downloads"` mounted at
    `/data/downloads`, read-write. Only the downloads dataset is mounted, not the
    whole pool: NZBGet needs no access to the library or the other datasets, and
    it still sees the same `/data/downloads` path HolyArrs uses.
  - `nzbget_web_user: ben` (shared in `group_vars/all/main.yml` because the
    HolyArrs role renders it too).
  - `nzbget_tweaknews_host: news.tweaknews.eu`,
    `nzbget_tweaknews_port: 563`, `nzbget_tweaknews_connections: 10` (up to 60
    allowed; start at 10 per TweakNews's NZBGet guide).
  - `nzbget_caddy_labels: { caddy: nzbget.poppylabs.dev, caddy.reverse_proxy:
    "nzbget:6789" }`.
- **Minimal templated config** (`templates/nzbget.conf.j2` →
  `{{ nzbget_config_path }}/nzbget.conf`, owner 1000, mode `0600`), rendered from
  fnox-backed variables — omitted options use NZBGet's built-in defaults:

  ```ini
  MainDir=/data/downloads
  InterDir=/data/downloads/intermediate
  # WebDir must point at the image's packaged UI (path verified at implementation)
  WebDir=/app/nzbget/share/nzbget/webui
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
  ```

  `ANSIBLE_VAULT`-less, like `roles/valkey/templates/valkey.conf.j2`: the
  password lands in a root/1000-owned `0600` file on the host at converge time,
  never in git. No `NZBGET_USER`/`NZBGET_PASS` env needed; the config file owns
  the credentials (and the UI reverting a declared option on next converge is
  documented).
- Tasks, in order:
  1. **Mountpoint check** (`findmnt -n -o TARGET --target`, `check_mode: false`),
     the immich pattern: `{{ nzbget_downloads_path }}` must resolve to itself. The
     playbook guard allows an absent dataset on a first build; this assert is what
     stops a plain directory being created on `/hddpool` if `--tags storage` was
     skipped, and its failure message says so.
  2. Create `nzbget_config_path` and `nzbget_downloads_path` through
     `import_role: docker tasks_from: directory`, owner/group 1000. (The ZFS
     mountpoint exists root-owned until chowned.)
  3. **Assert the three NZBGet secrets are non-empty** (`no_log: true`), message
     pointing at Proton Pass and `fnox exec`.
  4. **Render `nzbget.conf`** from the template (register the result). On first
     boot this must happen before the container starts; if the rendered file
     changed on a later converge, **restart the container** so NZBGet reloads it
     (conditional restart task, tagged `nzbget`, check-mode safe).
  5. **Run the container** (`community.docker.docker_container`): name `nzbget`,
     image `{{ nzbget_image }}`, `state: started`, `restart_policy: always`;
     env `PUID: "1000"`, `PGID: "1000"`, `TZ: Europe/London`; volumes
     `nzbget_config_path:/config`, `nzbget_downloads_path:/data/downloads`;
     networks `app` and `caddy`; labels
     `caddy_common_labels | combine(nzbget_caddy_labels)`; no `published_ports`.
  6. **Verify the running config** (`check_mode: false`): `docker exec nzbget
     nzbget -c /config/nzbget.conf --print-config` (or the image's binary path if
     different) shows `Server1.Host` = TweakNews, `Server1.Encryption` = yes,
     MainDir `/data/downloads`; fail the converge if not. This is what catches a
     minimal config that NZBGet silently ignored.
  - No empty-data guard: losing NZBGet's config loses the (now reproducible)
    provider setup and history, not the library. The library guard belongs to the
    filesystem/Jellyfin side.

### `roles/holyarrs` (new)

Every task carries the `holyarrs` tag.

- Defaults:
  - `holyarrs_version: "1.4.22"`, image
    `holyarrs/holyarrs:{{ holyarrs_version }}` (tag verified on Docker Hub).
  - `holyarrs_config_path: "{{ docker_data_root }}/holyarrs/config"` mounted at
    `/config`, owner 1000:1000. SQLite databases, settings, backups and the
    master key live here; `/config` must be local disk (it is, on `ssdpool`).
  - `holyarrs_config_file_path: "{{ docker_data_root }}/holyarrs/config-file/holyarrs.yaml"`
    mounted **read-only** at `/config-file/holyarrs.yaml`, owner 1000, mode
    `0600`; `HOLYARRS_CONFIG_FILE=/config-file/holyarrs.yaml`.
  - `holyarrs_owner_password_file_path: "{{ docker_data_root }}/holyarrs/secrets/owner"`
    mounted read-only at `/run/secrets/holyarrs_owner`, owner 1000, mode `0600`;
    `HOLYARRS_OWNER_PASSWORD_FILE=/run/secrets/holyarrs_owner`,
    `HOLYARRS_OWNER_NAME: ben` (non-secret, `holyarrs_owner_name` default).
    Upstream reads the owner password file only while no owner exists, so it can
    stay mounted after first start.
  - Data: `{{ media_data_root }}:/data`, read-write — library folders and
    `/data/downloads` in one view, matching NZBGet's path with no mapping.
  - `holyarrs_allowed_hosts: holyarrs.poppylabs.dev`.
  - `holyarrs_trusted_proxies: "172.21.0.0/16"` — the `caddy` Docker network
    subnet, with a comment to update it if the network subnet ever changes.
  - `holyarrs_caddy_labels: { caddy: holyarrs.poppylabs.dev,
    caddy.reverse_proxy: "holyarrs:6262" }`.
  - `holyarrs_publish: true` (kept only as an escape hatch; no bootstrap mode is
    needed because the owner is created before the app answers).
- **Templated config file** (`templates/holyarrs.yaml.j2`): declarative entries
  for the pipeline, with secrets referenced by env name so nothing secret is in
  the file itself:

  ```yaml
  version: 1
  library_folders:
    - path: /data/media/movies
      kind: movie
      label: Movies
    - path: /data/media/tvshows
      kind: show              # literal confirmed from /api/v1/openapi.json
      label: TV Shows
  downloaders:
    - name: NZBGet
      kind: nzbget
      url: http://nzbget:6789
      username: {{ nzbget_web_user }}
      secret: { from_env: NZBGET_PASSWORD }
  sources:
    - name: NZBGeek
      format: newznab
      url: https://api.nzbgeek.info
      api_key: { from_env: NZBGEEK_API_KEY }
  # subtitle_sites entries (no-account sites; OpenSubtitles only if key set)
  # settings.subtitles (languages)
  ```

  Exact field names come from the running app's `/api/v1/openapi.json` (docs:
  "Each block takes the same fields as the API"; or set one up in the app and
  `GET` it back), confirmed during implementation. The file is applied at every
  start; the log's `config file:` lines show what was added/changed/refused. If a
  value is missing or refused, HolyArrs logs it and keeps serving — the role's
  verification checks the entries (see below) so a partial apply does not pass
  silently.
- Container env: `PUID: "1000"`, `PGID: "1000"`, `TZ: Europe/London`,
  `HOLYARRS_ALLOWED_HOSTS`, `HOLYARRS_TRUSTED_PROXIES`,
  `HOLYARRS_SAVE_PATH: /data/downloads`, `HOLYARRS_CONFIG_FILE`,
  `HOLYARRS_OWNER_NAME`, `HOLYARRS_OWNER_PASSWORD_FILE`,
  `NZBGEEK_API_KEY: "{{ nzbgeek_api_key }}"`,
  `NZBGET_PASSWORD: "{{ nzbget_password }}"` (plus OpenSubtitles vars if
  enabled). Env values are visible in `docker inspect`, the same as every other
  role's env-passed secrets (postgres, readeck, immich).
- Tasks, in order:
  1. **Mountpoint checks** (`findmnt`, `check_mode: false`) for
     `{{ media_data_root }}/downloads`, `.../media/movies` and
     `.../media/tvshows`: each must resolve to itself, so the role never creates
     or writes into a plain directory on the parent dataset. Failure names
     `--tags storage` (and, for the library, that the out-of-band datasets must
     be mounted).
  2. **Write-access probe** (`check_mode: false`): a plain `test -w` for each of
     the two library folders and the downloads folder. Ansible connects as `ben`
     (uid 1000, the containers' PUID), so the check is exactly what the container
     will see.
  3. **Assert the required secrets are non-empty** (`no_log: true`):
     `holyarrs_owner_password`, `nzbgeek_api_key`, `nzbget_password` (plus
     OpenSubtitles if enabled).
  4. Create config dir, downloads dir (via `docker tasks_from: directory`, owner
     1000) and the config-file/secrets directories.
  5. **Render `holyarrs.yaml` and the owner password file** (`template`/`copy`
     with `no_log: true`, both mode `0600`, owner 1000). Restart the container if
     either changed after first start so `HOLYARRS_CONFIG_FILE` is re-applied.
  6. **Run the container**: name `holyarrs`, image above, `state: started`,
     `restart_policy: always`; volumes `holyarrs_config_path:/config`,
     `holyarrs_config_file_path:/config-file/holyarrs.yaml:ro`,
     `holyarrs_owner_password_file_path:/run/secrets/holyarrs_owner:ro`,
     `{{ media_data_root }}:/data`; networks `app` + `caddy` and combined labels
     when `holyarrs_publish`; no `published_ports`.
  7. **Verify the applied state** (`check_mode: false`, after the container is
     up): follow the container log for `config file:` refusal lines and check
     the three key facts — the owner exists and the config applied. The owner can
     be checked read-only with `sqlite3` against the database under
     `holyarrs_config_path` (`users.role = 'owner'`), the indexer/downloader
     check by querying the SQLite tables or by `GET`ting `/api/v1/sources` and
     `/api/v1/downloaders` with an API key (if we add `HOLYARRS_API_KEY_FILE`),
     whichever is stable in 1.4.22. This replaces the earlier publish gate: the
     owner is guaranteed by the start env, and the verification proves the
     declarative entries landed. Fail the converge on a refused entry.
  - **Master key:** `/config/holyarrs.key` is generated on first start and is not
    included in HolyArrs backups. The role leaves it where upstream puts it;
    copying it off-host and taking a first backup are documented operator steps.

### Jellyfin (unchanged)

Jellyfin already mounts `{{ media_data_root }}/media/movies` and
`.../media/tvshows` read-only, and fetches metadata itself on scan. HolyArrs
writes Jellyfin-compatible folders and subtitle files into those host
directories, so new titles appear with metadata on the next scan. No Jellyfin
role change and no restart is caused by converging these roles.

### First deploy (README runbook)

Prerequisites in Proton Pass (vault `System`): `nzbget/password`,
`tweaknews/username`, `tweaknews/password`, `nzbgeek/API Key`,
`holyarrs/password` (new — the HolyArrs owner password), and optionally
`opensubtitles/*`. `fnox check` healthy; all commands go through
`mise run coruscant` (which wraps `fnox`).

1. `mise run coruscant -- --tags storage` — creates and mounts
   `hddpool/downloads`.
2. `mise run coruscant -- --tags nzbget` — writes `nzbget.conf` (TweakNews
   server, paths, web credentials) and starts NZBGet at
   `https://nzbget.poppylabs.dev`. Sign in as `ben` with the Proton Pass
   password; confirm Settings → News-Servers shows Tweaknews and the
   configuration check passes.
3. `mise run coruscant -- --tags holyarrs` — writes the owner password file and
   `holyarrs.yaml`, starts HolyArrs at `https://holyarrs.poppylabs.dev`; no
   wizard and no manual setup. Sign in as the owner (`ben`) and confirm the
   library folders, NZBGeek indexer (Working), NZBGet downloader (Working) and
   subtitle languages were applied. Expect the folder check's "Each import makes
   a full copy" warning — that is the separate-dataset behaviour, not a fault.
4. Add a movie and a show in HolyArrs, run a search, verify the finished file
   lands under `hddpool/media/movies` or `hddpool/media/tvshows`, appears in
   Jellyfin with metadata, and has its subtitle beside it.
5. Copy `/ssdpool/docker/holyarrs/config/holyarrs.key` somewhere safe (Proton
   Pass), then take/download a backup via **Settings → Backups**.

### Verification, per `AGENTS.md`

- **Container identity** before/after each converge; a second converge with the
  same variables reports `changed=0`. (A template change restarts its container
  deliberately — a restart keeps the ID; template x→x must not restart.)
- **Routes by set** from Caddy's live config: the existing set plus
  `nzbget.poppylabs.dev` and `holyarrs.poppylabs.dev`.
- **On the host:** `hddpool/downloads`, `hddpool/media/movies` and
  `hddpool/media/tvshows` each report themselves from `findmnt`;
  `/hddpool/downloads` owned 1000:1000; NZBGet's public hostname rejects
  unauthenticated requests (no default credentials); the rendered
  `nzbget.conf` is mode 0600 and the running config shows the TweakNews server;
  HolyArrs's config log has no refusals and the API/database shows the NZBGeek
  source and NZBGet downloader; a test movie lands in `movies/` with a subtitle
  beside it and shows in Jellyfin with metadata; the working copy is removed from
  `downloads/` after import.
- Probe tasks (`findmnt`, `test -w`, config/state checks) carry
  `check_mode: false`; mutating tasks do not.
- `--tags nzbget` and `--tags holyarrs` each run their whole role. Verify that
  `holyarrs` and `nzbget` have every task tagged and no task depends on the
  other role's handlers.

### Documentation

`README.md`: add `nzbget` and `holyarrs` to the role table; add
`hddpool/downloads` to the dataset list; add a short "Media automation" runbook
with the steps above and the notes that NZBGeek is an indexer not a provider, that
imports copy because the media datasets are separate filesystems, that the
config files are authoritative (UI edits to declared settings are reverted at
next converge/start), that titles/people stay in HolyArrs (back it up), and that
`holyarrs.key` must be kept off-host; update the route count. `AGENTS.md` gains
one short convention note if warranted: credential-bearing templates are rendered
from fnox and owned 0600, and the two pipeline config files are the source of
truth.

## Left to the builder

- Exact HolyArrs config-file schema for 1.4.22 (`library_folders[].kind`,
  `downloaders[].kind`, `sources[].format`, `subtitle_sites`, `settings.subtitles`
  field names) — confirm against `/api/v1/openapi.json` on the running app or the
  upstream repo, and how the verification reads back sources/downloaders (SQLite
  query vs API key from `HOLYARRS_API_KEY_FILE`, which would be a new Proton
  Pass item `holyarrs/api_key`).
- Exact minimal `nzbget.conf` option set in v26.3, especially `WebDir` (packaged
  UI path in the LinuxServer image) and whether `Server1.Encryption` accepts
  `yes` (it does in the template) and any first-boot defaults needed; verify the
  running config with `nzbget --print-config` (or JSON-RPC `config`).
- Whether `tweaknews/username` resolves via fnox if the Proton Pass field is
  named `username` (likely), and whether `nzbgeek/API Key` (with a space) resolves
  — if not, rename the field to `api_key` in Proton Pass and reference
  `nzbgeek/api_key`.
- How to deliver secrets without rewriting the config on every converge when the
  value hasn't changed (templates are deterministic, so `changed` only on real
  diffs — confirm `no_log` templating doesn't break idempotence).
- Subtitle provider and language choices (English only? OpenSubtitles account or
  only no-account sites); exact `subtitle_sites` entries.
- Whether `holyarrs_owner_name` should be `ben` or `admin`, and whether the owner
  password file should be removed after first start (upstream ignores it once an
  owner exists).
- Whether `nzbget.poppylabs.dev` should be published or reached only over an SSH
  tunnel; the design publishes it with fnox-set credentials, matching the other
  web tools.
