# Managed Platform Services Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring the reverse proxy, the media server and the network controller under Ansible in per-tool roles, on the ZFS pools, without taking a single live site down.

**Architecture:** `roles/docker` becomes the platform base (network set, a reusable directory task, the one definition of the Cloudflare DNS challenge and resolvers). Three tool roles follow the shape the repo already uses — defaults, one `tasks/main.yml`, one container task, `docker_data_root` for state — each combining its own `caddy.*` labels with the shared set. Their data reaches the pools through the existing `roles/migrate`, so the copy is proven identical before anything is deleted.

**Tech Stack:** Ansible (community.docker), caddy-docker-proxy, linuxserver images, ZFS, fnox.

**Spec:** `docs/superpowers/specs/2026-12-12-managed-platform-services-design.md`

## Global Constraints

- Images, exactly as they run today: `caddy-docker-proxy:2.7.6-alpine`, `lscr.io/linuxserver/jellyfin:10.10.3`, `linuxserver/unifi-network-application:9.0.114`.
- Caddy: `CADDY_INGRESS_NETWORKS=caddy`, ports `80:80`, `443:443`, `443:443/udp`, `restart_policy: always`, mounts `/var/run/docker.sock`, `{{ docker_data_root }}/caddy/data:/data`, `{{ docker_data_root }}/caddy/config:/config`.
- Jellyfin: `PUID=1000`, `PGID=1000`, `TZ=Europe/London`, port `8096:8096`, mounts `{{ docker_data_root }}/jellyfin:/config`, `{{ media_data_root }}/media/movies:/data/movies:ro`, `{{ media_data_root }}/media/tvshows:/data/tvshows:ro`. **No `device_requests`.**
- Unifi: `PUID=1000`, `GUID=1000`, `TZ=Europe/London`, `MONGO_USER=unifi`, `MONGO_HOST=mongodb`, `MONGO_PORT=27017`, `MONGO_DBNAME=unifi`, ports `8080:8080`, `3478:3478/udp`, `10001:10001/udp`, mounts `{{ docker_data_root }}/unifi/config:/config`.
- Directory ownership: `1000:1000` for caddy, jellyfin and `unifi`'s parent; `1000:911` for `{{ docker_data_root }}/unifi/config` (911 is the group the live controller uses).
- `caddy_common_labels` is the only place the Cloudflare challenge is written: `caddy.tls.dns: "cloudflare {{ cloudflare_api_token }}"`, `caddy.tls.resolvers: 1.1.1.1`. No literal token anywhere.
- Every migration target must also be a bind source in its role, or `--tags verify` fails.
- Per-task `become: true`, never play-level (`ansible.cfg`).
- Every run goes through `fnox exec --`, and every commit passes `prek run --all-files`.

## Review Focus

- **A dropped label is a dead site.** Caddy's config is generated from container labels; a role that omits one removes a hostname and nothing says so until someone opens a bookmark. Task 9 compares the full hostname set.
- **An empty data directory is a factory reset.** Unifi re-adopts every device, Jellyfin loses its library, Caddy re-issues ten certificates. Adding the roles to the playbook before the copy makes this one `mise run coruscant` away; Tasks 3–5 each refuse to start a container on an empty volume.
- **Unifi's `config` group is 911, not 1000.** Losing it makes the controller unable to write its own state, which looks like a login failure.
- **`mongodb_user` rewrites passwords.** A missing secret blanks the live password; the assert added with the design is what prevents it, so do not run anything without `fnox exec --`.
- **Caddy's downtime is everyone's downtime.** Its copy is 12K and must happen in its own run, not alongside 150M of other data.
- **443/udp.** Adding HTTP/3 to a proxy that has never served it is the one behaviour change here; the TCP sites prove it did not regress.

---

### Task 1: The `docker` base role

**Files:**
- Create: `roles/docker/meta/main.yml`, `roles/docker/defaults/main.yml`, `roles/docker/tasks/main.yml`, `roles/docker/tasks/directory.yml`

