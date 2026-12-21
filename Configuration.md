# Configuration

Most players do not need to change any configuration. When you do want to adjust settings, Hopline exposes in-game toggles for common options and JVM system properties for advanced network setups and testing.

## In-game settings

Open settings from the gear button (`⚙`) in the top-right corner of the **World status** screen (**Esc → Invite friends**), or by typing `/hopline settings` in chat.

### General

Saved in `<gameDir>/hopline/update-check.json`:

| Setting | Default | Description |
|---|---|---|
| **Update check** | On | Once every 24 hours, checks GitHub Releases for a newer version of Hopline (and any mod registered with Hopline's update checker, such as PermaLAN). Locked off when `-Dhopline.updateCheck=false` is passed. |

### This world

Shown while you are hosting a singleplayer world shared directly by Hopline. Saved in `<world>/hopline/settings.json`:

| Setting | JSON key | Default | Description |
|---|---|---|---|
| **Non-premium friends** | `onlineMode` *(inverted)* | Allowed (`onlineMode: false`) | Lets players without an official Minecraft account join; each player name keeps its own stable UUID and inventory. |
| **Skins** | `skinsEnabled` | On (`true`) | Enables or disables Hopline's custom skin system in this world. |
| **Automatic skins** | `autoSkins` | On (`true`) | Automatically fetches each premium username's official Mojang skin when they join. |
| **/skin for everyone** | `customSkinCommands` | On (`true`) | Allows any player to change their own skin with `/skin`; when Off, only the host and admins can use it. |

*(The `settings.json` file also contains `passwordsEnabled`, which defaults to `false` in standalone Hopline; player passwords are enabled from PermaLAN's world settings UI.)*

### On Forge 1.20.1

Forge 1.20.1 has no configuration phase, so the password check happens right after the guest joins the world. Until they answer, the guest is frozen (cannot move, interact, chat or use commands) and cannot be hurt, and is kicked after 60 seconds without an answer. The password screen opens once the world has loaded.

## JVM system properties

Add these to your Minecraft launcher's JVM arguments (`-Dname=value`). None is required for normal play; Hopline logs when a transport or network override takes effect.

| Property | Default | Effect |
|---|---|---|
| `-Dhopline.transports=<list>` | Unset *(all known: `lan`, `tailscale`, `upnp`, `p2p`, plus add-on types)* | Comma-separated list of transport types a **joining guest** is allowed to try (for example, `upnp,p2p`). Add-on route types registered via the Transport API are allowed too; guests keep a transport type from an invite only if it is built in or registered by an installed add-on. |
| `-Dhopline.host.transports=<list>` | Unset *(all discovered)* | Comma-separated list of non-P2P transport types a **host** publishes (`lan`, `tailscale`, `upnp`). |
| `-Dhopline.ntfy.base=<url>` | `https://ntfy.sh` | Custom `ntfy` server base URL used for encrypted P2P signaling. Set to an empty value to disable `ntfy` signaling. |
| `-Dhopline.relays=<urls\|off>` | Unset *(4 n0 public relays + 2 Heroku relays)* | Comma-separated list of `iroh-relay` URLs to use instead of the built-in relays, or `off` to disable relays completely. |
| `-Dhopline.relay.token=<token>` | Unset | Bearer access token sent only to the relay origins listed in `hopline.relays`. |
| `-Dhopline.relay.rateKBps=<int>` | Unset *(100 KB/s on n0, 1536 KB/s on own/custom relays)* | Overrides the relay token-bucket pacing rate in KB/s. |
| `-Dhopline.p2p.relayOnly=true` | `false` | Forces a joining guest to skip all direct UDP candidates and connect only through the relay (useful for testing). |
| `-Dhopline.updateCheck=false` | Enabled *(any value other than `false`)* | Disables the daily GitHub Releases update check and locks the in-game toggle off. |
| `-Dhopline.updateCheck.apiBase=<url>` | `https://api.github.com` | Overrides the GitHub API base URL used by the update checker. |

### Legacy property aliases

The older PermaLAN 1.2.x names `-Dpermalan.transports`, `-Dpermalan.host.transports`, and `-Dpermalan.ntfy.base` still work as fallbacks when the corresponding `hopline.*` property is unset, logging a deprecation warning once per launch.

## Voice chat

- **Simple Voice Chat** (`voicechat`) uses the game's port number in a world opened to LAN.
- **Plasmo Voice** (`plasmovoice`) uses the port configured in `config/plasmovoice/config.toml` under section `[host]`, key `port`. A value of `0` or a missing key uses the game's port.
- If both mods end up on the same UDP port, only Simple Voice Chat is carried and a warning is logged.

## Local files created by Hopline

| Path | Purpose |
|---|---|
| `<gameDir>/hopline/update-check.json` | Update check toggle, 24-hour release cache, and dismissed versions. |
| `<gameDir>/hopline/p2p-key` | Host static X25519 keypair (64 bytes, private permissions applied where supported). |
| `<gameDir>/hopline/relay-key` | Host Ed25519 relay identity key. |
| `<gameDir>/hopline/keys/<worldKey>.json` | Saved player password keys (for worlds with passwords enabled via PermaLAN). |
| `<world>/hopline.json` | Persistent room UUID for that singleplayer world. |
| `<world>/hopline/settings.json` | Per-world join and skin policy. |
| `<world>/hopline/identities.json` | Per-world stable player UUID registry. |
| `<world>/hopline/skins.json` and `skins/<sha256>.png` | Per-world custom skin index and PNG blobs. |
