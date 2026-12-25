---
title: Segment the network
description: Put the compute modules and the BMC on separate VLANs using the board's own switch, and give the BMC a fixed address or leave it on DHCP.
slug: guides/segment-the-network
---

By default everything on this board shares one network: the four compute
modules, the BMC itself, and both uplink jacks. Anything a module can reach,
it can reach the BMC on — and the BMC can reflash any of them.

This page is how to change that, and what it costs.

## What the board's switch actually is

Seven ports on one chip:

| | |
|---|---|
| four | one per compute module |
| one | the BMC's own, behind a 100 Mbit PHY |
| two | the uplink jacks, `ge0` and `ge1` |

All seven ports sit in one bridge. VLAN filtering is off, and spanning tree is
off too. Spanning tree is the protocol that lets a bridge find a loop and block
one cable. This layout is named Flat. A board ships with Flat, and this page
describes Flat below. Two consequences follow from Flat, and they are the
reason this page exists.

**The management plane shares a network with your workloads.** A container on
a module can reach the interface that can power it off and overwrite it.

**Two cables to the same switch make a loop, unless something breaks the
loop.** In Flat, nothing on the board breaks the loop. Both jacks plugged into
one network then flood that network. Two things on the board can break the
loop. The first is an LACP bond, which makes the two cables act as one link.
LACP is the Link Aggregation Control Protocol. The second is spanning tree.
You must turn spanning tree on. Spanning tree works on the board from firmware
v2.61.0.
[Use both cables of a board](/guides/use-both-cables/) tells you which of the
two to choose and how to set up each one.

## Three shapes to choose from

The board offers three, and it expands them itself — the interface, `tpi` and
the fleet all ask the board what a preset means rather than deciding for
themselves, so none of them can disagree with the switch about what is
configured.

### Flat

What a board ships as, and what the reset goes back to. One network, no
filtering. Choose it when the board is on a network you already trust.

### Split

Two groups that never meet, and **nothing tagged ever leaves the board**:

- the BMC's own port and `ge0`
- the four modules and `ge1`

Two cables, two separate things on the other end, and the upstream switch
needs no VLAN configuration at all — it never sees a tag. This is the shape
for somebody with a plain unmanaged switch, or two of them.

It is also the least that can go wrong. No tags, no spanning tree, no router
configuration to match.

**What has to be true first:** both jacks plugged into whatever separation you
want. The board does not create that separation upstream; it only stops the
two groups meeting *inside the board*.

### Trunk

One cable carrying both networks, tagged, for a router that speaks VLANs:

- a **management VLAN**, untagged on the BMC's own port and tagged on `ge0`
- a **node VLAN**, untagged on the modules and tagged on `ge0`

The second jack is **redundant by default**: `ge1` carries the same VLANs and
spanning tree decides which one forwards. You may turn it off instead, leaving
`ge1` carrying nothing. The board refuses two uplinks sharing a VLAN with
spanning tree off, because that is the loop above.

On firmware before v2.61.0, the board does not see spanning-tree messages.
Spanning tree on the board then protects nothing. Only an upstream switch that
runs spanning tree keeps the two uplinks free of a loop. From v2.61.0, the
board takes part in spanning tree itself.

The two VLAN numbers are **yours**. Your router has to use the same ones, and
only you know what is free there.

**What has to be true first, on the other end:**

- both VLANs exist on the router, on the port the board is plugged into
- something answers DHCP on the management VLAN, or the board holds a static
  address there

That second one is the trap. Spanning tree's delay is handled for you — see
below — but a DHCP server that does not answer on the new segment is not, and
it looks exactly like a board that has gone away.

## Your own layout

The three above are starting points, not modes. **The table is editable**, and
once you have picked a preset you are simply editing it — there is nothing to
switch into and nothing to switch back out of.

Each port gets one **untagged** VLAN, or none, and any number of **tagged**
ones. A port in no VLAN carries nothing, which is how you park an uplink you
are not using. Two switches sit under the table: whether the switch looks at
VLANs at all, and whether spanning tree is on.

**The BMC's own port is untagged only**, so its tagged box cannot be typed in.
This board's network stack reads untagged frames; a tag there would be traffic
it cannot see.

**Name your VLANs.** Beside each number there is a box for a word —
`management`, `storage`, `guests`. The board carries the names with the
configuration and never acts on them. They are for the person who opens this
board in a year, which is usually you, having forgotten what 30 was for.

**The board checks every edit as you make it.** Not this page, and not the
interface — the board. Each change goes to it and comes back either accepted,
or refused with the reason in the board's own words, and Apply is greyed out
until it is accepted. Warnings appear beside the port they are about. Nothing
here keeps its own copy of the rules, because a copy would eventually disagree
with the board, and the way that disagreement shows up is a board nobody can
reach.

### One module on its own network

Say `node3` runs something that should not see the rest.

