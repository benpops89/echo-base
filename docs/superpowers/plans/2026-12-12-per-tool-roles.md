# Per-Tool Roles Implementation Plan (revision 2)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace six area roles with eleven per-tool roles, each built on `roles/docker`, each tagged with its own name, and collapse six orphan networks into `app` + `caddy`.

**Architecture:** Two passes, because they fail differently. **Pass one is structural and must not recreate a single container.** **Pass two is topology**: move every tool onto `app`, delete the area networks, converge once, and prove the route set is identical. A single pass would conflate "did I mistype a role" with "did networking break routing".

**Revision 2 changes** (from an independent review of revision 1): the acceptance test is now container-ID fingerprints per task instead of trusting `--check changed=0`, because `docker_container` reports spurious changes (the llama-router task does it today, with no diff); `include_role` does not propagate tags, so every include carries `apply:`; `llama_router` needs its template and handler; and the six area networks need a creator for the whole of pass one or the repo stops being reproducible mid-change.

**Tech Stack:** Ansible (community.docker), caddy-docker-proxy, ZFS.

**Spec:** `docs/superpowers/specs/2026-12-12-per-tool-roles-design.md`

## Global Constraints

- Role inventory after this plan, 17: `storage`, `nvidia`, `docker`, `caddy`, `postgres`, `mongodb`, `llama_router`, `openwebui`, `kestra`, `echo`, `makemkv`, `handbrake`, `readeck`, `fizzy`, `jellyfin`, `unifi`, `migrate`.
- Networks after this plan: `app` and `caddy` only. `app` carries every tool; `caddy` carries `caddy` plus the eight routed services (`openwebui`, `kestra`, `echo`, `makemkv`, `handbrake`, `readeck`, `fizzy`, `unifi`). `jellyfin` is on `app` only — it has no caddy label and publishes `8096`, so a `caddy` membership would be decoration.
- Not web-facing: `postgres`, `mongodb`, `llama_router`, `jellyfin`.
- **No `docker_network_name` anywhere after this plan.** Every role names its networks literally. That variable is a per-area default that will not exist.
- **`include_role` does not propagate tags to the included task.** Every `include_role: docker tasks_from=directory` carries `apply: {tags: ['<tool>']}`, verified in this repo's history as the only thing that works (`roles/migrate/tasks/main.yml` and the `apply:` fix in the llama include).
- Every tool role tags every one of its tasks with its own name.
- Web-facing roles pass `labels: "{{ caddy_common_labels | combine(<role>_caddy_labels) }}"`. No role writes `caddy.tls.*` itself.
- Container names, images, ports, volumes, env and ownership do not change. `mongodb` stays on `127.0.0.1:27017`; `unifi`'s config stays `1000:911`.
- Nothing is deleted from the host except the six area networks in Task 9.
- Every run goes through `fnox exec --`; every commit passes `prek run --all-files`.

## The acceptance test

`--check` cannot prove "nothing changed": `docker_container` in check mode reports `changed` with no diff for the llama-router task today, a known, unfixed noise source. So pass one is proved by **container identity**:

It lives in a script, not a shell function: every step runs in its own shell, so a
function defined in one has already been forgotten by the next.

```bash
# /tmp/fingerprints.sh
ssh ben@10.0.1.200 'for c in $(docker ps --format "{{.Names}}"); do
  printf "%s %s\n" "$c" "$(docker inspect "$c" --format "{{.Id}}" | cut -c1-12)"
done' | sort
```

`chmod +x /tmp/fingerprints.sh`, then capture the baseline once before Task 2. After every pass-one task, `diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh)` must show **exactly one changed line: `echo`**, which is deliberately recreated by Task 4 to gain the label and network its live container already has. Any other difference is a container that got recreated, and pass one has failed its own premise.

## Review Focus

