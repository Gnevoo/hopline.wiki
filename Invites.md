# Invites

Hopline connects friends with a single self-contained invite code that begins with `hop1:` (for example, `hop1:<encoded-payload>`).

## What an invite contains

An invite is a URL-safe Base64 string encoding a small compressed JSON payload (raw DEFLATE in the current format 2; legacy uncompressed format 1 is also accepted). It contains:

- **Format version** and **world name** (truncated to at most 64 characters).
- **World room UUID:** a randomly generated ID persisted in `<world>/hopline.json` that identifies the world's signaling channel.
- **Host transport list** (up to 16 entries):
  - Direct network addresses discovered by the host (LAN, Tailscale, and/or UPnP external address and port, when available).
  - A **P2P offer** containing the host's static X25519 public key, gathered P2P candidate endpoints (IPv6, STUN, UPnP, LAN), the host's home relay URL and 32-byte relay endpoint ID, and the host's Simple Voice Chat UDP port (if installed).

### What an invite does NOT contain

- No Minecraft or Microsoft account credentials or tokens.
- No private keys (the host's X25519 private key and relay signing key stay on the host's PC).
- No relay access tokens.
- No cloud storage credentials or world passwords.

## Masking in the UI

Because anyone holding an active invite code can try to join your world while you host (and the code contains connection addresses), Hopline hides it on screen:

- On the host's **World status** screen, the code is always masked after `hop1:` with `*` so it cannot be leaked accidentally on streams or screenshots; use **Copy invite** to put the full code on your clipboard.
- On the guest's **Direct Connection** and **Add Server / Edit Server** screens, the address box accepts up to 4,096 characters, masks everything after `hop1:` with `*`, and provides a **Show / Hide** button beside the box. If you paste an invite after leftover text, Hopline automatically trims the box down to the `hop1:` code.

## How long an invite stays valid

There is no fixed expiration timer inside a `hop1:` code, and Hopline reuses the same room ID (`<world>/hopline.json`) and host keys across sessions. In practice, however:

- The world is **only reachable while the host is currently playing and sharing it**.
- Direct LAN ports, UPnP ports, public IP addresses, STUN-mapped UDP ports, or the selected home relay can change when the host restarts the world, switches networks, or reconnects.
- Once you copy an invite that includes a P2P offer during a session, Hopline stops switching its home relay for the rest of that session so the handed-out code stays usable.
- If the invite changes while you are hosting (for example, because UPnP or P2P finished after an earlier copy), the status screen displays **"The invite changed: copy it again"**. If a friend's saved invite fails to connect while you are online, send them a freshly copied code.

## Revoking or regenerating an invite

Hopline 1.0.0 does not include a dedicated in-game "Revoke invite" button.

- **Stop accepting connections immediately:** leave/close the singleplayer world.
- **Permanently invalidate old invites for a world:**
  1. Close the world so hosting stops.
  2. Delete `<world>/hopline.json` inside that world's save folder. The next time you share the world, Hopline generates a brand-new room UUID, which changes the signaling topic and encryption key so old invites can no longer signal or probe the host.
  3. Optionally, also delete `<gameDir>/hopline/p2p-key` and `<gameDir>/hopline/relay-key` to regenerate the host's X25519 and relay identities (note that those two key files are shared across all singleplayer worlds on that Minecraft installation).

## Server-list entries and online status

Saving a `hop1:` code with **Multiplayer → Add Server** turns it into a normal-looking server list entry:

- **Automatic naming:** if you leave the default server name (`Minecraft Server` or `hop1`), Hopline automatically fills in the world's name from the invite.
- **Online/offline status and real ping (`PresenceProbe`):** when the Multiplayer screen refreshes, Hopline sends an AES-256-GCM encrypted presence ping (carrying a random 16-byte nonce) to the host through the relay listed in the invite (4-second timeout). If the host is online, it replies with an encrypted acknowledgement (rate-limited on the host to 3 replies per source every 10 seconds, and 30 replies globally per minute).
  - **Host online:** displays `Hopline invite · host online` along with the measured round-trip ping in milliseconds.
  - **Host offline:** displays `Host offline` if the host does not respond within 4 seconds or the relay denies the request.
  - **Invite without a relay:** displays `Hopline invite · joinable while the host is playing`.
- **30-second cache (`PresenceCache`):** presence results are cached in memory for 30 seconds per invite (up to 64 entries, sharing one in-flight probe if multiple refreshes overlap) so redrawing the server list does not repeatedly ping the relay.