**Interfaces:**
- Produces: `docker_networks`, `caddy_common_labels`, and `tasks/directory.yml` consumed with `docker_dir_path` / `docker_dir_owner` / `docker_dir_group` by Tasks 2–4.

- [ ] **Step 1: Write `roles/docker/meta/main.yml` and `defaults/main.yml`**

```yaml
---
# Networks every tool role may join. Created here so a role never repeats the
# `Create docker network` task, and so a rebuild has them before any container.
docker_networks:
  - caddy

# The one place the Cloudflare DNS challenge is defined. Every web-facing role
# combines this with its own host and upstream; no role carries the token, and no
# container label is written by hand.
caddy_common_labels:
  caddy.tls.dns: "cloudflare {{ cloudflare_api_token }}"
  caddy.tls.resolvers: 1.1.1.1
```

`meta/main.yml` is `---` plus `dependencies: []`, matching the other roles.

- [ ] **Step 2: Write `tasks/main.yml` and `tasks/directory.yml`**

`tasks/main.yml`:

```yaml
---
- name: Create the docker networks
  community.docker.docker_network:
    name: "{{ item }}"
    driver: bridge
    state: present
  loop: "{{ docker_networks }}"
```

`tasks/directory.yml`, included with the three `docker_dir_*` vars set:

```yaml
---
- name: "Create {{ docker_dir_path }}"
  ansible.builtin.file:
    path: "{{ docker_dir_path }}"
    state: directory
    owner: "{{ docker_dir_owner }}"
    group: "{{ docker_dir_group }}"
    mode: "0755"
  become: true
```

- [ ] **Step 3: Verify the labels are templated, not literal**

Role defaults are only in scope while a role runs, so an ad-hoc `ansible -m debug`
cannot read `caddy_common_labels` — do not try. Check the source and the repo instead:

```bash
grep -c 'caddy.tls.dns: "cloudflare {{ cloudflare_api_token }}"' roles/docker/defaults/main.yml
git grep -nE "cloudflare [A-Za-z0-9_-]{20,}" -- ':!docs' ':!*.md'
```

Expected: `1`, then no output. The resolved value is proven end to end in Task 9, where
the sites still answer over TLS.

- [ ] **Step 4: Commit**

```bash
git add roles/docker
git commit -m "feat(docker): add the platform base role"
```

---

### Task 2: The caddy role

**Files:**
- Create: `roles/caddy/meta/main.yml`, `roles/caddy/defaults/main.yml`, `roles/caddy/tasks/main.yml`
- Modify: `coruscant.yml` (add `docker` and `caddy` to `roles:`)

**Interfaces:**
- Consumes: `docker_networks`, `caddy_common_labels`, `tasks/directory.yml` from Task 1; `docker_data_root` from `group_vars/all/main.yml`.
- Produces: the `caddy` container and the `caddy` network that Tasks 3–4 join.

- [ ] **Step 1: Write defaults and the container task**

```yaml
# roles/caddy/defaults/main.yml
---
caddy_image: caddy-docker-proxy:2.7.6-alpine
caddy_data_path: "{{ docker_data_root }}/caddy"
# Data is the ACME account and issued certificates; config is the file caddy
# writes its generated routes to. Only data was mounted before this role, so the
# generated config died with the container.
caddy_allow_empty_data: false
```

