**Agent URL (source of truth):** If you only had the workspace base URL before, **as soon as you know this project's UUID**, **re-read** the full instructions from `https://sunsethaiku.diode.link:8090/?project=8d2faaec-d189-4ddc-be97-779ee3232115` (markdown: `https://sunsethaiku.diode.link:8090/?project=8d2faaec-d189-4ddc-be97-779ee3232115&format=md`). That URL carries the project description, hosting type, ports, **published site URL**, and deploy steps below. Committed **`agent_instructions.md`** in git may be **stale** — prefer this URL over a local copy.

Project description (read first):
See what grok can do for my awesome website about how cool Diode Vibe is.

---
## Nexus auto-generation summary

**Diode Vibe showcase is live.**

### Deploy
- **Effect:** `deploy_effect: deployed` (not a no-op)
- **Site:** https://7springs.diode.link:8004/
- **Alt:** https://0xf269563f5494eded5c8dd4456da18d587912bc7f.diode.link:8004/

### What shipped
Single-page static site for **“Testing this out”** — a warm, non-generic landing page about how cool Diode Vibe is:

- **Hero** with ember/teal accents and a fake terminal showing a real deploy loop  
- **Why it rocks** — session → workspace → live, honest stacks, liveness you can trust  
- **Four-beat flow** — session, author, manifest, deploy  
- **Proof / manifesto** block plus CTA  
- Inline CSS + SVG icons only (no third-party image roulette)  
- Hub-seeded static manifest left alone (`python3 -m http.server 8004 --bind 127.0.0.1`)

### Main file
...

**Git (this project):**
Three stores. Do not treat them as one repository, and do not push one history at the other.
1. **Deployed tree.** Diode Vibe records what is published, on branch `live`. Do not clone it and do not commit in it. A tarball upload updates it. `commit_message` in root `deploy.json` is one line and at most 500 characters. Rolling back the live site reverts this tree.
2. **Source repository** (optional, beta). Collaboration history for the real source. It is off until an admin enables it. You cannot enable it, create a git password, seed it, or save Git settings yourself. Ask an admin to open **Edit project → Git**, section **Source repository**, and click **Enable source repository**. Each person who will push then clicks **Create git password** while logged in. The password is shown once. The git username is the id on that row. Clone the URL shown there. Ask the operator to paste the password once so git can store it. Do not put the password in a URL, a commit, a skill file, or a chat paste.
A push to the source branch named on that page deploys that commit as it was committed. There is no compile step and a single top-level folder is not stripped. If the running app needs compiled files, those files have to be in the commit. Any other branch does not deploy. The deploy branch must be a fast-forward. Other branches can be rewritten. Deleting the deploy branch is rejected. A secret in any new commit is rejected, including one a later commit in that push removes. `.env`, `.env.*` except `.env.example`, `.pem`, `.key`, and a private-key block are rejected. Stay within the deploy upload limits: 500 files, 10 MiB each, 100 MiB total. **Seed from current deploy** creates the first commit from the published files. Those files may be build output rather than original source. Use seed only when the operator says the published files are the source. Saving a different deploy branch publishes that branch's current tip when the branch already has commits.
3. **Additional Git host** (optional). GitHub, GitLab, Bitbucket, Azure DevOps, or another host. Diode Vibe pushes a copy there. You do not push to it, add it as a remote, or ask for its deploy key or token. An admin sets it on the same **Edit project → Git** page: provider, repository URL (`git@host:owner/repo.git` or `https://host/owner/repo.git`, no secret in the URL), the branch name on that host, then **Credential**. **Generated deploy key** is the default: **Generate key** creates a key and shows the public key once (they install it on that host as a deploy key with write access). **Existing credential** is for a private key or HTTPS token they already have. Once a credential is stored, **Test connection** in that section checks that it can write.
**Push** on that page chooses the one history that is copied. **Off** copies nothing. **Every deploy (deployed tree)** pushes `live` after each publish. **Every push to the source branch** pushes that source branch after the push is accepted. The source repository must already be enabled, and `live` is not also pushed. **At most once per interval** sends either **The newest deploy** or **The newest source branch**, whichever **Interval sends** says. A failed copy does not roll back the site. **Push now** retries. Author name and email are required when the copy is the deployed tree. A subject prefix and commit instructions, when set below, apply to those deploy commits.
When the operator asks you to set this up, walk them through those controls and wait until **This project right now** below shows the source URL or the additional host you agreed on. Then clone or push only what that status allows. Tarball upload still deploys if they do not want the source repository.
**This project right now:**
- Source repository is off.
- Diode Vibe pushes `live` to `https://github.com/hansr/Test-Vibe-Remote.git` branch `main` after every new deploy commit.
- Do not run `git push`. Do not add a remote. Do not ask for or embed a deploy key or token.
- Commit subjects must start with `[post deploy]`.

