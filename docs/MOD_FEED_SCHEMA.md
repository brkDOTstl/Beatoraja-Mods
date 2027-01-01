# Beatoraja-Mods Feed Schema (v1)

Official and third-party MOD update feeds share the same JSON schema so `RajaLauncher` can verify, display, install, update, and isolate MODs consistently without trusting remote metadata blindly.

## Trust & Security Rules

1. **HTTPS only**: Feed URLs and `downloadUrl` assets must use `https://` (no `file://`, no `http://`, no embedded credentials).
2. **Client-enforced trust tier**: Remote `"official": true` is ignored. Only the built-in URL `https://raw.githubusercontent.com/brkDOTstl/Beatoraja-Mods/main/mods-index.json` (`feedId: "official.beatoraja-mods"`) is marked **Official**; all user-added URLs are always shown as **Third-party** with their host domain.
3. **No cross-source auto-upgrade**: Installed entries are tracked per instance by `(feedId, modId)`. Two feeds publishing the same `modId` never silently upgrade across sources.
4. **Capability-based compatibility**: Compatibility is checked against actual classes/symbols inside the target instance's core JAR (O(1) ZIP lookup), not version strings alone:
   - `hostModSpi`: requires both `bms/player/beatoraja/mod/BeatorajaMod.class` and `bms/player/beatoraja/mod/ModRuntime.class` (`beatoraja-e`).
   - `irConnection`: requires `bms/player/beatoraja/ir/IRConnection.class`.
   - `multiRuleIr`: optional bonus capability (`supportsMultiRulePlayData` present in `IRConnection.class`).
5. **SHA-256 verification**: Every downloaded package is verified against `sha256` (64 lowercase hex) in staging before atomic placement.
6. **Out-of-dir disabling for `host-mod-spi`**: Because `beatoraja-e` scans `mods/*.jar` (or `-Dbeatoraja.mods.dir`), disabling a `host-mod-spi` MOD moves the file out of the scanned `*.jar` namespace (`mods/.disabled/<file>.disabled`). Staging and rollback copies never remain as `*.jar` inside `mods/`.
7. **Per-instance isolation**: Installing, updating, or disabling a MOD in one launcher instance never alters another instance's files, enabled state, or config.

## Release Retention Policy

- Repositories retain at most the **3 latest GitHub Releases**.
- `Beatoraja-Mods` uses **full-snapshot releases**: every retained Release attaches the full `mods-index.json` and active MOD packages so frequent updates to one MOD never evict another MOD's downloadable artifact.
- Existing legacy Song Request releases (`v1.0.0`, `v1.1.0`) stay intact until the next Song Request release is verified and approved for cleanup.

## Feed Document Fields (`schemaVersion: 1`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `schemaVersion` | `1` | Yes | Schema version integer. |
| `feedId` | `string` | Yes | Stable feed identifier (`[a-z0-9._-]{3,64}`). |
| `name` | `{ en, ja, zh }` | Yes | Localized feed name. |
| `publisher` | `string` | Yes | Publisher display label. |
| `updatedAt` | `string` | Yes | ISO-8601 UTC timestamp. |
| `retentionPolicy` | `object` | No | `{ maxReleases: 3, strategy: "full-snapshot" }`. |
| `mods` | `ModFeedEntry[]` | Yes | List of published MOD entries. |

### `ModFeedEntry` Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` | Yes | Real MOD ID (e.g. `raja.songreq`, `beatoraja.arena`, `rice.ir`). |
| `name` / `subtitle` | `{ en, ja, zh }` | Yes | Localized display metadata. |
| `version` | `string` | Yes | Version string (semver recommended). |
| `channel` | `"stable" \| "beta"` | Yes | Release channel. |
| `loadKind` | `"javaagent" \| "host-mod-spi" \| "ir-plugin"` | Yes | How the host loads the JAR; completely independent of feed source. |
| `installDir` | `string` | Yes | Relative install dir inside the game folder (e.g. `mod/songreq`, `mods`, `ir`). |
| `fileName` | `string` | Yes | Target `.jar` filename (no slashes or `..`). |
| `requiredCapabilities` | `string[]` | Yes | Mandatory host JAR capabilities (`hostModSpi`, `irConnection`). |
| `enhancedCapabilities` | `string[]` | No | Optional capabilities unlocking extra features (`multiRuleIr`). |
| `supportedClients` | `string[]` | Yes | Informational labels (`beatoraja-e`, `beatoraja`, `lr2oraja`, `endless-dream`). |
| `minHostApiVersion` | `number` | No | Optional `Beatoraja-Mod-Api-Version` floor for `host-mod-spi`. |
| `downloadUrl` | `string` | Yes | Direct HTTPS artifact URL. |
| `sha256` | `string` | Yes | 64-char lowercase SHA-256 hex digest. |
| `sizeBytes` | `number` | Yes | Exact artifact byte size. |
| `releaseNotesUrl` | `string` | No | Optional HTTPS release notes URL. |
| `enabledByDefault` | `boolean` | No | Default enabled state on first install (existing state always preserved on update). |

## Planned Next Official Snapshot Addition

- **`beatoraja.arena`** (`loadKind: "host-mod-spi"`, `installDir: "mods"`, `fileName: "beatoraja-arena-mod.jar"`, `requiredCapabilities: ["hostModSpi"]`, `supportedClients: ["beatoraja-e"]`) will be added once its first public GitHub Release asset is published in `Beatoraja-Mods`.
