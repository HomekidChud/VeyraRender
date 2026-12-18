# Changing the Render services

Everything Render knows about Veyra lives in `render.yaml`. This page covers the changes you are likely to make and the traps in each one.

## How a change reaches Render

1. Edit `render.yaml` (or have Veyra's config command write it — see [Changing the plan](#changing-the-plan)).
2. Commit and push to `main`.
3. Render syncs the Blueprint, shows the planned changes, and redeploys the affected services.

If you would rather approve each change by hand, set **Auto Sync** to *No* on the Blueprint's settings page and use **Manual sync** ([Render Blueprints](https://render.com/docs/infrastructure-as-code)).

Validate before pushing, if you have the Render CLI:

```bash
render blueprints validate render.yaml
```

It reports problems with line numbers and exits non-zero on failure. Editors can validate too by pointing YAML at `https://render.com/schema/render.yaml.json`.

## The three traps

- **Name is identity.** A block's `name` is how Render recognises which service it is. Change the name and Render creates a *second* service rather than renaming the first.
- **The file wins.** A dashboard edit that contradicts `render.yaml` is overwritten at the next sync. Change the file instead.
- **One Blueprint per service.** `VeyraServer/render.yaml` also describes a service called `VeyraServer`. If both Blueprints are live, they will argue. Retire one before adopting the other.

## Changing the plan

Edit the `plan:` line on the service:

```yaml
    plan: 2c-4g     # 2 CPU, 4 GB RAM
```

Common plans, with the legacy names Render still accepts ([Render compute plans](https://render.com/docs/compute-plans)):

| Plan ID | Legacy name | CPU / RAM |
|---|---|---|
| `free` | — | 0.1 CPU / 512 MB, sleeps when idle |
| `0.5c-512mb` | `starter` | 0.5 CPU / 512 MB |
| `1c-2g` | `standard` | 1 CPU / 2 GB |
| `2c-4g` | `pro` | 2 CPU / 4 GB |
| `2c-8g` | — | 2 CPU / 8 GB |
| `4c-8g` | `pro_plus` | 4 CPU / 8 GB |
| `4c-16g` | `pro_max` | 4 CPU / 16 GB |
| `8c-32g` | `pro_ultra` | 8 CPU / 32 GB |

The Chromium lane needs at least 1 GB of RAM. Below that, expect the browser mode to be squeezed out and the app to report the engine as unavailable.

Veyra's own capacity numbers — crawler count, fetch slots, browser sessions — follow the instance size. It reads the real RAM and CPU from cgroups, so a plan change takes effect on restart without matching edits anywhere else. If you want the numbers committed rather than inferred, run in the server repo:

```bash
npm run config -- plan standard
```

That writes both `veyra.config.json` and the `plan:` line of `VeyraServer/render.yaml`. Since this repo is the Blueprint owner, copy the resulting `plan:` value across so the two files do not disagree. `VEYRA_PLAN` set in the dashboard also works, with no commit at all.

## Changing an environment variable

Three shapes, and the difference matters:

```yaml
      - key: SHIELD_LEVEL
        value: medium          # committed, visible in git — for non-secrets
      - key: VEYRA_AUTH_SECRET
        sync: false            # never in git; supplied in the dashboard
      - key: SOMETHING_RANDOM
        generateValue: true    # Render generates a 256-bit value
```

- Use `value:` only for things safe to publish, like `BROWSER_ENABLED` or timeouts.
- Use `sync: false` for every credential.
- For a service the Blueprint *already* manages, Render will not accept a `sync: false` value through a Blueprint sync. Set those secrets on the service's **Environment** page in the dashboard instead ([Render Blueprints](https://render.com/docs/infrastructure-as-code)).

New variables take effect on the next deploy, which a sync triggers for you.

## Adding a service

Append another entry to the `services` list. Each needs a unique `name`, a `type`, and a `runtime`.

A background worker, for example:

```yaml
  - type: worker
    name: veyra-worker
    runtime: docker
    repo: https://github.com/HomekidChud/VeyraServer
    branch: main
    plan: 1c-2g
    dockerfilePath: ./Dockerfile
    envVars:
      - fromGroup: veyra-shared
```

Useful shapes:

| `type` | Use it for | Notes |
|---|---|---|
| `web` | Anything with an HTTP port | Add `healthCheckPath` for zero-downtime deploys |
| `worker` | Long-running jobs, no HTTP | No health check field |
| `cron` | Scheduled runs | `schedule:` is required, in cron syntax |
| `pserv` | Private service, reachable only inside Render | Good for an internal relay |
| `keyvalue` | Redis-compatible store | `ipAllowList` is required |
| `web` + `runtime: static` | A static site | Needs `staticPublishPath` |

Postgres goes under a separate top-level `databases:` list, not in `services`. Definition order does not matter, but names must be unique across the whole file.

If two services should share configuration, put the variables in a top-level `envVarGroups:` block and reference it with `- fromGroup: <name>` in each service. One place to edit, applied everywhere.

## Removing a service

Deleting a block from `render.yaml` does **not** delete the service. Render keeps existing resources as a safety net against a bad revert ([Render Blueprints](https://render.com/docs/infrastructure-as-code)). To actually remove it:

1. Delete the block, push, let the sync finish.
2. Delete the now-unmanaged service in the dashboard.

Do it in that order. Deleting the service first and syncing second makes Render helpfully recreate it.

## Renaming a service

Because the name is the identity, an edit like `VeyraServer` → `VeyraServer-Prod` produces a brand-new service on a new URL. The old service keeps running and keeps billing.

If you genuinely want a rename: add the new block alongside the old, deploy, move DNS and references across, then remove the old block and delete the old service. If you only meant to change the display, leave the name alone.

## What cannot be changed in place

`type` and `region` are fixed when a service is created. To move the service to another region, or turn a web service into a worker, define a new service, cut over, then retire the old one.

Almost everything else — plan, image, Dockerfile path, health check, environment, scaling — is editable in place.

## Attaching a persistent disk

Render's filesystem is ephemeral. Veyra writes accounts and relay identities under `VEYRA_DATA_DIR`, which `Dockerfile.browser` sets to `/data`, so a disk mounted there survives deploys:

```yaml
    disk:
      name: veyra-data
      mountPath: /data
      sizeGB: 10
```

Two things to weigh: a disk ties the service to a single instance, and `MONGODB_URI` is the option Veyra is actually built around for durable state. Use the disk for a small self-hosted setup and Mongo when you want the data to outlive the instance entirely.

## Pointing a service at a different repo or branch

`repo:` and `branch:` are per service, so one Blueprint can drive several codebases ([Blueprint reference](https://render.com/docs/blueprint-spec)). A staging service on a feature branch is just a second block:

```yaml
  - type: web
    name: VeyraServer-Staging
    runtime: docker
    repo: https://github.com/HomekidChud/VeyraServer
    branch: staging
    plan: 1c-2g
```

Leave `branch:` out if you use preview environments, or every preview will build that fixed branch instead of the pull request's.

## Checking your work

The Blueprint page in the dashboard shows the pending change list before it applies anything. Read it: a surprise "will create" entry almost always means a renamed block, and a surprise "will delete" is worth stopping for.