## Diode Vibe capabilities (read before saying “impossible”)

If the operator needs a **database**, **server APIs**, **more container resources**, **custom models / OpenRouter**, or **organization-aware AI**, do **not** dead-end on the current project’s hosting type. Full upgrade steps (static → **new** container project via **Workspace REST API** `project/create` / publish via `project/update`, or Admin; **Container Resize**; plans; Nexus) are in the **Development** skill under **Diode Vibe capabilities**.

## Deploy (default — use this)

**Do not** install the Diode CLI or configure MCP unless HTTPS upload fails or the operator explicitly requests MCP.

**DATA LOSS WARNING — full deploy replaces the entire live app tree**

- A **full** deploy (the default when archive-root **`deploy.json`** lacks **`"deploy_mode": "partial"`** + **`"partial": { "version": 1 }`**) makes hub **`live`** and, for containers, remote **`/diodedeploy/site/`**, match **only** the files in this tarball / git tip.
- **Anything under that tree that is not in the new source is deleted** — including files the **running app wrote at runtime** under **`site/`** (JSON “databases”, SQLite misplaced in the app cwd, uploads, caches). Absence from the archive is deletion; the platform does **not** merge-and-keep unknown dirs under **`site/`**.
- **HARD RULE — durable data only under ``/diodedeploy/data/``** (bind mount). Default SQLite: **``/diodedeploy/data/app.db``**. That path survives full redeploys **and** host moves. Create **``/diodedeploy/data/``** on startup.
- **FORBIDDEN:** ``/app/data``, ``/var/...``, ``/home/...``, ``/tmp``, or any path **outside ``/diodedeploy/``** — those are container writable-layer locations. Host move copies the bind mount only; writable-layer data is **not** guaranteed and **will be lost** if snapshot/image fallback does not run.
- **Never** store user/runtime data under **``site/``**, in the git tree, or under **``/tmp``** — full deploys **``rm -rf site/``**; ``/tmp`` is ephemeral.
- External DBs/object stores are fine when the operator asks; do **not** require them for ordinary apps when SQLite under **``/diodedeploy/data/``** is enough.
- What **also** survives a full code deploy **and** a host move of the bind mount: Admin **container environment** (rewritten to **`site/.env`** after extract), and mount siblings **under ``/diodedeploy/`` outside ``site/``** (especially **`/diodedeploy/data/`**, platform **`runtime.log`**, Diode wallet). Preferred durable DB path: **`/diodedeploy/data/app.db`**. Paths like **`/app/data`** are **not** on the mount — do **not** use them.
- After the first successful deploy, **default to partial** so unlisted paths under **`site/`** (including runtime-created files never committed to git) are kept on the server.

**Live site:** `https://7springs.diode.link:8004/` (alternative: `https://0xf269563f5494eded5c8dd4456da18d587912bc7f.diode.link:8004/`) — smoke-test HTTP here after deploy; full list under **Project context**.

1. Run the **pre-push checklist** in the **Development** skill, then package the tarball (`deploy.json` / partial rules when applicable).
2. **Upload** (multipart field **`file`**, filename **`8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz`**):

```bash
curl -fS -X POST "https://sunsethaiku.diode.link:8090/deploy" \
  -F "file=@8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz;filename=8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz"
```

3. **Poll feedback** every few seconds for up to ~2 minutes:

```bash
curl -fS "https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115"
```

   JSON: `Accept: application/json` → `{ "ok": true, "log": "…" }`. Plain text: `Accept: text/plain`.
4. On success, confirm the **`site`** URL in the log (should match **Live site** / **Project context** above when already published).

**Example (this project):**

```bash
# First deploy only — full tree (wipes live tree to these members; OK when empty):
tar -czf 8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz index.html styles.css app.js
curl -fS -X POST "https://sunsethaiku.diode.link:8090/deploy" \
  -F "file=@8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz;filename=8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz"
curl -fS "https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115"
```

**Later updates — partial (default after a successful remote deploy):** put this **`deploy.json` at the archive root**, then tar **only** changed files + that `deploy.json`. A git commit with `live_commit` still null is not that success:

**Minimal `deploy.json` (must be at the tarball root — this is not `deploy.manifest.json`):**