```yaml
# roles/caddy/tasks/main.yml
---
- name: Create the caddy data directories
  ansible.builtin.include_role:
    name: docker
    tasks_from: directory
  vars:
    docker_dir_path: "{{ item }}"
    docker_dir_owner: "1000"
    docker_dir_group: "1000"
  loop:
    - "{{ caddy_data_path }}/data"
    - "{{ caddy_data_path }}/config"

# Refusing an empty data directory is what stops this role from silently
# replacing a proxy that owns ten certificates with a fresh one that owns none.
- name: Count caddy's stored certificates
  ansible.builtin.command:
    cmd: find {{ caddy_data_path }}/data -mindepth 1
  register: caddy_data_entries
  changed_when: false
  check_mode: false

- name: Refuse to start caddy on empty data
  ansible.builtin.assert:
    that:
      - caddy_data_entries.stdout_lines | length > 0 or (caddy_allow_empty_data | bool)
    fail_msg: >-
      {{ caddy_data_path }}/data is empty. This container's ACME account and every
      issued certificate live there; starting on an empty directory re-issues them
      all. Run the migration first, or set caddy_allow_empty_data=true for a host
      with no history.

- name: Run the caddy container
  community.docker.docker_container:
    name: caddy
    image: "{{ caddy_image }}"
    state: started
    restart_policy: always
    env:
      CADDY_INGRESS_NETWORKS: caddy
    published_ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - "{{ caddy_data_path }}/data:/data"
      - "{{ caddy_data_path }}/config:/config"
    networks:
      - name: caddy
```

- [ ] **Step 2: Add both roles to the playbook, before the apps**

```yaml
  roles:
    - storage
    - nvidia
    - docker
    - caddy
    - database
```

Caddy is placed before `database` on purpose: everything after it is a site.

- [ ] **Step 3: Watch the empty-data guard refuse, on purpose**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become --check --diff 2>&1 | grep -A3 "caddy :"
```

Expected: `Create the caddy data directories` reports changed, and then `Refuse to start
caddy on empty data` **fails** — caddy's certificates are still in `~/docker` and Task 8
moves them. A failing run here is the guard doing its job; nothing is applied until then.

- [ ] **Step 4: Commit**

```bash
git add roles/caddy coruscant.yml
git commit -m "feat(caddy): manage the reverse proxy"
```

---

### Task 3: The jellyfin role

**Files:**
- Create: `roles/jellyfin/meta/main.yml`, `roles/jellyfin/defaults/main.yml`, `roles/jellyfin/tasks/main.yml`
- Modify: `host_vars/coruscant.yml` (declare the media library datasets), `coruscant.yml`

**Interfaces:**
- Consumes: `tasks/directory.yml` (Task 1), `docker_data_root`, `media_data_root`.
- Produces: `jellyfin_media_root`, and the `jellyfin` container on port 8096.

- [ ] **Step 1: Declare the library datasets**

`hddpool/media`, `hddpool/media/movies` and `hddpool/media/tvshows` exist on the host but not in the repo, so appending them to `storage_zfs_datasets` changes nothing today and recreates them on a rebuild.

```yaml
  - name: hddpool/media
    extra_zfs_properties:
      compression: "off"
      recordsize: 1M
      atime: "off"
  - name: hddpool/media/movies
  - name: hddpool/media/tvshows
```

- [ ] **Step 2: Write the role**

```yaml
# roles/jellyfin/defaults/main.yml
---
jellyfin_image: lscr.io/linuxserver/jellyfin:10.10.3
jellyfin_data_path: "{{ docker_data_root }}/jellyfin"
jellyfin_media_root: "{{ media_data_root }}/media"
jellyfin_allow_empty_data: false
```

```yaml
# roles/jellyfin/tasks/main.yml
---
- name: Create the jellyfin data directory
  ansible.builtin.include_role:
    name: docker
    tasks_from: directory
  vars:
    docker_dir_path: "{{ jellyfin_data_path }}"
    docker_dir_owner: "1000"
    docker_dir_group: "1000"

- name: Count jellyfin's stored configuration
  ansible.builtin.command:
    cmd: find {{ jellyfin_data_path }} -mindepth 1 -maxdepth 1
  register: jellyfin_data_entries
  changed_when: false
  check_mode: false

