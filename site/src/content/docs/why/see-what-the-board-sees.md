---
title: See what the board sees
description: Why the board's temperature and fan readings belong together, and what upstream's firmware never described.
slug: why/see-what-the-board-sees
---

This is the argument behind [See what the board sees](/features/see-what-the-board-sees/), with the measurements that back it. The feature page is the short version.

This fork adds the sensor to the device tree and lets the kernel's thermal
governor drive the fan from it. That is a two-line change with a consequence
worth an article: the board became explicable.

## "Why is the fan on 4?"

That question is what started this. A fan control showing `4` with no
explanation reads as *someone set this to 4*, and the honest answer is that
nobody did — the governor did, and it was right.

The governor is `step_wise`. The device tree declares five trip points, and
the fan's step follows the highest `active` trip the board is above:

| trip | temperature | fan step |
|---|---|---|
| `fan_min` | 20 °C | 3 |
| `fan_low` | 45 °C | 4 |
| `fan_mid` | 60 °C | 5 |
| `fan_high` | 70 °C | 6 |
| `hot` | 95 °C | kernel escalation |

So a board sitting at 50 °C is on step 4 because it is above 45 and below 60.
There was never a mystery — only a number with its reason removed.

The daemon now reports the trips it read from sysfs, and both clients say
which one is in force:

```console
$ tpi thermal
bmc-thermal    50.0 C
               above the 45 C trip
pwm-fan        step 4 of 6  (40% duty)
```

The 40% is not step 4 of 6 as a fraction. It is the PWM duty that step
commands, read from the board's own `cooling-levels` table — which is
`0, 16, 32, 64, 102, 170, 254` and is not linear. An interface that divided
4 by 6 and said 67% would be inventing a number about hardware it had not
looked at.

## And when you want the fan somewhere else

Reading the governor's mind is most of the answer. The rest is being able to
overrule it — and until v2.14.0 the interface offered a slider that could not.
Dragging it wrote a step the kernel took back within a poll, so the control
appeared to work, sprang back, and taught the operator not to trust the page.

The slider now sits behind an explicit **Override** switch, which pauses the
zone's governor for as long as it is on:

```console
$ tpi cooling set "system fan" 6 --hold
$ tpi cooling status
|----Device-----|-Speed-|-Max Speed-|-Governor-|
|system fan     |      6|          6|    paused|

$ tpi cooling set "system fan" --auto
```

Turning it on does not move the fan. Whatever step the governor has it on
becomes the step it is held at, so the only thing that changes is who is
deciding.

The switch appears **only where a step would actually hold** — where the daemon
reports both a governor it can pause and the state of that governor. On an
older daemon there is no switch and the plain slider stays, under its note
admitting the governor undoes it. A control that visibly fails is worse than
one that admits it cannot.

:::caution[What is not underneath you]
This board declares no `critical` trip. Nothing shuts it down if it gets
hot — with the governor running or paused. So a held fan is taken back
automatically above the zone's hottest `active` trip, 70 °C here, read
from the trips rather than written down as a number.