1. Start from **Flat**, then turn *Look at VLANs* on.
2. Set `node3`'s untagged VLAN to `30`, and name it.
3. The board warns: *VLAN 30 has one member, node 3. It can talk to nobody.*
   True — it has no way off the board.
4. Put `ge1` in `30` as well and plug `ge1` into the port your router serves
   that network on. The warning goes.

Everything else stays in VLAN 1 out of `ge0`, including the BMC.

### Two networks, one cable

Both VLANs tagged out of `ge0`, which is what **Trunk** builds — but by hand
you can mix: the modules split across two VLANs, one uplink trunked and the
other parked, the BMC untagged on the management VLAN. The refusals below are
the only shapes the board will not build.

## Applying it without locking yourself out

The board's own port is the one that can strand it. Put it in a VLAN nothing
else is in, and nothing can reach the board — including the page you would use
to undo it.

So the board refuses the configurations that do that, rather than warning:

- the BMC's port in no untagged VLAN
- the BMC's port alone in its VLAN
- a BMC VLAN that no uplink carries, so the board would answer only to the
  modules it exists to administer
- a tagged BMC port, which the board's own network stack cannot read
- two uplinks sharing a VLAN with spanning tree off

Everything else is a warning next to the port it is about, and you may
proceed.

### Apply, then confirm

An apply does **not** keep the change. It puts it on the switch and starts a
window; a second request confirms it.

That second request is the whole proof. After an apply the old path no longer
exists, so if a confirmation reaches the board at all, the new configuration
works. Nothing else has to be checked.

**If it does not reach the board, there is nothing to press.** The board puts
the previous configuration back by itself and records why, and the next time
you load the page it tells you: *your change at 12:03 was put back because it
was not confirmed in time*. That is the design working.

<a id="try-it"></a>

### To try a layout, do not confirm it

**Apply** asks first, and says how long you have. After it, the page shows the
countdown with two buttons: **Keep it** and **Put the old one back now**. If you
press neither, the board puts the old configuration back by itself.

So Apply is also the dry run for a layout made by hand. A configuration can be
correct, pass every refusal, and still cut the path *you* arrive by. Apply it,
watch what you reach the board by, and keep it only if that still works.

The switch card had a separate **Try it** button until firmware v2.40.0. The
board's address card still has one.

### Confirm from the network you just changed

> Confirm from the browser, or from `tpi` on the machine you reach the board
> with. That is the whole proof: if the confirmation arrives, the new
> configuration works for you. A confirmation sent from a shell **on the board
> itself** arrives over nothing, proves nothing, and the board refuses it.

This is not theory. On 20 September 2026 a configuration that had been reasoned
through and looked harmless was applied to a board and confirmed from that
board's own console. It locked its owner out of the interface — and the revert
window, which exists for exactly that, never got the chance to run, because
the confirmation had already arrived.

### Why the countdown starts late

**The window is 30 seconds by default, and it does not start when you press
Apply.** It starts when the uplink carrying the BMC's VLAN begins forwarding.

Spanning tree holds a port in listening and then learning for its own
forwarding delay — also 30 seconds, by default — before it passes a frame. A
window counted from the apply would therefore expire before anybody could
confirm a correct Trunk change, every time.

The page says which of the two it is waiting on, so a countdown that has not
started reads as *waiting for the uplink* rather than as a number you are
losing.

You can set the window per apply, between 10 seconds and 5 minutes.

## If it goes wrong

In order. The first one is almost always enough.

**1. Wait.** Do not confirm, and the board reverts on its own within the
window. This is the ordinary recovery and it needs nothing from you. And if
you are ever tempted to confirm from the board's own console to save the
change — do not. Let it revert.

**2. Reboot.** Only a *confirmed* configuration is ever written down. A reboot
during the window comes back on the previous one, because the pending change
never reached the disk.

**3. Hold the safe-mode key at power-on.** The board then skips applying its
switch configuration entirely and comes up on the default network. This is the
exit from a configuration that *was* reachable when you confirmed it and has
since stopped being — because a cable moved, or the router changed.

**4. The USB-OTG console.** A serial console over the micro-USB port, which
needs no network at all. [Recovering a bad flash](/guides/recover-a-bad-flash/)
describes it.

