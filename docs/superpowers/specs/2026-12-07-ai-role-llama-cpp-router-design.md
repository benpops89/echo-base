# AI Role: llama.cpp Router Replacing Ollama — Design

**Date:** 2026-12-07
**Status:** Draft for approval
**Source spec:** `local_ai_hub_specification_qwen4_35b_a3b.md` (attached by user; sections 1–2, 4, 5, 8 are in scope here, the rest is deferred)

## Intent

`roles/ai` currently runs Ollama with whatever quant of a model fits, and Open WebUI
talks to it at `chat.poppylabs.dev`. We want `Qwen4-35B-A3B` on a 12 GB GPU, which
Ollama cannot express: the model needs its ~11.5 GB N-gram Engram table and its routed
MoE experts pinned in system RAM while attention layers and the quantized KV cache stay
in VRAM. That offload strategy is llama.cpp flag territory (`-ot per_layer_token_embd=CPU`,
`--cpu-moe`, `--lazy-mode off`), so the frontend moves to llama.cpp's OpenAI-compatible
`llama-server`, run in router mode so further models can be added later without
re-architecting.

Ollama is retired in the same change. Open WebUI stays, rewired onto the router.

## Goals

- `llama-router` container serving `qwen4-35b` over `http://llama-router:8080/v1`,
  GPU-passthrough via `device_requests`, `ipc_mode: host`, `127.0.0.1:8081` on the host.
- Model configuration lives in a templated `presets.ini` (router mode, `--models-max 1`),
  not in CLI flags, so models are added by editing one file.
- Weights and the HF cache live on the SSD pool dataset, not in `$HOME`.
- Open WebUI serves `qwen4-35b` at `chat.poppylabs.dev` with no Ollama dependency.
- `WEBUI_SECRET_KEY` comes from Proton Pass via `fnox`, like every other secret.
- `ollama` task file and container are removed; the `~/docker/ollama` volume is left on
  disk (data retention, not cleanup).

## Non-goals (this change)

- `llama-embed`, `whisper-stt`, `kokoro-tts`, and the RAG/STT/TTS env vars that point at
  them. Nothing in Open WebUI gets configured against a service that doesn't exist yet.
- The podcast transcriber tool and the four Action buttons.
- Moving `openwebui`/`comfyui` data to the SSD pool. Their data stays in `~/docker/...`
  in this change: the 36 GB model is what needs the SSD, and a live SQLite copy on a
  running service is its own migration. `docker_data_root` makes it a later one-line
  move per service.
- `~/.pi/agent/models.json` client config.
- Benchmarking `--lazy-mode on` vs `off`, or comparing quants.

## Anti-goals

- Inference that spills into shared GPU memory or system RAM. If VRAM doesn't fit, lower
  `ctx-size` or KV quantization — do not let it silently degrade.
- A `presets.ini` that can't be read back and understood by a human in a year.
- Downtime beyond the cut-over run, or an orphaned `openwebui` still pointed at a dead
  Ollama endpoint.
- Secrets invented in Ansible. If the value is missing, the run fails loudly.

## Constraints

- Repo conventions: one task file per service included from `roles/ai/tasks/main.yml`,
  `defaults/main.yml` for versions/paths, `community.docker.docker_container`,
  idempotent re-runs, `ansible-playbook --syntax-check` + `ansible-lint` clean.
- Data root: **SSD pool dataset, root-level mountpoint** — `/ssdpool/docker/...`, not
  `$HOME`. Pool name `ssdpool` is confirmed in `host_vars/coruscant.yml`.
  `storage_zfs_datasets` is currently `[]`, so this change declares the dataset,
  `ssdpool/docker` (ZFS default mountpoint `/ssdpool/docker`). The router's own directory
  inside it is `/ssdpool/docker/llama-router/{cache,config}` — service-named, matching
  the `~/docker/<service>` convention the other services use.
- Host RAM: 128 GB, ~100 GB free at present. The ~22 GB resident footprint (Engram plus
  CPU-resident experts) is comfortable, so `UD-Q4_K_XL` at 16384 context stands and the
  disk, not memory, is the binding constraint (~36 GB on `ssdpool`).
- GPU host facts (12 GB card, driver, container toolkit) are the `nvidia` role's job and
  are assumed working. Note `roles/nvidia/templates/daemon.json.j2` sets
  `default-runtime: nvidia`, i.e. every container can reach the GPU.
