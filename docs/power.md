# Power use

Unless noted, all measurements on this page were taken with the Performance power mode.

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
uses about 0.94 W asleep.

The CPU package uses S0i2.1 during suspend and never reaches S0i2.2. Over 182 hours
asleep, across 12 suspends in one boot, `pmc_core` counted no time at all in S0i2.2:

```
sudo cat /sys/kernel/debug/pmc_core/substate_residencies
```

The counters in this file wrap every 36.4 hours (2^32 ticks at 32,768 Hz), so the
S0i2.0 and S0i2.1 figures are only useful over shorter periods. Between two readings with
10.8 hours of suspend in between, S0i2.1 grew by the same 10.8 hours, so the package stays
in S0i2.1 for nearly all of the time asleep.

`/sys/power/suspend_stats/last_hw_sleep` wraps even sooner, every 71.6 minutes (2^32
microseconds), so after a long suspend it shows far less time than the machine really spent
asleep.

The storage mode in the BIOS setup makes no difference here. With **RAID On** (Intel RST
with VMD), a suspend of 26.7 hours used 0.40 W and spent 99.9% of the time in S0i2.1.

Whether S0i2.2 is reachable on this platform is not known.

## Idle

Screen on, nothing running, brightness at about one third, on battery:

| Power mode | Battery drain | CPU package |
|---|---|---|
| Performance | 6.8 W | about 5 W |
| Balanced | 5.9 W | about 3.5 W |

With the screen on, the system does not enter S0ix (`SYS%LPI` in `turbostat` stays at 0).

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