That is a daemon doing it, not a kernel, which is a weaker guarantee than
it sounds. See [what is and isn't fixed](/reference/known-faults/).
:::

## Read from the board, never written into a client

Every figure above is read at runtime: the trips from `/sys/class/thermal`,
the duty table from the device tree, the step from the cooling device. None
of it is a constant in the daemon or the web interface.

That rule costs a little code and buys the only property that matters here —
the numbers cannot go stale relative to the board they describe. A table
copied into a client is correct until someone changes the device tree, and
then it is a confident lie.

## A catalogue, not a number

Upstream exposes no metrics at all. This fork serves
[a catalogue of them](/reference/metrics/):
temperatures and the cooling state, per-port switch traffic and errors, node
power and uptime, NAND wear, memory and load, the clock's discipline and
offset, the firmware slots, and the health gate's own record.

They are served on **a port that reaches nothing else** — `9110`, plain HTTP,
no credential. Adding metrics behind the root password would have been worse
than having none — a scrape config is a file on another machine, and it should
not be able to power off a node.

:::note[One of these is about this fork's own mistakes]
`bmcd_process_resident_bytes` was added on 2026-09-09, the night a board
ran out of memory and stopped answering. The board-level memory metric
could show *that* it was being consumed and not *by what*, so the
diagnosis had to be argued from timing. One number closes that gap. See
[what is and isn't fixed](/reference/known-faults/).
:::

## Our own metrics and logs, in the format of OpenTelemetry

OpenTelemetry is an open standard for logs, metrics and traces. We decided on
29 December 2026 that the firmware speaks this standard, but **without the
official library**:

- **Metrics** stay as they are. The OpenTelemetry Collector
  [reads them today](/reference/metrics/#with-opentelemetry).
- **Logs** get a small sender of our own, which sends them as OTLP over HTTP.
  It is in firmware **v2.72.0**. It is off until you enter the address of your
  server and turn it on: see
  [Send the logs to another machine](/guides/send-the-logs/).
- **Traces** are not planned. The daemon is one small program with short
  requests, so they would show little.

We measured both ways before we decided. Each line is the same daemon
(2.59.1), built for the board, plus the part named there:

| What is added | More in the image | Memory in use | Time to stop when the log server does not answer |
|---|---|---|---|
| Nothing | | 7.5 MB | 0.3 s |
| Our sender, logs | 106 KB | 8.7 MB | 0.6 s |
| Official library, logs | 123 KB | 8.9 MB | 0.8 s |
| Official library, logs and metrics | 287 KB | 9.6 MB | 5.8 s |
| Official library, logs, metrics and traces | 365 KB | 11.2 MB | 5.8 s |

The image sizes are for the board, compressed in the same way as in the
firmware. Memory and stop time were measured on a PC, so use them only to
compare the lines. The lines with the library are the smallest case: our
sender already has its settings, its API and the kernel's messages in it, and
with the library these would come on top.

**So size did not decide it.** The board has room for both. These points did:

- **When the log server is away**, our sender keeps up to 1000 lines (at most
  512 KB) and tries again. The library (version 0.33.1) tries for at most
  10 seconds with its normal settings and then drops those lines. A restart of
  the log server can take longer than that.
- **When the queue is full**, our sender drops the oldest lines and counts
  them, and the board can show the number. The library drops the newest lines,
  and its count is not open to our program.
- **Restarting the daemon** must be quick. The metrics part of the library
  waits up to 5 seconds for a silent server, and this time is fixed in its code.
- **New settings** must work without a restart. The library is built for
  settings that stay the same while a program runs.

The price is that we maintain our sender ourselves. It sends the standard
format, so your server sees no difference: we tested it with the OpenTelemetry
Collector 0.161.0 and VictoriaLogs 1.52.0. We then measured it with
v2.72.0-rc.1 on a v2.5.2 board: 1400 kernel messages waited while the server
was away, and all arrived once and in order. If the library learns to keep logs
while the server is away, we will look at it again.

The discussion is [on GitHub](https://github.com/excavador-turing/BMC-Firmware/discussions/22).

## Where the reading lives

On the Cooling page, and as a row on the Dashboard, since BMC-UI 4.0.0. Before
that it was on Board Health, beside load and memory, from BMC-UI 3.26.0; and
before that on the Settings tab inside the fan card — a reading filed with a
control, so someone asking "is this board hot?" opened the tab called Board
Health, found five other health numbers, and concluded the board could not
tell them.

It shows the temperature, the fan's step, and the trip point that explains the
step, because a step with no reason beside it reads as arbitrary:

```
Temperature   53.8 °C   fan step 5 of 6   above the 45 °C trip
```

The control that commands the fan was kept apart from the reading on purpose.
Since BMC-UI 4.0.0 they are two cards on the same Cooling page, the reading
first.

## What it does not cover

The board reads its own temperature; it does not act on it. There is no `critical` trip, so nothing shuts the board down if it overheats — a held fan is taken back by the daemon above the hottest active trip, which is a weaker guarantee than a kernel doing it. That is [an open fault](/reference/known-faults/), not a setting.

And a reading is not a record. These numbers are what the board says now; keeping them means [scraping the metrics port](/guides/monitor-it/), which is a separate thing to run.

<div class="tp-next tp-next--argument"><a href="/features/see-what-the-board-sees/"><b>Back to the feature →</b><span>The short version: the claim, its numbers and the picture.</span></a><a href="/#demo/fork"><b>See it in the demo →</b><span>The Cooling page, with real readings from a board.</span></a><a href="/guides/monitor-it/"><b>Do it on your board →</b><span>The metrics port, a scrape config and the dashboard.</span></a><a href="/reference/metrics/"><b>The evidence →</b><span>Every family the board can measure, catalogued.</span></a><a href="/why/the-board-describes-itself/"><b>The board describes its own API →</b><span>Where the readings on this page come from.</span></a></div>
