# Linux on the Dell Pro Max 16 Premium (MA16250)

> Unofficial. Not affiliated with or endorsed by Dell or the Fedora Project.

> [!TIP]
> Dell supports this laptop with its OEM Ubuntu 24.04 LTS image, available from
> [Dell's official website](https://www.dell.com/support/product-details/en-au/product/dell-pro-max-ma16250-laptop/drivers). **If you use the official image, you likely do not
> need this repository.**

## Official support

| | | | |
|---|---|---|---|
| Ubuntu | Certified | Core Ultra 7 265H, 32 GB, Intel graphics only | [202504-36597](https://ubuntu.com/certified/202504-36597) |
| | | Core Ultra 7 265H, 32 GB, NVIDIA GPU (`10de:2db8`) | [202504-36641](https://ubuntu.com/certified/202504-36641) |
| | | Core Ultra 9 285H, 64 GB | [202504-36642](https://ubuntu.com/certified/202504-36642) |
| RHEL | Certified | RHEL 9.6 – 9.x | [283917](https://catalog.redhat.com/hardware/system/detail/283917) |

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

## OS installation

Fedora 45 Workstation installs normally. On this laptop it works with either storage mode in
the BIOS setup (AHCI/NVMe or RAID On).

> [!TIP]
> AHCI/NVMe is recommended. See
> [firmware-setup](https://github.com/linux-dell/firmware-setup#storage-mode-satanvme-operation)
> for details, **especially if Windows is installed**.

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
| ➖ | Not supported / not applicable |

| Hardware | ID | Status | Notes |
|---|---|---|---|
| Intel graphics | `8086:7d51` | ✅ | `i915` |
| Internal display, 120 Hz with PSR1 | | ✅ | [No setup needed](docs/power.md#display-psr) |
| Wi-Fi 7 (Intel BE201) | `8086:7740` | ✅ | `iwlwifi` |
| Fingerprint reader (Goodix) | `27c6:634c` | ✅ | Login and `sudo` |
| Suspend (s2idle) | | ✅ | [About 10% of the battery per day](docs/power.md#suspend) (about 0.4 W) |
| **Webcam (8 MP)** | | **⚠️ Privacy warning** | **[See below](#webcam)** |
| IR camera | | ❌ | [No driver yet](#ir-camera) |
| Speakers, microphone | | ✅ | SoundWire, Cirrus Logic amplifiers |
| 3.5 mm jack | | ✅ | Tested with headphones, not with a headset microphone |
| Bluetooth | `8087:0037` | ✅ | `btusb` |
| Keyboard | | ✅ | The Copilot key sends Shift+Super+F23, which can be used as a custom shortcut in GNOME |
| Haptic touchpad | `27c6:0f62` | ✅ | Clicks work without the kernel's haptic support |
| Touchscreen | `2808:3dc2` | ✅ | Multi-touch |
| Thunderbolt 5, DisplayPort over USB-C | `8086:5780` | ❓ | |
| Battery status and charging | | ✅ | |
| Charging limits | | ✅ | [See below](#charging-limits) |
| Ambient light sensor | | ✅ | Automatic screen brightness in GNOME |
| Presence sensor | | ✅ | GNOME does not use it. Also reports whether you look at the screen, and how far away you are. Detects nobody while the camera is covered |
| SD card reader | `10ec:5264` | ✅ | `rtsx_pci` |
| HDMI | | ✅ | |
| **NPU** | `8086:7d1d` | **⚠️ Privacy warning** | **[See below](#npu)** |

## AI capability

See [benchmark](docs/npu.md#inference).

## Known issues

### Webcam

**Problem:** the picture looks like raw sensor output, without colour or brightness
correction, and the privacy light stays off while the camera is in use, so you cannot tell
when it is recording.

**Solution:** none yet. Until it is fixed, turn the camera off in the BIOS setup. The
privacy light is fixed in the kernel, expected in 7.5. Details: [Camera](docs/camera.md).

> [!TIP]
> Turning the camera off does not affect the presence sensor.

### IR camera

**Problem:** the kernel has no driver for its sensor (Himax HM1092), so the IR camera does
not work.

**Solution:** none yet. Driver patches have been proposed on the linux-media mailing list
but are not in the kernel. Dell's Ubuntu image for this laptop has no driver for it either.
Details: [Camera](docs/camera.md#ir-camera).

### NPU

**Problem:** OpenVINO lists the NPU, but compiling any model for it fails with
`ZE_RESULT_ERROR_UNSUPPORTED_FEATURE`, because Fedora's `intel-npu-driver` does not include
the model compiler. Also, OpenVINO sends telemetry by default.

**Solution:** use the compiler library from Intel's `linux-npu-driver` release of the same
version, and turn off OpenVINO's telemetry. Steps:
[npu-intel-3720](https://github.com/linux-dell/npu-intel-3720#setup).

### Charging limits

**Problem:** GNOME's Preserve Battery Health, and the BIOS setting it uses (Custom
charging with start and stop levels), may not work:

- With a BIOS admin password set, Linux cannot change the limits, and GNOME goes back to
  Maximize Charge after every reboot. See
  [firmware-setup](https://github.com/linux-dell/firmware-setup#admin-password-and-battery-charge-limits).
- Even with the limits set, the laptop at first ignored them and charged to 100%, whether
  they were set in the BIOS setup or from Linux. It started to stop at the limit only after
  the limits were changed once from Linux to different values. From then on it kept
  stopping at the limit after unplugging, suspend and reboots, also with new values set in
  the BIOS setup. Why it ignored them before is not known.

**Solution:** remove the BIOS admin password. Then, in GNOME Settings, under Power, switch
Battery Charging to Maximize Charge and back to Preserve Battery Health once. To check,
plug in while the battery is above the stop level: `/sys/class/power_supply/BAT0/status`
should read `Not charging`.

GNOME uses the start and stop levels stored in the BIOS (change them in the BIOS setup).
Choosing Maximize Charge switches the BIOS charging mode to Standard.

## Guides

- [Power use](docs/power.md): suspend, idle, display self refresh (PSR)
- [Camera](docs/camera.md): why it is best turned off for now
- [NPU](docs/npu.md): setup, driver tests, and inference speed and power compared with the CPU and GPU

## Licence

[MIT](LICENSE)