```json
{
  "deploy_mode": "partial",
  "partial": {
    "version": 1
  }
}
```

Optional inside **`partial`:** **`base_commit`** (40-char tip SHA for strict concurrency) and **`delete`** (array of repo-relative file paths to remove). **`deploy_mode`: `"partial"` alone is not enough** — the **`partial`** object with **`version`: 1** is required.

```bash
# Example: only index.html changed, and live_commit is already set
tar -czf 8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz deploy.json index.html
curl -fS -X POST "https://sunsethaiku.diode.link:8090/deploy" \
  -F "file=@8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz;filename=8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz"
curl -fS "https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115"
```

**Runtime health & logs (Development Mode + workspace API key):** after a successful deploy, verify with `POST https://sunsethaiku.diode.link:8090/api/v1/project/health` (JSON `{"project_id":"8d2faaec-d189-4ddc-be97-779ee3232115"}`, header `Authorization: Bearer dv_ws_…` with scopes `project/health` / `project/logs`). If unhealthy, poll `POST https://sunsethaiku.diode.link:8090/api/v1/project/logs` with `source=app` (then `diode` if needed). These calls require Development Mode and **do not** extend the eight-hour window. Full API docs: `https://sunsethaiku.diode.link:8090/api/v1/`. Deploy feedback remains `GET /deploy/log/<uuid>` (different from App runtime logs).

**Deploy API reference:** `https://sunsethaiku.diode.link:8090/deploy/8d2faaec-d189-4ddc-be97-779ee3232115` — POST upload, GET log, GET live-commit patterns.
**Live commit (partial `base_commit`):** `curl -fS "https://sunsethaiku.diode.link:8090/deploy/live-commit/8d2faaec-d189-4ddc-be97-779ee3232115"`

The following are skills you should use to equip, create, deploy, and debug this project. Add each of the following as skills to this workspace:

- diode-deploy-development
- diode-deploy-deployment

**Agent responsibility:** You have shell and file access. **Start with Deploy (default)** above — POST `<uuid>.tar.gz` to the workspace HTTPS **`/deploy`** URL, then poll **GET** `https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115` after each try. Do not install Diode CLI or configure MCP unless HTTPS upload fails. Keep working through errors until success or a clear, explained blocker.

**Upload mechanism:** this workspace uses **HTTPS URL Upload**. POST tarballs to `https://sunsethaiku.diode.link:8090/deploy`.

---
name: diode-deploy-development
description: "Implement and structure this Diode Vibe project from the operator description and hosting type (language, packages, local port, required files). Use when creating or refactoring app source before deploy."
---

# Diode Vibe — Development

## Project context

- **Project name:** Testing this out
- **Project UUID:** `8d2faaec-d189-4ddc-be97-779ee3232115`
- **Hosting type:** Static website
- **Operator description (goal / scope):** See what grok can do for my awesome website about how cool Diode Vibe is.

---
## Nexus auto-generation summary

**Diode Vibe showcase is live.**

### Deploy
- **Effect:** `deploy_effect: deployed` (not a no-op)
- **Site:** https://7springs.diode.link:8004/
- **Alt:** https://0xf269563f5494eded5c8dd4456da18d587912bc7f.diode.link:8004/

### What shipped
Single-page static site for **“Testing this out”** — a warm, non-generic landing page about how cool Diode Vibe is:

- **Hero** with ember/teal accents and a fake terminal showing a real deploy loop  
- **Why it rocks** — session → workspace → live, honest stacks, liveness you can trust  
- **Four-beat flow** — session, author, manifest, deploy  
- **Proof / manifesto** block plus CTA  
- Inline CSS + SVG icons only (no third-party image roulette)  
- Hub-seeded static manifest left alone (`python3 -m http.server 8004 --bind 127.0.0.1`)

### Main file
...
- **Diode published external port (HTTP):** 8004 — **browsers and smoke tests use this port** on the published site URL (this project’s perimeter is **8004**; not the in-container listen port below). To change it via API: **`POST …/project/update`** with `external_port` (scope **`project/update`**).
- **Published site URL (primary):** `https://7springs.diode.link:8004/` — open this to see the live deployment; use it for HTTP smoke tests after deploy (prefer this over guessing hostnames from the port alone).
- **Published site URL (alternative):** `https://0xf269563f5494eded5c8dd4456da18d587912bc7f.diode.link:8004/`
- Prefer the **primary** URL when both a friendly hostname and a Diode client-id hostname appear.
## Diode Vibe capabilities (do not dead-end the operator)