- `comfyui` also claims the GPU and is not modified here. Three GPU tenants do not fit in
  12 GB; running ComfyUI while `qwen4-35b` is loaded will squeeze it. Accepted and
  documented, not solved.
- Image: `ghcr.io/ggml-org/llama.cpp:server-cuda`, **pinned by digest**. Upstream stopped
  publishing per-build CUDA tags (`server-cuda-b<N>` ends at `b5343`), so the floating tag
  is the only way to the current build: it resolved to `b13043` on 2026-12-07, whose index
  digest is `sha256:6bbf1bd33f7f5e12bbeb6d6f08c1df30367bb03727521bc222e286ee083eb5e3`.
  Pin that digest, not the tag, and keep the tag in the same string so a reader knows
  where it came from. This is far past upstream PR #33626, so Qwen4 is supported.
- Model: `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_XL`, ~36 GB on disk. Downloaded into the
  mounted HF cache on first use.
- Ansible cannot verify VRAM; verification is manual on the host after the run.

## Approaches considered

**A. One cut-over PR.** Router, presets, cache, `ollama.yml` deleted, Open WebUI env
rewritten — all applied in one playbook run. Fewer steps, but the GPU must be freed from
Ollama before the router can be tuned, so chat is down for the whole run and any VRAM
misconfiguration is discovered against a live service.

**B. One PR, staged and gated (chosen).** The same file set, but the tasks are ordered so
the router comes up first (`llama.yml`), the play can be stopped and checked on the host
(`/v1/models`, `nvidia-smi`), then `openwebui.yml` rewires and `ollama.yml` goes. Same
deliverable, one reviewable PR, and the risky tuning happens before the frontend moves.
Rollback is `git revert` + re-run.

**C. Runtime toggle variables** (`ai_backend: ollama|llama`). Keeps both paths correct
and configurable. Rejected: two live inference configurations to maintain forever, for a
rollback that git history already provides.

## The design (approach B)

### Files

| File | Change |
| --- | --- |
| `roles/ai/defaults/main.yml` | `docker_data_root: /ssdpool/docker`; `llama_router_data_root: "{{ docker_data_root }}/llama-router"`; `llama_router_image` (digest-pinned); `llama_model`, `llama_ctx_size`; drop `ollama_version` |
| `roles/ai/tasks/llama.yml` | new: preflight mountpoint assert, dirs, `presets.ini` template, router container |
| `roles/ai/templates/presets.ini.j2` | new: model presets, templated from vars |
| `roles/ai/handlers/main.yml` | new: `Restart llama-router` |
| `roles/ai/tasks/main.yml` | include `llama.yml` before `openwebui.yml`; drop the Ollama include |
| `roles/ai/tasks/ollama.yml` | deleted |
| `roles/ai/tasks/openwebui.yml` | env rewritten, `WEBUI_SECRET_KEY`; data volume path unchanged |
| `group_vars/all/secrets.yml` | `openwebui_secret_key: "{{ lookup('env', 'OPENWEBUI_SECRET_KEY') }}"` |
| `fnox.toml` | `OPENWEBUI_SECRET_KEY = { provider = "protonpass", value = "openwebui/API Token" }` |
| `host_vars/coruscant.yml` | `storage_zfs_datasets`: `ssdpool/docker`, `compression: zstd`, `atime: off` |

### Container shape

`llama-router`

- `image`: pinned `server-cuda` build
- `command`: `["--models-preset", "/config/presets.ini", "--models-max", "1", "--host", "0.0.0.0", "--port", "8080"]`
- `device_requests`: `driver: nvidia`, `count: -1`, `capabilities: [["gpu"]]`
- `ipc_mode: host`
- `published_ports`: `127.0.0.1:8081:8080` (loopback only; the UI reaches it over `ai` net)
- `volumes`: `{{ llama_router_data_root }}/cache:/root/.cache`, `{{ llama_router_data_root }}/config:/config:ro`
- `networks`: `{{ docker_network_name }}`
- `restart_policy: always`

`openwebui` (changes only)

- volumes: unchanged, still `~/docker/openwebui:/app/backend/data`
- env: `OPENAI_API_BASE_URL=http://llama-router:8080/v1`, `OPENAI_API_KEY=sk-local-no-key-needed`,
  `DEFAULT_MODELS=qwen4-35b`, `WEBUI_SECRET_KEY={{ openwebui_secret_key }}`; remove `OLLAMA_BASE_URL`
