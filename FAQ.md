# FAQ

### Do both the host and joining friends need Hopline installed?
Yes. Every player who hosts or joins via a `hop1:` invite needs Hopline (plus its Kotlin/Fabric API dependencies and any gameplay mods the world uses). Hopline is client-side only and runs on Minecraft's integrated server — no dedicated server is required.

### Can Fabric and NeoForge players play together?
Yes, as long as everyone is on the same Minecraft version and any other installed mods are compatible across both loaders. Forge 1.20.1 players can play with Fabric 1.20.1 players too, under the same rule. Hopline's `hop1:` invites and network protocols are identical on Fabric, NeoForge, and Forge.

### Do I need an account or router port forwarding?
No. Hopline requires no account and no manual port forwarding. It tries LAN and UPnP automatically, then falls back to direct P2P hole punching and encrypted relays.

### Does the world stay online after I close Minecraft?
No. With Hopline alone, the world is only reachable while the host has it open. If you want a permanent world stored in your own cloud that friends can open and host whenever you are away, use [PermaLAN](https://github.com/Gnevoo/permalan) together with Hopline.

### What is the relationship between Hopline and PermaLAN?
Hopline is the connection layer extracted into its own standalone mod. PermaLAN 1.3.0+ requires Hopline installed alongside it (just like the Kotlin language mod). Use Hopline by itself for simple invite-to-singleplayer play, or add PermaLAN for permanent cloud-synced worlds.

### Can non-premium (offline-mode) friends join? Will they keep their inventories?
Yes. **Non-premium friends** is enabled by default in Hopline (and can be toggled per world in **Hopline settings → This world**). Hopline stores a stable UUID per player name in `<world>/hopline/identities.json`, so inventories stay intact even if the world switches between online and offline mode.

### Does Hopline work for public servers or hide my IP address?
No. Hopline is made for trusted friends. Direct routes and direct P2P hole punching exchange IP addresses between peers, and anyone with an active invite can try to connect while you host. For public servers, rent a dedicated server. See [Security and Privacy](Security-and-Privacy).

### Why does my invite code show up as stars (`****`)?
Hopline masks everything after `hop1:` by default so you do not accidentally leak your invite on a stream or screenshot. Use **Copy invite** on the host, or click **Show / Hide** next to the address box on the Multiplayer screens.

### Why is my ping higher than expected?
Run `/ping` or `/ping all` in chat (or check the host's **World status** screen). If the player's route shows **P2P via relay**, a strict firewall or symmetric NAT prevented direct P2P and traffic is traveling through a relay. Hopline periodically retries direct hole punching every 60 seconds and upgrades automatically if a direct path opens.

### Does voice chat work?
**Simple Voice Chat** has experimental support in 1.0.0 over UPnP and P2P encrypted datagrams. Full, verified support for both **Simple Voice Chat** and **Plasmo Voice** across every route is planned for 1.1.0. See [Voice Chat](Voice-Chat).

### Can I host my own relay?
Yes. Any server running the `iroh-relay` protocol works. Pass `-Dhopline.relays=<url>` (and `-Dhopline.relay.token=<token>` if your relay requires authentication) in your launcher's JVM arguments. See [Relays](Relays).

### Does Hopline send telemetry?
No. Hopline sends zero telemetry. The only automatic background check is an optional once-a-day GitHub Releases version check (cached for 24 hours), which can be turned off in **Hopline settings** or with `-Dhopline.updateCheck=false`.
