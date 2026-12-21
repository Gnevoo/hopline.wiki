# For Developers

Mods built on top of Hopline (such as [PermaLAN](https://github.com/Gnevoo/permalan)) can depend on Hopline at compile time and declare it as a required runtime mod dependency rather than bundling its networking, invite, identity, or skin code.

The complete list of supported public classes and functions is maintained in [PUBLIC_API.md](https://github.com/Gnevoo/hopline/blob/main/PUBLIC_API.md).

## Stability and semantic versioning

- Everything listed in [PUBLIC_API.md](https://github.com/Gnevoo/hopline/blob/main/PUBLIC_API.md) follows semantic versioning: breaking changes to listed names occur only in a major release (`2.0`), while additions and backwards-compatible changes may arrive in minor or patch releases.
- Wire formats and frozen protocol identifiers in `dev.hopline.compat.WireCompat` do not change within the `1.x` line.
- Everything not listed in `PUBLIC_API.md` is internal and may change or be removed without notice, even where it remains `public` in bytecode for Hopline's Java mixins or loader entrypoints.

## Building and Maven artifacts

Hopline uses **Stonecutter** with **Fabric Loom** (`loom-back-compat`), **NeoForge ModDevGradle**, and ModDevGradle Legacy for Forge 1.20.1 to build all Minecraft version and loader targets from a single source tree.

- **Build all versions (requires JDK 25 for Gradle):** `./gradlew build`
- **Build one version/loader combo:** `./gradlew :1.21.1-fabric:build`
- **Publish to local Maven repository:** `./gradlew publishToMavenLocal`
- **Publish to local file repository (`build/repo`):** `./gradlew publish`

Each combo publishes Maven coordinates in the form:

```text
dev.hopline:hopline-<loader>-<mc>:<version>
```

For example: `dev.hopline:hopline-fabric-1.21.1:1.0.0` (the same mod jar players install, plus sources).

Live relay integration tests can be enabled with the `HOPLINE_LIVE_RELAY=1` environment variable (and optional `HOPLINE_LIVE_RELAY_URL`).

## Public API overview

Mods can build on the following packages documented in [PUBLIC_API.md](https://github.com/Gnevoo/hopline/blob/main/PUBLIC_API.md):

| Package | What it provides |
|---|---|
| `dev.hopline` | `DevFlags` (system property parsing), `HoplineHooks` (`registerInviteHandledElsewhere`, `openingLanForInvite`), and `HookRegistration`. |
| `dev.hopline.api.transport` | Transport API v1 (`HoplineTransports`, `HoplineTransport`, `HostedRoute`, `RouteTunnel`, `TransportStatus`, `Text`, `SlowRelayContext`, `RouteAdvice`) and voice integration (`HoplineVoice`, `VoiceEndpoint`). |
| `dev.hopline.invite` | `InviteScheme` and `InviteSchemes`: register custom invite prefixes that integrate automatically with vanilla server screens (masking, paste cleanup, naming, server-list pinging, and joining). |
| `dev.hopline.client` | `HoplineClient` (`openNextTick`, `lastDisconnectReasonKey`) and `InviteFields` (masked invite fields, server-list helpers, join/ping routing). |
| `dev.hopline.client.settings` | `SettingsPage`, `SettingsPages`, and `HoplineSettings`: add custom mod settings pages to Hopline's settings screen. |
| `dev.hopline.client.status` | `HostStatusSource`, `HostStatusSources`, `StatusSectionProvider`, `StatusSections`, `StatusButton`, `StatusPlayer`, `StatusPlayers`, and `HoplineStatus`: supply custom status sources, sections, and bottom-row buttons to Hopline's **World status** screen. |
| `dev.hopline.client.ui` | Shared UI primitives: `HoplineScreen`, `HoplineConfirmScreen`, `HoplineUi`, `RowList`, `InfoColumns`, `CachedLabel`, `ellipsize`, and `wrapLines`. |
| `dev.hopline.transport` | `HostTransports` (LAN, Tailscale, UPnP discovery) and `Transport` (`type`, `addr`). |
| `dev.hopline.join` | `TransportConnector` (phased route probing and P2P connection) and `ActiveTunnel` (lifecycle of the active guest P2P tunnel). |
| `dev.hopline.p2p` & `dev.hopline.p2p.relay` | `P2pHost`, `P2pClient`, `P2pSignal`, `HostOffer`, `ClientRequest`, `P2pFailReport`, `EncryptedSignal`, `SignalStore` (pluggable shared-folder signaling), `NtfySignal`, `Crypto`, `P2pDiagnostics`, `P2pSessionStats`, `P2pBridgePorts`, and `RelayMap`. |
| `dev.hopline.players` | `PlayerDataStore` (pluggable per-world key-value/blob storage with conditional writes), `IdentityRegistry`, `HoplineIdentity`, `JoinPolicy`, `AuthContext`, and `PlayerHooks` (`registerAuthContext`, `registerPlayerJoined`). |
| `dev.hopline.skins` | `SkinService` and `SkinSettings` for per-world automatic and command-driven skins. |
| `dev.hopline.update` | `UpdateChecker`: register a GitHub repository and Modrinth slug to share Hopline's daily cached update check and in-screen update notice. |
| `dev.hopline.compat` & `dev.hopline.util` | Cross-version Minecraft UI/server helpers, `WireCompat`, `Blake3`, `Hashing`, `Json`, JSON field helpers, and `Loopback`. |

## Writing an add-on route

Add-on mods can register extra routes alongside Hopline's built-in transports (`lan`, `tailscale`, `upnp`, `p2p`) using the Transport API v1 documented in [PUBLIC_API.md](https://github.com/Gnevoo/hopline/blob/main/PUBLIC_API.md):

1. Register a `HoplineTransport` with `HoplineTransports.register(...)` during mod initialization. Its join attempt runs alongside Hopline's P2P attempt.
2. Close the returned `HookRegistration` on shutdown.
3. Carry voice chat traffic for Simple Voice Chat and Plasmo Voice using `HoplineVoice` (`hostEndpoints(gamePort)`, `installedLocally(mod)`, and `reportGuestBridge(mod, port, active)`).

Guests keep a transport type from an invite only if it is built in or registered by an installed add-on. Add-on routes can also implement `slowRelayAdvice` to suggest themselves once per session when a connection runs over a slow relay.

## Hook guidelines

Hopline hooks are registries (`register*` returning a `HookRegistration` whose `close()` is idempotent) rather than assignable globals. Dependent mods should customize Hopline's behavior through its hooks and APIs rather than relying on mixin injection order on shared vanilla classes.
