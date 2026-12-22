# NPU

**Status: works on Fedora 45 after one extra step.** The NPU (Intel NPU 3720, "Intel AI
Boost", PCI `8086:7d1d`) passes Intel's driver tests and runs inference through OpenVINO
at its full clock in every power mode. On this laptop's own test model, though, the
integrated GPU is faster and uses less energy per result.

## Setup

The kernel driver (`intel_vpu`), the firmware and the user-space driver are all in
Fedora. What is missing is the model compiler: Fedora's `intel-npu-driver` package does
not include it, so OpenVINO lists the NPU but compiling any model for it fails with
`ZE_RESULT_ERROR_UNSUPPORTED_FEATURE`. Intel ships the compiler,
`libnpu_driver_compiler.so`, in the `intel-driver-compiler-npu` package of its
[linux-npu-driver](https://github.com/intel/linux-npu-driver/releases) releases, built
for Ubuntu. Taking the library from the release of the same version as Fedora's driver
(1.32.0) and pointing `LD_LIBRARY_PATH` at it is enough; nothing has to be installed
system-wide.

Tested with:

| | Version |
|---|---|
| Kernel | 7.3.8 |
| `intel-npu-firmware` | 20261124 (firmware version 20261028) |
| `intel-npu-driver` | 1.32.0 |
| `intel-compute-runtime` | 26.44.40734.11 (for the integrated GPU) |
| OpenVINO | 2026.5.1, from pip |

After upgrading `intel-npu-firmware`, run `sudo dracut -f` before rebooting: Fedora puts
the NPU firmware into the initramfs, and the package upgrade does not rebuild it, so the
old firmware stays in use.

## Driver tests

Intel's `npu-kmd-test` and a subset of `npu-umd-test` (from `intel-npu-driver-test`), run
on battery in Balanced mode and on AC in Performance mode, with the same result:

| | Result |
|---|---|
| `npu-kmd-test` | 91 passed, 5 skipped |
| `npu-umd-test` | 131 passed, 27 skipped, 4 failed |
| NPU clock while busy | 1600 MHz, the maximum, in both modes |

The four failures are `CommandMemoryFill.FillMemoryWithPattern/1` and `/2`, and
`CommandMemoryFill.FillMemoryWithPatternUseEventSync/1` and `/2`. They fail on another
computer with the same NPU as well, and with older firmware. Inference is not affected.

## Inference

A small CNN (12 convolution layers, input 224×224, random weights, ONNX) run with
OpenVINO's `benchmark_app` (throughput mode) for 20 s on each device, 3 runs per power
condition, with the screen off. Power is the CPU package power (RAPL), which includes the
integrated GPU and the NPU; idle is the package power with nothing running. Ranges are
over the 3 runs.

| | Battery, Balanced | Battery, Performance | AC, Balanced | AC, Performance |
|---|---|---|---|---|
| Idle | 3.2 W | 6.4–6.6 W | 3.1 W | 5.9–6.9 W |
| CPU | 77–78 FPS, 24 W | 136–139 FPS, 78–80 W | 78–79 FPS, 25 W | 137–141 FPS, 79–85 W |
| Integrated GPU | 720–723 FPS, 17–18 W | 853–889 FPS, 31–33 W | 718–722 FPS, 17–18 W | 963–969 FPS, 35–38 W |
| NPU | 502–503 FPS, 16 W | 525–526 FPS, 25 W | 502–503 FPS, 16 W | 528 FPS, 25 W |

- The NPU runs at 1600 MHz in every condition. Performance mode makes it only about 4.5%
  faster, for about 9 W more.
- Power source makes no difference in Balanced mode. In Performance mode, only the
  integrated GPU is faster on AC, by about 10%.
- In Balanced mode the integrated GPU gives about 41 FPS per watt (about 50 counting only
  the power above idle), the NPU about 32 (about 40). The NPU's advantage here is that it
  leaves the GPU and CPU free, not speed or efficiency. Other models may give other
  results.
- First compile with an empty cache: NPU about 180 ms in Performance mode and 300–460 ms
  in Balanced mode; integrated GPU about 800 ms and 1.8–2.2 s. From the cache: NPU about
  20–40 ms, integrated GPU about 220–560 ms.
