# Voice Chat

Since **1.1.0**, Hopline supports both **Simple Voice Chat** (`voicechat`) and **Plasmo Voice** (`plasmovoice`) across every route:

- **Same network (LAN):** works directly.
- **Tailscale:** works directly over the Tailscale network (the voice client dials the same host address the game joined). The host's firewall must allow the UDP port.
- **Router port mapping (UPnP):** Hopline maps a UDP port for every voice mod's port. Mapping is skipped if that external port is already taken.
- **Direct P2P and relay:** each voice mod gets its own channel of unreliable, end-to-end encrypted datagrams (up to 1,200 bytes) over the P2P session: channel `0` = Simple Voice Chat, channel `1` = Plasmo Voice. The host lists them in its P2P offer (`vc`); `voice` (the Simple Voice Chat port) stays for guests on Hopline 1.0.x. Since **1.1.2**, Simple Voice Chat needs no free port on the guest's computer: Hopline hands its packets straight to the session. For Plasmo Voice (and both mods before 1.1.2) the guest listens on `127.0.0.1` on the same port number and bridges packets; if that port is busy, voice for that mod is skipped (with a warning in the log) and the game connection is unaffected.
- **Add-on routes (e.g. Hopline Steam):** carry voice through `dev.hopline.api.transport.HoplineVoice` (`hostEndpoints(gamePort)`, `installedLocally(mod)`, `reportGuestBridge(mod, port, active)`).
- **World status screen:** the host's **World status** screen shows a **Voice** row listing the active voice mods and UDP ports.

> **Note:** voice is covered by automated tests, and both voice mods were checked to connect in game over P2P (Simple Voice Chat also over LAN). Relay, UPnP, Tailscale and Hopline Steam are still to be tested with two players. If something does not sound right, please [report it](https://github.com/Gnevoo/hopline/issues).

## Requirements

- The host and every guest who wants to talk need the **same voice mod** (Simple Voice Chat or Plasmo Voice). Guests without it can still play.
- Hopline 1.1.0 or newer on both sides (1.1.3 recommended). There is no extra port to open by hand.
- **Simple Voice Chat port:** uses the game's port number in a world opened to LAN, or a free one if another mod holds it (since 1.1.2).
- **Plasmo Voice port:** read from `config/plasmovoice/config.toml`, section `[host]`, key `port` (`0` or missing means the game's port, or a free one if another mod holds it, since 1.1.3). A port you set there is never changed.

## Troubleshooting

- **Create Aeronautics / Sable:** Sable takes the UDP port that voice chat wants on the host, so guests could not connect to voice (crossed-out icon next to the name). Fixed for Simple Voice Chat in **1.1.2**, and for Plasmo Voice and Hopline Steam in **1.1.3**. Whoever opens the world has to update; Simple Voice Chat must be 2.6.13 or newer. With an older version, set `disable_udp_pipeline = true` in the host's `config/sable-common.toml` and restart the game (moving structures may look a bit less smooth).
- **Port busy on the guest** (Plasmo Voice, or Hopline before 1.1.2): if the local UDP port on `127.0.0.1` is already in use, voice for that mod is skipped (a warning is logged) and the game connection is unaffected.
- **Router refused UPnP mapping:** if the router rejects the mapping or the external UDP port is already taken, Hopline skips the UPnP mapping for that port.
- **Host without Plasmo Voice:** before 1.1.3, a host whose world opened right after joining it could stay without voice until they ran `/vrc`.
- **Both mods on one port:** since 1.1.3 each mod gets its own port. Before that, or if both configs name the same port: if Simple Voice Chat and Plasmo Voice end up configured on the same UDP port, only Simple Voice Chat is carried and a warning is logged.
- **Firewall on Tailscale:** allow the voice mod's UDP port through the host's firewall so the guest's voice client can reach it over Tailscale.

## 1.0.x

In Hopline 1.0.x, only Simple Voice Chat was supported, and it was marked experimental.
