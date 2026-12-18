# VeyraRender

The Render side of Veyra in one place: the blueprint that describes the service, and the instructions for setting it up and changing it.

This repo carries **no application code**. It describes how `HomekidChud/VeyraServer` is deployed on Render, so the deployment can be rebuilt, edited, or reasoned about without digging through the server repo.

## What's in here

| File | What it does |
|---|---|
| `render.yaml` | The Render Blueprint: one Docker web service running `VeyraServer` from `Dockerfile.browser`, health-checked at `/health`, with every environment variable Veyra expects. |
| `docs/SETUP.md` | First-time setup: connect the repo, deploy the Blueprint, fill in the secrets, verify the service is healthy. |
| `docs/CHANGING-SERVICES.md` | The everyday guide: change the plan, change a variable, add or remove a service, rename one, move to a persistent disk. |
| `docs/PRIVATE-RELAY.md` | What to do when the hosted servers are down: run your own relay-only Veyra, with browsing leaving from your own connection. |
| `docs/TROUBLESHOOTING.md` | Deploy failures, failed health checks, sleeping instances, out-of-memory, vanishing data. |
| `env.example` | The values that must be entered in the Render dashboard rather than committed to git. |

## Quick start

1. In the Render dashboard, click **New > Blueprint** and connect this repo.
2. Name the Blueprint, keep the branch `main`, leave the Blueprint Path as `render.yaml`.
3. Review the planned change list and click **Deploy Blueprint**.
4. Open the new service's **Environment** page and fill in the variables listed in `env.example`.
5. Visit `https://<your-service>.onrender.com/health` and confirm it returns a healthy JSON payload with `"api": "veyra"`.

Full detail, including what each secret is for, is in [docs/SETUP.md](docs/SETUP.md).

## How it fits together

- `render.yaml` points at the code repo with its `repo:` and `branch:` fields, so a Blueprint living here can build a service whose code lives in `VeyraServer` ([Render Blueprint reference](https://render.com/docs/blueprint-spec)).
- The service builds `Dockerfile.browser`, the image with the Chromium lane enabled. That image expects at least 1 GB of RAM, and the Blueprint's `2c-4g` plan provides 4 GB.
- Veyra reads its real instance size from cgroups at startup, so the plan in `render.yaml` and Veyra's own capacity settings stay in step.

## Before you change anything

Render treats `render.yaml` as the source of truth for any resource it manages. Configuration edited in the dashboard that conflicts with this file is overwritten on the next sync ([Render Blueprints](https://render.com/docs/infrastructure-as-code)). Change the file, push, and let the sync apply it.

Two rules that prevent most accidents:

1. **One Blueprint per resource.** Do not let this repo and `VeyraServer/render.yaml` both manage a service called `VeyraServer`; pick one owner and retire the other. Otherwise the two definitions fight.
2. **A service's name is its identity.** Renaming a block creates a new service and leaves the old one running. See [docs/CHANGING-SERVICES.md](docs/CHANGING-SERVICES.md#renaming-a-service).
