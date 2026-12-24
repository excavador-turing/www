---
title: Update the BMC without touching your nodes
description: Why a BMC update leaves the compute modules powered, and the measurements taken across every flash on these boards.
slug: why/update-without-touching-your-nodes
tp:
  ogTitle: Update without touching your nodes
---

This is the argument behind [Update the BMC without touching your nodes](/features/update-without-touching-your-nodes/), with the measurements that back it. The feature page is the short version.

## Why upstream cycles them at all

Not out of malice: the daemon persisted each node's power state to a file and
re-applied it on start. A firmware upgrade restarts the daemon, the daemon
re-applies what the file says, and every module is switched to match — which
means off and on again, whatever it was doing.

The file is also the wrong source. It records what someone last asked for, not
what the hardware is doing, so after any disagreement the daemon confidently
restores a state that was never true.

## What happens instead

The daemon **reads the power state from the hardware on start** instead of
re-applying it from a file. There is nothing to restore, so nothing is
switched. On a v2.5, a module that was running before the upgrade is still running
during and after it, with no interruption to its power.

Staging is separate from applying, too. Writing a new image arms the next
boot and changes nothing else; the board only moves when you reboot it. Right
up to that moment the whole thing is reversible with one `fw_setenv` — and
once it does move, [the image has to prove itself](/features/updates-that-undo-themselves/)
before it is kept.

## Measured on a nine-node cluster

**On a Turing Pi 2 v2.5.** A v2.5 latches the node power rails, so a BMC that restarts leaves them as they were. A v2.4 has no latch and drives the rails from the BMC's own pins, so on a v2.4 any reboot that goes through U-Boot power-cycles all four nodes, whatever the daemon does. See [the fault entry](/reference/known-faults/#the-reboot-dialog-told-v24-owners-their-nodes-keep-running). Until v2.62.0 the reboot into an update, and the rollback reboot, both went through U-Boot. From v2.62.0 they are kexecs, like any other BMC reboot. That alone was not enough: before v2.65.0 the daemon itself can switch a v2.4's nodes off and on again when it starts. An update into v2.65.0 or later, started from v2.62.0 or later, should therefore keep them powered. Everything on this page was measured on v2.5 boards; I have no v2.4 to measure. A reader's v2.4 with one CM5 kept it running through an update and four other reboots, and one earlier update fell back to U-Boot ([#199](https://github.com/excavador-turing/BMC-Firmware/issues/199)). Shut the nodes down before an update there until you have seen one keep them running.

Board B was upgraded from stock firmware to this fork while its four modules
were running Kubernetes workloads, including an etcd member of the cluster's
control plane.

| | |
|---|---|
| Transfer of 36.12 MiB | 26.6 s |
| Reboot, until the board answered again | 48 s |
| Modules power-cycled | **0** |
| Nodes that went `NotReady` | **0** |

The honest detail: the network switch on the board *is* driven by the BMC, so
a BMC reboot does interrupt the modules' **links**, even though their power is
untouched — [the switch ports are visible per module](/reference/api/network/)
if you want to watch it happen. On this run the reboot was quick enough that no node's kubelet
noticed. That is a property of the measurement, not a guarantee — a slower
boot could cross a readiness threshold, and this page says so rather than
claiming an isolation the hardware does not provide.

## What it does not cover

Before this upgrade the expectation written down was that four nodes would
drop and etcd would fall to two of three members. None of that happened.
The prediction is recorded on the ticket beside the result, because a
project that only publishes its correct predictions is not measuring
anything.

<div class="tp-next tp-next--argument"><a href="/features/update-without-touching-your-nodes/"><b>Back to the feature →</b><span>The short version: the claim, its numbers and the picture.</span></a><a href="/#demo/fork"><b>See it in the demo →</b><span>The Power Control page, with every module powered and counted.</span></a><a href="/guides/upgrade-from-stock/"><b>Do it on your board →</b><span>Coming from stock firmware, step by step.</span></a><a href="/reference/comparison/"><b>The evidence →</b><span>This row and twelve others, each with its method.</span></a><a href="/why/updates-that-undo-themselves/"><b>Updates that undo themselves →</b><span>What happens if the image you are updating to is bad.</span></a></div>
