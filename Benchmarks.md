# Benchmarks — 2026-10-30

Measurement record for [#46](https://github.com/sargunv/linux.apk/issues/46),
refreshed on 2026-10-30 PDT after the performance wave. Values are observations
on this shared machine, not performance guarantees.

These are software-path measurements on an isolated **virtual KWin output**, not
physical input-to-photon or acoustic latency. The
[harness README](https://github.com/sargunv/linux.apk/blob/7d1b5ea87e5ce7b8212e79f1a5259a11119ad581/tests/bench/README.md)
classifies nested-compositor runs as proof only. “Valid” below means the
harness's trace/completeness and load checks passed; it does not remove that
limitation. Native GTK and emulator notes are historical observations from
2026-10-29, explicitly distinguished from the refreshed Android measurements.

## Configuration

- **Hardware:** AMD Ryzen AI MAX+ 395, 16 cores / 32 logical CPUs, Radeon 8060S,
  125 GiB visible RAM; `performance` CPU governor. Host power settings and other
  workloads were left unchanged; no other Linux.apk session was present.
- **Kernel / compositor:** Linux `7.1.9-200.fc44.x86_64`; KWin 6.7.5, Qt 6.11.2,
  OpenGL/EGL, Mesa 26.2.5 radeonsi/ACO on Radeon 8060S.
- **Display:** private KWin VirtualBackend, 1920×1080 at 60 Hz, scale 1;
  benchmark content 1280×800, Android 160 dpi. Presentation feedback reports
  `CLOCK_MONOTONIC` and a 16,666,666 ns refresh interval.
- **Release stage and harness:** current `origin/main` at
  [`7d1b5ea87e5ce7b8212e79f1a5259a11119ad581`](https://github.com/sargunv/linux.apk/commit/7d1b5ea87e5ce7b8212e79f1a5259a11119ad581),
  built with `mise run build`, including `build:system-app`: Rust release, C/C++
  RelWithDebInfo (`-O2 -DNDEBUG`), platform-signed release system app and
  probes; all **103 staged files from 12 modules**, no missing artifacts or
  undeclared conflicts. NDK r30 `30.0.16248370`, API/build-tools 37.
- **Android:** prepared pinned AOSP 17 image `ci-16644040`,
  `aosp_cf_x86_64_only_phone-userdebug`, `CP2A.260605.016`, in a private image
  cache under `out/images/`. GLES is ANGLE over the shipped Mesa 26.2.5 RADV.
- **Gate:** every benchmark used the default **16.0** one-minute load gate, with
  **no `--noisy` or `--max-load` override**. All twelve collections were
  complete, had no warnings and were harness-valid. No gate retry was needed.

Every Android run used a fresh `bench-*` instance, its safety selftest and fresh
data; session MemoryHigh/Max were 6/8 GiB. Collections ran sequentially, without
builds or reviewers alongside them, with private PipeWire/Pulse, a private bus,
private XDG/runtime directories and isolated desktops. All started sessions and
desktops were stopped. One-minute load **before → after** is recorded below.

Percentiles use nearest rank. Each `p50 / p95` pair is in the stated unit.
Single observations and aggregate scores have no measured percentile
distribution; `—` means unavailable, never zero. Medians across the three runs
are summaries of those observations, not pooled sample percentiles.

## Input

| Timing, ms p50 / p95                       | Linux.apk run 1 | Linux.apk run 2 | Linux.apk run 3 | Native GTK, 2026-10-29 |
| ------------------------------------------ | --------------: | --------------: | --------------: | ---------------------: |
| Intermediate: bridge commit / GTK draw-end |   22.35 / 34.92 |   30.79 / 60.28 |   29.78 / 33.81 |            0.06 / 1.11 |
| Input → compositor presentation            |   37.94 / 45.08 |   40.18 / 67.69 |   35.60 / 49.78 |          16.24 / 29.42 |

Method: ten serialized SPACE colour toggles; Linux.apk timestamps bridge
input/commit and samples the buffer's centre pixel, then matches presentation
feedback. All three runs have **10/10 intermediate and presentation samples**.
Loads: r1 **6.77 → 6.49**; r2 **6.49 → 6.63**; r3 **6.63 → 7.16**.

The historical GTK baseline timestamps its key handler/draw callback end and
Wayland presentation. Its intermediate endpoint and instrumentation differ; GTK
draw-end is not a surface commit or GPU completion. It is not a new run.

What changed: [#178](https://github.com/sargunv/linux.apk/pull/178) removes CPU
frame copies using retained dma-bufs. Input latency remains **structural,
dominated by Android's vsync phase**; transport/copy savings do not fix that
scheduling delay. The investigation and unshipped scheduler experiments are
documented in the
[#8 comment](https://github.com/sargunv/linux.apk/issues/8#issuecomment-6518751078).
The new p50 values span 35.60–40.18 ms versus the previous complete run's 38.03
ms; this does not establish an input-latency win.

## Frame pacing

| Workload / run | Linux.apk commit, ms p50 / p95 | Linux.apk presentation, ms p50 / p95 | Discarded | GTK presentation, ms p50 / p95, 2026-10-29 | Linux.apk load |
| -------------- | -----------------------------: | -----------------------------------: | --------: | -----------------------------------------: | -------------- |
| scroll / 1     |                  16.67 / 17.31 |                        16.67 / 16.67 |         3 |                              16.67 / 16.67 | 7.16 → 8.09    |
| scroll / 2     |                  16.63 / 17.60 |                        16.67 / 16.67 |         2 |                              16.67 / 16.67 | 8.09 → 7.90    |
| scroll / 3     |                  16.66 / 17.18 |                        16.67 / 16.67 |         1 |                              16.67 / 16.67 | 7.90 → 7.29    |
| game / 1       |                  16.65 / 17.03 |                        16.67 / 16.67 |         1 |                              16.67 / 16.67 | 7.16 → 8.09    |
| game / 2       |                  16.66 / 17.01 |                        16.67 / 16.67 |         1 |                              16.67 / 16.67 | 8.09 → 7.90    |
| game / 3       |                  16.64 / 17.50 |                        16.67 / 16.67 |         3 |                              16.67 / 16.67 | 7.90 → 7.29    |

Method: five seconds each of a scrolling text list and 200 moving circles,
reporting commit and presentation intervals separately. The historical GTK
column uses equivalent drawing-area workloads on a private 60 Hz KWin output;
GTK was not rerun. Android presentation intervals numbered 288–297 per
workload/run.

Presentation p50/p95 remains **16.67 / 16.67 ms** in all six observations.
Scroll presentation p99 was 33.33 / 33.33 / 16.67 ms across runs; its maximum
was 66.67 / 116.67 / 116.67 ms. Run 1 also contains a zero-length presentation
interval. Raw traces retain these outliers and discarded feedback; stable
p50/p95 is not a claim that every frame met its deadline.

What changed: [#178](https://github.com/sargunv/linux.apk/pull/178) retains
dma-bufs through presentation and removes CPU frame copies. These pacing
observations do not measure its CPU saving. The 60 Hz presentation cadence was
already 16.67 ms before this change.

## Audio

| Single observation per run; no p50/p95 | Linux.apk run 1 | Linux.apk run 2 | Linux.apk run 3 | Native libpulse-simple, corresponding runs |
| -------------------------------------- | --------------: | --------------: | --------------: | ------------------------------------------ |
| First-sample output estimate           |        58.01 ms |        57.21 ms |        57.07 ms | -2.33 / -3.91 / -0.17 ms‡                  |
| Marker round-trip upper bound          |        93.59 ms |        93.72 ms |        93.50 ms | 13.65 / 12.12 / 15.80 ms                   |
| Raw queued output latency              |               — |               — |               — | 14.71 / 14.64 / 14.70 ms                   |

Method: 48 kHz mono PCM, a 127-sample marker and private PipeWire null sink;
Android extrapolates an AudioTrack timestamp to its first submitted sample.
Concurrent AudioRecord capture detects the marker on the sink monitor, yielding
a round-trip upper bound at read-return, including capture buffering. All three
detections had `capture_peak=16000`. Native estimates from write completion plus
queued latency minus a 100 ms buffer and detects the marker on the same monitor.
Loads: r1 **7.29 → 7.89**; r2 **7.89 → 9.00**; r3 **9.00 → 8.96**.

Median Android output is **57.21 ms** (range 57.07–58.01), down from the
previous single observation of 87.27 ms. Median Android round trip is **93.59
ms** (93.50–93.72); it was previously unavailable because capture returned
silence. This is software loopback, with no physical DAC or acoustic
measurement. The output and round-trip endpoints differ; do not subtract them to
infer capture latency.

What changed: [#172](https://github.com/sargunv/linux.apk/pull/172) adds
device-clock output streaming,
[#173](https://github.com/sargunv/linux.apk/pull/173) halves the normal mixer
period from 20 to 10 ms, and
[#176](https://github.com/sargunv/linux.apk/pull/176) fixes sustained capture
gaps after the capture backend introduced in
[#169](https://github.com/sargunv/linux.apk/pull/169). The new round trip
replaces the previous unimplemented-capture limitation.

‡ Negative native output estimates reflect offset/error in that software
estimator, **not negative physical latency**. Values are retained without
clipping. The native queue estimate and Android timestamp estimate have
different error sources; no output-latency ratio is claimed.

**30-minute playback soak:** continuous 440 Hz AudioTrack playback on this
release stage into a private 48 kHz stereo S16 null sink, with monitor
recording. The same continuity thresholds as #172/#173 were used: two seconds
trimmed from each boundary; 1 ms RMS silence threshold 1,000 S16 units; 440 Hz
second-order prediction residual threshold 100, with outliers grouped within 10
ms. The analyzer was cross-checked against #173's saved failing capture and
reproduced its two discontinuity events and 14 silent 1 ms windows exactly.

| Soak observation                                                         |                Result |
| ------------------------------------------------------------------------ | --------------------: |
| Recorded / analyzed duration                                             | 1,805.65 / 1,801.65 s |
| Pulse underflows, 364 reports                                            |                     0 |
| AudioFlinger track / normal-mixer partial or empty underruns             |                     0 |
| FastMixer scheduling underruns / normal-track partial or empty underruns |                 0 / 0 |
| Silent 1 ms / 10 ms windows                                              |                 0 / 0 |
| Waveform discontinuity events / outlier samples                          |                 0 / 0 |
| Maximum prediction residual                                              |        1.69 S16 units |
| Mean ring fill / downstream queue                                        |       6.73 / 16.00 ms |

Load before → after: **4.87 → 4.24**; 30-second context samples ranged
**4.03–7.54**, with only the owned session broker observed and none after
cleanup. Starting and ending AudioFlinger snapshots show zero track/mixer
underruns and zero write errors. FastMixer cycle scheduling **overruns**
increased 1,004 → 113,656; those count slow cycles, not discarded audio buffers.
The monitor waveform was continuous throughout the analyzed interval.

**No drops were observed with #173 on the quiet machine.** The conditional
30-minute A/B with #173 reverted was therefore not needed, and no revert PR was
opened. This is a successful observation under this workload, not a guarantee
for every host or application. The session, private audio server, null sink and
isolated desktop were stopped after collection.

## GPU

| Aggregate result; no p50/p95 | Linux.apk Android | Native Wayland/GLES | Emulator                    |
| ---------------------------- | ----------------: | ------------------: | --------------------------- |
| glmark2 score                |            24,466 |              33,767 | — (historical boot failure) |
| build scene, duration 2 s    |        25,639 FPS |          31,315 FPS | —                           |
| texture scene, duration 2 s  |        23,294 FPS |          36,221 FPS | —                           |

Method: upstream glmark2
[`22c527cb0556f3a1ac4445aaa52cc532760928d5`](https://github.com/glmark2/glmark2/commit/22c527cb0556f3a1ac4445aaa52cc532760928d5),
`build:duration=2` then `texture:duration=2`, 1280×800, reusing the same locally
built x86_64/API-37 APK and native `glmark2-es2-wayland` as the previous record.
The APK has one SDK-37 declaration, exported activities and C++ exceptions. This
is unpaced scene throughput, not display refresh or an app/game score.

Verified Android renderer:
`ANGLE (AMD, Vulkan 1.4.354 (AMD Radeon 8060S Graphics (RADV STRIX_HALO) (0x00001586)), radv-26.2.5)`;
GLES **3.2**, ANGLE **2.1**, git hash
`8d8796935e4faeaf19e67ac0a5949e71a5252e7f`. Native uses GLES **3.2 Mesa
26.2.5**, radeonsi/ACO on the same Radeon 8060S. Android selected **RGB565,
depth 16, stencil 0**; native selected **RGBA8888, depth 32, stencil 0, no
MSAA**. Different visuals prevent treating the two scores as a controlled
performance ratio. Android's initial `Surface Size: 100x100` is logged before
its resize callback; the window/surface trace confirms **1280×800** content.

Load: **8.48 → 10.40**; complete and harness-valid, with no other session
brokers at either context check. Scores were 23,743 / 35,840 in the previous
record. One observation per side does not establish a repeatable throughput
change.

What changed: [#157](https://github.com/sargunv/linux.apk/pull/157) fixes the
harness launch on Android's desktop display and retains the native score log;
the refreshed stage also includes
[#178](https://github.com/sargunv/linux.apk/pull/178). The old display-0 launch
triggered upstream's self-killing `onPause()` during the move to a desktop
display. No GLES/ANGLE/RADV product fix was needed for that harness bug.

## CPU and memory

| Five-second state; no p50/p95               | Linux.apk CPU, % of one core | Cgroup charged, GiB | Summed PSS, GiB | Emulator                    |
| ------------------------------------------- | ---------------------------: | ------------------: | --------------: | --------------------------- |
| Idle after 60 s settling, no probe activity |                         2.18 |                2.04 |            0.85 | — (historical boot failure) |
| One static colour probe                     |                         5.65 |                2.10 |            0.88 | — (historical boot failure) |

Method: session-cgroup CPU delta over five seconds and end-of-interval
`memory.current`, plus per-process `smaps_rollup` PSS; includes Android, bridge
and broker, excludes the separate nested desktop. PSS was readable for all 80
idle / 81 one-app processes. A local copy of the current benchmark runner adds
only a **60-second wait before idle collection**; no product/source file was
changed. Gate, workload, accounting and collection remain the same.

Load: **10.40 → 6.19**; complete and harness-valid. The previous 95.25% CPU /
2.29 GiB charged / 1.05 GiB PSS idle observation was a **warm post-boot/install
sample**, without the new settling wait. The new 2.18% CPU is a settled sample,
so the entire reduction cannot be attributed to code. One-app CPU was previously
19.24%, charged memory 2.31 GiB and PSS 1.03 GiB. Cgroup charged memory includes
cache; PSS apportions shared pages. The two columns are not interchangeable.

What changed: [#171](https://github.com/sargunv/linux.apk/pull/171) trims boot
receiver caches; [#174](https://github.com/sargunv/linux.apk/pull/174) and
[#175](https://github.com/sargunv/linux.apk/pull/175) remove idle broker-input
and gamepad polling. [#178](https://github.com/sargunv/linux.apk/pull/178)
removes frame copies, relevant to active animation rather than a static idle
sample. This run does not isolate the contributions of those changes from
settling and host load.

## Binder

| Workers / transactions | Linux.apk round trip, µs p50 / p95 | Linux.apk transactions/s | Emulator/kernel baseline             |
| ---------------------- | ---------------------------------: | -----------------------: | ------------------------------------ |
| 1 / 500                |                      50.45 / 83.37 |                   12,866 | — (historical emulator boot failure) |
| 8 / 4,000              |                    269.21 / 342.00 |                   18,362 | — (historical emulator boot failure) |

Method: a synchronous four-byte echo through BinderProxy to a service in a
distinct Android process, 500 calls per synchronized worker; reply validation
and all per-call samples complete. Timing excludes shell launch and service
lookup; throughput uses count/elapsed.

Load: **6.19 → 6.68**; complete and harness-valid. Previous p50/p95 was 59.69 /
80.79 µs with one worker and 263.18 / 305.64 µs with eight; throughput was
11,273 / 20,175 transactions/s. This is a Parcel/echo microbenchmark, not AOSP
`binderThroughputTest -w 8` or evidence that Binder limits a real app.
Historical kernel figures in #46 are not a same-run baseline.

What changed: no Binder-specific change in this performance wave; this is a
fresh measurement on the integrated release stage, not an attributed Binder
optimization.

## Baseline limitations and provenance

- **GTK, historical 2026-10-29:** ad hoc GTK 4.22.5 C drawing-area probe,
  compiled `-O2` with installed GTK/Wayland libraries, same 1280×800 window,
  SPACE colours, scrolling text and 200-circle formula. `GskVulkanRenderer` was
  verified separately; drawing-area content uses Cairo. Text uses host
  Sans/Cairo rather than Android's font/Skia stack. Input/scroll/game were
  collected below 16, loads **7.47 → 7.47**, **7.47 → 7.19**, **7.19 → 7.41**;
  presentation samples 10 / 297 / 298, no discards. GTK draw intervals were
  16.88 / 17.29 ms scroll and 16.64 / 17.51 ms game. Source SHA-256:
  `dbfeaf81bec4854f93c98ec65fc1a9298e508cb8093e53ea02a259bb1a1550b7`.
- **Android emulator, historical 2026-10-29:** SDK emulator 37.3.5.0, build
  16632760; AOSP 17 x86_64/API 37 image 16571990. Private AVD, 4 vCPUs, 4096 MiB
  guest RAM, 1280×800/160 dpi/60 Hz, no window/audio, snapshots or boot
  animation; host MemoryHigh/Max 6/8 GiB. KVM version 12 was available.
  `-gpu host` failed to initialize X/EGL; `-gpu swiftshader` crashed QEMU with
  SIGSEGV about 20 s into boot at 2.1 GiB peak, before ADB. Neither was an OOM.
  Both owned attempts stopped; existing emulators were untouched. Not rerun for
  this refresh; all emulator comparisons remain unavailable. No older-API
  substitute was used.
- **Physical input/audio:** no camera/photodiode or wired acoustic loopback was
  used. The virtual output has no photons to measure. Android audio capture now
  detects the private sink's monitor; this remains software loopback rather than
  a microphone or DAC measurement.
- **Waydroid:** not provisioned; its root services and Binder setup remain
  outside this rootless benchmark environment.

New raw traces and result JSON remain local under `out/bench/`; the release
build log, runner copy, reused glmark2 binaries, soak PCM/analysis and context
samples are under `out/refresh/`. Nothing from those directories is committed.
The one excluded startup attempt used an overlong instance/socket path and
failed before boot or measurement; fresh shorter names were used for all
published collections. A short preliminary soak without verbose Pulse counters
was stopped and excluded before starting the full instrumented soak. Historical
GTK/emulator sources and artifacts remain in the previous record's local
`out/bench-record/`. The dated record still leaves physical and emulator
comparisons open; it does not complete every comparison proposed in #46.

*AI-assisted — Tool: Codex; model: openai/gpt-6.1-sol*
