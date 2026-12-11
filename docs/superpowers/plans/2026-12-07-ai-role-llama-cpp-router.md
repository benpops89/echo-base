# AI Role llama.cpp Router Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace Ollama in `roles/ai` with a digest-pinned llama.cpp router container serving `qwen4-35b` (Qwen4-35B-A3B, `UD-Q4_K_XL`) with attention and KV cache in 12 GB VRAM and the Engram table plus MoE experts in system RAM, then repoint Open WebUI at it.

**Architecture:** A new `roles/ai/tasks/llama.yml` creates `/ssdpool/docker/llama-router/{cache,config}`, templates a router-mode `presets.ini`, and runs `llama-router` with `device_requests` GPU passthrough and `ipc_mode: host`. `openwebui.yml` is rewired to the router's OpenAI-compatible endpoint, then `ollama.yml` is deleted. Work is one PR applied in gated stages: router up and verified, then the frontend cut over, then Ollama removed.

**Tech Stack:** Ansible (`community.docker.docker_container`), ZFS datasets, Docker with NVIDIA Container Toolkit, llama.cpp `server-cuda` build `b13043`, Open WebUI 0.10.2, fnox + Proton Pass for secrets.

**Spec:** `docs/superpowers/specs/2026-12-07-ai-role-llama-cpp-router-design.md`

## Global Constraints

- Every value below is fixed by the spec; do not re-derive or "improve" them.
- `docker_data_root: /ssdpool/docker`; router data at `{{ docker_data_root }}/llama-router`.
- Dataset `ssdpool/docker`, ZFS properties `compression: zstd`, `atime: "off"`.
- Image: `ghcr.io/ggml-org/llama.cpp:server-cuda@sha256:6bbf1bd33f7f5e12bbeb6d6f08c1df30367bb03727521bc222e286ee083eb5e3` (build `b13043`, 2026-12-07). Keep the tag in the string.
- Model `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL`; `llama_ctx_size: 16384`; preset section name `qwen4-35b` (it is the API model id).
- Router CLI is exactly `--models-preset /config/presets.ini --models-max 1 --host 0.0.0.0 --port 8080`; GPU via `device_requests` (`driver: nvidia`, `count: -1`, `capabilities: [["gpu"]]`) and `ipc_mode: host`; published on `127.0.0.1:8081` only.
- Open WebUI env: `OPENAI_API_BASE_URL=http://llama-router:8080/v1`, `OPENAI_API_KEY=sk-local-no-key-needed`, `DEFAULT_MODELS=qwen4-35b`, `ENABLE_OLLAMA_API=false`, `WEBUI_SECRET_KEY={{ openwebui_secret_key }}`. `OLLAMA_BASE_URL` is removed. Caddy labels unchanged. These are `PersistentConfig` values in Open WebUI, so on this existing install they seed nothing and Task 7 Step 3 reconciles the database by hand; the env is what makes a *fresh* install correct.
- Secret: `openwebui_secret_key: "{{ lookup('env', 'OPENWEBUI_SECRET_KEY') }}"` in `group_vars/all/secrets.yml`; `fnox.toml` reference `openwebui/API Token`; `openwebui.yml` asserts `| length >= 64` before starting the container.
- Preserve repo conventions: `include_tasks` per service from `tasks/main.yml`, `defaults/main.yml` for versions and paths, `meta/main.yml` untouched, every task named.
- `~/docker/ollama` data stays on disk. Nothing deletes it.
- Out of scope, do not touch: `llama-embed`, `whisper-stt`, `kokoro-tts`, RAG/STT/TTS env vars, the podcast tool, the Action functions, `comfyui`, Open WebUI's data volume path.

## Review Focus

