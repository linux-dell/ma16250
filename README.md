# Linux on the Dell Pro Max 16 Premium (MA16250)

> Unofficial. Not affiliated with or endorsed by Dell or the Fedora Project.

> [!TIP]
> Dell supports this laptop with its OEM Ubuntu 24.04 LTS image, available from
> [Dell's official website](https://www.dell.com/support/product-details/en-au/product/dell-pro-max-ma16250-laptop/drivers). **If you use the official image, you likely do not
> need this repository.**

## Official support

| | Supported | | Certificate |
|---|---|---|---|
| Ubuntu | Yes | Core Ultra 7 265H, 32 GB, Intel graphics only | [202504-36597](https://ubuntu.com/certified/202504-36597) |
| | | Core Ultra 7 265H, 32 GB, NVIDIA GPU (`10de:2db8`) | [202504-36641](https://ubuntu.com/certified/202504-36641) |
| | | Core Ultra 9 285H, 64 GB | [202504-36642](https://ubuntu.com/certified/202504-36642) |
| RHEL | Yes | | [283917](https://catalog.redhat.com/hardware/system/detail/283917) |

## Test machine

**Ownership**: I currently have this device

| | |
|---|---|
| CPU | Intel Core Ultra 7 265H |
| Memory | 32 GB LPDDR5X, 8400 MT/s, soldered |
| Storage | Two M.2 slots, both PCIe 4.0 x4, both work |
| GPU | Intel Arc 140T (integrated), no discrete GPU |
| Display | 16-inch tandem OLED, 3840x2400, 30–120 Hz variable refresh, HDR, touch |
| Camera | 8 MP with IR, no shutter |
| Input | Haptic touchpad, fingerprint reader (both Goodix), backlit keyboard with Copilot key |
| Battery | 6-cell, 96 Wh, Long Life Cycle (LCL) |
| Charger | 100 W USB-C |
| BIOS | 1.12.0 (2026-07-14), Secure Boot enabled |
| OS | Fedora Workstation 45, kernel 7.3.8, GNOME 51 on Wayland |

> [!NOTE]
> The tests use Fedora, but this repository prefers solutions that work on any
> distribution.

## Installation

Nothing special is needed. Fedora Workstation installed normally and booted straight
away, with no workarounds. Everything in this repository is about what comes after.

The storage mode in the BIOS setup (**AHCI/NVMe** or **RAID On**, which is Intel RST with
VMD) does not matter for installing. With either one, the installer sees both SSDs and an
installed system boots. On some Dell models this option only shows after turning on
**Advanced Setup** in the top left of the BIOS setup. Suspend also uses the same power with
either mode (about 0.4 W). This machine is otherwise tested with AHCI/NVMe.

Switching the mode can swap the disk names (`nvme0n1` and `nvme1n1`). Fedora mounts its
disks by UUID, so it is not affected, but scripts or commands that name a disk directly
would then point at the other one.

If you dual boot, note that Windows is less forgiving: a Windows 11 installed with
AHCI/NVMe fails to boot with `INACCESSIBLE_BOOT_DEVICE` (0x7B, on a black screen) after
switching to RAID On. Switching back makes it boot again straight away, without asking for
the BitLocker recovery key.

## Hardware status

As of Fedora 45.

| | Meaning |
|---|---|
| ✅ | Works out of the box |
| ✳️ | Works, but worth a look, for example something to optimise |
| ☑️ | Works after extra steps, such as installing a driver or running a script |
| ❗ | Works, but with a problem that affects use |
| **⚠️** | **Needs action from the user to avoid a problem** |
| 🔄 | Work in progress by us |
| ❌ | Does not work, or no solution found yet |
| ❓ | Unknown or not tested |

| Hardware | ID | Status | Notes |
|---|---|---|---|
| Intel graphics | `8086:7d51` | ✅ Works | `i915` |
| Internal display, 120 Hz with PSR1 | | ✅ Works | [No setup needed](docs/power.md#display-psr) |
| Wi-Fi 7 (Intel BE201) | `8086:7740` | ✅ Works | `iwlwifi` |
| Fingerprint reader (Goodix) | `27c6:634c` | ✅ Works | Login and `sudo` |
| Suspend (s2idle) | | ✅ Works | [About 10% of the battery per day](docs/power.md#suspend) (about 0.4 W) |
| **Webcam (8 MP)** | | **⚠️ Picture looks unprocessed, privacy light stays off** | **[Best turned off in the BIOS until fixed](docs/camera.md)** |
| IR camera | | ❌ No driver | [The kernel has no driver for its sensor yet](docs/camera.md#ir-camera) |
| Speakers, microphone | | ✅ Works | SoundWire, Cirrus Logic amplifiers |
| 3.5 mm jack | | ✅ Works | Tested with headphones, not with a headset microphone |
| Bluetooth | `8087:0037` | ✅ Works | `btusb` |
| Keyboard | | ✅ Works | The Copilot key sends Shift+Super+F23, which can be used as a custom shortcut in GNOME |
| Haptic touchpad | `27c6:0f62` | ✅ Works | Clicks work without the kernel's haptic support |
| Touchscreen | `2808:3dc2` | ✅ Works | Multi-touch |
| Thunderbolt 5, DisplayPort over USB-C | `8086:5780` | ❓ Not tested | |
| Battery status and charging | | ✅ Works | Charge limits can be set |
| Ambient light sensor | | ✅ Works | Automatic screen brightness in GNOME |
| Presence sensor | | ✅ Works | GNOME does not use it. Also reports whether you look at the screen, and how far away you are. Detects nobody while the camera is covered |
| SD card reader | `10ec:5264` | ✅ Works | `rtsx_pci` |
| HDMI | | ✅ Works | |
| NPU | `8086:7d1d` | ☑️ Works | [OpenVINO needs Intel's NPU compiler, which Fedora does not include](docs/npu.md) |

## Guides

- [Power use](docs/power.md): suspend, idle, display self refresh (PSR)
- [Camera](docs/camera.md): why it is best turned off for now
- [NPU](docs/npu.md): setup, driver tests, and inference speed and power compared with the CPU and GPU

## Licence

[MIT](LICENSE)
