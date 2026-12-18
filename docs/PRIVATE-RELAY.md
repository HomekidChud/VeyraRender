# Running your own private Veyra

If the hosted servers are down, or you would rather nothing leave from an address Veyra owns, you can run Veyra yourself. The server runs on your machine and a relay carries the browsing from your own connection, so the sites you visit see you and not a hosted instance.

This is the same relay that rescues a blocked page on the hosted service, used as the only way out rather than as a rescue.

## What you need

- Node 18 or newer.
- The [`VeyraServer`](https://github.com/HomekidChud/VeyraServer) repo, cloned locally.
- A Chrome-family browser on the same machine (Chrome, Chromium, Edge or Brave). The relay drives it over DevTools to clear security checks that a plain fetch cannot answer.
- About 10 minutes, most of it `npm install`.

## 1. Start a server of your own

```bash
git clone https://github.com/HomekidChud/VeyraServer.git
cd VeyraServer
npm install
```

Generate the two secrets it will not start without:

```bash
node scripts/generate-signup-key.js
```

That prints `VEYRA_AUTH_SECRET` and `VEYRA_SIGNUP_KEY`. Keep both; the auth secret must stay the same across restarts or every login is invalidated.

```bash
export VEYRA_AUTH_SECRET="<from the command above>"
export VEYRA_SIGNUP_KEY="<from the command above>"
export VEYRA_DATA_DIR="$PWD/data"
export VEYRA_RELAY_MODE=required
export BROWSER_ENABLED=false
npm start
```

The server listens on port 10000 by default. `BROWSER_ENABLED=false` keeps the hosted Chromium lane off, which is right here: with a relay connected the browser lane is disabled for the session anyway.

## 2. Make it relay-only

`VEYRA_RELAY_MODE=required` is the setting that makes this instance private in the meaningful sense: a session with no relay is refused, and browsing answers `503 DEVICE_RELAY_REQUIRED` instead of quietly leaving from your server's address.

The three modes, for reference:

| Mode | Behaviour |
|---|---|
| `only` (default) | A connected relay carries everything. If it stops polling, ordinary lanes resume, so a session is never bricked. |
| `required` | Same, but a session with no relay is refused. This is the private-only setting. |
| `fallback` | Relay handles refused hosts, everything else uses the ordinary lanes. |

While a relay is connected it is the only exit for that session. Nothing falls back to a direct fetch, a proxy, or a browser on the server, and no relayed response is cached or served from cache.

## 3. Point the browser at your server

Open Veyra, go to **Settings → System**, and choose your own server with the address `http://localhost:10000`. Then create an account, entering the `VEYRA_SIGNUP_KEY` from step 1 when asked.

If you ever want to come back to the hosted service, add `?server=hosted` to the address — that works even from the recovery screen.

## 4. Pair the relay

In Veyra, open **Settings → Veyra VPN → Veyra Relay** and use **Copy command**. It carries this session's code and secret, which is why both flags are required:

```bash
node relay/veyra-relay.js --code <CODE> --secret <SECRET>
```

Useful flags: `--browser-window` runs the driven browser visibly instead of headless, `--no-browser` turns the browser half off entirely, and `VEYRA_RELAY_CHROME` points at a specific browser binary. The relay has no dependencies and prints a pairing link you can open on another computer to run the same relay there.

Nothing runs in the background once it exits, and stopping it is the fastest way to end the relay.

## 5. Check it worked

- `http://localhost:10000/health` returns JSON with `"ok": true` and `"api": "veyra"`.
- The relay window reports that it is connected, and `/api/relay/status` on your server agrees.
- Load a page. It should come back through your connection.

## Things that surprise people

- **The crawler and page accelerator are off for a relay-only session.** `POST /api/open` answers `state: "disabled"` with `relayOnly: true`. That is deliberate: a crawl from your server would put its address in front of a site the relay is meant to be fronting.
- **The relay outlives sessions.** It is tied to your account, not one browsing session, so it keeps answering across reloads, new sessions and server restarts until you stop it or revoke it with `POST /api/relay/revoke`.
- **Keep `VEYRA_DATA_DIR`.** It holds `users.json` and `relay-identities.json`. Lose it and the identity behind the relay code goes with it, and a running relay stops.
- **Two refusal codes, two meanings.** `402 RELAY_PAYWALL` means the server's plan check said no — on your own instance that check is yours, not a subscription. `410 RELAY_SESSION_GONE` means the session behind the code ended; the relay says so, waits, and picks up again when a session returns.

## When this is the wrong tool

If you only need to get past one stubborn site while the hosted service is up, pair the relay to the hosted session instead — that is the normal flow, and it leaves everything else on the hosted lanes. Running your own server is for when you want the whole instance, and the browsing with it, under your own roof.
