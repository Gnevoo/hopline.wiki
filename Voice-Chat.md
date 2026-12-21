# Voice Chat

## Status in 1.0.0

In Hopline 1.0.0, **Simple Voice Chat** (`voicechat`) support is **experimental**:

- **Same network (LAN):** Simple Voice Chat works directly on the LAN port it binds when the world is opened to LAN.
- **Router port mapping (UPnP):** when Hopline detects Simple Voice Chat on the host, it automatically requests a UPnP **UDP** port mapping for the voice server's port (in a LAN-opened world, Simple Voice Chat uses the same port number as the game's TCP port). If that external UDP port is already taken on the router, Hopline skips the UPnP voice mapping and leaves voice traffic to the P2P bridge.
- **P2P (direct UDP and relay):** when Simple Voice Chat is installed on both host and guest, the host advertises its voice UDP port in the P2P offer (`HostOffer.voice`) and starts a local UDP bridge (`HostVoiceBridge`). On the guest side, `GuestVoiceBridge` listens on that same UDP port on the loopback interface and forwards voice UDP packets between the guest's voice client and the host's voice server as **unreliable, end-to-end encrypted datagrams** (up to 1,200 bytes per datagram) over the active P2P `SecureChannel`.
  - If the guest's local UDP port is already in use by another process, the guest voice bridge logs a warning and voice chat stays unavailable for that session.

> **Note:** Simple Voice Chat over direct P2P and relay has not yet been fully verified across all in-game scenarios, which is why it is marked experimental in 1.0.0. **Plasmo Voice** is not yet detected or bridged over P2P/relay in 1.0.0.

## Planned for 1.1.0

According to the Hopline roadmap, version **1.1.0** targets full, in-game verified support for both **Simple Voice Chat** and **Plasmo Voice** across every transport Hopline offers (LAN, Tailscale, UPnP, direct P2P, relay, and Steam once that transport exists):

- Detect Plasmo Voice's server-side UDP port from its configuration alongside Simple Voice Chat.
- Carry Plasmo Voice UDP traffic over the P2P and relay tunnel.
- Display voice chat status for both mods on the **World status** screen.
