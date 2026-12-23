# Camera

**Status: works on Fedora 45, but the picture looks unprocessed and the privacy light stays
off while it is in use.** Until this is fixed, it is best to turn the camera off in the BIOS
setup. Work on a fix is ongoing.

The laptop has an 8 MP camera (OmniVision OV08X40) and an IR camera (Himax HM1092), both
behind the Intel IPU6 (PCI `8086:7d19`). There is no camera shutter.

## Fedora 43 and 45

| | Fedora 43 | Fedora 45 |
|---|---|---|
| Camera found by apps | No | Yes |
| Picture | | Looks like raw sensor output, without colour or brightness correction |
| Privacy light | | Stays off |

On Fedora 45, `cam -l` (from `libcamera-tools`, version 0.7.2) lists one camera:

```
Available cameras:
1: Internal front camera (\_SB_.PC00.LNK1)
```

The IR camera is not listed.

## Choosing the right camera

Besides the camera from `libcamera`, which apps show as **Built-in Front Camera**, PipeWire
lists dozens of raw IPU6 devices, each shown as **ipu6 (V4L2)**. If one of these is the
default, apps open it and show a black picture. This happened with GNOME Snapshot on the
Fedora 45 live image.

Choose **Built-in Front Camera** in the app. To make it the default, find its number in the
`Sources` list under `Video`, then set it:

```
wpctl status
wpctl set-default <number>
```

The picture then looks as described above: unprocessed, with the privacy light off.

**Undo:** `wpctl clear-default`

## IR camera

The IR camera does not work, so face login (for example with Howdy) is not possible. The
kernel finds its sensor (`Found supported sensor HIMX1092:00` in the kernel log) and
registers its illuminator, but kernel 7.3.8 has no driver for the Himax HM1092 sensor
itself, so no driver binds to `i2c-HIMX1092:00`. Drivers for this sensor have been
proposed on the linux-media mailing list since June 2026 but are not in this kernel.

## Privacy light

The light next to the camera does not turn on while the camera is in use, so there is no
sign that it is recording. The kernel registers a light only for the IR camera's
illuminator (`HIMX1092_00::ir_flood_led` in `/sys/class/leds`), and none for the 8 MP camera.

The kernel also logs this when the USB bridge that controls the camera's power and lights
starts. Whether it is related has not been checked:

```
gpio_usbio.usbio-gpio usbio.usbio-gpio.0: [Firmware Bug]: GPIO 4 is not in FW pins bitmap
```

## Recommendation

Until the privacy light works, turn the camera off in the BIOS setup. Apps then cannot
use it at all.

> [!TIP]
> Turning the camera off does not affect the presence sensor.

The unprocessed picture is not a safeguard. It already shows shapes and colours, so an app
that reads the camera could turn it into a normal picture, and the light would stay off the
whole time. This has been tried: a photo saved by GNOME Snapshot was turned into a
picture with a recognisable face, using only a few lines of common image processing
(joining the two half-height copies of the frame, denoising and per-channel colour
correction).

**Undo:** turn it back on in the BIOS setup.

## Kernel log

After each boot or resume, the kernel logs this once or more:

```
auxiliary intel_ipu6.psys.40: Failed to get runtime PM
```

The IPU still powers down when the camera is not in use (its runtime PM status is
`suspended`), so the message does not seem to keep it awake. Its effect, if any, is
unknown.