- Caddy labels unchanged (`chat.poppylabs.dev`)

### `presets.ini`

```ini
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

`flash-attn = 1` is not optional here: a quantized V cache (`cache-type-v = q8_0`) requires
flash attention, and `jinja = 1` is needed for Qwen's chat template and tool calls through
Open WebUI. Both appear in Unsloth's own mainline Qwen4 command. There is no `[*]` section:
`load-mode = mmap` already expresses the mmap setting and two spellings of it invite drift.

Rationale, as decided: `lazy-mode = off` keeps the Engram resident in RAM rather than
paging from SSD per token (we have the RAM, and the SSD pool is the model store);
`cpu-moe = 1` puts routed experts in RAM; `spec-draft-n-max = 1` because Unsloth
recommends depth 1 exactly "when experts spill to CPU"; `no-mmproj` frees ~1 GB.
`-ot per_layer_token_embd=CPU` is Unsloth's pattern for this exact GGUF, not an invention.

The key names are taken from a known-good mainline command (Qwen4 support landed in
upstream PR #33626), so a pinned build at or after that one is expected to accept them.
They are still checked at the operator gate against the load log, and amending
`presets.ini` during the gate is **in scope** — the gate exists to catch exactly this.

### Settled by review

| Question | Decision |
| --- | --- |
| `llama_ctx_size` | `65536`. The card is 16 GB rather than the 12 GB assumed; measured cost is ~1.4 GB per doubling of q8_0 KV. |
| Preset key names vs pinned build | From the Unsloth mainline command; verified at the gate, amendable there. |
| Model id in router mode | Preset section name becomes the API model id, so `[qwen4-35b]` serves `qwen4-35b`. Gate checks `/v1/models` **before** Open WebUI is rewired; if the build disagrees, add an explicit router alias then. |
| Stale Ollama config inside Open WebUI | Settled twice. First by a one-time admin-UI reconciliation, because `ENABLE_OLLAMA_API`/`OPENAI_*` are `PersistentConfig` rows in `webui.db` and the database wins over the environment. Then properly: `ENABLE_PERSISTENT_CONFIG=false` makes the environment authoritative on every start, so the whole configuration lives in Ansible. Cost: settings changed in the admin UI no longer survive a restart. |
| `WEBUI_SECRET_KEY` new vs adopted | New value. Rotating off the auto-generated key is the point of managing it in Proton Pass. Cost: one re-login at cut-over; accounts live in the DB and survive. |
| Fail loudly on a missing secret | A bare `lookup('env', ...)` yields `""` silently, which contradicts the anti-goal, so `openwebui.yml` asserts `openwebui_secret_key | length >= 64` before the container task. One task, local to the service that needs it. |
| ComfyUI during the gate | May be stopped by hand to free VRAM/RAM for the measurement. Its config is not touched. |
| Tuned on hardware (2026-12-11) | 8 424-token prompt, 160-token generation, measured on the live host: `batch-size 8192` / `ubatch-size 4096` took prompt eval from 149 tok/s (2048/512) to 813 tok/s; ubatch 8192 reached 941 but cost 3.3 GB for 14%. Experts moved to GPU via `n-cpu-moe` failed to allocate compute buffers below ~28 layers on CPU and bought only 29→33 tok/s, so they stay in RAM. MTP depth 2 measured no gain (29.97 vs 29.75), so depth stays 1. Vision enabled: ~750 MB, verified answering an image request. Final: 10 335 MiB of 16 380, prompt eval 813 tok/s, generation 29.7 tok/s. |
| Image encoder budget | `image-max-tokens = 4096`. llama.cpp defaults to 2116 for Qwen4 and warns; the model supports 4096, which matters for dense images (slides, photos of text). Verified by answering a colour question from a generated PNG. |
| Thinking default and override | `llama_thinking` (default `true`) controls a preset-level `chat-template-kwargs = {"enable_thinking": false}`. Measured per-request `reasoning_effort`: default 82 reasoning chars, `low` 37, `none` 0 (0.89s vs 1.09s for a one-line answer). Open WebUI 0.10.2 exposes "Reasoning Effort" in the UI, so the per-chat override needs no server change; the variable only changes the default. |
| Preset change → restart | Router mode reads presets at startup only, so the `presets.ini` template notifies a `Restart llama-router` handler. Without it a later model addition would silently not take effect. |

### Open WebUI settings ownership

`ENABLE_PERSISTENT_CONFIG=false` makes the container environment authoritative instead of
seeding `webui.db` once. Everything below is therefore in `roles/ai/tasks/openwebui.yml`,
and the UI is read-only in effect — an admin change is lost on the next restart.

| Setting | Value |
| --- | --- |
| `WEBUI_SECRET_KEY` | from Proton Pass (`openwebui/API Key`) |
| `OPENAI_API_BASE_URL` / `OPENAI_API_KEY` | `http://llama-router:8080/v1` / `sk-local-no-key-needed` |
| `DEFAULT_MODELS` | `qwen4-35b` |
| `ENABLE_OLLAMA_API` | `false` |
| `ENABLE_WEB_SEARCH`, `WEB_SEARCH_ENGINE`, `WEB_SEARCH_RESULT_COUNT` | `true`, `exa`, `5` |
| `EXA_API_KEY` | from Proton Pass (`exa/API Key`) |
| `CONTENT_EXTRACTION_ENGINE`, `FIRECRAWL_API_KEY` | `firecrawl`, from Proton Pass (`firecrawl/API Key`) |

