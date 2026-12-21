# Troubleshooting

When diagnosing a connection problem, start by opening the host's **World status** screen (**Esc → Invite friends**). Its **Direct connection (P2P)** section shows the active `Open routes`, `Backup relay` state, `NAT` type, `Router` (UPnP) status, `Last request`, and `Last hole punch` result.

## "Could not reach `<world>`."

- **Make sure the host is inside the world:** Hopline worlds are only reachable while the host is actively playing in that singleplayer world.
- **Ask for a fresh invite:** LAN ports, UPnP ports, STUN ports, public IPs, or the host's home relay can change between sessions. If the host copied the code before UPnP and P2P finished preparing, the status screen warns **"The invite changed: copy it again"** — copy it again and send the updated code.
- **Check `Last request` on the host:** if the host never sees a join request appear, check whether a firewall, VPN, or ISP is blocking both the host's relay and `ntfy.sh`.

## "This world only lets in players with an official (premium) Minecraft account."

The host has disabled non-premium accounts for this world. To allow friends with offline-mode/non-premium accounts:

1. On the host, press **Esc → Invite friends**.
2. Click the gear button (`⚙`) in the top-right corner (or run `/hopline settings`).
3. Under **This world**, toggle **Non-premium friends** to **allowed**.

## Router shows "no UPnP", "refused", or "no public IP (CGNAT)"

- **no UPnP / refused:** your router either does not support UPnP or has UPnP disabled. You can either enable UPnP in your router settings or ignore it — Hopline automatically falls back to direct P2P hole punching and encrypted relays.
- **no public IP (CGNAT):** your ISP uses carrier-grade NAT (or you are behind double NAT), so the router's WAN address is not publicly reachable. UPnP port forwarding cannot work under CGNAT; Hopline automatically skips UPnP and uses P2P or a relay instead.

## NAT shows "symmetric (difficult)" or hole punch fails

- A symmetric NAT assigns a different public UDP port for each remote destination, which makes UDP hole punching fail (`Last hole punch: failed` or `no answer`). Hopline automatically falls back to the encrypted relay so friends can still play.
- **Windows / local firewall:** if a local firewall blocks Java's UDP or LAN traffic, direct LAN and direct P2P connections may fail even on compatible NATs. Allow Minecraft's Java executable (`javaw.exe` / `java`) through your firewall on private networks.

## Backup relay is "connecting", "reconnecting", or "busy (...): slower"

- **`connecting` / `reconnecting`:** Hopline is trying to establish or restore its WebSocket connection to the relay. Check your internet connection or whether a VPN/corporate firewall is blocking WebSocket traffic.
- **`busy (...): slower`:** the active relay reported rate limiting (common on n0's public relays, which throttle near ~128 KB/s). Hopline automatically paces traffic down and clears the state after 20 seconds without new rate-limit notices.
- **Testing relay vs. direct paths:** a joining guest can pass `-Dhopline.p2p.relayOnly=true` in JVM arguments to bypass direct UDP and verify whether the relay path works on its own.
- **Relays disabled:** if `-Dhopline.relays=off` is set, both relay fallback and server-list online checks are turned off. Remove that flag unless you intentionally want direct-only connections.

## Conflicting mod warning on the title screen

Hopline displays a warning toast on the title screen if another mod that manages LAN/world sharing is installed:

- **Custom LAN** (`customlan`)
- **LAN World Plug-n-Play** (`mcwifipnp`)
- **World Host** (`world-host`)
- **Essential** (`essential-container`)

Running two mods that open worlds to other players can cause both to fight over the same LAN/server settings. Remove the other mod if you run into hosting issues.

## "This world is shared by another mod: use its invite."

This message appears when another mod using Hopline's hooks (such as PermaLAN) already manages the current world. Use that mod's invite button or command instead of Hopline's standalone **Invite friends** flow.

## Server list always shows "Host offline"

- Server-list status probes go through the relay embedded in the `hop1:` invite with a **4-second** timeout, and results are cached for **30 seconds**.
- If the host closed the world, switched to a different home relay on a new session, or relays are blocked/disabled, the entry shows **Host offline**. Wait 30 seconds or ask the host for a fresh invite if they are currently playing.

## Skins not loading or `/skin` errors

- Verify that **Skins**, **Automatic skins**, and **/skin for everyone** are enabled under **Hopline settings → This world**.
- Check common `/skin` validation rules:
  - URLs must start with `https://`.
  - Skin files must be valid **64×64** or **64×32** PNGs, **64 KB** or smaller.
  - There is a **10-second** cooldown between skin changes per player.
  - If Mojang returns a rate-limit error (HTTP 429), wait a short while and try again.

## Still stuck?

Check your `logs/latest.log` (Hopline automatically masks friend IP addresses and never logs invite codes or relay tokens) and ask for help on [Discord](https://discord.gg/bYCJXYBxtj) or open an issue on [GitHub](https://github.com/Gnevoo/hopline/issues).