- **Tag propagation.** `include_role` drops tags on the floor. A missing `apply:` means `--tags readeck` runs the container task and silently skips creating its data directory — and it emits no line at all, so a naive grep cannot see it.
- **The acceptance test being vacuous.** Container IDs do not lie. `changed` counts do.
- **A dropped caddy label.** Nine label blocks move into `combine()` calls; Task 10 compares the route set, eight entries, no allowable removals.
- **`llama_router` without its template.** `llama.yml` renders `presets.ini.j2` and notifies a handler; both live in `roles/ai` today and would be deleted with it.
- **An undefined `docker_network_name`.** Nine files reference it; the role that defines it is being deleted.
- **A repository that cannot converge mid-change.** After Task 7 the area roles are gone, so something else must create the six area networks until Task 9 removes them.
- **`echo` being knocked off `caddy`.** Its live container is on `caddy` and carries a label its task does not; a "verbatim move" would detach it and drop a route.
- **`fizzy.yml` carrying its own `Create docker network`.** Moving it verbatim leaves a task whose variable no longer exists.

---

## Pass one — structure only

### Task 1: The base role owns every network, including the six it will later retire

**Files:**
- Modify: `roles/docker/defaults/main.yml`

**Interfaces:**
- Produces: `docker_networks` (eight entries during pass one), consumed by every tool role.
- Produces: the `fingerprints` shell function, used by every later task's acceptance step.

- [ ] **Step 1: List every network the host has, so a fresh host can rebuild this state**

```yaml
# roles/docker/defaults/main.yml
docker_networks:
  - caddy
  - app
  # Area networks. Nothing new joins them, and Task 9 removes them, but they stay
  # declared for the whole of pass one: the tool roles still attach to them, and a
  # repo that cannot converge on a fresh host is not a repo.
  - ai
  - automation
  - collab
  - database
  - media
  - pkm
```

- [ ] **Step 2: Capture the baseline fingerprints**

```bash
cat > /tmp/fingerprints.sh <<'SCRIPT'
ssh ben@10.0.1.200 'for c in $(docker ps --format "{{.Names}}"); do
  printf "%s %s\n" "$c" "$(docker inspect "$c" --format "{{.Id}}" | cut -c1-12)"
done' | sort
SCRIPT
chmod +x /tmp/fingerprints.sh
/tmp/fingerprints.sh > /tmp/fp-baseline.txt
cat /tmp/fp-baseline.txt
```

Expected: 13 lines, one per running container.

- [ ] **Step 3: Create `app` and prove no container moved**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh) && echo "no container recreated"
```

Expected: the play creates the two missing networks, and the diff is empty.

- [ ] **Step 4: Commit**

```bash
git add roles/docker/defaults/main.yml
git commit -m "feat(docker): declare every network, including the ones being retired"
```

---

### Task 2: Split `database` into `postgres` and `mongodb`

**Files:**
- Create: `roles/postgres/{meta,defaults,tasks}/main.yml`, `roles/mongodb/{meta,defaults,tasks}/main.yml`
- Modify: `coruscant.yml`

**Interfaces:**
- Consumes: `docker_networks`, `tasks/directory.yml`.
- Produces: `postgres_users`, `postgres_databases`, `mongodb_users` — the standing convention: a tool needing a database edits these files, never its own role.

- [ ] **Step 1: `roles/postgres`**

Defaults: `postgres_version`, `postgres_users` (only `readeck`), `postgres_databases` (only `readeck`).
Tasks: `roles/database/tasks/postgres.yml` with its own `Create folder to store data` task **replaced** by:

```yaml
- name: Create the postgres data directory
  ansible.builtin.include_role:
    name: docker
    tasks_from: directory
  vars:
    docker_dir_path: "{{ docker_data_root }}/postgres/data"
    docker_dir_owner: "0"
    docker_dir_group: "0"
  apply:
    tags: ['postgres']
  tags: ['postgres']
```

The container keeps `networks: [{name: database}]` — literally, not `docker_network_name`. Every task carries `tags: ['postgres']`.

- [ ] **Step 2: `roles/mongodb`**, same treatment

From `mongo.yml` and the mongo half of the defaults (`mongodb_version`, `mongodb_users` with `unifi` only). Keep `ports: ["127.0.0.1:27017:27017"]`, the empty-password assert with its comment and `no_log`, and the local `pymongo` install. Replace its folder task with the directory include, `networks: [{name: database}]`, tag everything `['mongodb']`.

- [ ] **Step 3: Wire both in, replacing `- database`**

```yaml
    - postgres
    - mongodb
