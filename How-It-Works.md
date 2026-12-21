# How It Works

When a host shares a world, Hopline gathers every available way to reach it and embeds those transports into a `hop1:` invite. When a friend joins, Hopline automatically tries the fastest routes first and falls back to slower ones only when needed.

```mermaid
flowchart TD
    A["Friend joins with hop1: invite"] --> B["Phase 1: Direct TCP probes in parallel<br/>(UPnP, Tailscale, LAN — 2.5 s wait)"]
    B -->|Answered| C["Direct Minecraft TCP connection"]
    B -->|No answer| D["Phase 2: P2P session (15 s timeout)<br/>Encrypted join request via relay & ntfy.sh"]
    D --> E["UDP hole punching + Relay path<br/>Whichever answers first establishes SecureChannel"]
    E -->|Direct UDP works| F["Direct P2P (KCP + ChaCha20-Poly1305)"]
    E -->|Blocked / Symmetric NAT| G["Encrypted Relay (KCP + ChaCha20-Poly1305)"]
    G -. "Re-punches every 60 s" .-> F
    F -. "Fallback after 6.5 s silence" .-> G
```

## Route discovery and selection order

### On the host

When hosting starts, Hopline opens the integrated server to LAN and starts two discovery tracks:

1. **Direct TCP transports (`HostTransports`):**
   - **LAN:** enumerates active non-loopback network interfaces and publishes up to 3 site-local IPv4 addresses, skipping common virtual/container adapters (VMware, VirtualBox, Hyper-V/vEthernet, Docker, WSL).
   - **Tailscale:** detects active Tailscale interfaces if installed and publishes their address.
   - **UPnP:** sends SSDP discovery queries for an Internet Gateway Device, requests a TCP port mapping (trying up to 5 ports on port conflict), and verifies that the router's external IPv4 address is publicly routable (rejecting CGNAT / double NAT). If Simple Voice Chat is installed, Hopline also requests a matching UPnP UDP mapping for the voice port.
   - Direct transports are ordered by host preference: `upnp`, then `tailscale`, then `lan`.
2. **P2P and relay (`P2pHost`):**
   - Opens a local UDP socket (`P2pEngine`), attempts a UPnP UDP mapping for it, enumerates non-virtual local addresses (up to 1 global IPv6 and 2 IPv4 addresses, default-route first), and queries public STUN servers (`stun.cloudflare.com:3478` and `stun.l.google.com:19302`) to discover the public NAT-mapped UDP address and check whether NAT mapping is consistent or symmetric.
   - Sends periodic STUN keepalives every 15 seconds so carrier-grade NATs do not drop the idle UDP mapping before friends join.
   - Subscribes to an encrypted topic on `ntfy.sh` (or custom `hopline.ntfy.base`) and connects to the lowest-latency home relay (using the iroh relay protocol).
   - Publishes a `p2p` transport offer containing the host's static X25519 public key, gathered candidates (IPv6 ordered first), home relay URL and relay endpoint ID, and optional Simple Voice Chat UDP port.

### On the joining friend

`TransportConnector` tries the transports listed in the invite in two main phases:

1. **Phase 1 — Direct TCP paths (`lan`, `tailscale`, `upnp`):**
   - All direct transports are probed with TCP connects **in parallel** (up to 2.5 seconds overall wait, 3 seconds per-socket connect timeout).
   - If one or more direct transports answer, Hopline picks the first responding one in the host's preference order and connects Minecraft straight to it — no P2P tunnel overhead.
