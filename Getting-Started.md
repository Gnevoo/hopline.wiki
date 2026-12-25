# Getting Started

Hopline works on the client side with Minecraft's vanilla integrated server. Both the host and every joining friend need Hopline installed (plus matching gameplay mods, if the world uses any).

## Supported versions and loaders

| Minecraft | Fabric | NeoForge | Forge | Java |
|---|---|---|---|---|
| 1.20.1 *(1.20–1.20.1)* | Yes | — | Yes | Java 17 |
| 1.21.1 *(1.21–1.21.1)* | Yes | Yes | — | Java 21 |
| 1.21.11 | Yes | Yes | — | Java 21 |
| 26.1.2 | Yes | Yes | — | Java 25 |
| 26.2 | Yes | Yes | — | Java 25 |
| 26.3 | Yes | Yes | — | Java 25 |
| 26.4.1 | Yes | Yes (NeoForge beta) | — | Java 25 |

*(Your Minecraft launcher usually provides the required Java runtime automatically.)*

### Required dependencies

- **Fabric:** [Fabric API](https://modrinth.com/mod/fabric-api) and [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin).
- **NeoForge:** [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge).
- **Forge (1.20.1):** [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge) 4.13.0 or newer.

## 1. Install Hopline

1. Install **Fabric**, **NeoForge**, or **Forge** (1.20.1 only) for one of the supported Minecraft versions above.
2. Download the matching dependencies for your loader and Minecraft version and put them in your Minecraft `mods` folder.
3. Download Hopline from [Modrinth](https://modrinth.com/mod/hopline), [CurseForge](https://www.curseforge.com/minecraft/mc-mods/hopline), or [GitHub Releases](https://github.com/Gnevoo/hopline/releases) and place the `.jar` in your `mods` folder.

Every friend who wants to join must install Hopline and its dependencies too.

## 2. Host a world

1. Open any singleplayer world.
2. Press **Esc → Invite friends** (or type `/hopline invite` in chat).
   - Hopline opens the world to LAN automatically if it is not already open and displays the **World status** screen.
3. Wait a moment for the route checks (**Same network (LAN)**, **Router (UPnP)**, and **Internet (P2P / relay)**) to finish. Once UPnP and P2P finish preparing, Hopline automatically copies the `hop1:` invite code to your clipboard. You can also click **Copy invite** at any time.
4. Send the invite code to your friends through a private message (do not share it publicly or show it on streams).

While you host, the **World status** screen shows active routes, relay/NAT/router diagnostics, and connected players with their route and ping. Click the gear button (`⚙`) in the top-right corner — or run `/hopline settings` — to configure world options such as **Non-premium friends** and [Skins](Skins).

Your world stays joinable only while you remain in it. When you save and quit, hosting stops.

## 3. Join as a friend

1. Open **Multiplayer**.
2. Choose **Direct Connection** to join once, or **Add Server** to save the world in your server list.
3. Paste the `hop1:` invite code into the server address box.
   - Hopline automatically strips stray text before `hop1:` and masks the code with `*` so it stays hidden on screen. A **Show / Hide** button beside the box lets you reveal it if needed.
   - If you use **Add Server** and leave the default server name, Hopline automatically names the entry after the world.
4. Click **Join Server** (or double-click the saved server entry).

When saved in the server list, Hopline checks through the relay whether the host is online and displays the round-trip ping. See [Invites](Invites) for details.

## Useful in-game commands

- `/hopline invite` — starts sharing the current singleplayer world and opens the **World status** screen.
- `/hopline settings` — opens **Hopline settings**.
- `/ping`, `/ping <player>`, `/ping all` — measures live round-trip latency to the host (unlike Minecraft's slow moving average).
- `/skin` — manages custom skins in the world. See [Skins](Skins).

## Next steps

- [How It Works](How-It-Works) · [Invites](Invites) · [Relays](Relays) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting)