```

- [ ] **Step 4: Apply and prove no container was recreated**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh) && echo "no container recreated"
```

Expected: empty diff. A recreate here means the move changed a container's config.

- [ ] **Step 5: Commit**

```bash
git add roles/postgres roles/mongodb coruscant.yml
git commit -m "refactor(database): split into postgres and mongodb roles"
```

---

### Task 3: Split `ai` into `llama_router` and `openwebui`

**Files:**
- Create: `roles/llama_router/{meta,defaults,tasks}/main.yml`, `roles/llama_router/templates/presets.ini.j2`, `roles/llama_router/handlers/main.yml`
- Create: `roles/openwebui/{meta,defaults,tasks}/main.yml`
- Modify: `coruscant.yml`

**Interfaces:**
- Produces: `llama_router_image`, `llama_router_data_root`, `llama_router_host_port`, `llama_model` and the tuning vars; `openwebui_version`, `openwebui_caddy_labels`.

- [ ] **Step 1: `roles/llama_router`, including its template and handler**

`roles/ai/tasks/llama.yml` renders `presets.ini.j2` and notifies `Restart llama-router`. Both must move or the first converge fails on a missing template and a later `presets.ini` change never restarts the router:

```bash
mkdir -p roles/llama_router/{defaults,tasks,templates,handlers}
cp roles/ai/templates/presets.ini.j2 roles/llama_router/templates/
cp roles/ai/handlers/main.yml      roles/llama_router/handlers/
```

Move `llama.yml` → `roles/llama_router/tasks/main.yml` and the llama half of the defaults (image pin, data root, port, model, expert placement, batches, thinking default, spec depth, mmproj, image tokens, ctx size). Keep the `findmnt` probe's `check_mode: false`, its comment, and the assert message. Container keeps `networks: [{name: ai}]`. **Tag stays `llama`**, because `--tags llama` is what has always worked. (Later retagged to `llama_router` — see `fix(llama_router): tag its tasks with its own name`.) The template task keeps `notify: Restart llama-router`.

- [ ] **Step 2: `roles/openwebui`**

Move `openwebui.yml`; add to defaults:

```yaml
openwebui_version: 0.10.2
openwebui_caddy_labels:
  caddy: chat.poppylabs.dev
  caddy.reverse_proxy: openwebui:8080
```

Replace its inline label block with `labels: "{{ caddy_common_labels | combine(openwebui_caddy_labels) }}"`, its folder task with the directory include (`apply: tags: ['openwebui']`), and its networks with `[{name: ai}, {name: caddy}]` literally. Keep the settings assert and the `ENABLE_PERSISTENT_CONFIG` comment. Tag everything `['openwebui']`.

- [ ] **Step 3: Wire in, replacing `- ai`**

```yaml
    - llama_router
    - openwebui
```

- [ ] **Step 4: Apply and prove no container was recreated**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh) && echo "no container recreated"
ssh ben@10.0.1.200 'docker inspect openwebui --format "{{json .Config.Labels}}" | python3 -m json.tool | grep caddy'
```

Expected: empty diff, and the same four `caddy.*` keys the container already has.

- [ ] **Step 5: Commit**

```bash
git add roles/llama_router roles/openwebui coruscant.yml
git commit -m "refactor(ai): split into llama_router and openwebui roles"
```

---

### Task 4: Split `automation` into `kestra` and `echo`

**Files:**
- Create: `roles/kestra/{meta,defaults,tasks}/main.yml`, `roles/echo/{meta,defaults,tasks}/main.yml`
- Modify: `coruscant.yml`

- [ ] **Step 1: `roles/kestra`**

Move `kestra.yml` and `kestra_version`. Networks `[{name: automation}, {name: caddy}]` literally, `kestra_caddy_labels` (`kestra.poppylabs.dev` / `kestra:8080`) merged with `caddy_common_labels`. Keep the docker socket, the three volumes and `KESTRA_CONFIGURATION`. Directory include with `apply: tags: ['kestra']`. Tag everything `['kestra']`.

- [ ] **Step 2: `roles/echo`, explicitly matching what is live**

`echo.yml` today declares **only** `networks: [{name: "{{ docker_network_name }}"}]` and no labels, but its running container is on `caddy` and carries `caddy=echo.poppylabs.dev`. Moving it "verbatim" would detach it and drop a route. It must declare what is live:

```yaml
echo_caddy_labels:
  caddy: echo.poppylabs.dev
  caddy.reverse_proxy: echo:8080