**5. An SD-card boot** from a released image, the last exit for anything else.
Delete `install.txt` from the card first, or the card installs. A card from
v2.42.0 keeps the board's settings when it can verify them; an older one erases
them: [Installing on your own board](/guides/install/#from-an-sd-card-the-installer).

The thing worth carrying away: **nothing you can do from this page survives a
power cycle unless you confirmed it.**

## The board's own address

Once the modules are on their own network, the next thing people change is
the BMC's address — and until v2.35.0 that meant SSH and a hand-edited
`/etc/network/interfaces`, which on this image leaves the board with no
resolver. Now it is a card on the Network page, beside the hostname.

**DHCP or Static.** The card shows what the bridge has right now — the lease
or the fixed address, the gateway, the resolvers — and two pills. Static asks
for the address with its prefix (`192.168.1.20/24`), the gateway, the
resolvers and a search domain. The board judges the document as you type:
a gateway off the subnet, the network or broadcast address, or a prefix with
no room for a host are refused with a sentence; no gateway and no resolver
are warnings, because they are legal and usually a mistake — without a
resolver `pool.ntp.org` never resolves.

**The same rule as the switch: apply, then confirm at the new address.** The
address is how you reach the page you are changing it from. Apply puts it on
the bridge and starts a window; this page stops answering here; open it at
the new address and press *Keep it* within the window, or the board puts
the old address back by itself. A confirmation from a shell on the board is
refused — it never used the address, so it proves nothing. `tpi` does the
same: `tpi network address apply --static 192.168.1.20/24 --gateway
192.168.1.1 --dns 192.168.1.1`, then `tpi --host 192.168.1.20 network
address confirm <token>` as a new invocation.

**What it never does is bring the bridge down.** `ifdown br0` would take the
modules' ports out of the bridge for as long as it was down. The address is
changed on a bridge that stays up, and udhcpc is stopped or started the way
the boot path does it. Only a confirmed document is written to
`/etc/network/interfaces` — as the stanza the image already boots from, so
nothing new runs at boot.

**One change at a time.** A switch layout waiting to be confirmed and an
address change are two windows; the card says so when the other is pending.

**A layout you made by hand.** The card manages `br0`, because that is the
bridge the image ships. If you split the bridge yourself in
`/etc/network/interfaces` (say `br-wan` on `ge0` and `br-lan` on `ge1`), then
from v2.45.0 the page shows the address of the interface that carries it and
lists every interface the board has, but the address card is read-only and
says why: the change belongs in your own file, over SSH, and the page notices
when the file changes. Before v2.45.0 such a board showed no address and
failed every change with a 500. The board's `.local` name follows from v2.46.0:
mDNS is bound to one interface, `br0` if there is one, otherwise the bridge that
carries the default route, and re-checked every five minutes (tried on the stock
layout only, where it stays on `br0`). Where the file is hand-written but still has
`br0`, and you press Apply, the card says that a confirmed change
replaces the whole file, asks before it does, and keeps the old one as
`/etc/network/interfaces.hand-written.<time>` (the newest five are kept). The
image's own stock file is replaced without the question and is not copied.
[The fault, with the range →](/reference/known-faults/#the-network-page-broke-on-a-board-whose-bridge-is-not-br0)

### What survives a reboot, and how

Two files, two different lives. The stanza is written to
`/etc/network/interfaces`, which lives on the overlay and is what the boot
path reads: the address, the gateway and the bridge come back from it. The
resolvers do not live in a file that survives — `/etc/resolv.conf` on this
image is a link into a memory filesystem, empty at every boot, filled by
whoever brings the bridge up. On DHCP that is the lease; on a static address
it is an `up` hook in the stanza, which prints the resolvers the moment the
bridge is up. A static address without resolvers in its stanza therefore has
none after a reboot, however carefully they were typed into `resolv.conf`.

That hook had a fault in **v2.35.0**: it carried a `#` (the tag the DHCP
client puts on its own resolv.conf lines, kept so a later lease can replace
them), and the board's `ifup` reads `#` anywhere on a line as a comment. The
hook was cut off, the shell refused it, and `ifup br0` failed at every boot
— after the address was already on the bridge, so the board came up
reachable and mute. **v2.36.0** spells the character so the hook survives,
and on its first start rewrites any stanza v2.35.0 left behind and writes the
missing resolvers. Measured on a board before it shipped; reported from
another, on 2026-09-22, by the reader whose report shaped v2.35.0.

## What this does not cover

**The BMC's own port is untagged only.** Giving the board's Linux a tagged
sub-interface, so the BMC itself sits on several VLANs, is not in the
first version. Ask if you want it.

**There is no "apply to every board" in the fleet.** Deliberately. Stranding
eight boards in one click is the worst thing this feature could do, and
applying per board with a confirmation each costs about a minute.

**An LACP bond of both jacks has its own guide.** From firmware v2.52.0, the
`flat-lag` and `trunk-lag` presets make `ge0` and `ge1` one bond. A bond adds
bandwidth for the board as a whole. A bond does not add speed for one module.
[Use both cables of a board](/guides/use-both-cables/) gives the steps for
`flat-lag` and the speeds that we measured.

<div class="tp-next">
<a href="/features/see-what-the-board-sees/"><b>What the switch reports →</b><span>Link, speed and counters per port, before you move anything onto an uplink.</span></a>
<a href="/guides/recover-a-bad-flash/"><b>The console and the SD card →</b><span>The two recoveries that need no network.</span></a>
<a href="/guides/facing-the-internet/"><b>Should it face the internet? →</b><span>The other half of keeping this board where it belongs.</span></a>
<a href="/roadmap/"><b>Vote on what comes next →</b><span>Including per-port tagging for the BMC itself.</span></a>
</div>