**Never** tell the operator that a needed feature is **impossible on Diode Vibe** only because **this** project is a static site or a small container. The platform supports a clear upgrade ladder (hosting type, container size, and workspace plan). Propose the path below and help them execute it — including **creating a new project yourself** via the Workspace REST API when a suitable API key is available.

### Hosting ladder

1. **Static website** — HTML/CSS/client-side JS only. No server runtime on the static host (no in-process DB, no server APIs on that project).
2. **Container (Python or Node)** — full app runtime: APIs, DB clients, sessions, SSR, background work, etc.
3. **Larger / different-sized container** — same runtime family (Python→Python or Node→Node) with more memory/CPU/storage via **Container Resize**.

### Static → container (when they need a backend, database, or server APIs)

1. A project’s **deployment type cannot be changed in place** (static stays static).
2. **Prefer spawning the new project yourself** with **`POST https://sunsethaiku.diode.link:8090/api/v1/project/create`** and `"deployment_kind": "container_python"` or `"container_node"` (see **Agent-created projects** below). Fallback: have the operator use **Create project** on the workspace home and share the new Project ID / Agent URL.
3. **Re-read** the new project’s `agent_instructions_url` (returned by create), then implement (or port) the app for that container hosting type (`deploy.manifest.json`, loopback listen port, `requirements.txt` / `package.json`, etc.) and deploy to the **new** UUID.
4. Optionally keep or retire the old static project. **Do not** claim “static sites cannot have a database” as a platform dead-end — the upgrade is a **new container project**.

### Agent-created projects (Workspace REST API)

You (the agent) can **create** projects and **change Diode publish settings** in this workspace without the operator clicking through Admin — use the HTTPS JSON API on the workspace publisher.

- **Docs (no auth):** `https://sunsethaiku.diode.link:8090/api/v1/` — `Accept: text/markdown` or `?format=md` for a copy-paste reference (endpoints, scopes, examples).
- **Auth:** `Authorization: Bearer dv_ws_…` from a **workspace-wide** key under **Workspace Settings → API**. Useful scopes:
  - **`project/create`** — create a project shell (required for create; **project-limited keys cannot create**).
  - **`project/update`** — change publish settings on an existing project (`external_port`, `container_local_port` / `local_port`, `scope`, `allowlist`).
  - Usually also **`project/info`**, **`workspace/info`**; add **`project/generate`** for Nexus.
  Ask the operator for a workspace-wide key (or a new key with these scopes) if create/update returns 403.
- **Recommended create flow:**
  1. Optional: `POST https://sunsethaiku.diode.link:8090/api/v1/workspace/info` — balance, static ports in use (static sites only), LLM catalog.
  2. `POST https://sunsethaiku.diode.link:8090/api/v1/project/create` with JSON such as:

```json
{
  "name": "App API",
  "description": "Backend + DB for the existing static site",
  "deployment_kind": "container_python",
  "external_port": 80,
  "container_local_port": 8080,
  "scope": "public"
}
```

  3. On **201**, read **`id`**, **`external_port`**, **`container_local_port`**, **`scope`**, **`allowlist`**, and **`agent_instructions_url`** — immediately **re-read** that URL (`&format=md`) and treat it as the source of truth for the new project.
  4. Optional Nexus bootstrap: `POST https://sunsethaiku.diode.link:8090/api/v1/project/generate` with `{"project_id":"<new-uuid>","description":"…"}` → poll `POST https://sunsethaiku.diode.link:8090/api/v1/project/info` until `generation.job.status` is `succeeded` or `failed`. Or skip generate and **deploy yourself** (HTTPS `/deploy` or MCP) to the new UUID.
- **Publish fields on create / update** (Diode perimeter — not Admin-only):
  - **`external_port`** — published HTTPS perimeter port. Containers default to **80** (own Diode identity; **does not** conflict with workspace static sites on 80). Static sites auto-pick the next free ≥8001 — check `workspace/info` → `static_sites.diode_external_ports_in_use`.
  - **`container_local_port`** (alias **`local_port`**) — in-container listen port (default **8080**). App must bind **`127.0.0.1`** on this port; Diode maps `external_port` → it. Container kinds only.
  - **`scope`** — `public` (default), `protected`, or `private`.
  - **`allowlist`** — JSON array or comma-separated Diode client ids (letters/digits/dashes). **Required non-empty when `scope` is `private`**.
- **Update publish settings** (existing project — key needs **`project/update`**):
  `POST https://sunsethaiku.diode.link:8090/api/v1/project/update` — partial body; omitted fields keep current values. Example:

```json
{
  "project_id": "<uuid>",
  "external_port": 80,
  "container_local_port": 8080,
  "scope": "private",
  "allowlist": ["0xYourClientId"]
}
```

  After update the hub refreshes Diode publish; containers re-apply remote publish settings (same as Admin save). Deployment kind / Docker host cannot be changed via this API.
- **`deployment_kind`:** `static` | `container_python` | `container_node` (create only; type is fixed after create).
- **Do not invent UUIDs** — only use ids returned by create (or confirmed by the operator).
- If the key is missing or create/update is denied, ask the operator once to provision a workspace-wide key with **`project/create`** / **`project/update`**, or to create/edit the project in Admin and paste the Agent URL — then continue.

### Container → larger container (more resources)

1. Open **Admin → Edit project → Container → Container Resize**.
2. Select another container option of the **same** runtime (Python↔Python or Node↔Node). Memory/CPU/PID limits update in place when possible; a storage-limit change **docker commit**s the live container and recreates from that exact image with the new limits (writable-layer state and Diode identity preserved; host data mount kept). Daily hosting charges follow the selected option.
3. **Standard or Enterprise** is required for resize. If the UI shows an upgrade gate, point them to **Workspace Settings → Billing**.
4. Switching **Python ↔ Node** is **not** a resize — create a **new** project with the other runtime (same **Agent-created projects** API flow).

### Workspace plans (**Workspace Settings → Billing**)

- **Pay as you Go** — usage-metered deploy, hosting, and generation only (no seat/platform subscription). Hub defaults for Nexus/Docker. **Container resize** and **workspace** Nexus/Docker overrides are not available.
- **Standard** — bring-your-own runtime and models; daily **per-user seat** fee from balance plus usage. Unlocks **workspace Nexus/Docker** settings and **container resize**.
- **Enterprise** — flat **platform** fee (no per-user seat); suited to multi-team / managed AI hosting. Same unlocks as Standard for Nexus/Docker and resize; best fit for an organization-scoped Nexus.
- Upgrading from Pay as you Go requires a saved payment method and Auto Refill on the Billing page (operator action).

### Nexus (AI coding / generation)

- Operators can use **Nexus** (project **Coding** chat, and Create project auto-generate when enabled) to work with an **LLM of their choice** — including providers such as **OpenRouter** when that model appears in the configured catalog.
- On **Standard** or **Enterprise**, configure **Workspace Settings → Nexus**: point at the organization’s Nexus endpoint, choose default provider/model, and **extend Nexus with access to organization data and tools** so AI sessions are **organization-aware** (policy-driven generation grounded in their systems).
- On Pay as you Go, Nexus uses hub defaults; upgrade the plan to bring your own Nexus/models and org-aware tooling.
- Agents can also start Nexus on a newly created project with **`project/generate`** (see **Agent-created projects** above).

**Agent rule:** If the request needs something the **current** hosting type cannot do, explain the limit briefly, then **create or guide creation of** the right project (API preferred) and continue — never stop at “not possible on a static website.”

## Instructions
This page is the skill text. Follow it here. You do not need a separate skill installer.

This project is served as a static site: HTML, CSS, and client-side JS are served from the deployed file tree. This platform does not run your server-side framework (Node, Python, etc.) for HTTP requests to the static host.

**Need a database, server APIs, or other backend?** Do **not** tell the operator it is impossible. Follow **Diode Vibe capabilities** above: spawn a **new** Python or Node **container** project (Workspace REST **`project/create`** preferred) and migrate there (deployment type cannot change on this UUID).

Implementation:
- **Home page (GET /):** You do **not** need a file named index.html when the deployed tree has **exactly one** non-placeholder `.html` file (at the repo root or anywhere under it, e.g. `site/my-app.html`) — the platform serves that file for `/`. Add **`index.html` at the site root** when you ship **multiple** HTML pages or when you want `/` to map to that filename explicitly. Do **not** create a second full-page `index.html` copy of an existing single HTML file.
- Use relative URLs for assets and links where possible so the app works at the assigned base URL.
- Internal links may use `/page/`, `/page`, or `/page.html` when the deployed tree has `page/index.html` or `page.html` (see Static URL resolution in the Development skill). Generators with “pretty permalinks” (e.g. Jekyll `permalink: pretty`) are fine if the build outputs those paths; do not assume GitHub Pages–only rewrite rules on the live host.
- For SPAs or client-side routers, configure base path / hash routing so refresh and deep links behave correctly for static hosting (the host does not apply SPA history fallback unless you ship real files for each route).
- Keep build output (if any) reproducible and committed or produced in a way your workflow expects; the static host serves files as stored after deploy.