```

with `networks: [{name: automation}, {name: caddy}]` and `labels: "{{ caddy_common_labels | combine(echo_caddy_labels) }}"`. `echo:8080` is what the live container already declares and its log confirms (`Uvicorn running on http://0.0.0.0:8080`). Tag `['echo']`.

- [ ] **Step 3: Wire in, replacing `- automation`**

```yaml
    - kestra
    - echo
```

- [ ] **Step 4: Apply, and expect exactly one recreation — echo's**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh)
curl -s -o /dev/null -w 'echo %{http_code}\n' --max-time 8 https://echo.poppylabs.dev
```

Expected: the diff contains **only** `echo`, and the route still answers (404 from the app, as it did before). Save the new fingerprints over the baseline once the route is confirmed:

```bash
/tmp/fingerprints.sh > /tmp/fp-baseline.txt
```

- [ ] **Step 5: Commit**

```bash
git add roles/kestra roles/echo coruscant.yml
git commit -m "refactor(automation): split into kestra and echo roles" -m "echo is the one deliberate recreation in pass one: its live container is on the
caddy network and carries caddy=echo.poppylabs.dev, while its task declared
neither. Writing what is live restores the label the repo had lost track of
rather than creating a new one."
```

---

### Task 5: Split `media` into `makemkv` and `handbrake`

**Files:**
- Create: `roles/makemkv/{meta,defaults,tasks}/main.yml`, `roles/handbrake/{meta,defaults,tasks}/main.yml`
- Modify: `coruscant.yml`

- [ ] **Step 1: `roles/makemkv`**

Move `mkv.yml`, `makemkv_version`. Keep `/dev/sr0`, `/dev/sg12`, `5800`, and the `output` volume — handbrake reads it by host path. Networks `[{name: media}, {name: caddy}]`, `makemkv_caddy_labels` (`mkv.poppylabs.dev` / `makemkv:5800`), directory include with `apply: tags: ['makemkv']`, everything tagged `['makemkv']`.

- [ ] **Step 2: `roles/handbrake`**

Move `handbrake.yml`, `handbrake_version`. Keep the cross-mount `{{ media_data_root }}/makemkv/output:/storage:rw` — a shared host path, not a network. Networks `[{name: media}, {name: caddy}]`, `handbrake_caddy_labels` (`handbrake.poppylabs.dev` / `handbrake:5800`), directory include with `apply: tags: ['handbrake']`, tag everything.

- [ ] **Step 3: Wire in, replacing `- media`**

```yaml
    - makemkv
    - handbrake
```

- [ ] **Step 4: Apply and prove no recreate**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh) && echo "no container recreated"
grep -n "makemkv/output" roles/handbrake/tasks/main.yml roles/makemkv/tasks/main.yml
```

Expected: empty diff; both paths present.

- [ ] **Step 5: Commit**

```bash
git add roles/makemkv roles/handbrake coruscant.yml
git commit -m "refactor(media): split into makemkv and handbrake roles"
```

---

### Task 6: Split `pkm` and `collab`

**Files:**
- Create: `roles/readeck/{meta,defaults,tasks}/main.yml`, `roles/fizzy/{meta,defaults,tasks}/main.yml`
- Modify: `coruscant.yml`

- [ ] **Step 1: `roles/readeck`**

Move `readeck.yml`, `readeck_version`. Networks **verbatim**: `[{name: database}, {name: pkm}, {name: caddy}]` — `database` is how it reaches postgres. `readeck_caddy_labels` (`read.poppylabs.dev` / `readeck:8000`), directory include with `apply: tags: ['readeck']`, keep `READECK_DATABASE_SOURCE`, tag everything.

- [ ] **Step 2: `roles/fizzy`, minus the network task it carries**

