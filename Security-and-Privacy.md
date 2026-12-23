# Security and Privacy

## Trust model

Hopline is built for playing with **trusted friends**:

- **Anyone who has your `hop1:` invite code can try to join your world while you are hosting** (and can check whether you are online through the relay). Share invites only in private messages — never post them publicly or reveal them on streams or screenshots.
- **Hopline is not designed to hide your IP address.** For public servers or players you do not trust, rent a dedicated server.
- **Non-premium mode is allowed by default:** standalone Hopline sets `onlineMode = false` by default so non-premium friends can join. In offline mode, Minecraft does not verify player accounts with Mojang, so anyone with the invite could pick any username. If everyone in your group uses official Minecraft accounts, you can turn **Non-premium friends** off under **Hopline settings → This world**.

## What is visible to whom

| Party | What they can see | What they cannot see |
|---|---|---|
| **Host and joining friends (peers)** | Each other's IP addresses on direct routes (LAN, Tailscale, UPnP) and direct P2P hole punching; the host's gathered candidate addresses embedded in the `hop1:` invite. | The other side's private keys or Minecraft account tokens. |
| **Relays** (n0 public relays & Heroku relays) | Connecting client IP addresses, 32-byte relay endpoint IDs, packet sizes/timing, and encrypted payloads. | Plaintext Minecraft traffic, voice chat audio, join requests, presence pings, world names, or player names. |
| **`ntfy.sh`** *(or custom `hopline.ntfy.base`)* | The connecting IP address, a SHA-256-derived topic ID, and AES-256-GCM ciphertext. | Invite contents, candidate addresses, world names, or player names. |
| **STUN servers** (`stun.cloudflare.com:3478`, `stun.l.google.com:19302`) | Standard STUN binding requests from your UDP socket (your public IP and UDP port). | Any Minecraft, world, player, or invite information. |
| **Mojang skin servers** (`api.mojang.com`, `sessionserver.mojang.com`, `textures.minecraft.net`) | Username skin lookups initiated by the host when **Automatic skins** is enabled or when `/skin <name>` is used. *(If someone runs `/skin url <https link>`, the host contacts that HTTPS URL.)* | Invite codes or connection traffic. |
| **GitHub Releases** (`api.github.com`) | At most one `GET /repos/<Owner>/<Repo>/releases/latest` request per 24 hours with `User-Agent: Hopline/<version>` (from your IP address). | Any player data, world data, invite codes, or telemetry. |

## Encryption

- **Signaling and server-list presence:** P2P join requests, failure reports, and server-list online probes sent via relays or `ntfy.sh` are encrypted with **AES-256-GCM** using a key derived from the world's room UUID and the host's X25519 public key.
- **P2P and relayed session traffic:** all game TCP streams (over KCP) and voice chat UDP datagrams (Simple Voice Chat, Plasmo Voice) traversing direct P2P or a relay are encrypted end-to-end with **ChaCha20-Poly1305** AEAD (`SecureChannel`), using directional session keys derived from an **X25519** static + ephemeral handshake and **HKDF-SHA256**, with a 1024-packet replay protection window.
- **Direct TCP routes (`lan`, `tailscale`, `upnp`):** connect directly with vanilla Minecraft's TCP protocol (encrypted by Minecraft in online mode; unencrypted in offline mode).

## Log and UI privacy

- **Masked IP addresses in logs:** Hopline masks peer IP addresses before they reach Minecraft logs (`LogSafe`, `ConnectLogMask`, and connection/login log mixins):
  - Public IPv4 addresses are masked to their first two octets (`a.b.x.x`).
  - Public IPv6 addresses are masked to their first two hex groups.
  - Private LAN ranges are replaced with `lan`.
  - Loopback addresses remain unchanged (they only refer to the local P2P tunnel).
  - When joining a shared world over a direct route, vanilla's `"Connecting to <host>, <port>"` line is suppressed and replaced with a masked Hopline line so sharing `latest.log` for bug reports does not leak your friend's IP.
- **No secrets in logs:** invite codes, relay tokens, and session keys are never written to logs.
- **Masked invite UI:** invite boxes mask the code after `hop1:` with `*` by default (and stay permanently masked on the host's **World status** screen).

## Telemetry and update check

Hopline collects **no telemetry** and requires **no account**.

The only automatic background network request on startup is a daily check against GitHub Releases for newer versions of Hopline (and registered mods such as PermaLAN), cached for 24 hours in `<gameDir>/hopline/update-check.json`. You can turn it off in **Hopline settings → General → Update check**, or disable it at launch with `-Dhopline.updateCheck=false`.
