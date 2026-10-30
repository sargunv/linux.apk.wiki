# Benchmarks — 2026-10-29

Measurement record for [#46](https://github.com/sargunv/linux.apk/issues/46),
collected on 2026-10-29 PDT (2026-10-30 UTC). Values are observations on this
shared machine, not performance guarantees.

These are software-path measurements on an isolated **virtual KWin output**, not
physical input-to-photon or acoustic latency. The
[harness README](https://github.com/sargunv/linux.apk/blob/26554a091bb4fe807cc70f17c899674f0776ab6c/tests/bench/README.md)
classifies nested-compositor runs as proof only. “Valid” below means the
harness's trace/completeness and load checks passed; it does not remove that
limitation.

## Configuration

- **Hardware:** AMD Ryzen AI MAX+ 395, 16 cores / 32 logical CPUs, Radeon 8060S,
  125 GiB visible RAM; `performance` CPU governor, boost enabled. Existing host
  workloads and emulators were left running.
- **Kernel / compositor:** Linux `7.1.9-200.fc44.x86_64`; KWin 6.7.5, Qt 6.11.2,
  OpenGL/EGL, Mesa 26.2.5 radeonsi/ACO on Radeon 8060S. The desktop's normal
  power settings were unchanged.
- **Display:** private KWin VirtualBackend, 1920×1080 at 60 Hz, scale 1;
  benchmark content 1280×800, Android 160 dpi. Presentation feedback reports
  `CLOCK_MONOTONIC` and a 16,666,666 ns refresh interval.
- **Release stage:**
  [`f60318c89ae99a0fabc43a8505d7609bf66b8fdb`](https://github.com/sargunv/linux.apk/commit/f60318c89ae99a0fabc43a8505d7609bf66b8fdb),
  built with `mise run build`, including `build:system-app`: Rust release, C/C++
  RelWithDebInfo (`-O2 -DNDEBUG`), platform-signed release system app/probes;
  all 99 staged artifacts present. NDK r30 `30.0.16248370`, API/build-tools 37.
- **Android:** prepared pinned AOSP 17 image `ci-16644040`,
  `aosp_cf_x86_64_only_phone-userdebug`, `CP2A.260605.016`. GLES is configured
  as ANGLE over the shipped Mesa 26.2.5 RADV; Android glmark2 did not get far
  enough to verify its renderer string.
- **Harness:** input/first frame attempt at `f60318c8`; resumed measurements at
  [`26554a091bb4fe807cc70f17c899674f0776ab6c`](https://github.com/sargunv/linux.apk/commit/26554a091bb4fe807cc70f17c899674f0776ab6c),
  the CPU-scaled default gate in
  [PR #156](https://github.com/sargunv/linux.apk/pull/156). Runtime stage
  unchanged. Input used explicit `--max-load 10`; resumed runs used
  `--max-load 16`. **No `--noisy` runs.**

Every Android run used a fresh `bench-*` instance, its safety selftest and fresh
data; session MemoryHigh/Max were 6/8 GiB. Collections ran sequentially, without
setup builds alongside them. No build or Sol reviewer was active during
collection, including the original load-spiking frame run (the reviewer started
afterward). All started sessions and desktops were stopped. One-minute load
**before → after** is recorded for every collection below.

Percentiles use nearest rank. Each `p50 / p95` pair is in the stated unit.
Single observations and aggregate scores have no measured percentile
distribution; `—` means unavailable, never zero.

## Input

| Timing, ms p50 / p95                       | Linux.apk run 1 | Linux.apk run 2 | Linux.apk run 3 |    Native GTK |
| ------------------------------------------ | --------------: | --------------: | --------------: | ------------: |
| Intermediate: bridge commit / GTK draw-end |   28.05 / 33.26 |   30.63 / 33.00 |   25.65 / 32.68 |   0.06 / 1.11 |
| Input → compositor presentation            |  36.20 / 48.81† |  33.90 / 49.81† |   38.03 / 49.39 | 16.24 / 29.42 |

Method: ten serialized SPACE colour toggles; Linux.apk timestamps bridge
input/commit and samples the buffer's centre pixel, then matches presentation
feedback; GTK timestamps its key handler/draw callback end and the same Wayland
presentation protocol. The intermediate endpoints and instrumentation differ;
GTK draw-end is not a surface commit or GPU completion.

All runs have ten intermediate samples. † Runs 1/2 have only **9/10
presentations** because one changed frame was discarded; both are incomplete and
excluded from comparison. Run 3 and GTK have 10/10 presentations. Loads:
Linux.apk r1 **5.09 → 5.92**, r2 **5.78 → 6.51**, r3 **5.79 → 8.20**; GTK **7.47
→ 7.47**. Only Linux.apk run 3 is harness-valid.

## Frame pacing

| Workload / run | Linux.apk commit, ms p50 / p95 | Linux.apk presentation, ms p50 / p95 | Discarded | GTK presentation, ms p50 / p95 | Linux.apk load |
| -------------- | -----------------------------: | -----------------------------------: | --------: | -----------------------------: | -------------- |
| scroll / 1     |                  16.65 / 17.09 |                        16.67 / 16.67 |         2 |                  16.67 / 16.67 | 4.98 → 5.62    |
| scroll / 2     |                  16.67 / 17.10 |                        16.67 / 16.67 |         2 |                  16.67 / 16.67 | 5.23 → 8.20    |
| scroll / 3     |                  16.65 / 17.16 |                        16.67 / 16.67 |         1 |                  16.67 / 16.67 | 7.83 → 15.07   |
| game / 1       |                  16.66 / 17.19 |                        16.67 / 16.67 |         2 |                  16.67 / 16.67 | 4.98 → 5.62    |
| game / 2       |                  16.66 / 17.16 |                        16.67 / 16.67 |         0 |                  16.67 / 16.67 | 5.23 → 8.20    |
| game / 3       |                  16.65 / 18.46 |                        16.67 / 16.67 |         1 |                  16.67 / 16.67 | 7.83 → 15.07   |

Method: five seconds each of a scrolling text list and 200 moving circles,
reporting commit and presentation intervals separately; equivalent GTK
drawing-area workloads on the same private 60 Hz KWin output. All three
Linux.apk redos are harness-valid.

GTK draw intervals were **16.88 / 17.29 ms** for scroll and **16.64 / 17.51 ms**
for game; presentation samples numbered 297/298, with zero discards. GTK load:
scroll **7.47 → 7.19**, game **7.19 → 7.41**. Linux.apk presentation intervals
numbered 284–298 per workload/run.

The earlier `--max-load 10` frame attempt was excluded: load **7.14 → 23.78**
exceeded its configured limit. It was not pooled with the redos. The third
redo's **7.83 → 15.07** rise stayed within 16; no owned build/review work was
running. The source of shared-host load spikes was not established.

## Audio

| Single observation; no p50/p95 |                  Linux.apk | Native libpulse-simple on PipeWire |
| ------------------------------ | -------------------------: | ---------------------------------: |
| First-sample output estimate   |                   86.76 ms |                          -0.61 ms‡ |
| Marker round-trip upper bound  | — (silent capture; peak 0) |                           10.06 ms |
| Raw queued output latency      |                          — |                           14.68 ms |

Method: 48 kHz mono PCM, a 127-sample marker and private PipeWire null sink;
Android extrapolates an AudioTrack timestamp to its first submitted sample,
while native estimates from write completion plus queued latency minus a 100 ms
buffer and detects the marker on the sink monitor.

Load: **9.62 → 8.74**. Android's capture HAL supplied silence, so Android round
trip is unavailable and the combined measurement is incomplete. ‡ The native
output estimator's small negative result is an offset/error of that software
estimate, **not negative physical latency**; it is retained without clipping and
no output-latency ratio is claimed. Native marker detection succeeded. No DAC,
microphone or wired-loopback measurement was made.

## GPU

| Aggregate result; no p50/p95 | Linux.apk Android            | Native Wayland/GLES | Emulator        |
| ---------------------------- | ---------------------------- | ------------------: | --------------- |
| glmark2 score                | — (no score before deadline) |              32,907 | — (boot failed) |
| build scene, duration 2 s    | —                            |          32,927 FPS | —               |
| texture scene, duration 2 s  | —                            |          32,890 FPS | —               |

Method: upstream glmark2
[`22c527cb0556f3a1ac4445aaa52cc532760928d5`](https://github.com/glmark2/glmark2/commit/22c527cb0556f3a1ac4445aaa52cc532760928d5),
`build:duration=2` then `texture:duration=2`, 1280×800; native
`glmark2-es2-wayland`, GLES 3.2 Mesa 26.2.5 radeonsi/ACO, 32-bit colour/depth,
no MSAA. This is unpaced scene throughput, not display refresh or an app/game
score.

Clean native-only baseline load: **6.90 → 7.15**. The harness correctly marks
the combined GPU comparison incomplete because Android has no score. The first
Android install attempt (**7.19 → 7.58**) failed on duplicate `<uses-sdk>`
declarations in upstream's wrapper. The scratch APK was repackaged with one
SDK-37 declaration and exported activities, NDK r30 x86_64/API 37 and C++
exceptions. It installed, but produced no `files/last_run.log` before the
bounded deadline; load was **5.28 → 18.11**, also invalidating that attempt. No
build/reviewer ran alongside either attempt; their sessions were stopped. Their
native scores were not substituted for the clean baseline above.

## CPU and memory

| Five-second state; no p50/p95 | Linux.apk CPU, % of one core | Cgroup charged, GiB | Summed PSS, GiB | Emulator        |
| ----------------------------- | ---------------------------: | ------------------: | --------------: | --------------- |
| Warm idle, no probe activity  |                        95.25 |                2.29 |            1.05 | — (boot failed) |
| One static colour probe       |                        19.24 |                2.31 |            1.03 | — (boot failed) |

Method: session-cgroup CPU delta over five seconds and end-of-interval
`memory.current`, plus per-process `smaps_rollup` PSS; includes Android, bridge
and broker, excludes the separate nested desktop. PSS was readable for all 95/96
processes.

Load: **13.38 → 15.36**; harness-valid. These are **warm post-boot/install
samples, not settled idle**. Cgroup charged memory includes cache, whereas PSS
apportions shared pages; the two columns are not interchangeable. No emulator
process-tree baseline could be collected.

## Binder

| Workers / transactions | Linux.apk round trip, µs p50 / p95 | Linux.apk transactions/s | Emulator/kernel baseline |
| ---------------------- | ---------------------------------: | -----------------------: | ------------------------ |
| 1 / 500                |                      59.69 / 80.79 |                   11,273 | — (emulator boot failed) |
| 8 / 4,000              |                    263.18 / 305.64 |                   20,175 | — (emulator boot failed) |

Method: a synchronous four-byte echo through BinderProxy to a service in a
distinct Android process, 500 calls per synchronized worker; reply validation
and all per-call samples complete. Timing excludes shell launch and service
lookup; throughput uses count/elapsed.

Load: **11.16 → 12.04**; harness-valid. This is a Parcel/echo microbenchmark,
not AOSP `binderThroughputTest -w 8` or evidence that binder limits a real app
workload. Historical kernel figures in #46 were not treated as a same-run
baseline.

## Baseline limitations and provenance

- **GTK:** ad hoc GTK 4.22.5 C drawing-area probe, compiled `-O2` with the
  installed GTK/Wayland libraries; same 1280×800 window, SPACE colours,
  scrolling text and 200-circle formula. GTK selected `GskVulkanRenderer` in a
  separate configuration check; drawing-area content uses Cairo. Text uses host
  Sans/Cairo rather than Android's font/Skia stack. It records real monotonic
  Wayland presentation feedback; its draw-end marker is only an intermediate
  CPU-side proxy. A first attempt at load **19.31 → 17.86** was excluded, then
  input/scroll/game were rerun below 16 as listed above. Probe source SHA-256:
  `dbfeaf81bec4854f93c98ec65fc1a9298e508cb8093e53ea02a259bb1a1550b7`.
- **Android emulator:** installed SDK emulator **37.3.5.0, build 16632760**,
  AOSP 17 x86_64/API 37 image **16571990**. Private `bench-record` AVD under
  `out/`, 4 vCPUs, 4096 MiB guest RAM, 1280×800/160 dpi/60 Hz,
  `-no-window -no-audio -no-snapshot -no-boot-anim`; host cgroup MemoryHigh/Max
  6/8 GiB. KVM version 12 was available. `-gpu host` failed to initialize its
  X/EGL display; `-gpu swiftshader` then crashed QEMU with **SIGSEGV about 20 s
  into boot**, at 2.1 GiB peak, before ADB was available. Neither was an OOM.
  Both owned attempts stopped; existing emulators were untouched. Consequently
  emulator input/frame/audio/GPU/memory/binder comparisons are unavailable; no
  older-API substitute was used and no download was needed.
- **Physical input/audio:** no camera/photodiode or wired acoustic loopback was
  used. The virtual output has no photons to measure, and the Android capture
  backend returned silence.
- **Waydroid:** skipped because installing/running its root services and binder
  setup was outside the permitted rootless baseline.

Raw traces, result JSON, GTK probe source/runner and baseline build products are
retained locally under `out/bench/` and `out/bench-record/`; none are committed.
This page contains the dated record rather than raw dumps. The measurements
leave Android GPU, capture round trip and emulator baselines open; they do not
complete every comparison proposed in #46.

*AI-assisted — Tool: Codex; model: openai/gpt-6.1-sol*