- name: Refuse to start jellyfin on empty data
  ansible.builtin.assert:
    that:
      - jellyfin_data_entries.stdout_lines | length > 0 or (jellyfin_allow_empty_data | bool)
    fail_msg: >-
      {{ jellyfin_data_path }} is empty. The library, the users and every watch
      position live there. Run the migration first, or set
      jellyfin_allow_empty_data=true on a host with no history.

- name: Run the jellyfin container
  community.docker.docker_container:
    name: jellyfin
    image: "{{ jellyfin_image }}"
    state: started
    restart_policy: always
    env:
      PUID: "1000"
      PGID: "1000"
      TZ: Europe/London
    published_ports:
      - "8096:8096"
    volumes:
      - "{{ jellyfin_data_path }}:/config"
      - "{{ jellyfin_media_root }}/movies:/data/movies:ro"
      - "{{ jellyfin_media_root }}/tvshows:/data/tvshows:ro"
    networks:
      - name: caddy
```

Read-only on both library mounts: Jellyfin only reads them, and a bad metadata scan should not be able to write to 126 GB of film.

- [ ] **Step 3: Add `- jellyfin` to `coruscant.yml` after `collab`**

- [ ] **Step 4: Verify lint and shape**

Run: `ansible-lint --profile min roles/jellyfin && ansible-playbook coruscant.yml --syntax-check`
Expected: no findings, syntax ok.

- [ ] **Step 5: Commit**

```bash
git add roles/jellyfin host_vars/coruscant.yml coruscant.yml
git commit -m "feat(jellyfin): manage the media server"
```

---

### Task 4: The unifi role

**Files:**
- Create: `roles/unifi/meta/main.yml`, `roles/unifi/defaults/main.yml`, `roles/unifi/tasks/main.yml`
- Modify: `coruscant.yml`

**Interfaces:**
- Consumes: `caddy_common_labels`, `tasks/directory.yml`, `unifi_mongodb_password` (already in `group_vars/all/secrets.yml` from the credential commit).
- Produces: the `unifi` container on `8080/tcp`, `3478/udp`, `10001/udp`.

- [ ] **Step 1: Write defaults, including the labels this service actually needs**

```yaml
# roles/unifi/defaults/main.yml
---
unifi_image: linuxserver/unifi-network-application:9.0.114
unifi_data_path: "{{ docker_data_root }}/unifi"
unifi_allow_empty_data: false

# Not a plain host:port upstream: the controller serves its UI over TLS on 8443
# and Caddy talks to it without verifying that certificate.
unifi_caddy_labels:
  caddy: unifi.poppylabs.dev
  caddy.reverse_proxy: "https://unifi:8443"
  caddy.reverse_proxy.transport: http
  caddy.reverse_proxy.transport.tls_insecure_skip_verify: ""
```

- [ ] **Step 2: Write the container task**

`config/` is `1000:911` because that is the group the live controller uses; `1000:1000` makes it unable to write its own state, which presents as a login failure.

```yaml
# roles/unifi/tasks/main.yml
---
- name: Create the unifi data directories
  ansible.builtin.include_role:
    name: docker
    tasks_from: directory
  vars:
    docker_dir_path: "{{ item.path }}"
    docker_dir_owner: "1000"
    docker_dir_group: "{{ item.group }}"
  loop:
    - { path: "{{ unifi_data_path }}", group: "1000" }
    - { path: "{{ unifi_data_path }}/config", group: "911" }

- name: Count the controller's stored state
  ansible.builtin.command:
    cmd: find {{ unifi_data_path }}/config -mindepth 1 -maxdepth 1
  register: unifi_data_entries
  changed_when: false
  check_mode: false

- name: Refuse to start the controller on empty data
  ansible.builtin.assert:
    that:
      - unifi_data_entries.stdout_lines | length > 0 or (unifi_allow_empty_data | bool)
    fail_msg: >-
      {{ unifi_data_path }}/config is empty. The controller's site, devices and
      admin account live there; starting empty means re-adopting your whole
      network. Run the migration first, or set unifi_allow_empty_data=true on a
      host with no history.