Reasoning needs no setting: llama.cpp returns `reasoning_content` on the OpenAI-compatible
response and Open WebUI 0.10.x renders it as a reasoning block on the assistant message.

### Sequence

1. `llama.yml` preflights that `/ssdpool/docker` is really a ZFS mountpoint, creates
   `{{ llama_router_data_root }}/{cache,config}`, templates `presets.ini`, starts the router.
2. Operator gate, in this order: `curl 127.0.0.1:8081/v1/models` (id is `qwen4-35b`),
   one completion to force the load, then read the load log for `per_layer_token_embd`
   placement and `nvidia-smi` for the VRAM figure. Fix `presets.ini` here if the build
   disagrees with any key.
3. `openwebui.yml` recreates Open WebUI against the router; assert the secret and API keys
   are present; `ENABLE_PERSISTENT_CONFIG=false` makes the env authoritative, so no manual
   reconciliation is needed.
4. `ollama` include is gone; the existing `ollama` container is stopped and removed.
5. Re-run the playbook; expect no changes.

Steps 2 and 3 are the reason this is one PR with a manual gate rather than one blind run.

### Rollback

`git revert` the change and re-run; `~/docker/ollama` and its models are still on disk,
so Ollama returns without re-pulling. `openwebui`'s data volume is untouched by the
migration except for its path.

## Verification

1. `curl -s http://127.0.0.1:8081/v1/models` → 200, lists `qwen4-35b`.
2. One chat completion succeeds (this triggers the ~36 GB download; expect it to take
   a while and confirm disk headroom on `ssdpool` first).
3. Load log shows the Engram tensor on CPU, not CUDA.
4. `nvidia-smi` shows the `llama-server` process at ≤11 GB, no shared-memory allocation.
   `free -g` shows the resident set staying within host RAM, no swap thrash.
5. `chat.poppylabs.dev` loads, `qwen4-35b` is the default model, a streamed reply works;
   `webui.db` holds `ollama.enable: false` and an `openai.api_base_urls` entry of
   `http://llama-router:8080/v1`.
6. `docker ps` has no `ollama` container.
7. Second playbook run reports `changed=0`.

## Resolved with the user

1. **Dataset/mountpoint** — `/ssdpool/docker`, root-level, a new dataset this change
   creates. Router data at `/ssdpool/docker/llama-router/{cache,config}`.
2. **Host RAM** — 128 GB, ~100 GB free. Comfortable; no quant change needed.
3. **Image** — pin the current `server-cuda` build by digest (see Constraints).
4. **Proton Pass item** — user adds it. Generate with `openssl rand -hex 32` (64 hex
   chars, which is what the `length >= 64` assert checks), then create item `openwebui`
   in the `System` vault with field `API Token` (Proton Pass's standard API-key
   heading), matching the `fnox.toml` reference `openwebui/API Token`. Export as
   `OPENWEBUI_SECRET_KEY` before running the playbook.

## Left to the builder

- `ansible-lint`/`yamllint` cleanups, task names, and the tag names used for gating.
- Whether to pre-pull the full 36 GB model during the run (a `docker_container` with a
  one-shot `-p` prompt) or let the first web request trigger it. Default position: let it
  be lazy, document the wait.
- `ansible-lint`/`yamllint` cleanups, task names, and whether `llama.yml` should get tags.
- Nothing else; the design is otherwise decided.