1. **Missing secret** — an empty `OPENWEBUI_SECRET_KEY` must abort the run, not start Open WebUI with a blank signing key. Asserted before the container task (Task 5).
2. **Preset keys the pinned build rejects** — the router would crash-loop and `restart_policy: always` hides it. Log check in Task 4, corrected `presets.ini` is in scope there.
3. **Model id mismatch** — if router mode derives the id from the HF repo instead of the section name, Open WebUI silently has no default model. `/v1/models` is checked in Task 4, before the frontend moves.
4. **Cache landing on the root filesystem** — a missing ZFS mount means 36 GB written to `/`. `findmnt` preflight assert in Task 3.
5. **Stale persisted Ollama config** — env removal does *not* clear it: `ENABLE_OLLAMA_API` and `OPENAI_*` are `PersistentConfig` rows in `webui.db`, and the database wins over env once populated. Without the one-time reconciliation in Task 7 Step 3, Open WebUI comes back with a dead Ollama endpoint and no working model.

---

### Task 1: Declare the `ssdpool/docker` dataset

**Files:**
- Modify: `host_vars/coruscant.yml` (the `storage_zfs_datasets: []` line at the bottom)

**Interfaces:**
- Consumes: the `storage` role's `storage_zfs_datasets` schema (`name`, optional `extra_zfs_properties`).
- Produces: a mounted `/ssdpool/docker` that Task 3's preflight assert requires.

- [ ] **Step 1: Replace the empty dataset list**

```yaml
# ZFS datasets to create on the pools above.
storage_zfs_datasets:
  - name: ssdpool/docker
    extra_zfs_properties:
      compression: zstd
      atime: "off"
```

Keep the existing comment lines above it.

- [ ] **Step 2: Verify the playbook still parses**

Run: `ansible-playbook --syntax-check coruscant.yml`
Expected: exits 0, prints `playbook: coruscant.yml`.

- [ ] **Step 3: Commit**

```bash
git add host_vars/coruscant.yml
git commit -m "feat(storage): add ssdpool/docker dataset for container data"
```

---

### Task 2: Add llama.cpp defaults to the ai role

**Files:**
- Modify: `roles/ai/defaults/main.yml`

**Interfaces:**
- Produces: `docker_data_root`, `llama_router_data_root`, `llama_router_image`, `llama_model`, `llama_ctx_size` — consumed by Task 3's tasks/templates.
- Leaves `ollama_version` in place until Task 6.

- [ ] **Step 1: Write the defaults**

```yaml
---
docker_network_name: ai
ollama_version: 0.22.0

# Container data lives on the SSD pool (ssdpool, mirror vdevs), not in $HOME.
docker_data_root: /ssdpool/docker

# llama.cpp router. Pinned by digest: upstream no longer publishes per-build
# CUDA tags, so re-resolve `server-cuda` and update the digest deliberately.
llama_router_image: "ghcr.io/ggml-org/llama.cpp:server-cuda@sha256:6bbf1bd33f7f5e12bbeb6d6f08c1df30367bb03727521bc222e286ee083eb5e3"
llama_router_data_root: "{{ docker_data_root }}/llama-router"
llama_model: "unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL"
llama_ctx_size: 16384
```

- [ ] **Step 2: Verify the playbook still parses**

Run: `ansible-playbook --syntax-check coruscant.yml`
Expected: exits 0.

- [ ] **Step 3: Commit**

```bash
git add roles/ai/defaults/main.yml
git commit -m "feat(ai): add llama.cpp router defaults"
```

---

### Task 3: Router service, presets template, and restart handler

**Files:**
- Create: `roles/ai/tasks/llama.yml`
- Create: `roles/ai/templates/presets.ini.j2`
- Create: `roles/ai/handlers/main.yml`
- Modify: `roles/ai/tasks/main.yml` (add the include above OpenWebUI)

**Interfaces:**
- Consumes: the five `llama_*`/`docker_*` vars from Task 2, and `/ssdpool/docker` from Task 1.
- Produces: container `llama-router` on the `ai` network, reachable at `http://llama-router:8080/v1` — consumed by Task 5; handler name `Restart llama-router`; playbook tag `llama` used by Task 4.

- [ ] **Step 1: Write `roles/ai/tasks/llama.yml`**