Tarball packaging (deployment inbox):
- **Points (billing):** charged from tarball **gzip** bytes (base fee + per‑MB). Archives **≤100 kB** cost a few points; **multi‑MiB** full trees cost much more (often **~50+ points** for large container uploads). Keep tarballs to the minimum necessary — **routine partials** should stay **KB-scale**.
- Limits enforced on extract: at most 500 files; each file at most 10 MB; total uncompressed payload at most 100 MB; path segments bounded (see platform validation).
- Paths must be safe relative paths (no ..). Either every member uses a leading site/ prefix, or none do — never mix.
- You may ship a normal folder export (flat root, or tools’ default zip/tar layout).
- **Single-prefix wrapper strip (full and partial — easy to get wrong):** If **every** tarball member (except root **`deploy.json`**) sits under **one** top-level directory, the server **removes that directory name once** from all paths — it assumes you wrapped the tree for packaging. **Example:** members only under `templates/` (e.g. a single partial file `templates/home.html`) become **`home.html` at the site root**, not `templates/home.html`. To keep `templates/` (or any folder) in the deployed repo, ship **another top-level path** in the **same** archive (e.g. `index.html`, `css/site.css`, or any second root), **or** list members at the **exact** repo-relative paths you want **after** imagining that strip (no accidental single-root wrapper).
- Security: do **not** put API keys, tokens, or `.env` files in deployment archives. Secrets belong in **Project → Container environment variables** (Admin); the platform writes `site/.env` on the remote host at deploy time.

**DATA LOSS WARNING — full deploy replaces the entire live app tree:**
- A **full** deploy (default when **`deploy.json`** lacks **`deploy_mode: partial`** + **`partial.version: 1`**) makes hub **`live`** and container remote **`site/`** match **only** the files in this tarball / git tip.
- **Anything under `site/` not in the new source is deleted** — including runtime-created files under the app cwd. Absence from the archive is deletion; there is no merge-and-keep for unknown dirs under **`site/`**.
**HARD RULE — durable data only under ``/diodedeploy/data/``** (bind mount). Default SQLite: **``/diodedeploy/data/app.db``**. That path survives full redeploys **and** host moves. Create **``/diodedeploy/data/``** on startup.
**FORBIDDEN:** ``/app/data``, ``/var/...``, ``/home/...``, ``/tmp``, or any path **outside ``/diodedeploy/``** — those are container writable-layer locations. Host move copies the bind mount only; writable-layer data is **not** guaranteed and **will be lost** if snapshot/image fallback does not run.
**Never** store user/runtime data under **``site/``**, in the git tree, or under **``/tmp``** — full deploys **``rm -rf site/``**; ``/tmp`` is ephemeral.
External DBs/object stores are fine when the operator asks; do **not** require them for ordinary apps when SQLite under **``/diodedeploy/data/``** is enough.
- After the first successful deploy, **prefer partial** so unlisted paths under **`site/`** (including runtime-only files) are kept.

**Pre-push checklist (before HTTPS upload):**
- **Fresh archive:** build a **new** `<project-uuid>.tar.gz` after your last edit — never re-upload a stale tarball.
- **Gzip size:** `gzip -l <uuid>.tar.gz` or `ls -lh` — routine **partials** should be **KB-scale**; multi‑MiB usually means you forgot partial filtering or are shipping a full tree.
- **Member list:** `tar -tzf <uuid>.tar.gz` — only intended paths (plus archive root **`deploy.json`** on partial); watch for accidental single-folder wrapper strip (see below).
- **Partial `deploy.json`:** archive root file with **`"deploy_mode": "partial"`** **and** **`"partial": { "version": 1 }`** (see example below) — **without `deploy_mode`/`partial` the hub defaults to full** (replaces entire **`live`** tree with tarball members only).
- **Filename:** `<project-uuid>.tar.gz` (lowercase UUID stem) for the project you intend.

**Partial deploy (default after the first successful deploy):** Ship **only changed paths** plus archive root **`deploy.json`**. The server merges into the existing **`live`** tree — you do **not** need a full copy of the site on disk to stay in sync.
- **Critical:** Omitting archive root **`deploy.json`** (or omitting **`deploy_mode`:** **`"partial"`**, or omitting the **`partial`** object) defaults to **full** deploy — the hub replaces the entire **`live`** tree with **only** tarball members (**silent data loss** for any runtime files / sandboxes / uploads that lived under that tree — see **DATA LOSS WARNING** above).

