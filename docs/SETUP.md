# Setting up the Render service

This walks through deploying Veyra to Render from scratch using the Blueprint in this repo. Allow about 20 minutes, most of it waiting for the first Docker build.

## Before you start

- A Render account with GitHub connected, so Render can read `HomekidChud/VeyraServer` and this repo.
- Access to both repos. The Blueprint here builds code from `VeyraServer`; Render needs permission on both.
- The values for the secrets in `env.example`. Several features stay quiet rather than fail loudly when a key is missing.

## 1. Create the Blueprint

1. In the [Render dashboard](https://dashboard.render.com), click **New > Blueprint**.
2. Click **Connect** next to this repo (`VeyraRender`).
3. Give the Blueprint a name, keep the branch as `main`, and leave **Blueprint Path** as `render.yaml`.
4. Render shows a change list with one web service. Check the name and plan, then click **Deploy Blueprint**.

Each push to the linked branch that touches `render.yaml` triggers a deploy of the changed resources, so later edits only need a commit ([Render Blueprints](https://render.com/docs/infrastructure-as-code)).

## 2. Understand what gets created

A single web service named `VeyraServer`:

| Setting | Value | Why |
|---|---|---|
| Runtime | Docker | The app ships a `Dockerfile`; Veyra's browser lane needs the Playwright base image. |
| Dockerfile | `./Dockerfile.browser` | The plain `Dockerfile` has no Chromium. |
| Plan | `2c-4g` (2 CPU / 4 GB) | Chromium and the crawler share the instance; the browser image wants at least 1 GB. |
| Health check | `/health` | Render holds traffic until this returns 200, which gives zero-downtime deploys. |
| Region | Render's default | `region:` is not set, so Render picks its default. Region cannot be changed after creation. |

The code comes from `https://github.com/HomekidChud/VeyraServer` on `main`, set by the `repo:` and `branch:` fields at the top of the service block. Omitting `repo:` would make Render look for a Dockerfile in this repo instead ([Blueprint reference](https://render.com/docs/blueprint-spec)).

## 3. Fill in the dashboard-only values

Variables marked `sync: false` in `render.yaml` are deliberately absent from git. Render asks for them when the service is created and never writes them into the repo.

If you are creating the service fresh, you can paste them during the Blueprint deploy. If the service already exists, open **Environment** on the service and add them there — Render only accepts Blueprint-supplied values for `sync: false` variables when it first creates a service ([Render Blueprints](https://render.com/docs/infrastructure-as-code)).

### Required for a working instance

| Variable | What it is |
|---|---|
| `VEYRA_AUTH_SECRET` | Signs login tokens. Keep it stable across restarts or every existing session is invalidated. |
| `VEYRA_SIGNUP_KEY` | The server-side signup gate. Generate one with `node scripts/generate-signup-key.js` in the server repo. |
| `GATE_OWNER_TOKENS` | Your own never-rotating entry tokens for the access gate, comma separated. Treat them like passwords. |

### Strongly recommended

| Variable | What it is |
|---|---|
| `MONGODB_URI` | Durable storage for accounts and cache. Render's disk is ephemeral, so without this a redeploy wipes local state. |

### Feature keys — leave blank if you do not use the feature

| Variable | What it is |
|---|---|
| `RESEND_API_KEY`, `PLATFORM_EMAIL_FROM`, `PLATFORM_EARLY_ACCESS_URL` | Outbound platform email and its links. |
| `BRAVE_SEARCH_API_KEY`, `BING_SEARCH_API_KEY`, `GOOGLE_SEARCH_API_KEY`, `GOOGLE_SEARCH_CX` | The API-first search providers. `GOOGLE_SEARCH_CX` is the search engine ID that pairs with the Google key. |
| `OPENAI_API_KEY` | Optional model access. The official API base is used unless `OPENAI_API_BASE` is set. |
| `BROWSER_BACKEND_URL` | A `wss://` CDP endpoint for an external Chromium provider. Only read when `BROWSER_BACKEND` is `remote`. |
| `VEYRA_WARM_URL` | Where the keep-warm cron sends its ping. Point it at an always-on deployment, and leave it unset on this service itself. |

`render.yaml` also mentions `VEYRA_ADMIN_TOKEN`, `VPN_PROFILES_JSON` and `VPN_WIREGUARD_CONFIG_B64` in a comment. If you use them, add them to the service's `envVars` list with `sync: false` so the Blueprint owns them; variables added only in the dashboard can drift from the file.

Never commit a real secret to `render.yaml`. A declared `value:` is a value in git forever.

## 4. Verify the deployment

1. **Health.** Open `https://<service>.onrender.com/health`. It should return JSON containing `"ok": true` and `"api": "veyra"`. That same payload is what the keep-alive workflow in the server repo checks.
2. **Status.** Open `/status` and confirm the reported resource profile and memory limit look like the plan you chose. Veyra derives its crawler and browser capacity from the instance it actually sees.
3. **Frontend.** The Blueprint points `VEYRA_FRONTEND_URL` and `FRONTEND_ORIGIN` at the GitHub Pages build of `VeyraBrowser`. If you serve the frontend from somewhere else, change both values before expecting sign-in to work.
4. **Logs.** If the health check never passes, the deploy log is the fastest answer. See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## 5. Keep it awake

Render suspends idle free-tier services, and a woken instance serves its first page 30–50 seconds later. Paid plans stay up. For a free-tier service, the `keepalive.yml` workflow in `VeyraServer` pings configured backends every few minutes; set the repository variable `VEYRA_BACKENDS` to your service URL to use it. A ping is a warm-up, not a guarantee — the client also probes for readiness and retries.

## Next

Everyday changes — plan size, environment variables, extra services — are in [CHANGING-SERVICES.md](CHANGING-SERVICES.md).