```yaml
---
- name: Find the mountpoint backing the Docker data root
  ansible.builtin.command:
    cmd: findmnt -n -o TARGET --target {{ docker_data_root }}
  register: llama_mount_check
  changed_when: false
  failed_when: false

- name: Assert the Docker data root is its own mountpoint
  ansible.builtin.assert:
    that:
      - llama_mount_check.stdout == docker_data_root
    fail_msg: >-
      {{ docker_data_root }} is not a mountpoint (got
      '{{ llama_mount_check.stdout }}'). Create the ssdpool/docker dataset
      before deploying the router, or the 36 GB model cache lands on /.

- name: Create the router data directories
  ansible.builtin.file:
    path: "{{ item }}"
    state: directory
    mode: "0755"
  loop:
    - "{{ llama_router_data_root }}/cache"
    - "{{ llama_router_data_root }}/config"

- name: Template the model presets
  ansible.builtin.template:
    src: presets.ini.j2
    dest: "{{ llama_router_data_root }}/config/presets.ini"
    mode: "0644"
  notify: Restart llama-router

- name: Run the llama.cpp router container
  community.docker.docker_container:
    name: llama-router
    image: "{{ llama_router_image }}"
    state: started
    restart_policy: always
    command:
      - --models-preset
      - /config/presets.ini
      - --models-max
      - "1"
      - --host
      - 0.0.0.0
      - --port
      - "8080"
    device_requests:
      - driver: nvidia
        count: -1
        capabilities:
          - - gpu
    ipc_mode: host
    published_ports:
      - "127.0.0.1:8081:8080"  # host port is a var: llama_router_host_port
    volumes:
      - "{{ llama_router_data_root }}/cache:/root/.cache/llama.cpp"
      - "{{ llama_router_data_root }}/config:/config:ro"
    networks:
      - name: "{{ docker_network_name }}"
```

- [ ] **Step 2: Write `roles/ai/templates/presets.ini.j2`**

```ini
# llama.cpp router mode presets. The section name is the API model id.
# Engram table and routed experts are pinned to system RAM so the attention
# layers and q8_0 KV cache fit in 12 GB VRAM.
version = 1

[qwen4-35b]
hf = {{ llama_model }}
ctx-size = {{ llama_ctx_size }}
n-gpu-layers = 99
cpu-moe = 1
load-mode = mmap
lazy-mode = off
override-tensor = per_layer_token_embd=CPU
cache-type-k = q8_0
cache-type-v = q8_0
flash-attn = 1
jinja = 1
no-mmproj = 1
spec-type = draft-mtp
spec-draft-n-max = 1
temp = 1.0
top-p = 0.95
top-k = 20
min-p = 0.0
```

- [ ] **Step 3: Write `roles/ai/handlers/main.yml`**

Router mode reads presets only at startup, so a preset change needs a restart.

```yaml
---
- name: Restart llama-router
  ansible.builtin.command:
    cmd: docker restart llama-router
  changed_when: true
```

- [ ] **Step 4: Add the include to `roles/ai/tasks/main.yml`**

Insert before the OpenWebUI include. Tags on a *dynamic* `include_tasks` are not
inherited by the tasks inside it, so `apply` is what makes `--tags llama` run the
file's tasks; the include's own `tags` is what makes it run at all under a filter.

```yaml
- name: Include llama.cpp Router Tasks
  ansible.builtin.include_tasks:
    file: llama.yml
    apply:
      tags: ['llama']
  tags: ['llama']
```

- [ ] **Step 5: Verify the playbook parses and lints**

Run: `ansible-playbook --syntax-check coruscant.yml && ansible-lint roles/ai`
Expected: syntax check exits 0; lint reports no failures for the new files
(warnings about `include_tasks` naming are acceptable only if the existing
includes raise them too).

- [ ] **Step 6: Commit**

```bash
git add roles/ai/tasks/llama.yml roles/ai/templates/presets.ini.j2 \
        roles/ai/handlers/main.yml roles/ai/tasks/main.yml
git commit -m "feat(ai): add llama.cpp router service with qwen4 presets"
```

---

### Task 4: Bring the router up and verify the memory split (operator gate)

**Files:** none — this task runs the playbook and, if the build disagrees with a
preset key, amends `roles/ai/templates/presets.ini.j2` and re-runs the tag.

**Interfaces:**
- Consumes: Task 3's tag `llama`.
- Produces: a verified `qwen4-35b` endpoint; the go/no-go for Task 5.

