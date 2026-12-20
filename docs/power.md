# Power use

All measurements on this page were taken with the Performance power mode.

## Suspend

The only suspend mode available is `s2idle`. Measured with the lid closed on battery:

| | |
|---|---|
| Time asleep | 117 hours |
| Average power | **0.39 W** |
| Battery loss per day | **about 10%** |
| Full battery lasts | about 10 days |
| Time in the deepest idle state (S0ix) | nearly all |
| Battery capacity reported by Linux | 92.7 Wh (98% health) |

This figure comes from a single test. For comparison, the Dell Pro Max 18 Plus (MB18250)
[uses about 0.94 W](https://github.com/linux-dell/mb18250/blob/main/docs/power.md#suspend)
asleep.

The CPU package uses S0i2.1 during suspend and never reaches S0i2.2. After a week of uptime
with several suspends, `pmc_core` reported:

| Substate | Time |
|---|---|
| S0i2.0 | 1.8 s |
| S0i2.1 | 26.4 hours |
| S0i2.2 | 0 |

Whether S0i2.2 is reachable on this platform is not known.

## Display (PSR)

PSR (Panel Self Refresh) lets the panel show a still image from its own memory, so the
GPU can idle. It works out of the box on the internal display, with default `i915`
settings, but only as PSR1. The panel reports support for PSR1 only, not PSR2 or Panel
Replay. To check, run this and leave the mouse and keyboard alone for a few seconds:

```
sudo sh -c 'sleep 5; cat /sys/kernel/debug/dri/0000:00:02.0/eDP-1/i915_psr_status /sys/kernel/debug/dri/0000:00:02.0/eDP-1/i915_psr_sink_status'
```

The important lines, from this machine:

```
Sink support: PSR = yes [0x01], Panel Replay = no, Panel Replay Selective Update = no, Panel Replay DSC support = not supported
PSR mode: PSR1 enabled
Source PSR/PanelReplay status: SRDENT [0x40010000]
Sink PSR status: 0x2 [active, display from RFB]
```

`SRDENT` is the GPU side idling, and `display from RFB` is the panel using its own memory.