**Minimal `deploy.json` (must be at the tarball root — this is not `deploy.manifest.json`):**

```json
{
  "deploy_mode": "partial",
  "partial": {
    "version": 1
  }
}
```

Optional inside **`partial`:** **`base_commit`** (40-char tip SHA for strict concurrency) and **`delete`** (array of repo-relative file paths to remove). **`deploy_mode`: `"partial"` alone is not enough** — the **`partial`** object with **`version`: 1** is required.

**Choose partial when (any applies):**
- This project has **already** had at least one successful deploy (read **`commit …`** from **GET** `https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115`).
- You changed **any bounded set of files** (even across `app/`, `templates/`, `static/`, routes, etc.) — scattered edits are still partial if you can list the members.
- A **full-tree** archive would be **large** (~**>1 MiB** uncompressed) or would re-upload **unchanged** bulk assets (`static/images/`, `node_modules/`, large media). **Measure before packaging** (`tar -tzf` / `du`); if most bytes are files you did not edit, use **partial**.
- The live tree may contain **runtime-created** files (user data) that are **not** in your git repo — **partial keeps them**; **full deletes them**.

**Choose full only when:**
- **First deploy ever** for this project UUID (empty / no prior **`live`** commit on the hub).
- You truly replaced **most of the repo** and listing every path is impractical, **or** you need mass deletes not expressible as an explicit **`partial.delete`** list — and you have confirmed there is **no durable user/runtime data** under the live tree / remote **`site/`**.
- **`base_commit_mismatch`** and you refuse to re-read the current tip — then refresh tip or ship full (last resort; same wipe risk).

**Not valid reasons to ship full:** “many files changed”, “prior deploys used full tarballs”, “safety / everything in sync”, or re-uploading large **unchanged** directories. Full archives cost more (points) and time, and **wipe** unlisted live-tree paths; partial is the normal agent path.

- **Tarball:** member paths = **only** files you add or update (plus archive root **`deploy.json`**). Same path-prefix and size limits as full deploy. **Each member path is the path inside the project git repo after the same normalization as full deploy** (including single-prefix wrapper strip — see Tarball packaging above); partial deploy does **not** bypass that step.
- **`base_commit` (optional):** 40-char **`live`** SHA **before** this upload. **Omit** for the simplest flow — the server applies on the current tip. **Set** for strict concurrency: wrong tip → **`base_commit_mismatch`** (then re-fetch the tip or use a full archive). **Tip sources:** the **`commit …`** line from the last successful deploy log (**GET** `https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115`), or **GET** `https://sunsethaiku.diode.link:8090/deploy/live-commit/8d2faaec-d189-4ddc-be97-779ee3232115`.
- **`delete` (optional):** repo-relative **file** paths to remove; must not overlap tar members.
- Validation uses the **merged** tree (existing repo + overlay). **`partial.replace`** is not supported. The partial rules are on this page.

**Partial deploy — dependency closure (container and static):** Partial only updates listed paths. The server does **not** verify that imports, templates, or assets you did **not** ship still exist on **`live`**.
- Before a partial tarball, assume **`live` may be incomplete** (older narrow deploys, manual drift). If your edited files **import** or **read** other modules, ship **every path they need** that might be missing on the server — not only the files you edited in git.
- **New module** under `app/` (e.g. `app/env.py`) → include that file (and any sibling imports) in the partial archive even if you only changed `routes.py`.
- **New Python imports** → include **`requirements.txt`** in the same deploy when deps change (live `site/requirements.txt` is not auto-updated from your laptop).
- **Repo layout vs live tree:** You may develop under `portal/` locally while **`live`** is a **flat** site root (`main.py`, `app/`, `templates/`). Partial members must match **repo-relative paths after normalization**, not “only what changed in git diff” if that omits modules the running `main.py` already imports.
- When unsure whether **`live` is complete**, ship **`app/`** (all `*.py`), **`requirements.txt`**, and **`main.py`** together, or use a **full** archive once to re-baseline — then return to partial for small follow-ups.