- name: Run the unifi container
  community.docker.docker_container:
    name: unifi
    image: "{{ unifi_image }}"
    state: started
    restart_policy: always
    env:
      PUID: "1000"
      GUID: "1000"
      TZ: Europe/London
      MONGO_USER: unifi
      MONGO_PASS: "{{ unifi_mongodb_password }}"
      MONGO_HOST: mongodb
      MONGO_PORT: "27017"
      MONGO_DBNAME: unifi
    published_ports:
      - "8080:8080"
      - "3478:3478/udp"
      - "10001:10001/udp"
    volumes:
      - "{{ unifi_data_path }}/config:/config"
    networks:
      - name: caddy
      - name: database
    labels: "{{ caddy_common_labels | combine(unifi_caddy_labels) }}"
```

The role joins `database` so `mongodb` resolves without changing the database role's networks.

- [ ] **Step 3: Add `- unifi` to `coruscant.yml` last**

- [ ] **Step 4: Verify the role's label inputs, before anything runs**

Both vars are role defaults, so only the role can see them; the merge itself is proven
after apply in Task 9 Step 3 by reading the container's labels back.

```bash
grep -cE '^(  caddy:|  caddy.reverse_proxy:|  caddy.reverse_proxy.transport:|  caddy.reverse_proxy.transport.tls_insecure_skip_verify:)' roles/unifi/defaults/main.yml
ansible-lint --profile min roles/unifi
```

Expected: `4`, then no findings. The empty value on `tls_insecure_skip_verify` is
deliberate — it is what the live container carries.

- [ ] **Step 5: Commit**

```bash
git add roles/unifi coruscant.yml
git commit -m "feat(unifi): manage the network controller"
```

---

### Task 5: Stop publishing MongoDB to the network

**Files:**
- Modify: `roles/database/tasks/mongo.yml`

**Interfaces:**
- Produces: `mongodb` reachable only on `127.0.0.1:27017`, which Task 9 re-checks.

- [ ] **Step 1: Narrow the binding**

```yaml
    ports:
      - "127.0.0.1:27017:27017"
```

Every consumer — `unifi`, `librechat` — is on a Docker network and reaches `mongodb:27017`, so the host-wide binding was exposure with no user.

- [ ] **Step 2: Verify nothing resolves it over the host**

Run: `fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become --check --diff 2>&1 | grep -A4 "Run the MongoDB docker container"`
Expected: the container would be recreated with the loopback binding only.

- [ ] **Step 3: Commit**

```bash
git add roles/database/tasks/mongo.yml
git commit -m "fix(database): publish mongodb on loopback only"
```

---

### Task 6: Put the three into the migration table

**Files:**
- Modify: `roles/migrate/defaults/main.yml`

**Interfaces:**
- Consumes: the target paths Tasks 2–4 mount.
- Produces: `migrate_services` entries `caddy`, `jellyfin`, `unifi` usable by Tasks 8–9.

- [ ] **Step 1: Append three entries**

Each `target` equals a bind source in its role, which is what `verify.yml` asserts.

```yaml
  - name: caddy
    uid: "1000"
    gid: "1000"
    paths:
      - legacy: "{{ docker_legacy_root }}/caddy"
        target: "{{ docker_data_root }}/caddy/data"
  - name: jellyfin
    uid: "1000"
    gid: "1000"
    paths:
      - legacy: "{{ docker_legacy_root }}/jellyfin"
        target: "{{ docker_data_root }}/jellyfin"
  - name: unifi
    uid: "1000"
    gid: "911"
    paths:
      - legacy: "{{ docker_legacy_root }}/unifi/config"
        target: "{{ docker_data_root }}/unifi/config"