`roles/collab/tasks/fizzy.yml` opens with its own `Create docker network` using `docker_network_name` — a duplicate of the area role's, and unlike every other tool file. Moving it verbatim leaves a task whose variable will not exist. **Delete that task.** Keep the container, its full env and the SMTP settings, `networks: [{name: collab}, {name: caddy}]`, `fizzy_caddy_labels` (`fizzy.poppylabs.dev` / `fizzy:80`), directory include with `apply: tags: ['fizzy']`, tag everything.

- [ ] **Step 3: Wire in, replacing `- pkm` and `- collab`**

```yaml
    - readeck
    - fizzy
```

- [ ] **Step 4: Apply and prove no recreate**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh) && echo "no container recreated"
```

Expected: empty diff.

- [ ] **Step 5: Commit**

```bash
git add roles/readeck roles/fizzy coruscant.yml
git commit -m "refactor(pkm,collab): split into readeck and fizzy roles"
```

---

### Task 7: Tag the platform roles, delete the area roles, prove pass one was inert

**Files:**
- Delete: `roles/{ai,automation,collab,database,media,pkm}/`
- Modify: `roles/caddy/tasks/main.yml`, `roles/jellyfin/tasks/main.yml`, `roles/unifi/tasks/main.yml`

- [ ] **Step 1: Tag the three platform roles**

Add `tags: ['caddy']`, `['jellyfin']`, `['unifi']` to every task in those roles — including the `include_role: docker tasks_from=directory`, which needs `apply: {tags: [...]}` as well.

- [ ] **Step 2: Delete the six area roles**

```bash
git rm -r --quiet roles/ai roles/automation roles/collab roles/database roles/media roles/pkm
```

- [ ] **Step 3: Prove nothing dangling, and that every include propagates its tag**

```bash
grep -rn "docker_network_name" roles/ coruscant.yml || echo "no docker_network_name left"
grep -rn "include_tasks" roles/ | grep -v "roles/migrate" || echo "no include_tasks outside migrate"
ls roles/
python3 - <<'EOF'
import pathlib, re
missing = []
for f in sorted(pathlib.Path("roles").rglob("*.yml")):
    for m in re.finditer(r"include_role:\s*\n(?:\s+.*\n){0,10}", f.read_text()):
        if "apply:" not in m.group(0):
            missing.append(str(f))
print("\n".join(missing) or "every include_role carries apply:")
EOF
```

Expected: no `docker_network_name`; no stray `include_tasks`; `roles/` lists exactly the
seventeen; and every `include_role` reports `apply:`. `apply:` sits on a following line,
so a plain grep for it on the `include_role` line would pass a broken include — that is
what the python check is for.

- [ ] **Step 4: The pass-one acceptance test**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
diff /tmp/fp-baseline.txt <(/tmp/fingerprints.sh) && echo "no container recreated"
```

Expected: empty diff. Pass one is complete and the host is exactly as it was, except one network and echo's label.

- [ ] **Step 5: Commit**

```bash
git add -A roles
git commit -m "refactor(roles): delete the six area roles"
```

---

## Pass two — topology

### Task 8: Move every tool onto `app`

**Files:**
- Modify: every tool role's container `networks:`

- [ ] **Step 1: Set the networks**

| Role | `networks:` |
| --- | --- |
| `postgres` | `[{name: app}]` |
| `mongodb` | `[{name: app}]` |
| `llama_router` | `[{name: app}]` |
| `jellyfin` | `[{name: app}]` — no caddy: no label, no route |
| `openwebui` | `[{name: app}, {name: caddy}]` |
| `kestra` | `[{name: app}, {name: caddy}]` |
| `echo` | `[{name: app}, {name: caddy}]` |
| `makemkv` | `[{name: app}, {name: caddy}]` |
| `handbrake` | `[{name: app}, {name: caddy}]` |
| `readeck` | `[{name: app}, {name: caddy}]` |
| `fizzy` | `[{name: app}, {name: caddy}]` |
| `unifi` | `[{name: app}, {name: caddy}]` |
| `caddy` | `[{name: caddy}]` |

- [ ] **Step 2: Record the current attachments before touching them**

```bash
ssh ben@10.0.1.200 'for c in $(docker ps --format "{{.Names}}" | sort); do printf "%-14s %s\n" "$c" "$(docker inspect $c --format "{{range \$k,\$v := .NetworkSettings.Networks}}{{\$k}} {{end}}")"; done' > /tmp/networks-before.txt
cat /tmp/networks-before.txt
```

