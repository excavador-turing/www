---
title: Roadmap
description: 'What is planned for the Turing Pi 2 BMC firmware and what has shipped: 16 open ideas ordered by your vote, proposed and voted on in GitHub Discussions.'
slug: roadmap
tableOfContents: false
tp:
  hideTitle: true
---

<div class="tp-hero-band">

<span class="tp-eyebrow">Roadmap</span>
# 16 things planned. Your vote orders them.

<p>Every card is a GitHub Discussion. Upvote the ones you want and this page reorders itself: the votes are read every hour, so a vote cast now is on the page within one. Not on the list? <a href="https://github.com/excavador-turing/BMC-Firmware/discussions/new?category=ideas">Propose it</a> — a sentence about the problem is enough.</p>

</div>

<div class="tp-proof">
<div><b>16</b><span>planned, ordered by votes</span></div>
<div><b>47</b><span>votes cast, read hourly</span></div>
<div><b>5</b><span>shipped from this list</span></div>
</div>

<div class="tp-ideas">
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/29"><b class="tp-idea__votes">5<small>votes</small></b><span class="tp-idea__title">Manage the BMC&#x27;s SSH keys and change its password from the interface and the fleet</span><span class="tp-idea__what">The only way to put an SSH key on the BMC, or take one off, is to log in over SSH and edit <code>/root/.ssh/authorized_keys</code> by hand.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/26"><b class="tp-idea__votes">2<small>votes</small></b><span class="tp-idea__title">Choose the self-signed certificate&#x27;s key type and validity</span><span class="tp-idea__what">When no operator certificate is installed the board issues its own: EC P-384, real names, 825 days, renewed 30 days out.</span><span class="tp-idea__status">Closed</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/174"><b class="tp-idea__votes">2<small>votes</small></b><span class="tp-idea__title">Version update notification</span><span class="tp-idea__what">- **BMC-Firmware:** report fix releases of the two bases the image is built on, and nothing else.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/177"><b class="tp-idea__votes">2<small>votes</small></b><span class="tp-idea__title">MCP Interface</span><span class="tp-idea__what">I have been away from development of the BMC for a while.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/198"><b class="tp-idea__votes">2<small>votes</small></b><span class="tp-idea__title">OIDC login</span><span class="tp-idea__what">would be nice to be able to login to the webui through oidc authority (zitadel, authentic etc)</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--started" href="https://github.com/excavador-turing/BMC-Firmware/discussions/22"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">OpenTelemetry: traces, logs and metrics over OTLP, opt-in</span><span class="tp-idea__what">The board already exposes Prometheus metrics on their own credential-free listener, which is the right thing when the cluster is down.</span><span class="tp-idea__status">Logs shipped in v2.72.0</span></a>
<a class="tp-idea tp-idea--started" href="https://github.com/excavador-turing/BMC-Firmware/discussions/23"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">SD card: checksums computed on the board, upload, rename and move</span><span class="tp-idea__what">The interface can now list what is on the card and say which files can be written to a module (v3.25.0).</span><span class="tp-idea__status">Listing shipped in v3.25.0; the rest is open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/173"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">Firmware Hardening</span><span class="tp-idea__what">*Updated 30 Dec 2026.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/186"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">ge0 and ge1 LAG bonding modes - add static LAG (balance-xor) option</span><span class="tp-idea__what">Currently the ge0 and ge1 port bonding only supports 802.3ad.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/310"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">Node management</span><span class="tp-idea__what">Updated 30 December 2026, after the maintainer’s reply on this discussion.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/318"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">Stubbed bmcd container for API consumers</span><span class="tp-idea__what">Updated 30 December 2026, after the maintainer’s reply on this discussion.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/320"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">U-Boot vanilla packaging and version bump</span><span class="tp-idea__what">- **U-Boot version**: the vanilla U-Boot release this firmware builds.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/328"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">Linux 7.3 longterm kernel upgrade</span><span class="tp-idea__what">Pin Linux **7.3.11** (23 Dec 2026), or the newest 7.3.y when work starts.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/332"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">After a power cut: a restore policy, a start order and a start delay for each node</span><span class="tp-idea__what">**The problem**</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/337"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">Linux storage gadgets for node msd: all disks, ~37 MB/s, CM4/CM5/RK1/Orin, plus inventory</span><span class="tp-idea__what">Today <code>tpi advanced msd</code> / flashing exports only the eMMC of a CM4 or RK1, at about 10-13 MiB/s.</span><span class="tp-idea__status">Open</span></a>
<a class="tp-idea tp-idea--open" href="https://github.com/excavador-turing/BMC-Firmware/discussions/340"><b class="tp-idea__votes">1<small>vote</small></b><span class="tp-idea__title">React to a UPS over the network: show its state, shut the nodes down cleanly</span><span class="tp-idea__what">*This post was drafted by an AI agent working with me.</span><span class="tp-idea__status">Open</span></a>
</div>