```

They are **not** added to `migrate_stale_paths`: their legacy directories stay until an explicit cleanup, which is the rollback path.

- [ ] **Step 2: Verify the guard accepts them and the table is coherent**

Run: `fnox exec -- ansible-playbook migrate-data.yml --become-password-file ~/.ansible/echo-base-become -e migrate_confirm=yes -e '{"migrate_services":["caddy","jellyfin","unifi"]}' --check 2>&1 | grep -E "assert the service is in|refuse to copy over a live" -A1`
Expected: all three pass the table assert and pass the still-legacy guard, because the containers still mount `~/docker/...`.

- [ ] **Step 3: Commit**

```bash
git add roles/migrate/defaults/main.yml
git commit -m "feat(migrate): add caddy, jellyfin and unifi to the migration table"
```

---

### Task 7: Capture the route baseline

**Files:** none — this produces an artefact the last task reads.

**Interfaces:**
- Produces: `/tmp/caddy-routes-before.txt`, the set of hostnames caddy is publishing *now*.

`/config` is not mounted today, so the baseline can only come from inside the container, and the recreate destroys that layer.

- [ ] **Step 1: Capture it**

```bash
ssh ben@10.0.1.200 'docker exec caddy cat /config/caddy/autosave.json' \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("\n".join(sorted({h for r in d["apps"]["http"]["servers"]["srv0"]["routes"] if "match" in r for m in r["match"] for h in m.get("host",[])})))' \
  > /tmp/caddy-routes-before.txt
wc -l < /tmp/caddy-routes-before.txt
```

Expected: 15.

- [ ] **Step 2: Record the two allowed removals**

```bash
printf 'comfyui.poppylabs.dev\nmatrix.poppylabs.dev\n' > /tmp/caddy-routes-allowed-gone.txt
```

Neither has a running container carrying the label. `echo.poppylabs.dev` is **not** in this list: its container carries the label even though the role task does not, so it must survive this change.

---

### Task 8: Run the migration, in the order that keeps the proxy up

**Files:** none — this changes the host.

**Interfaces:**
- Consumes: everything from Tasks 1–7.

- [ ] **Step 1: Copy jellyfin and unifi first**

Neither is proxied, so caddy keeps serving all thirteen sites throughout.

```bash
fnox exec -- ansible-playbook migrate-data.yml --become-password-file ~/.ansible/echo-base-become \
  -e migrate_confirm=yes -e '{"migrate_services":["jellyfin","unifi"]}'
```

Expected: both stop, copy, and pass `assert every entry arrived` and `assert the copy is identical`.

- [ ] **Step 2: Copy caddy on its own**

12K, so the whole-site outage is seconds; it is not sharing a run with 150M of other data.

```bash
fnox exec -- ansible-playbook migrate-data.yml --become-password-file ~/.ansible/echo-base-become \
  -e migrate_confirm=yes -e '{"migrate_services":["caddy"]}'
```

Expected: same two asserts, passing.

- [ ] **Step 3: Converge**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
```

Expected: `caddy`, `jellyfin` and `unifi` recreated onto the pool paths, `failed=0`. The three empty-data asserts pass because the copies landed.

- [ ] **Step 4: Verify with the migration role**

```bash
fnox exec -- ansible-playbook migrate-data.yml --become-password-file ~/.ansible/echo-base-become \
  -e migrate_confirm=yes --tags verify
```

Expected: no failures — including the health check, which is what catches a container that mounts the right path while crash-looping.

---

### Task 9: Prove no site was lost

**Files:** none.

- [ ] **Step 1: Capture the routes the new caddy publishes**

```bash
ssh ben@10.0.1.200 'docker exec caddy cat /config/caddy/autosave.json' \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print("\n".join(sorted({h for r in d["apps"]["http"]["servers"]["srv0"]["routes"] if "match" in r for m in r["match"] for h in m.get("host",[])})))' \
  > /tmp/caddy-routes-after.txt
diff /tmp/caddy-routes-before.txt /tmp/caddy-routes-after.txt
```