Expected: `database` on postgres/mongodb/readeck/unifi, `ai` on llama-router/openwebui, `automation` on kestra/echo, `media` on makemkv/handbrake, `pkm` on readeck, `collab` on fizzy, plus `caddy` on nine.

- [ ] **Step 3: Converge once**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
```

Expected: every tool container recreated — that is the point of this task — and `failed=0`. There is **not** one site-wide blip: each routed container is recreated in role order, so there are up to eight short per-site windows and caddy itself is untouched.

- [ ] **Step 4: Verify attachments**

```bash
ssh ben@10.0.1.200 'for c in $(docker ps --format "{{.Names}}" | sort); do printf "%-14s %s\n" "$c" "$(docker inspect $c --format "{{range \$k,\$v := .NetworkSettings.Networks}}{{\$k}} {{end}}")"; done'
```

Expected: `caddy` on `caddy` alone; `jellyfin` on `app` alone; the eight routed services on `app caddy`; `postgres`, `mongodb`, `llama_router` on `app` alone. No area network anywhere.

- [ ] **Step 5: Commit**

```bash
git add -A roles
git commit -m "refactor(networks): move every tool onto the app network"
```

---

### Task 9: Remove the six area networks

**Files:**
- Modify: `roles/docker/defaults/main.yml`, `roles/docker/tasks/main.yml`

- [ ] **Step 1: Confirm nothing is attached**

```bash
ssh ben@10.0.1.200 'for n in ai automation collab database media pkm; do printf "%-12s [%s]\n" "$n" "$(docker network inspect "$n" --format "{{range \$k, \$v := .Containers}}{{\$v.Name}} {{end}}" 2>/dev/null)"; done'
```

Expected: six lines of empty brackets. Any container name means Task 8's table was not applied to that role — stop.

- [ ] **Step 2: Move them from "declared" to "retired"**

```yaml
# roles/docker/defaults/main.yml
docker_networks:
  - caddy
  - app

# Removed once nothing is attached. Listed rather than run by hand so the state is
# in the repo, and so a rebuild removes them too.
docker_retired_networks:
  - ai
  - automation
  - collab
  - database
  - media
  - pkm
```

```yaml
# roles/docker/tasks/main.yml, after the create loop
- name: Remove retired networks
  community.docker.docker_network:
    name: "{{ item }}"
    state: absent
  loop: "{{ docker_retired_networks }}"
```

- [ ] **Step 3: Converge — this is the step that actually removes them**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become
ssh ben@10.0.1.200 'docker network ls --format "{{.Name}}" | sort | tr "\n" " "'
```

Expected: `app bridge caddy host none` plus nothing else. Re-running the converge must report no changes, because `state: absent` on a missing network is a no-op.

- [ ] **Step 4: The route set is the acceptance test**

```bash
ssh ben@10.0.1.200 'docker exec caddy wget -qO- http://127.0.0.1:2019/config/ 2>/dev/null' \
 | python3 -c 'import json,sys; d=json.load(sys.stdin); r=sorted({h for x in d["apps"]["http"]["servers"]["srv0"]["routes"] if "match" in x for m in x["match"] for h in m.get("host",[])}); print(len(r)); print("\n".join(r))'
```

Expected exactly eight, unchanged: `chat`, `echo`, `fizzy`, `handbrake`, `kestra`, `mkv`, `read`, `unifi`, all `.poppylabs.dev`. **No removals are allowed in this phase.**

- [ ] **Step 5: The services still answer, and the expensive things are intact**

```bash
for h in chat read kestra fizzy mkv handbrake unifi echo; do
  printf '%-10s ' "$h"; curl -s -o /dev/null -w '%{http_code}\n' --max-time 8 "https://$h.poppylabs.dev"
done
curl -s -o /dev/null -w 'jellyfin %{http_code}\n' --max-time 8 http://10.0.1.200:8096
ssh ben@10.0.1.200 'docker inspect mongodb --format "{{json .HostConfig.PortBindings}}"; stat -c "%u:%g" /ssdpool/docker/unifi/config'
```

