# Compatibility

> Seeded from the last in-repo table (2026-10-28). The nightly compatibility job replaces this page with each run's results.

Apps from the F-Droid corpus (`tests/compat/corpus.toml`), smoke-tested by the compat harness (`mise run test:compat`): install, launch, a non-blank first frame, then a tap, a scroll and Back without a crash or ANR, plus an optional per-app script. Failures are triaged in [tests/compat](https://github.com/sargunv/linux.apk/tree/main/tests/compat).

Image `generic/aosp_cf_x86_64_only_phone/vsoc_x86_64_only:17/CP2A.260605.016/16644040:userdebug/test-keys`. 31 apps: ✅ 29 · ⚠️ 1 · ❌ 1 · ➖ 0.

| App | Version | Framework | Native code | Result | Notes |
| --- | --- | --- | --- | --- | --- |
| OpenCalc | 3.2.0 | Android Views | none | ✅ Works |  |
| Open Sudoku | 4.11.3 | Android Views | arm64-v8a only | ❌ Doesn't work | install: INSTALL_FAILED_NO_MATCHING_ABIS: Failed to extract native libraries, res=-113 |
| SudoQ | 3.3.3 | Android Views | none | ✅ Works |  |
| Unit Converter Ultimate | 5.7.3 | Android Views | none | ✅ Works |  |
| Simple Solitaire Collection | 3.13 | Android Views | none | ✅ Works |  |
| Wikipedia | r/50612-r-2026-10-19 | Views + Compose, MapLibre | x86_64 | ✅ Works |  |
| AntennaPod - Podcast Player | 3.12.3 | Android Views | x86_64 | ✅ Works |  |
| Thunderbird: Free Your Inbox | 24.0 | Jetpack Compose | x86_64 | ✅ Works |  |
| Aurora Store | 4.8.4 | Jetpack Compose | x86_64 | ✅ Works |  |
| F-Droid | 2.0.2 | Jetpack Compose | x86_64 | ✅ Works |  |
| Read You | 0.16.2 | Jetpack Compose | x86_64 | ✅ Works |  |
| Tomato | 2.0.1 | Jetpack Compose | x86_64 | ✅ Works |  |
| Mindustry | 8-fdroid-160.7 | Arc (libGDX-like) | x86_64 | ✅ Works |  |
| Shattered Pixel Dungeon | 4.0.2 | libGDX | x86_64 | ✅ Works |  |
| Unciv | 4.22.13 | libGDX | x86_64 | ✅ Works |  |
| OpenTTD | 14.1.rev128 | SDL 1.2 (C++) | x86_64 | ✅ Works |  |
| StreetComplete | 63.4 | Compose + MapLibre Native (GLES) | x86_64 | ✅ Works |  |
| Saber | 1.36.3 | Flutter | x86_64 | ✅ Works |  |
| Ente Auth - 2FA Authenticator | 4.4.26 | Flutter | x86_64 | ✅ Works |  |
| Joplin | 3.7.8 | React Native (Hermes) | x86_64 | ✅ Works |  |
| Logseq | 0.10.15 | Capacitor (WebView) | x86_64 | ✅ Works |  |
| Pomodorot | 0.13.3 | Godot 4 | x86_64 | ✅ Works |  |
| Droid-ify | 0.7.8 | Jetpack Compose | x86_64 | ✅ Works |  |
| VLC | 3.7.2 | Android Views + libVLC | x86_64 | ✅ Works |  |
| NewPipe | 0.29.1 | Android Views | x86_64 | ✅ Works |  |
| Fennec F-Droid | 158.0.2 | GeckoView + Compose | x86_64 | ✅ Works |  |
| FlorisBoard | 0.5.2 | Jetpack Compose (IME) | x86_64 | ✅ Works |  |
| Rethink: DNS + Firewall + VPN | v0.5.8 | Android Views + Go | x86_64 | ⚠️ Partly works | first frame ok; VPN unavailable in Flatpak: no TUN device (host-mode VPN check passes) |
| Jellyfin for Android TV | 0.19.10 | Leanback / Compose for TV | x86_64 | ✅ Works |  |
| Mastodon | 2.13.4 | Android Views | none | ✅ Works |  |
| Floating Mute | 4.0.1 | Android Views (overlay) | none | ✅ Works |  |

Session memory (cgroup) at the end of the run: 954 MiB.

## Budgets

A run fails when a measurement is over its budget by more than the margin (`tests/compat/budgets.toml`). Cold session start is `start` to `sys.boot_completed` with no session running, on a `/data` that has booted before. Warm app start is the median start of the apps that work, in the running session (full runs only). Idle session memory is the session cgroup's memory without page cache, 90 s after a cold start. Session start and idle memory are measured only when the run starts the session itself.

| Measure | Budget | Margin | Fails above | Last measured |
| --- | --- | --- | --- | --- |
| cold session start | 2500 ms | 25% | 3125 ms | 2162 ms |
| warm app start | 200 ms | 25% | 250 ms | 171 ms |
| idle session memory | 575 MiB | 10% | 633 MiB | 542 MiB |
