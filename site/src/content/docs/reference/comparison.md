---
title: Upstream, and this fork
description: What upstream's Turing Pi 2 BMC firmware does and what this fork does instead, set side by side, with where each difference was measured.
slug: reference/comparison
tp:
  htmlTitle: Upstream vs this fork
  ogTitle: Upstream vs this fork
---

Every number here was measured on a running board or read from a live server,
on **2026-09-08**, and re-measured on 2026-09-09 where it says so. Where a
claim could not be checked, it says so.

## The two upstreams disagree with each other

Turing Pi publishes firmware by two routes, and they do not agree:

| route | newest | checksums |
|---|---|---|
| [GitHub releases](https://github.com/turing-machines/BMC-Firmware/releases) | **v2.1.0** | — |
| [firmware.turingpi.com](https://firmware.turingpi.com/turing-pi2/) | **v2.0.5** | **none published** |

The mirror is what the stock web interface follows. On a board running anything
newer, following it walks the board *backwards*.

:::note[No checksums at all]
`SHA256SUMS`, `sha256sum.txt`, `sha256` and `checksums.txt` all return 404
on the mirror. An image from there is trusted on TLS and nothing else —
which is why this fork labels such a source **TLS only** rather than
pretending it was verified.
:::

Both routes ship as sources in this fork, precisely so the disagreement is
visible on one page rather than discovered later.

## Platform

| | upstream | fork |
|---|---|---|
| Kernel | 6.8 — not a longterm release | **6.12.109 LTS** |
| Buildroot | 2024.05.1 (EOL) | **2025.02.17 LTS** |
| Rust | 1.85.0 | **1.98.1** |
| Image size | — | 37.8 MB (v2.15.0), 80 % of the UBI slot; build fails at 90 % |

## Updating

| | upstream | fork |
|---|---|---|
| Bad image | power cut, hard-cutting four modules | **reboots back by itself** |
| Modules during a flash | power-cycled | **untouched** (v2.5; a v2.4 from the update into v2.65.0, seen by one reader) |
| What is staged | not reported | **version, checksum, source** |
| Newer release available? | mirror that stops at v2.0.5 | **from any configured source** |
| Install a chosen version | — | **from the web interface** |

**The gate's record is a counter the board keeps**, not a number written here:
`bmcd_firmware_promotion_total{result}`. One rollback in that record was
deliberate, to prove the gate could refuse. The figures are on
[the gate's record](/reference/gate-history/).

Every time, each module's uptime advanced by exactly the wall-clock duration
of the flash, which is the evidence that nothing was reset.

*This paragraph used to say "fifteen consecutive times", and elsewhere this
site said nineteen. Both were counted by hand and both had drifted by the time
a metric existed to check them. Then this paragraph quoted the counter's value
in prose and drifted too, from 14 to 17 in a day. The number now appears in
exactly one place, written there from the board by `just refresh-gate-history`.*

:::caution[What the gate cannot see]
It checks that the daemon answers, that the switch ports exist, that the
image is the one that was staged and that `/metrics` answers. An image
whose *new feature* is broken passes all four. This fork's own metrics
endpoint could once have shipped completely broken and been promoted
happily — that check was added afterwards — which is why release
verification is explicit and written down, not left to the gate.
:::

## Hardware the board could not see

| | upstream | fork |
|---|---|---|
| SoC temperature | **none** — no thermal node in any device tree | reads through `thermal_zone0` |
| Fan | fixed persisted speed | **kernel-driven** from that sensor, and holdable |
| Switch port state | not exposed | per-port link, speed, counters |
| Module power-on time | one shared bit, correct only for node 1 | **per node, as a duration** |

The temperature sensor is the clearest example. The driver was compiled in and
never probed, because mainline describes no thermal node for this SoC — so the
fan ran flat out with nothing to regulate against. Adding the node to the board
device tree is what made both work.

## Monitoring

A [catalogue of metric families](/reference/metrics/), none of which existed
upstream. Where it is served is the part worth noting: since v2.15.0
`/metrics` is on **its own listener, port 9110**, plain HTTP and no credential
— a port that reaches nothing else, so a scrape config cannot power-cycle a
module or flash the board. Earlier releases bought the same property with a
token; the port gives it without a secret to keep.

Upstream has no metrics endpoint, so it has no equivalent question.

## What is still missing

Honest gaps, not roadmap:

- **A watchdog that covers everything.** Since v2.67.0 the hardware watchdog
  runs on v2.5 boards, and an image that hangs between its start and the gate
  goes back by itself. A hang earlier in the boot still needs physical access,
  and on a v2.4 board the watchdog is off, because its reset cuts the power of
  the modules.
- **A usable TLS certificate.** The daemon mints a self-signed one only when
  the files are *missing*; if it finds an expired one it uses it. The
  certificate on the reference board was issued June 2025 and **expired in
  July 2025** — RSA, no subject-alternative name, and on the overlay, so it
  has survived every upgrade this fork has shipped. There is no path to
  install a real one but `scp`.
- **A flash that targets the module you chose.** On v2.5 boards the daemon
  writes to whichever module is in maskrom *first* and reports success,
  whatever was selected. With one module in maskrom this is correct; with two
  it is a coin toss, and the interface now says so in red.
- **VLAN filtering and STP** on the switch: `br0` bridges all six ports flat.