2. **Phase 2 — Direct P2P with UDP hole punching and encrypted relay fallback (`P2pClient`):**
   - If no direct TCP path answers within 2.5 seconds, Hopline starts a P2P client (15-second connect timeout in standalone Hopline).
   - The guest gathers its own local and STUN candidates, connects to the host's home relay, and sends an encrypted join request (`ClientRequest`) through both the relay (arrives in milliseconds) and `ntfy.sh`.
   - Both sides run simultaneous UDP hole punching across candidates (IPv6 first, then STUN, UPnP, and LAN) using HMAC-SHA256 authenticated `PROBE` / `PROBE_ACK` packets: fast bursts every 25 ms for the first 3 seconds, then every 200 ms.
   - The home relay is added as a candidate path alongside direct UDP candidates. Whichever path answers first completes the handshake and starts the session.
   - **Automatic upgrade and fallback:** If a session starts over the relay, `P2pEngine` retries direct hole punching for a 5-second window every 60 seconds and transparently switches to direct P2P as soon as a direct probe succeeds. Conversely, if a direct P2P path goes silent for 6.5 seconds while a relay fallback is available (checked with 2-second keepalives), the session falls back to the relay without dropping the player.
   - Once established, `P2pClient` opens a local loopback TCP proxy (`TCP_NODELAY` enabled) and hands that local address to Minecraft. Game TCP traffic is multiplexed into reliable **KCP** streams carried inside the encrypted channel. Simple Voice Chat UDP traffic is bridged as unreliable encrypted datagrams over the same channel.

## What is encrypted end-to-end

- **P2P signaling and presence checks:** Join requests, failure reports, and server-list online probes sent through relays or `ntfy.sh` are encrypted with **AES-256-GCM** using a 32-byte key derived (via SHA-256) from the world's room ID and the host's X25519 public key. Relays and `ntfy.sh` only see opaque ciphertext.
- **All P2P and relayed session traffic:** Every KCP game stream and voice datagram sent over direct P2P or through a relay is encrypted inside `SecureChannel` using **ChaCha20-Poly1305** AEAD with a 1024-packet sliding replay window. Directional 32-byte send/receive keys are derived via an **X25519** handshake (combining the host's static key and fresh ephemeral keys from both sides) and **HKDF-SHA256** bound to a random 16-byte session token.
- **Direct TCP routes (`lan`, `tailscale`, `upnp`):** Handed straight to vanilla Minecraft's TCP client. When the world requires premium accounts, Minecraft uses its standard protocol encryption; when non-premium friends are allowed, Minecraft's offline-mode protocol is unencrypted.

## Timeouts in code

| Operation | Timeout / Interval | Source |
|---|---|---|
| Direct TCP probe batch wait | 2.5 s | `TransportConnector` |
| Individual TCP connect probe | 3 s | `TransportConnector` |
| UPnP SSDP discovery | 3 s (9.5 s max total, 2 s per HTTP/SOAP call) | `UpnpClient` |
| Host P2P UDP UPnP setup | 6 s | `P2pHost` |
| STUN query | 1.5 s | `Stun` |
| Host STUN NAT keepalive | Every 15 s | `P2pHost` |
| Relay latency probe | 3 s (4 rounds on keep-alive HTTP) | `RelayMap` |
| Relay WebSocket connect / handshake | 10 s connect, 10 s handshake | `RelayClient` |
| Guest P2P connect timeout | 15 s *(60 s with Apps Script cloud store)* | `TransportConnector` / `P2pClient` |
| Guest relay connect wait for signaling | 5 s | `P2pClient` |
| `ntfy.sh` connect / publish timeout | 5 s | `NtfySignal` |
| Hole punching duration | Up to 70 s (client) / 20 s (host); fast 25 ms for 3 s, then 200 ms | `P2pEngine` |
| Pre-handshake session timeout | 75 s | `P2pEngine` |
| Established dead-session timeout | 45 s | `P2pEngine` |
| Direct-path silence before relay fallback | 6.5 s (with 2 s keepalives when relay is attached) | `P2pEngine` |
| Direct re-punch while on relay | 5 s window every 60 s | `P2pEngine` |
| Host stop drain (flush disconnect packets) | 1.5 s | `P2pHost` |
| Server-list presence probe | 4 s (cached 30 s) | `PresenceProbe` / `PresenceCache` |
| Live `/ping` command wait | 5 s | `LivePing` |
