# Voice Chat

Since **1.1.0**, Hopline supports both **Simple Voice Chat** (`voicechat`) and **Plasmo Voice** (`plasmovoice`) across every route:

- **Same network (LAN):** works directly.
- **Tailscale:** works directly over the Tailscale network (the voice client dials the same host address the game joined). The host's firewall must allow the UDP port.
- **Router port mapping (UPnP):** Hopline maps a UDP port for every voice mod's port. Mapping is skipped if that external port is already taken.
- **Direct P2P and relay:** each voice mod gets its own channel of unreliable, end-to-end encrypted datagrams (up to 1,200 bytes) over the P2P session: channel `0` = Simple Voice Chat, channel `1` = Plasmo Voice. The host lists them in its P2P offer (`vc`); `voice` (the Simple Voice Chat port) stays for guests on Hopline 1.0.x. The guest listens on `127.0.0.1` on the same port number and bridges packets; if that port is busy, voice for that mod is skipped (with a warning in the log) and the game connection is unaffected.
- **Add-on routes (e.g. Hopline Steam):** carry voice through `dev.hopline.api.transport.HoplineVoice` (`hostEndpoints(gamePort)`, `installedLocally(mod)`, `reportGuestBridge(mod, port, active)`).
- **World status screen:** the host's **World status** screen shows a **Voice** row listing the active voice mods and UDP ports.

> **Note:** voice is covered by automated tests; two-player tests in game are still pending on each route. If something does not sound right, please [report it](https://github.com/Gnevoo/hopline/issues).

## Requirements

- The host and every guest who wants to talk need the **same voice mod** (Simple Voice Chat or Plasmo Voice). Guests without it can still play.
- Hopline 1.1.0 or newer on both sides. There is no extra port to open by hand.
- **Simple Voice Chat port:** uses the game's port number in a world opened to LAN.
- **Plasmo Voice port:** read from `config/plasmovoice/config.toml`, section `[host]`, key `port` (`0` or missing means the game's port).

## Troubleshooting

- **Port busy on the guest:** if the local UDP port on `127.0.0.1` is already in use, voice for that mod is skipped (a warning is logged) and the game connection is unaffected.
- **Router refused UPnP mapping:** if the router rejects the mapping or the external UDP port is already taken, Hopline skips the UPnP mapping for that port.
- **Both mods on one port:** if Simple Voice Chat and Plasmo Voice end up configured on the same UDP port, only Simple Voice Chat is carried and a warning is logged.
- **Firewall on Tailscale:** allow the voice mod's UDP port through the host's firewall so the guest's voice client can reach it over Tailscale.

## 1.0.x

In Hopline 1.0.x, only Simple Voice Chat was supported, and it was marked experimental.