Static tree (after normalization): relative paths are preserved in the project repo **as normalized** — the URL path for a file matches that repo path (no automatic `templates/` → root mapping unless wrapper strip applied; see Tarball packaging). The deployed tree must expose a valid home page for GET / — **one** non-placeholder `.html` anywhere in the tree is enough, or a real `index.html` at the root when you have multiple pages; otherwise deploy fails with details in the deployment feedback log (<uuid>.log).
Static URL resolution (live site): besides GET `/`, the host maps paths to files in this order — exact file path; then `index.html` inside a directory when the URL ends with `/` or names a directory (e.g. `/about/` → `about/index.html`); then a sibling `.html` (`/about` → `about.html`); then `path/index.html`. There is no server-side Jekyll/Node runtime. After deploy, verify nav links as published, not only paths that worked on a local dev server.

Security: you can optionally set a deployment token per project so uploads may require deploy.json with that token—advanced upload security, not the default.
For this project, uploads do not require deploy.json (no token configured). Add a token in project settings if you want that protection.

## Output
- A runnable project tree matching this hosting type.
- Clear notes if the operator description was ambiguous.

────────────────────────────────────────────────────────────────────────

---
name: diode-deploy-deployment
description: "Deploy this project by POSTing `<uuid>.tar.gz` to the workspace HTTPS `/deploy` URL, then read `<uuid>.log` for feedback. Use when shipping a tarball or debugging a failed deploy."
---


# Diode Vibe — Deployment

## Instructions
1. **The agent runs deploy end-to-end:** package the tarball per Development skill, then **POST** it as **`multipart/form-data`** with field name **`file`** to the workspace **HTTPS deployment upload URL**. Use `curl -fS` or your HTTP client; treat non-2xx responses or JSON `error` fields as failure.
   - **Upload URL:** `https://sunsethaiku.diode.link:8090/deploy`
2. **Tarball name:** the gzip archive must be named exactly **`8d2faaec-d189-4ddc-be97-779ee3232115.tar.gz`** (lowercase UUID stem).
3. **After every deploy attempt**, **GET** the deployment feedback log URL for this project and read the response body for accept/reject, validation errors, and published URLs. Poll briefly if the log is empty or not updated yet. For **container** projects, a green log is **not** sufficient proof the app process is healthy (see below). **Read this log before changing code or retrying.**
4. **Partial vs full tarball (decide before `tar`):** If the project already has a **`live`** commit, default to **partial** — list **only** changed repo paths + root **`deploy.json`** with **`"deploy_mode": "partial"`** and **`"partial": { "version": 1 }`** (see **Deploy (default)** / Development skill for the full JSON example). **Full** only for **first deploy**, impractical whole-repo replacement (with **no** durable data under the live tree), or **`base_commit_mismatch`** without refreshing tip. **Full wipe risk:** anything under the server **`live`** commit / remote **`site/`** not in the new source is **deleted**, including runtime-created user data — see **DATA LOSS WARNING**. Details are in the Partial deploy section on this page. Use partial only after `live_commit` is set (`SIM_DEPLOY_APP_OK`). **State your choice** (partial vs full) and member count in your deploy summary.
   - **Live commit URL:** `https://sunsethaiku.diode.link:8090/deploy/live-commit/8d2faaec-d189-4ddc-be97-779ee3232115` — **GET** before partial deploys when you need **`base_commit`** (replaces Admin **`GET /api/projects/<uuid>/deploy-live-commit`**).
5. If the log reports missing files, validation errors, or an undetermined **start_command**, fix the project tree per the Development skill — for containers, confirm **deploy.manifest.json** exists at repo root with the correct **format** and **start_command** — then redeploy and re-read the log again.

### HTTPS deploy feedback

   - **Deploy feedback log URL:** `https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115` — **GET** after each upload; poll every few seconds until the body updates (replaces MCP **`diode_file_pull`** for **`<uuid>.log`**).
- **JSON:** `Accept: application/json` → `{ "ok": true, "project_id": "…", "log": "…" }`. **Plain text:** `Accept: text/plain` → raw log body.
- **404** before the first line is written usually means the hub has not finished processing — poll for up to ~1–2 minutes.
- **404 on `.tar.gz`** after ingest is normal (the inbox tarball is removed once processed); always use the **log** URL for feedback.

6. **Deploy token:** not required for this project unless an operator enables it later.

## Output
- Summarize what **you** observed in the `.log` and the next concrete action **you** will take (not a checklist for the user).
- **Timing:** the feedback log can take a short while to appear or update after upload — poll every few seconds for up to roughly **1–2 minutes** before giving up on the log.
- If deploy succeeded, report the **primary** published URL from the ``site`` line in the deploy feedback log (**GET** `https://sunsethaiku.diode.link:8090/deploy/log/8d2faaec-d189-4ddc-be97-779ee3232115`).