Something broken rather than missing? [Report it](/feedback/), and read [what is and isn't fixed](/reference/known-faults/) first, because it may already be there.

## Shipped from this list

Voted for, built, released. Each card still opens its discussion.
<div class="tp-ideas tp-ideas--done">
<a class="tp-idea tp-idea--shipped" href="https://github.com/excavador-turing/BMC-Firmware/discussions/24"><b class="tp-idea__votes">6<small>votes</small></b><span class="tp-idea__title">A hardware watchdog, so a hung daemon does not mean a trip to the rack</span><span class="tp-idea__what">The hardware watchdog restarts a hung v2.5 board.</span><span class="tp-idea__status">Shipped in v2.67.0</span></a>
<a class="tp-idea tp-idea--shipped" href="https://github.com/excavador-turing/BMC-Firmware/discussions/27"><b class="tp-idea__votes">6<small>votes</small></b><span class="tp-idea__title">Remote syslog, and an audit line for every mutating API call</span><span class="tp-idea__what">Ship the board&#x27;s logs somewhere that survives it, and write one line per call that changes state — who, what, from where.</span><span class="tp-idea__status">Shipped in v2.72.0</span></a>
<a class="tp-idea tp-idea--shipped" href="https://github.com/excavador-turing/BMC-Firmware/discussions/25"><b class="tp-idea__votes">5<small>votes</small></b><span class="tp-idea__title">VLANs on the board&#x27;s switch, with apply-then-confirm</span><span class="tp-idea__what">**VLANs on the board&#x27;s switch — shipped in firmware v2.33.0, with three ways to use them**</span><span class="tp-idea__status">Shipped in v2.33.0</span></a>
<a class="tp-idea tp-idea--shipped" href="https://github.com/excavador-turing/BMC-Firmware/discussions/46"><b class="tp-idea__votes">4<small>votes</small></b><span class="tp-idea__title">ACME against a private CA, so the certificate renews itself</span><span class="tp-idea__what">ACME is a protocol, not a company.</span><span class="tp-idea__status">Shipped in v2.69.0</span></a>
<a class="tp-idea tp-idea--shipped" href="https://github.com/excavador-turing/BMC-Firmware/discussions/45"><b class="tp-idea__votes">2<small>votes</small></b><span class="tp-idea__title">Install a certificate from your own CA</span><span class="tp-idea__what">If you run a private certificate authority — step-ca, your router&#x27;s, your own — you can already trust its root in your browser and get a green padlock on anything it issues.</span><span class="tp-idea__status">Shipped in v2.33.0</span></a>
</div>

## Recently shipped

One post per firmware release, from the repositories' own changelogs — [all of them](/news/), or [by feed](/feed.xml).

<div class="tp-releases">
<a href="/changelog/firmware/"><b>Unreleased</b><span>merged, not yet on a board</span></a>
<a href="/news/v2.73.0/"><b>v2.73.0</b><span>1 January 2027</span></a>
<a href="/news/v2.72.1/"><b>v2.72.1</b><span>1 January 2027</span></a>
<a href="/news/v2.72.0/"><b>v2.72.0</b><span>30 December 2026</span></a>
<a href="/news/v2.71.1/"><b>v2.71.1</b><span>28 December 2026</span></a>
</div>

## How a thing gets from here to there

A feature is a ticket in the maintainer's tracker, a Discussion here, and then a page under [Features](/features/) with the numbers that prove it — in that order. The [known-faults page](/reference/known-faults/) is the other half of this one: what is wrong today, with the ticket that tracks it. A roadmap that lists only what is coming is advertising.

Votes read 2 January 2027 by `just refresh-roadmap`, which runs every hour.

<div class="tp-next">
<a href="/news/"><b>What shipped →</b><span>One post per firmware release, newest first.</span></a>
<a href="/feedback/"><b>Propose or report →</b><span>Ideas carry votes; faults go on the list.</span></a>
<a href="/reference/known-faults/"><b>What is not fixed →</b><span>The honest list of open faults.</span></a>
<a href="/features/"><b>What it does today →</b><span>Every feature, with the measurement behind it.</span></a>
</div>
