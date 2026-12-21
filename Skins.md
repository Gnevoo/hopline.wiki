# Skins

Hopline includes a built-in per-world skin system so both premium and non-premium (offline-mode) players can display skins in shared worlds. Skins are stored alongside the world in `<world>/hopline/` (`skins.json` and immutable PNG files in `skins/<sha256>.png`) and synced automatically to everyone in the session.

## How skins load

- **Automatic premium skins (default: On):** when a player joins — or when hosting starts for players already in the world — Hopline checks whether they have a saved custom skin in the world. If not, the host queries Mojang's official API (`api.mojang.com`, `sessionserver.mojang.com`, and `textures.minecraft.net`) for that player's username, downloads their skin (preserving `slim` or `classic` arm model), caches it in memory for the session (and for 1 hour in the fetcher), and broadcasts it to all connected players.
- **Non-premium launchers and offline-mode players:** Hopline constructs Mojang API URLs at runtime so non-premium launchers using `authlib-injector` do not redirect skin lookups to a local proxy. As a result, premium players keep their official skins even when the host uses a non-premium launcher. If a non-premium player's username matches an existing Mojang account and automatic skins are on, that account's skin loads automatically; otherwise they keep the default skin until they set one with `/skin`.
- **Saved custom skins:** skins set via `/skin` are saved in `<world>/hopline/` and restored automatically whenever the player rejoins that world.

## Skin commands

| Command | What it does |
|---|---|
| `/skin` | Shows usage help in chat. |
| `/skin <premium name>` | Fetches and applies the official Mojang skin of that Minecraft username (`A-Z`, `a-z`, `0-9`, `_`, 1–16 characters). |
| `/skin url <https link> [slim\|classic]` | Downloads and applies a PNG skin from an `https://` URL. Defaults to `classic` if no model is given. |
| `/skin reset` | Removes your saved custom skin from this world. |
| `/skin set <player> <name>` | Changes an online player's skin to the Mojang skin of `<name>`. Changing another player's skin requires being the world host or having operator/admin permissions. |

### Limits and validation

- **Image format:** valid PNG file, **64×64** or **64×32** pixels, maximum **64 KB**.
- **URLs:** `/skin url` only accepts `https://` links.
- **Cooldown:** players must wait **10 seconds** between skin changes.
- **Timeouts & rate limits:** HTTP downloads time out after **5 seconds**. If Mojang responds with HTTP 429, Hopline tells you that lookups are temporarily rate-limited.

## World skin settings

The host can configure skins per world under **Esc → Invite friends → `⚙` (Settings) → This world** (or `/hopline settings`), stored in `<world>/hopline/settings.json`:

- **Skins** *(default: On)* — enables or disables custom skins in the world. Turning it off clears synced skins for online players.
- **Automatic skins** *(default: On)* — automatically loads official Mojang skins by username when players join.
- **/skin for everyone** *(default: On)* — lets all players use `/skin` on themselves. When Off, only the world host and admins can use `/skin`.
