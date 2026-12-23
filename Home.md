# Hopline

**Hopline** is a client-side Minecraft connection mod for **Fabric**, **NeoForge**, and **Forge** (1.20.1 only) (Minecraft Java Edition 1.20.1 to 26.4.1) that lets you play your singleplayer world with friends using a single invite code. There are no accounts to create, no port forwarding to configure, and no server to rent.

When you open your world and click **Invite friends**, Hopline generates an invite code starting with `hop1:` and automatically picks the fastest route for your friends to connect — same LAN, UPnP port mapping, direct peer-to-peer with UDP hole punching, or an end-to-end encrypted relay fallback.

## Who Hopline is for

Hopline is designed for playing with **trusted friends**:

- **Both the host and joining friends need Hopline installed** (along with any gameplay mods the world uses). It is client-side only and runs on top of Minecraft's vanilla integrated server.
- **The world is only reachable while the host is playing.** Closing the world stops hosting immediately.
- **It is not designed to hide your IP address.** Direct routes and direct P2P hole punching connect players directly to each other, so peers can see each other's IP addresses. If you want to run a public server or play with people you do not trust, rent a dedicated server instead. See [Security and Privacy](Security-and-Privacy).

## Related mods

- **[PermaLAN](https://github.com/Gnevoo/permalan)** builds on Hopline to make worlds permanent: the world is stored in the players' own cloud and hosted by whoever is online, with automatic handoff when the host leaves. PermaLAN 1.3.0+ requires Hopline as a separate mod (similar to the Kotlin language adapter), so PermaLAN players install both. Use Hopline on its own when you only want to play together while the host is online.
- **[Hopline Steam](https://github.com/Gnevoo/hopline-steam)** is an optional add-on that adds a route through Steam's network (voice chat included) for when no direct path opens. See the [Hopline Steam wiki](https://github.com/Gnevoo/hopline-steam/wiki).

## Wiki pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Supported versions, dependencies, and how to host or join a world |
| [How It Works](How-It-Works) | Route discovery order, P2P hole punching, encryption, and timeouts |
| [Invites](Invites) | What `hop1:` invites contain, validity, regeneration, and server-list status |
| [Relays](Relays) | Built-in relays, latency selection, access tokens, and hosting your own relay |
| [Skins](Skins) | Automatic premium skins, `/skin` commands, and non-premium player support |
| [Voice Chat](Voice-Chat) | Simple Voice Chat and Plasmo Voice: supported routes, requirements and troubleshooting |
| [Comparison](Comparison) | Hopline next to e4mc, Essential, World Host, e4all and LAN World Plug-n-Play |
| [Configuration](Configuration) | In-game settings, JVM system properties, and local files |
| [For Developers](For-Developers) | Maven artifacts, semantic versioning, and the public API |
| [Security and Privacy](Security-and-Privacy) | Visibility, trust model, log masking, and third-party services |
| [Troubleshooting](Troubleshooting) | Common errors, diagnostics, and mod conflicts |
| [FAQ](FAQ) | Short answers to frequently asked questions |

## Links

- Source code: <https://github.com/Gnevoo/hopline>
- Report a bug: [GitHub Issues](https://github.com/Gnevoo/hopline/issues)
- Community & help: [Discord](https://discord.gg/bYCJXYBxtj)
- Support the project: [Ko-fi](https://ko-fi.com/lxgnzlz05)
- PermaLAN wiki: <https://github.com/Gnevoo/permalan/wiki>
- License: MIT © Gnevoo
