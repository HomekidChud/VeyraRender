# Troubleshooting

Start with the deploy log and the service's **Events** tab. Most of what follows is visible in one of the two.

If Veyra is down and you need it now rather than diagnosed, you do not have to wait: [PRIVATE-RELAY.md](PRIVATE-RELAY.md) walks through running your own relay-only Veyra locally.

## The Blueprint will not deploy

`render blueprints validate render.yaml` names the file and line. The usual causes:

- **A duplicate key.** The same `- key:` twice in one `envVars` list. This repo's file had exactly that (`MAX_BROWSER_PAGES` at 8 and later at 1) and it was collapsed to one entry. Duplicate keys are invalid YAML, and a Blueprint carrying them fails before Render reads it.
- **A branch that does not exist.** Validation resolves `branch:` against the repo, so a typo fails immediately.
- **A plan Render no longer recognises.** Check the ID against [Render's compute plans](https://render.com/docs/compute-plans) — legacy names like `pro` still work, invented ones do not.
- **A resource declared twice.** The same `name` in two blocks, or in two Blueprints.

## The Docker build fails

- Confirm `dockerfilePath` still points at a file that exists in the code repo. `./Dockerfile.browser` is the Chromium image; `./Dockerfile` is the lean one.
- The Playwright base image is large. A build that dies partway is often the image pull or the `npm ci` step running out of build memory, not a code error — the log says which layer failed.
- A plan change is not a build fix. The image is built before the service starts, so look at the failing layer first.

## The health check never passes

Render holds traffic until `healthCheckPath` answers 200. Veyra's `/health` returns JSON with `"ok": true` and `"api": "veyra"`, so a 200 with a different body means you are not hitting Veyra.

- The app must listen on the port Render provides. `Dockerfile.browser` sets `PORT=10000` and Render detects that port; if you change the Dockerfile, keep it consistent.
- A slow first start is normal — the image installs wireproxy and prepares Chromium. Watch the log for the server's listening line before assuming a failure.
- If the log shows the process exiting, the reason is usually a missing `VEYRA_AUTH_SECRET` or a malformed `MONGODB_URI`. Both are fatal at startup by design.

## The browser lane says the engine is unavailable

Veyra checks for a Chromium binary at startup and reports `BROWSER_ENGINE_UNAVAILABLE` rather than downloading one mid-request. You are probably on `Dockerfile` instead of `Dockerfile.browser`, or you enabled `BROWSER_ENABLED` on an image without Chromium installed.

The alternative that keeps the app image lean: set `BROWSER_BACKEND=remote` and point `BROWSER_BACKEND_URL` at an external CDP endpoint (`wss://…` from Browserless, Browserbase, Steel, or your own Chrome host).

## Pages are slow right after a quiet spell

A suspended instance takes 30–50 seconds to serve its first page. Free plans suspend when idle; paid plans do not. For a free-tier service, the keep-alive workflow in `VeyraServer` pings `/health` on a schedule — set the repository variable `VEYRA_BACKENDS` to your service URL. The client also detects a recoverable connection error, waits for readiness, and retries, rather than showing a host-branded error page.

## The service restarts or dies under load

Out of memory, almost always. Chromium plus the crawler on a small plan is a tight fit.

- Check the instance's memory graph against the plan in `render.yaml`.
- `RESOURCE_PROFILE=free` clamps real network concurrency and browser capacity while keeping the logical robot scheduler, which is the intended setting for a small instance.
- Lower `MAX_BROWSER_SESSIONS`, or move the browser lane off the instance with `BROWSER_BACKEND=remote`.

## Data vanishes after a deploy

Render's disk is ephemeral. Anything Veyra wrote under `VEYRA_DATA_DIR` is gone unless it was persisted.

- Preferred: set `MONGODB_URI` to a durable database.
- Local alternative: mount a persistent disk at `/data`, which is the directory the image uses. See [CHANGING-SERVICES.md](CHANGING-SERVICES.md#attaching-a-persistent-disk).

## An environment variable change did nothing

- If the variable is in `render.yaml` and you changed it in the dashboard, the next sync reverted it. Edit the file.
- If the variable is `sync: false`, the dashboard is the only place it can live for an existing service. Confirm it was saved on the right service.
- Some values are read once at startup. A saved variable still needs a deploy — the sync usually triggers one, a manual dashboard edit may not.

## Sign-in or API calls fail from the frontend

`FRONTEND_ORIGIN` must list every origin that calls the API, comma separated, with no trailing slash. The Blueprint ships the GitHub Pages origin plus `https://localhost` for the packaged Android WebView. A moved frontend, or a custom domain, needs that list updated before the browser will accept the API's responses.

## The keep-warm job is not keeping anything warm

`VEYRA_WARM_URL` is easy to get wrong in two ways: leaving it unset, or pointing it at the service that is doing the pinging. Set it on an always-on deployment and target the service that sleeps.