- [ ] **Step 1: Stop the GPU tenants so the VRAM budget can be measured**

```bash
docker stop comfyui ollama
```

Ollama is retired in Task 6 anyway; ComfyUI's config is untouched and it is
started by hand when needed.

- [ ] **Step 2: Deploy only the router**

Run: `ansible-playbook coruscant.yml --ask-become-pass --tags storage-zfs,llama`
Expected: the `ssdpool/docker` dataset task and the router's dir/template/container
tasks report `changed`, nothing else runs.

`storage-zfs` is required: without it the dataset does not exist and the `findmnt`
assert fails closed. The untagged `Create docker network` task is skipped too, which
is fine on `coruscant` because the `ai` network already exists from earlier runs; on
a host that has never been provisioned, run the full playbook once first.

- [ ] **Step 3: Check the router is healthy and the model id is right**

```bash
curl -s http://127.0.0.1:8081/v1/models
```

Expected: HTTP 200 and a JSON `data` array containing an `id` of exactly
`qwen4-35b`. If the id is something else, stop: add an explicit alias to
`presets.ini` (or `--alias`) before going on, because Task 5's `DEFAULT_MODELS`
depends on this exact string.

- [ ] **Step 4: Force a load with one completion**

The first request downloads ~36 GB into the cache; allow several minutes.

```bash
curl -s http://127.0.0.1:8081/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen4-35b","messages":[{"role":"user","content":"Say OK."}],"max_tokens":16}'
```

Expected: a completion, not an error object. On error, read
`docker logs llama-router 2>&1 | tail -60` and fix the offending preset key
(common candidates: a boolean written as `1` where the build wants `true`, or a
`spec-*`/`lazy-mode` key from a different build), then re-run Step 2.

- [ ] **Step 5: Verify the split**

```bash
docker inspect --format '{{.State.Status}} restarts={{.RestartCount}}' llama-router
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
free -g
docker logs llama-router 2>&1 | grep -i -E 'per_layer_token_embd|override|tensor.*CPU' | head
docker logs llama-router 2>&1 | grep -i -E 'not recognized|invalid|error' | head
```

Expected: `running restarts=0` — a non-zero restart count means the process is
crash-looping on a preset key upstream rejects (llama.cpp *throws* on unknown keys,
and `restart_policy: always` would otherwise hide it behind a green Ansible run);
`llama-server` holds ≤11 GB with no `[N/A]`/shared-memory allocation under
`nvidia-smi`; ~20–22 GB resident with ~100 GB free on a 128 GB host; the log shows
the Engram tensor placed on CPU rather than sequenced into CUDA; and the error grep
is empty. If VRAM is over budget, drop `ctx-size` to 8192 and repeat Steps 2–5.

- [ ] **Step 6: Commit any preset corrections**

```bash
git add roles/ai/templates/presets.ini.j2
git commit -m "fix(ai): correct preset keys for pinned llama.cpp build"
```

Skip if nothing changed.

---

### Task 5: Cut Open WebUI over to the router

**Files:**
- Modify: `roles/ai/tasks/openwebui.yml`
- Modify: `roles/ai/tasks/main.yml` (tag the OpenWebUI include)
- Modify: `group_vars/all/secrets.yml`
- Modify: `fnox.toml`

**Interfaces:**
- Consumes: `llama-router:8080` from Task 3.
- Produces: `openwebui_secret_key` variable (used only here).

- [ ] **Step 1: Add the secret reference to `group_vars/all/secrets.yml`**

```yaml
## Open WebUI
openwebui_secret_key: "{{ lookup('env', 'OPENWEBUI_SECRET_KEY') }}"
```

- [ ] **Step 2: Add the fnox mapping**

Append to the `[secrets]` table in `fnox.toml`, matching the existing formatting:

```toml
OPENWEBUI_SECRET_KEY= { provider = "protonpass", value = "openwebui/API Token" }
```

The user creates that Proton Pass item themselves: `openssl rand -hex 32`
(64 hex characters), stored as **`API Token`** — Proton Pass's standard heading for
API keys — on item `openwebui` in the `System` vault. Do not generate or commit a value.

