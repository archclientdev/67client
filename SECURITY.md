# Security Policy — 67client Paid Edition (Cross-Platform)

## Supported versions

| Version | Platform support | Status |
|---|---|---|
| paid (cross-platform) | Windows 10/11 x64, Linux (all distros), macOS (Intel + Apple Silicon) | **current / supported** |
| 1.0.0 (pyfast offline) | Windows only (ships a Windows JNI DLL) | superseded |
| 3.1.0 and older loader builds | Windows only (license + native chain) | superseded |

## Reporting a vulnerability

Please report suspected vulnerabilities in the Discord server:
**https://discord.gg/jKyUdxt6Ft** (open a ticket or DM a maintainer).

Include:

1. The jar checksum (SHA-256) you tested.
2. Minecraft / Fabric Loader / Java versions and your OS.
3. Steps to reproduce, plus the relevant log excerpt
   (`logs/latest.log`).

Do not open public GitHub issues for security-sensitive findings.

## Security design (paid cross-platform build)

- **No native code ships in this build.** The Windows x64 JNI DLL
  (`dev/jnic/lib/66641a75-….dat`, ~3.1 MB, LZMA-packed) and its loader
  classes that previous builds carried were **removed entirely**; a full
  bytecode scan confirms zero remaining references. Nothing in this build calls
  `System.load`/`Runtime.loadLibrary` outside the game's own LWJGL natives.
- **No license network.** The pre-launch entrypoint builds a fully offline
  session. The client makes no calls to `67clientofficial.com` or any licensing
  endpoint. (Minecraft's own Mojang/session services are still contacted by the
  game itself, as in vanilla.)
- **Device identity storage:** pure-Java Ed25519 key pair stored under the
  config directory with `0600` permissions on POSIX systems (Linux/macOS). No
  Windows DPAPI dependency. A legacy DPAPI file, if present, is archived next to
  the config and replaced by a fresh identity.
- **No obfuscated payloads.** All classes ship as readable, intermediary-space
  bytecode; no string-pool encryption, no runtime class generation outside the
  standard mod class loading.

## Audit summary (static + dynamic analysis)

A full audit of the original 67client artifacts and this build found:

- **No** C2/IP beacons, botnet or RAT behaviour, no download-and-exec.
- **No** keylogger, screenshot capture or clipboard access.
- **No** Discord token or browser credential theft paths.
- **No** cryptominer indicators (no stratum/xmrig strings or pools).
- **No** persistence mechanisms (no Run-key / service / cron writes).
- Base64 is used only for album art and Ed25519 key material.
- Network endpoints that exist in module code are feature-related and
  opt-in: lyrics lookup (lrclib.net), Spotify/YouTube/TikTok live-status
  checks for the Staff Live module, ~60 hardcoded Icecast/Shoutcast radio
  streams for the Radio module, and Microsoft OAuth endpoints used by the
  alt-manager when the user adds their own account.
- Dynamic test: launched real Minecraft 1.21.11 + Fabric Loader 0.20.1 on
  Linux with this jar — the client loads as `sixtyseven paid`, applies all
  54 mixins, performs no unexpected network access, and leaves no persistent
  changes outside `.minecraft/config/67client/`.

## Known limitations

- The Spotify media-key bridge (`smtc_bridge.ps1`, PowerShell) is invoked only
  on Windows; it is inert on other platforms.
- The embedded Chromium web view downloads per-OS natives on first use from
  the JCEF maven repository when a web popup is opened.
- The mod version string is `paid` (kept on purpose — it is the paid 67client
  identity, not a fake version number). Fabric Loader prints a harmless
  non-SemVer warning about it; loading and gameplay are unaffected.
- As with any Minecraft client, use on servers may violate their rules; that
  is a policy matter between you and the server, not a security issue of this
  build.
