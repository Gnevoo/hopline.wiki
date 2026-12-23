# Comparison with similar mods

Several mods let friends join your singleplayer world without renting a server. This page says what each one does well, Hopline included, so you can pick the one that fits your group. Checked on **23 December 2026** against each project's own page, documentation or source code; if something is out of date, [tell me](https://github.com/Gnevoo/hopline/issues).

**In short:** going by their documentation and code, Hopline is the only one of these six that has all of this together: direct connections, a free relay when no direct path opens, both Simple Voice Chat and Plasmo Voice, and non-premium friends who keep their inventory. In exchange, every player needs the mod, and it covers fewer Minecraft versions.

| | **Hopline** | [e4mc](https://modrinth.com/mod/e4mc) | [Essential](https://modrinth.com/mod/essential) | [World Host](https://modrinth.com/mod/world-host) | [e4all](https://modrinth.com/mod/e4all) | [LAN World Plug-n-Play](https://modrinth.com/mod/mcwifipnp) |
|---|---|---|---|---|---|---|
| Direct connection | **LAN, UPnP and P2P** | P2P, when both players have the mod | P2P | UPnP | P2P | UPnP |
| Relay when no direct path opens | **Yes** | Yes | Yes | Yes | No | No |
| Route through Steam | **Yes**, with [Hopline Steam](https://github.com/Gnevoo/hopline-steam) | No | No | No | No | No |
| Simple Voice Chat | **Yes** | Not built in | Yes | Yes | Yes | Not documented |
| Plasmo Voice | **Yes** | Not built in | Yes | Not documented | Not documented | Not documented |
| Non-premium friends | **Yes**, each name keeps its inventory | Not built in | No, official accounts only | Not documented | Yes | Yes |
| Friends can join without the mod | No | **Yes** | No | **Yes**, by IP | No | **Yes** |
| Minecraft versions | 1.20.1, 1.21.1, 1.21.11, 26.1.2 to 26.4.1 | 1.17 to 26.3 | **1.8.9 to 26.4.1** | 1.16.1 to 1.21.5 | Lists 1.7.10, 1.8.9, 1.12.2 and 1.16.5 among others | 1.15.2 to 26.4.1 |
| License | MIT | MIT | Source available, not open source | MIT | MIT | Apache-2.0 |
| Track record | New (December 2026) | **28 million** Modrinth downloads | **51 million** Modrinth downloads | 1.6 million; last release April 2025 | 470,000; its 3.x versions are in beta | 7.7 million |

"Not built in" means its code has nothing for it, so you need another mod or your own setup. "Not documented" means its page does not say.

## Advantages and disadvantages

### Hopline
- **For:** tries LAN, UPnP and P2P before using a relay, and keeps trying to go back to a direct path; voice chat with no extra port; non-premium friends keep their inventory and can have a skin; you see each player's route and real ping; the server list shows whether the host is online.
- **Against:** everyone needs the mod (plus Fabric API and the Kotlin mod for the loader); fewer Minecraft versions than most; it is new, so it has been tested by fewer people. Voice chat has automated tests, but the in-game tests on each route are still pending.

### e4mc
- **For:** only the host installs it and friends join with a normal address, even from an unmodded game; very widely used; open source, relay included.
- **Against:** if a friend does not have the mod, everything goes through a relay; no voice chat tunnel and no option for non-premium players.

### Essential
- **For:** the most polished social side: friends list, chat, screenshots and cosmetics; supports both voice chat mods; covers the most popular versions since 1.8.9.
- **Against:** needs official accounts; its license does not allow reusing the code; it includes a paid cosmetics shop, which you may or may not want.

### World Host
- **For:** friends list, UPnP first and a relay after; friends without the mod can join by IP; Simple Voice Chat since 0.5.0.
- **Against:** no release since April 2025, so nothing newer than Minecraft 1.21.5.

### e4all
- **For:** a fork of e4mc with non-premium players, passwords, Simple Voice Chat, Android and old Minecraft versions.
- **Against:** it has no relay, so some networks cannot connect; both players need it; its author describes the 3.x versions as beta.

### LAN World Plug-n-Play
- **For:** simple, with many LAN options (port, online mode, whitelist, message of the day); friends do not need it.
- **Against:** it depends on UPnP: if the host's router does not allow it, you have to open a port yourself.

## Which one should I use?

- **A group that plays together often, with voice chat or non-premium friends:** Hopline.
- **Friends who do not want to install anything:** e4mc.
- **You want a friends list, chat and cosmetics inside the game:** Essential.
- **Minecraft 1.8.9, 1.12.2 or 1.16.5:** Essential or e4all. Hopline does not support them today.
- **A world that stays available when the host is away:** [PermaLAN](https://github.com/Gnevoo/permalan), which is built on Hopline.

Use only one of these at a time: Hopline warns you when another mod that opens your world is installed.

## Sources

- e4mc: [website](https://e4mc.link), [source code](https://github.com/vgskye/e4mc-minecraft-architectury) and [changelog](https://modrinth.com/mod/e4mc/changelog) (direct connections since 6.0.0).
- Essential: wiki pages on [hosting](https://essential.gg/wiki/start-hosting), [voice chat](https://essential.gg/wiki/voice-chat) and [general questions](https://essential.gg/wiki); [source code and license terms](https://github.com/EssentialGG/Essential).
- World Host: [source code](https://github.com/Gaming32/world-host) and [changelog](https://modrinth.com/mod/world-host/changelog).
- e4all: [Modrinth page](https://modrinth.com/mod/e4all).
- LAN World Plug-n-Play: [Modrinth page](https://modrinth.com/mod/mcwifipnp).
- Versions, dates and downloads: Modrinth, 23 December 2026.