- [ ] **Step 3: Rewrite `roles/ai/tasks/openwebui.yml`**

```yaml
---
- name: Assert the Open WebUI secret key is present
  ansible.builtin.assert:
    that:
      - openwebui_secret_key | length >= 64
    fail_msg: >-
      OPENWEBUI_SECRET_KEY is missing or too short (got
      {{ openwebui_secret_key | length }} chars). Add openwebui/secret_key to
      the System vault in Proton Pass and export it before running.

- name: Create folder to store data
  ansible.builtin.file:
    path: "{{ ansible_facts['env']['HOME'] }}/docker/openwebui"
    state: directory

- name: Run the OpenWebUI docker container
  community.docker.docker_container:
    name: openwebui
    image: ghcr.io/open-webui/open-webui:0.10.2
    state: started
    restart_policy: always
    volumes:
      - "{{ ansible_facts['env']['HOME'] }}/docker/openwebui:/app/backend/data"
    env:
      OPENAI_API_BASE_URL: http://llama-router:8080/v1
      OPENAI_API_KEY: sk-local-no-key-needed
      DEFAULT_MODELS: qwen4-35b
      ENABLE_OLLAMA_API: "false"
      WEBUI_SECRET_KEY: "{{ openwebui_secret_key }}"
    networks:
      - name: "{{ docker_network_name }}"
      - name: caddy
    labels:
      caddy: chat.poppylabs.dev
      caddy.reverse_proxy: openwebui:8080
      caddy.tls.dns: "cloudflare {{ cloudflare_api_token }}"
      caddy.tls.resolvers: 1.1.1.1
```

- [ ] **Step 4: Verify parsing and that the secret fails loudly**

Add `tags: ['openwebui']` to the OpenWebUI include in `roles/ai/tasks/main.yml`
so the secret check can be exercised on its own. Use `apply`, not a bare tag on the
include — dynamic includes do not pass tags down:

```yaml
- name: Include OpenWebUI Tasks
  ansible.builtin.include_tasks:
    file: openwebui.yml
    apply:
      tags: ['openwebui']
  tags: ['openwebui']
```

Run: `ansible-playbook --syntax-check coruscant.yml`
Expected: exits 0.

Run: `env -u OPENWEBUI_SECRET_KEY ansible-playbook coruscant.yml --check --tags openwebui 2>&1 | tail -20`
Expected: the play aborts on `Assert the Open WebUI secret key is present` with
the `fail_msg`, not a blank key. Check mode makes no changes.

Re-run with the variable exported to confirm the assert passes:
`OPENWEBUI_SECRET_KEY=$(openssl rand -hex 32) ansible-playbook coruscant.yml --check --tags openwebui 2>&1 | tail -20`
Expected: the assert passes and the run proceeds past it without changing anything.

- [ ] **Step 5: Commit**

```bash
git add roles/ai/tasks/openwebui.yml roles/ai/tasks/main.yml \
        group_vars/all/secrets.yml fnox.toml
git commit -m "feat(ai): point Open WebUI at the llama.cpp router"
```

---

### Task 6: Retire Ollama

**Files:**
- Delete: `roles/ai/tasks/ollama.yml`
- Modify: `roles/ai/tasks/main.yml` (remove the Ollama include)
- Modify: `roles/ai/defaults/main.yml` (remove `ollama_version`)

**Interfaces:**
- Consumes: Task 5's verified Open WebUI cut-over.
- Produces: nothing downstream; `roles/ai` no longer references Ollama.

- [ ] **Step 1: Delete the task file and both references**

```bash
git rm roles/ai/tasks/ollama.yml
```

Remove the `Include Ollama Tasks` block from `roles/ai/tasks/main.yml` and the
`ollama_version: 0.22.0` line from `roles/ai/defaults/main.yml`.

- [ ] **Step 2: Verify nothing still references it**

Run: `grep -rn "ollama" roles/ai/`
Expected: no matches.

Run: `ansible-playbook --syntax-check coruscant.yml && ansible-lint roles/ai`
Expected: exits 0.