Expected: `chat 200`, `read 303`, `kestra 307`, `fizzy 302`, `mkv 200`, `handbrake 200`, `unifi 302`, `echo 404`; jellyfin `302`; `127.0.0.1:27017`; `1000:911`.

- [ ] **Step 6: Commit**

```bash
git add roles/docker
git commit -m "refactor(networks): retire the six area networks"
```

---

### Task 10: Prove the tags, update the README, merge

- [ ] **Step 1: Prove each tag runs exactly its own role, including included tasks**

Two traps, both verified against this repo:
- Counting `ok:` lines is meaningless: the three `always`-tagged `pre_tasks` emit them for
  every tag. `--tags jellyfin` today produces four such lines and runs nothing.
- `--list-tasks` **cannot see inside a dynamic include**. It prints
  `ai : Include llama.cpp Router Tasks` and none of the tasks beneath it, so it cannot
  prove that `apply:` propagated the tag.

What does work is a real check-mode run and a grep for the task banners, because an
included task that inherits the tag does appear:

```bash
for t in postgres mongodb llama openwebui kestra echo makemkv handbrake readeck fizzy jellyfin unifi caddy; do
  out=$(fnox exec -- ansible-playbook coruscant.yml --check --tags "$t" 2>/dev/null)
  own=$(echo "$out" | grep -cE "^TASK \[(${t/llama/llama_router}) :")
  dir=$(echo "$out" | grep -c "^TASK \[docker : Create ")
  printf '%-12s own=%-3s docker-dir=%s\n' "$t" "$own" "$dir"
done
```

Expected: `own` non-zero and **`docker-dir` = 1** for every tool except `caddy` (whose
include creates two directories, so 2) and `migrate`. A `docker-dir` of 0 is the
silently-skipped directory task: `apply:` is missing or mis-scoped on that role's
`include_role`.

Then confirm the tag is exclusive, not additive:

```bash
fnox exec -- ansible-playbook coruscant.yml --check --tags postgres 2>/dev/null | grep -E "^TASK \[" | grep -vE "Gathering|Read the imported|Find the filesystem|Refuse to create container data|postgres :|docker :" || echo "postgres tag is exclusive"
```

- [ ] **Step 2: Idempotency**

```bash
fnox exec -- ansible-playbook coruscant.yml --become-password-file ~/.ansible/echo-base-become --check 2>&1 | tail -3
```

Expected: `failed=0`. `changed` may be non-zero for the llama-router task; that is known module noise, which is why this plan's acceptance test is container identity rather than a changed count.

- [ ] **Step 3: Update the README roles table**

Replace the seven area rows with the seventeen per-tool ones, grouped: host (`storage`, `nvidia`), platform (`docker`, `caddy`), data (`postgres`, `mongodb`), AI (`llama_router`, `openwebui`), automation (`kestra`, `echo`), media (`makemkv`, `handbrake`), reading and notes (`readeck`, `fizzy`), serving (`jellyfin`, `unifi`), one-shot (`migrate`). Add one line to the layout section: two networks, `app` and `caddy`.

- [ ] **Step 4: Gate, commit, merge**

```bash
prek run --all-files
git add README.md
git commit -m "docs(readme): record the per-tool roles"
git switch main && git merge --ff-only feat/per-tool-roles && git push origin main
```

---

## Self-review notes

- Every reviewer finding is addressed: tag propagation via `apply:` (C1), container-identity acceptance instead of `changed=0` (C2), `presets.ini.j2` and the handler moved (C3), Task 9 converges and its `Files:` header is corrected (C4), echo declares the caddy network and label it is live with (I1), the six area networks stay declared through pass one so the repo converges at every commit (I2), the tag gate uses `--list-tasks` instead of counting `ok:` lines (I3), fizzy's own network task is dropped (I4), every role adopts `directory.yml` rather than only postgres (I5), no `docker_network_name` survives (M1), the blip is described as up to eight per-site windows rather than one (M2), Task 9's files are listed (M3), and jellyfin is on `app` only with the route count stated as eight (M4).
- Not in this plan: backups, kestra's storage backend, Jellyfin GPU, unifi's password rotation.