Expected: the only removed lines are `comfyui.poppylabs.dev` and `matrix.poppylabs.dev`, and nothing new. **Any other removal is a dropped label** — find it before going further, because a hostname that disappears here is a site that stops resolving.

- [ ] **Step 2: Check the sites answer**

```bash
for h in chat read kestra fizzy mkv handbrake unifi budget librechat hoth fn zot echo; do
  printf '%-10s ' "$h"
  curl -s -o /dev/null -w '%{http_code}\n' --max-time 8 "https://$h.poppylabs.dev"
done
```

Expected: a TLS handshake and an HTTP response for every one — codes vary (200, 302, 401), a `000` means the route or the container is missing.

- [ ] **Step 3: Check the three specifically, including what makes them fragile**

```bash
curl -s -o /dev/null -w 'jellyfin %{http_code}\n' http://10.0.1.200:8096
ssh ben@10.0.1.200 'stat -c "%u:%g %n" /ssdpool/docker/unifi/config'
ssh ben@10.0.1.200 'docker inspect unifi --format "{{.State.Status}} restarts={{.RestartCount}}"; docker logs --tail 40 unifi 2>&1 | grep -ci "authentication failed\|MongoServerError"'
ssh ben@10.0.1.200 'docker inspect unifi --format "{{json .Config.Labels}}" | python3 -m json.tool | grep caddy'
```

Expected: `jellyfin 200` or `302`; `1000:911` on the config directory — `1000:1000`
means the controller cannot write its own state and presents it as a login failure;
`running restarts=0` with `0` mongo auth errors; and the four `caddy.*` labels on the
container, `caddy.tls.dns` showing `cloudflare ` plus a long value, which is the merge
from Task 4 working.

- [ ] **Step 4: Confirm the loopback binding and the new HTTP/3 port**

```bash
ssh ben@10.0.1.200 'docker inspect mongodb --format "{{json .HostConfig.PortBindings}}"; ss -lntp 2>/dev/null | grep 27017'
ssh ben@10.0.1.200 'docker inspect caddy --format "{{json .HostConfig.PortBindings}}"; ss -lnup 2>/dev/null | grep 443'
```

Expected: `127.0.0.1:27017` and nothing on `0.0.0.0`; then caddy bound on
`80/tcp`, `443/tcp` **and** `443/udp`, with UDP 443 listening. HTTP/3 is the one new
behaviour in this change — if it is not bound, say so rather than leaving a decision
half-applied.

---

### Task 10: Merge and record

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Update the roles table**

Add `caddy`, `docker`, `jellyfin` and `unifi` rows, or fold `caddy`/`jellyfin`/`unifi` under their areas — whichever matches the table's existing granularity — and note that `hddpool/media` is now declared.

- [ ] **Step 2: Run the whole gate**

```bash
prek run --all-files
```

Expected: four hooks pass.

- [ ] **Step 3: Commit and merge**

```bash
git add README.md
git commit -m "docs(readme): record the platform roles"
git switch main && git merge --ff-only feat/managed-platform-services && git push origin main
```

---

## Self-review notes

- Spec coverage: base role (1), caddy (2), jellyfin + declared datasets (3), unifi (4), mongo loopback (5), migration entries (6), route baseline and comparison (7, 9), the copy order that keeps the proxy up (8), rollback documented in 6.
- Names carried across tasks: `docker_networks`, `caddy_common_labels`, `docker_dir_path/owner/group`, `*_data_path`, `*_allow_empty_data`, `caddy_*`/`jellyfin_*`/`unifi_*` prefixes.
- Every migration `target` is a bind source in its role (Task 6 Step 1), which is the assertion `verify.yml` applies.
- **Unifi's mongo password is NOT rotated by this plan** (decided 2026-12-12). The value was printed in a transcript, so it wants rotating, but that is deferred to after this migration: set a new value in Proton Pass whenever, and one converge updates both sides, because `database` runs before `unifi`. Nothing in these tasks depends on the rotation happening first — the vault already holds the value the controller is using.