- [ ] **Step 3: Remove the running container (data stays)**

```bash
docker rm -f ollama
```

`~/docker/ollama` is left in place so `git revert` plus a re-run restores the old
service without re-pulling models.

- [ ] **Step 4: Commit**

```bash
git add -A roles/ai
git commit -m "feat(ai): retire Ollama in favour of the llama.cpp router"
```

---

### Task 7: Documentation and end-to-end verification

**Files:**
- Modify: `README.md` (Roles table)

**Interfaces:** none.

- [ ] **Step 1: Update the `ai` row in the README Roles table**

From `| ai | ComfyUI, Ollama, Open WebUI |` to:

```markdown
| `ai`         | llama.cpp router (Qwen4-35B-A3B), ComfyUI, Open WebUI |
```

Keep the table's existing column alignment style.

- [ ] **Step 2: Full playbook run**

Run: `ansible-playbook coruscant.yml --ask-become-pass`
Expected: completes with `unreachable=0 failed=0`.

- [ ] **Step 3: Reconcile Open WebUI's persisted config (one time)**

Open WebUI stores `ollama.enable`, `ollama.base_urls` and `openai.*` in `webui.db`
as `PersistentConfig` rows: the environment only seeds rows that do not exist yet, and
this install already has a populated database. The container therefore comes back up
still pointing at `http://ollama:11434` with no working model, no matter what the env
says. Do the cut-over in the admin UI:

1. Open `https://chat.poppylabs.dev` (expect one re-login: `WEBUI_SECRET_KEY` is new).
2. **Admin Settings → Connections**: set the OpenAI connection to
   `http://llama-router:8080/v1` with key `sk-local-no-key-needed`, save, then verify
   the connection and confirm it lists `qwen4-35b`.
3. Delete or switch off the Ollama connection so nothing points at `ollama:11434`.
4. **Admin Settings → Models**: set `qwen4-35b` as the default model.

If the UI refuses the change, edit the persisted config while the container is stopped
(`docker stop openwebui`, then `docker start openwebui` afterwards), using the same
image to read and rewrite the row:

```bash
docker exec openwebui python3 -c "import sqlite3,json;d=json.loads(sqlite3.connect('/app/backend/data/webui.db').execute('select data from config order by id desc limit 1').fetchone()[0]);print(json.dumps({k:d[k] for k in ('ollama','openai') if k in d},indent=1))"
```

`ollama.enable` must be `false`, `openai.enable` `true`, and `openai.api_base_urls`
must contain `http://llama-router:8080/v1`.

- [ ] **Step 4: Verify the acceptance list**

```bash
curl -s http://127.0.0.1:8081/v1/models | grep -q '"id":"qwen4-35b"' && echo models-ok
docker inspect --format '{{.State.Status}} restarts={{.RestartCount}}' llama-router
docker ps --format '{{.Names}}' | grep -x ollama && echo "FAIL: ollama still running" || echo ollama-gone
docker exec openwebui python3 -c "import sqlite3,json;d=json.loads(sqlite3.connect('/app/backend/data/webui.db').execute('select data from config order by id desc limit 1').fetchone()[0]);print('ollama.enable',d['ollama']['enable']);print('openai.base',d['openai']['api_base_urls'])"
nvidia-smi --query-compute-apps=pid,used_memory --format=csv
```

Expected: `models-ok`, `running restarts=0`, `ollama-gone`, `ollama.enable False`,
`openai.base ['http://llama-router:8080/v1']`, and `llama-server` at ≤11 GB. The
environment is *not* evidence here — `docker exec openwebui env` showing
`ENABLE_OLLAMA_API=false` proves only that the variable is set, not that the UI
obeys it. Then send a message at `https://chat.poppylabs.dev` and get a streamed reply.

- [ ] **Step 5: Confirm idempotency**

Run: `ansible-playbook coruscant.yml --ask-become-pass | tail -5`
Expected: `changed=0` (the router is not restarted, the preset is not re-templated).

- [ ] **Step 6: Commit**

```bash
git add README.md
git commit -m "docs(readme): note llama.cpp router in the ai role"
```
