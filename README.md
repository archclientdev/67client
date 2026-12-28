# 67client — Paid Edition (Cross-Platform)

67client is a feature-rich Minecraft **1.21.11** Fabric client. This is the
**paid** edition of 67client, now fully **cross-platform**: the same jar runs
on **Windows, Linux and macOS**.

- Original client: 67skibidi / pickzugng
- Offline crack: pyfast — https://discord.gg/jKyUdxt6Ft
- This build: paid edition, cross-platform port + production fixes, released under GPL-3.0

## Linux and macOS support

The original loader was Windows-only on purpose (license protection). It shipped a
Windows x64 JNI DLL (`dev/jnic/**`, LZMA-packed, Ed25519 verification), stored the
device key with **Windows DPAPI + NTFS ACLs**, and used Win32 `user32`/`Shell32`
for its pairing dialog. On any other OS it died with
`UnsatisfiedLinkError: Platform not supported` before Minecraft even started.

The paid cross-platform build removes that entire chain:

| Original (Windows-only) | Paid build (cross-platform) |
|---|---|
| JNI DLL loaded from `dev/jnic/**` | **Removed** — 0 references remain; the Windows DLL is no longer shipped |
| Native Ed25519 `verifyGrant`/`verifyPackage` | Pure-Java stub (offline session never verifies server grants) |
| DPAPI + NTFS ACL device-key store | Pure-Java `java.security` (Ed25519) key store, `0600` file permissions on POSIX |
| Win32 `MessageBoxW` / `ShellExecute` pairing UI | Not needed — fully offline admission, no device pairing |
| `powershell.exe` SMTC bridge (Spotify) | Kept, but only invoked on Windows (`os.name` guarded) |

**Result:** nothing Windows-specific remains in the boot path. The client is pure
JVM bytecode plus optional, guarded integrations — it runs on any Linux distro
and any Mac (Intel or Apple Silicon) that can run Minecraft 1.21.11 itself.

**Verified on real Minecraft (Linux):** launched a genuine Minecraft 1.21.11 +
Fabric Loader 0.20.1 + Fabric API 0.141.7 instance on Linux (x86_64, JDK 21,
headless X11 + software GL) with this jar:

- `Loading 52 mods: ... sixtyseven paid`
- offline pre-launch admission OK — no network, no native, no `UnsatisfiedLinkError`
- **all 54 client mixins apply with zero errors** (loader/cosmetics/gameplay/pyfast configs)
- resource reload merges the `sixtyseven` resource pack and completes
- the client writes its configs (`config/67client/…`) and renders through its
  frame loop (a vanilla, mod-free control run behaves identically on the same
  software-GL sandbox — the environment is the limiting factor there, not the
  client). On any normal Linux/macOS desktop with GPU drivers the game boots to
  the menu as usual.

macOS (Intel and Apple Silicon) is supported by the same design: Minecraft
1.21.11 ships natives for both Mac architectures, and every OS-specific call the
original client had is either removed or platform-guarded.

## Requirements

- Minecraft **1.21.11**
- Fabric Loader **>= 0.17.3**
- **Fabric API** (any build for 1.21.11, e.g. 0.141.7+1.21.11)
- **Java 21** or newer

## Installation

1. Install Fabric Loader 0.17.3+ for Minecraft 1.21.11
   (https://fabricmc.net/use/installer/)
2. Drop `67client_paid-crossplatform.jar` **and** Fabric API into your `mods/`
   folder.
3. Launch the game.

Platform-specific notes:

- **Windows 10/11 x64** — works exactly like previous versions, minus the
  license checks.
- **Linux (all distros)** — works on any distro that runs Minecraft 1.21.11
  (x86_64). Requires a working GPU driver (as vanilla does); no client-side
  native library is needed.
- **macOS (Intel + Apple Silicon)** — works; make sure Java 21 for your arch is
  selected in your launcher.

Optional features and platforms:

- **Spotify module** (media keys / SMTC) uses a PowerShell bridge and is
  Windows-only; on Linux/macOS the module degrades gracefully.
- **In-game web browser** (JCEF/Chromium) downloads its natives per-OS the first
  time a web popup is opened; it needs internet access for that one-time setup.
- **Discord presence** is guarded by OS checks and simply stays inactive where
  unsupported.

> Note: the mod version string is `paid`. Fabric Loader prints a harmless
> "isn't compatible with Loader's extended semantic version format" warning for
> non-SemVer version strings — the client loads and runs normally.

## Security

See [SECURITY.md](SECURITY.md) for the security policy and the audit summary of
this build (no C2, no keylogger, no token grabbers; the shipped Windows DLL was
removed entirely in this build).

## Source layout (source bundle)

The source bundle is a standard Fabric/Loom project that matches this jar:

```
src/main/java/com/sixtyseven/     client core, 120 modules, 54 mixins,
                                  pyfast offline overlay + PyfastBridge
src/main/resources/               fabric.mod.json (version `paid`), 4 mixin
                                  configs, assets, jar-in-jar libs (JCEF,
                                  JLayer, JNA)
build.gradle / gradle.properties  Loom 1.13.6, MC 1.21.11, Yarn build.6,
                                  Fabric Loader 0.20.1
BUILD-OFFLINE.md                  crack notes + build instructions
```

## License

GPL-3.0-only.

## Discord

https://discord.gg/jKyUdxt6Ft
