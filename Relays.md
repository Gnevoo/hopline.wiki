# Relays

Hopline uses relays compatible with the **iroh relay protocol** (`iroh-relay`) for two purposes:

1. Delivering encrypted P2P join requests and server-list online probes in milliseconds.
2. Carrying end-to-end encrypted game and voice traffic as a fallback whenever direct routes and UDP hole punching cannot connect (for example, behind symmetric NAT or strict firewalls).

Relays never see plaintext game traffic, join requests, or presence messages — everything is encrypted end-to-end before leaving your PC.

## Built-in relays

By default (when `hopline.relays` is not set), Hopline knows six relays:

- **n0's four public relays** (free, no account required, rate-limited around ~128 KB/s, no uptime guarantee):
  - Europe (`euc1`)
  - US East (`use1`)
  - US West (`usw1`)
  - Asia-Pacific (`aps1`)
- **Two always-on relays on Heroku** (no n0 public rate limit):
  - **Europe**
  - **US**

The Europe relay is donated by [Jesús Rodríguez (@Jelosus2)](https://github.com/Jelosus2). Thank you!

Because n0's public relays throttle traffic near ~128 KB/s, Hopline paces traffic conservatively on them (starting at 100 KB/s) and uses faster pacing (starting at 1,536 KB/s, backing off on congestion) on the built-in Heroku relays and on any custom relay you configure.

## How the home relay is chosen

When a host starts sharing a world, `RelayMap` probes all healthy relays in parallel:

1. **Keep-alive latency probe:** sends four consecutive `GET /ping` requests on the same HTTP connection (3-second timeout). The first request warms up DNS, TCP, and TLS and is only counted if no later round succeeds; otherwise the lowest latency of rounds 2–4 is used.
2. **Preferring own relays:** the built-in Heroku relays (or any custom relays you configure) are preferred over n0's public relays as long as the best own relay is at or below **600 ms**, or within **150 ms** of the fastest public relay. Otherwise, the fastest answering relay wins.
3. **Timezone tie-breaking:** within each group, near-ties (within `max(15 ms, 15%)` of the fastest relay) are broken in favor of the relay matching your PC's timezone region (`Europe/` and `Africa/` → Europe, `America/` → US, `Asia/`, `Australia/`, and `Pacific/` → Asia-Pacific).
4. **Cold-network retry & re-check:** if none of the own relays answered the first probe, the host retries once after 2 seconds. If an n0 relay was chosen initially (or no relay answered), the host performs a one-time re-check 45 seconds later and switches to an own relay only if no invite has been copied yet and no guest is currently using the relay.
5. **Handling denied relays:** if a relay rejects authentication (via an `AuthDenied` frame or HTTP 401/403), Hopline marks that relay unhealthy for **30 minutes** and automatically picks another home relay (up to 2 restarts per hosting session).

## Access token policy

The built-in Heroku relays require an access token that is compiled into Hopline's open-source code. **That token is public by design** — anyone can inspect it in the source repository; it exists only to stop casual drive-by abuse, not determined attackers. Hopline never prints relay tokens in logs.

Tokens are matched strictly by normalized origin (scheme, lowercase host, and effective port): a built-in token is only ever sent to the built-in relay that owns it, and a custom token in `hopline.relay.token` is only ever sent to the relay origins you list in `hopline.relays`.

## Using your own relay

You can point Hopline at any self-hosted or third-party `iroh-relay` server by adding JVM arguments in your Minecraft launcher:

```text
-Dhopline.relays=https://relay.example.org
-Dhopline.relay.token=your-access-token
```

- **`hopline.relays`**: comma-separated list of relay URLs (`https://...` or `wss://...`) that replaces the built-in list. Set `-Dhopline.relays=off` to disable relays completely (direct routes and `ntfy.sh` P2P signaling still work, but relay fallback and server-list online probes are disabled).
- **`hopline.relay.token`**: optional bearer token sent as `Authorization: Bearer` only to the origins listed in `hopline.relays`.
- **`hopline.relay.rateKBps`**: optional integer to override the relay pacing limit in KB/s.

Host and guests do not need identical `hopline.relays` settings to join through a host's public or tokenless custom relay because the host includes its home relay URL in the `hop1:` invite. However, if your custom relay requires a token, joining friends also need matching `hopline.relays` and `hopline.relay.token` arguments so Hopline knows it is allowed to send the token to that origin.
