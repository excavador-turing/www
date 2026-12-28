---
title: What is and isn't fixed
description: What this fork has fixed, what is still open, and what upstream never fixed, each entry with where and when it was measured.
slug: reference/known-faults
---

A fork that lists only what it improved is advertising. This page is the other
half: what is wrong with this firmware today, measured. Nothing here is theoretical — each line is something observed on a
running board.

## Open

### The serial console needs a certificate your browser trusts

Every other tab works over a self-signed or internal-CA certificate once you
accept the warning. **The console does not.** A browser will not open a
WebSocket to a certificate it does not trust, and the exception you granted by
clicking through on the page does not extend to that connection — so the
console reports `not connected, close code 1006` while the rest of the
interface is fine.

Measured on 2026-09-12. What the browser reports:

```
webSocketCreated     wss://<board>/api/bmc/serial/ws?node=0
webSocketFrameError  net::ERR_SSL_PROTOCOL_ERROR
```

The board is not at fault. The same endpoint, from a client with verification
off and a valid token, answers `handshake: OK`.

Two ways round it, both of which work today:

* **Trust the authority that issued the board's certificate** in the browser's
  own store. A click-through exception is not enough; the certificate has to
  be trusted.
* **Reach the board through a proxy that terminates TLS on a certificate your
  browser already trusts.** That is what [one page over every
  board](/features/one-page-over-every-board/) does.

The board can serve a certificate from your own authority: [your own
certificate](/guides/your-own-certificate/) has the steps.

*Since **v2.33.0** the panel under the console says this when it is the cause.
A browser gives no reason for a failed handshake, so the page asks the board
for the console's history over plain HTTPS. If that answers, it concludes the
certificate is the problem. If not, it says what else is wrong: a refused
session, a daemon that is too old, or a board that does not answer.*

<a id="flashing-a-module-may-not-target-the-module-you-chose"></a>

### Flashing the chosen module is tested on one pair of slots only

On a **v2.5** board all four modules sit behind one USB hub, so several can be
in maskrom at once. Before **v2.14.0** `tpi flash` and the flash page wrote to
whichever answered first and reported success.

The daemon now reads from the board's device tree which hub port each node is
wired to. It accepts a module only on that port. A module on another port is
an error that names both ports, and nothing is written to it.

What has been tried: on 2026-09-10, with two modules in maskrom, we flashed
node 2, and node 4 was not touched. The interface's red warning was removed
after that test (v2.20.0). What has **not** been tried: every other slot, and
the same test since **v2.24.0** changed how ports are compared. That change
mattered: from v2.14.0 to v2.23.0 the check could refuse a healthy module that
was in the right slot.

If a mistake would cost you a lot, put only the target module into maskrom.

### Flashing a module in slot 1 or 2 fails when a mini-PCIe card uses USB

*Hardware; no firmware fix. Reported 2026-10-15.*

`tpi flash` and the interface's flash page fail on node 1 or 2 with
"Compute module's USB interface not found or supported" when a USB device sits
in that node's mini-PCIe slot. The report that found it was an RK1 in slot 2 on
a v2.4 board with a Zigbee stick in the slot. The board's `dmesg` showed the
module's high-speed enumeration failing again and again with `error -71`, then
"unable to enumerate", while a full-speed non-Rockchip device (`1a86:7523`, a
CH340) on the same lines enumerated without trouble. A VID:PID that is not
Rockchip's, next to `error -71`, is the signature.

The cause: the mini-PCIe slots of nodes 1 and 2 carry
USB 2.0, and a device there shares the USB pair the BMC uses to flash the
module. Two devices on one pair and the module cannot enumerate. This is
electrical. The BMC has no control over the slot's power, reset or USB lines on
v2.4 or v2.5; v2.5 has a per-node USB hub on the BMC side, but the clash is on
the node side of its port. **The v2.4 schematic shows it:** mini-PCIe pins 36
and 38 join the node's one USB pair through resistors, with no switch
([adberger read it on 2026-12-24](https://github.com/excavador-turing/BMC-Firmware/issues/172)).
For a v2.5 it still rests on the firmware source and the factory tests.

Two ways round it:

- Power the node off, remove the mini-PCIe USB card, flash, and put it back.
- Move the module to slot 3 or 4 and flash it there.

**v2.44.0 changes the message, not the hardware.** Flashing waits up to 15 s
for the module's USB boot device, where it used to look once, a second after
power-on. When the device does not appear, the error names the other USB
devices it saw on the node and says that a device in the node's mini-PCIe slot
may be in the way. A failed or cancelled flash now powers the node off and
restores the USB route, instead of leaving the node in flashing mode.

### Nothing shuts the board down if it overheats

The thermal zone declares four `active` trips, at 20, 45, 60 and 70 °C, and
one `hot` trip at 95 °C. There is no `critical` trip, and `hot` only notifies.
On a v2.5 board the four `active` trips each drive the fan a step harder. A
v2.4 board has no fan that the BMC controls. So if the fan fails, or is held
low, nothing shuts the board down.

The temperature is that of the BMC's own chip, not of the compute modules.
This fork added the sensor and its trips. It left out `critical` on purpose:
the sensor is not calibrated, and a wrong reading would power the board off.

It matters most because the fan can be **held** at a step from the interface.
The daemon takes a held fan back above 70 °C, but the daemon has to be running.
That is a weaker guarantee than a kernel trip.

A `critical` trip needs a checked sensor first, and a decision about the
temperature.

### The board can stop reading its own flash until you cut the power

**Reported on v2.61.0 and v2.62.1, twice in one week, on one v2.5.1 board. The
cause is not proven yet. v2.63.0 stops using what we suspect.** Every read from the BMC's own flash that is not
already in memory times out. The daemon keeps running from memory, so the board
looks healthy at first; then files, and later commands such as `tpi`, fail with
`Input/output error`. The compute modules are not involved.

Check your board over SSH:

```
$ dmesg | grep ubi_io_read
[432449.028560] ubi0 warning: ubi_io_read: error -110 while reading 65536 bytes from PEB 213:4096 ...
```

No output is the good answer. A second sign is the metrics page: it normally
answers in about 0.05 s, and takes about 1.65 s once the fault has started.

**What clears it:** cutting the board's power, which also cuts the compute
modules, so shut them down first. A forced reset of the BMC alone did not bring
the reporter's board back.

The suspect is a fast read mode of the flash chip ("continuous read"), which the
kernel turned on for this chip up to v2.62.1. Since v2.63.0 the kernel leaves it
off, and a metrics scrape no longer reads the flash each time. Nobody has made
the fault happen on demand, so this is a precaution and not a proven fix. It has a
price: reading the whole 47 MB system image took 6.8 s on our board, against
1.75 s before, and a boot took about 0.3 s longer. The two
boards this fork is developed on have flash of the same make and size, and
showed none of this on v2.61.0 after 6 and 8 days up (2026-12-24). If a board on
v2.63.0 or newer prints those lines, please say so in
[#244](https://github.com/excavador-turing/BMC-Firmware/issues/244).
Thank you, [@nason](https://github.com/nason), for the report and the
measurements in it.

<a id="there-is-no-watchdog"></a>

### The watchdog does not see everything, and is off on a v2.4

Since **v2.67.0** the board's hardware watchdog is on for v2.5 boards. When a
kernel panic or a hard hang stops it for 16 seconds, the chip resets the board,
and the compute modules keep running. We made the kernel of a v2.5.2 board
panic on purpose (2026-12-24): SSH answered again after 38 seconds, and its four
modules kept running.

What it does not cover:

* **A v2.4 board.** There the reset cuts the power of all four modules, so it is
  off. `WATCHDOG=on` in `/etc/default/watchdog` switches it on if you prefer a
  power cut to a dead BMC. We have not tested it on a v2.4.
* **A single service that died.** While the rest of the system runs, the
  watchdog is fed.
* **The first seconds of a boot,** before its script starts.

In those cases the last resort is still a person walking to the rack.

## Fixed, and worth knowing about

### With VLANs and DHCP, the BMC could take its address from the wrong VLAN

**Affected releases before v2.71.1; fixed in v2.71.1 (bmcd 2.59.1).** If GE0 and
GE1 are on different VLANs and the BMC uses DHCP, the board could ask for its
address before the VLANs of your switch layout were set. A DHCP server on
another VLAN could then answer. The BMC was unreachable until that lease ran
out, and a firmware update could go back to the old firmware.

On an older release, give the BMC a static address. This should avoid the wrong
lease; we have not tried it on a board. The fix was tested only in a container
with two DHCP servers on two VLANs, and nothing was tested on a v2.4 board.
mdella ([@mdella](https://github.com/mdella)) reported this and found the cause
([#312](https://github.com/excavador-turing/BMC-Firmware/issues/312)). Thank
you.

<a id="anything-local-is-trusted"></a>

### Anything on the board was trusted without a login

**Affected every release before v2.54.0; fixed in v2.54.0 (bmcd 2.48.0).** A
request from `127.0.0.1` needed no credential. So any program on the board,
or anything that could make the board call itself, could power off a module or
stage firmware.

That exemption is gone. Such a request now gets `401`, like any other. At every
start the daemon writes a new token to `/run/bmcd/local-token`, which only root
can read, and accepts it only from the board itself. The `tpi` on the board
uses it, so you type no password. A program that runs as root can still read
it. A script on the board has to send it:

```console
# curl -sk -H "Authorization: Bearer $(cat /run/bmcd/local-token)" \
    'https://127.0.0.1/api/bmc?opt=get&type=about'
```

### The Firmware page did not list new releases

**Affected v2.11.0 through v2.46.1, on any board whose list of this fork's
releases takes longer than two minutes to build; fixed in v2.47.0.** The
Firmware page showed the badge "Update available · v2.46.1" and, below it, a
list with only v2.44.0 (running), v2.1.0 and v2.0.5. The subtitle stayed on
*checking the sources now*, **Check now** stayed greyed out, and nothing
changed until the page was reloaded. A community member saw exactly this on a
board running v2.44.0 with no SD card.

The cause is two clocks that disagreed. The board's updater built the list of
this fork's releases by splitting GitHub's answer on `},{`, which only exists
in compact JSON; GitHub sends it pretty-printed, so every line of an answer of
about 690 KB became its own piece and cost five processes on a 116 MB board.
It took 170 seconds for 44 releases, and longer with every release published.
The page, meanwhile, stopped asking after 120 seconds, so it gave up and showed
the list without the fork's source, which is the one that has the newest
release. The badge comes from a cheaper check, so it knew about a release the
list did not.

From v2.47.0 (BMC-Firmware's `tpi-selfupdate`, BMC-UI 4.4.0) the list is built
in one pass in **5 seconds** and the page keeps asking for up to eleven
minutes. The badge is also an install button, so a release the list has not
caught up with can still be installed from it. A board still on v2.46.1 or
earlier has the old updater and the old page: it needs the upgrade done a
different way, and the way is the same one for every version:

```console
$ ssh root@BMC 'tpi-selfupdate --tag v2.47.0 --reboot'
```

That downloads the release, verifies it against the published `SHA256SUMS`,
stages it and reboots into it; the board rolls back on its own if the new image
fails its health gate. **On a v2.4 board the reboot power-cycles the four
compute modules, so shut them down first; a v2.5 keeps them running.** Without
SSH, open the Firmware page, wait about four minutes and reload: the board
keeps building its list in the background, and the second look has it.

*The range is measured from the tags and commits, 2026-11-01. The page started
polling a catalogue that refreshes behind its answer in BMC-UI 3.8.0 and bmcd
2.11.0 (first pinned together by v2.9.0), and the two-minute limit arrived in
BMC-UI 3.9.3 (`bd32047`, 2026-09-09), whose first firmware tag is v2.11.0
(v2.11.0 itself was built but not installed on our board, so
v2.12.0 is the first that was). `tpi-selfupdate --list` has split on `},{` since
it was written (`e88602be`, v2.7.0). How long it took depends on how many
releases the repository has: 170 s was measured on a Turing Pi 2 v2.5.1 board
running v2.46.1 with 44 releases, 2026-11-01, and 5 s with the new updater on
the same board. We have no measurement of the list time before v2.46.1 (the report came
from v2.44.0), so which earlier releases were visibly affected is not known; the shorter the list, the shorter
the wait.*

### Upload .tpu could not install on a board without an SD card

**Affected v2.9.0 through v2.46.1; fixed in v2.47.0.** On a board with no SD
card the Firmware page's **Upload .tpu** did nothing useful. The upload ended
in a toast that was easy to miss, and **Next boot** still said *nothing
staged*. With a card in the board it worked, and still does.

The web interface has asked the board to *park* an uploaded image since it
stopped installing straight away: the image is written to the SD card and
installing it is a separate choice (see [an upload is a file, not an
event](/why/pick-a-version/#an-upload-is-a-file-not-an-event)). A board without
a card has nowhere to park it, so the daemon refused, and the interface had no
other way to upload. The daemon's own message even suggested uploading without
parking, which the web interface could not do.

From v2.47.0 (BMC-UI 4.4.0, bmcd 2.42.2) the dialog installs directly when the
board has no card: the image is written to the spare slot and staged for the
next boot, with the same reboot warning as the Reboot button. bmcd 2.42.2 says
whether the card is mounted (`mounted` on the SD card entry of `GET
/api/bmc/info`), so the dialog no longer guesses. An error stays in the dialog
until you dismiss it, with an **Install directly instead** button beside a
refusal. If you are on an earlier release, `tpi firmware upload` without
`--park`, or `tpi-selfupdate --tag` as above, installs without a card.

*The range is measured from the tags, 2026-11-01. The upload form parks since
BMC-UI 3.9.0 (`a5ea571`, 2026-09-09) against bmcd's park mode (bmcd 2.12.0,
`d83d7433b`); the first firmware tag that pins both is v2.9.0, which carries
bmcd 2.15.1 and BMC-UI 3.9.0. Until BMC-UI 4.4.0 no version offers an upload
without parking. Known from a user report and from the code, not tried on a board of
ours: our boards have cards.*

### The (i) help links led to a dead host

**Affected v2.15.0 through v2.46.1; fixed in v2.47.0.** The **(i)** beside a
setting on the Firmware, Fan, Console and Nodes pages opens a short
explanation, with a *Read more* link to the longer one on this site. Those
links went to the site's old address, which answers a
Cloudflare 502 and will not be redirected. The two Console links also named
the wrong page, so even on a working host they landed at the top instead of at
the note.

BMC-UI 4.4.0 builds every link from `turingpi.xyz` and the two Console links
point at [the console argument](/why/a-console-to-every-module/), where their
anchors are. The Grafana dashboard's description, which is not part of the
image, had the same dead link and is fixed in the same release.

*The range is measured from the tags, 2026-11-01. The (i) notes arrived in
BMC-UI 3.16.0 (`77a74fe`, 2026-09-09), whose first firmware tag is v2.15.0,
with the address hard-coded; this site moved to turingpi.xyz on 2026-09-11
(`25bfe0c`), which is when the links stopped answering. BMC-UI 3.31.0 says it
fixed the old host and missed this one.*

### The board forgets everything at every reboot

**Silent before v2.46.0 (the board I have a report from ran v2.42.0). v2.46.0
says so on every page, and v2.46.1 is the release whose repair button is
offered on a real board.**
*Reported 2026-10-07, by one reader, on a v2.4 board running v2.42.0.* The
symptom was the factory-password page and a new self-signed certificate after a
reboot, and again after the next one. Nothing you changed survived. It is easy
to mistake for the old card-install reset (below), because an upgrade is the
usual reason the BMC reboots.

The cause, from reading the firmware's `/sbin/preinit` and
`/sbin/mount_overlay`: at boot, preinit mounts the UBI volume `overlay` (UBIFS)
at `/mnt/overlay` and uses it as the root filesystem's writable layer. If the
mount fails, it starts anyway on a layer in RAM (a tmpfs, `/tmp/safemode`): the
root password is the factory `turing`, a fresh certificate is generated, and
nothing survives a reboot. So every reboot was a factory reset, and the board
said nothing; the factory-password page was the only sign. On the reader's
board the kernel log said `UBIFS error (ubi0:2): ubifs_recover_leb: LEB 16
scanning failed`, a journal that would not replay. My guess at what damaged it
is a power cut while UBIFS was writing; that is one report, I have not
reproduced it, and as far as I know it is not specific to v2.4 or to v2.42.0. The flash's
own counters on that board were clean: `ecc_failures` 0, `corrected_bits` 1,
`bad_blocks` 1.

From v2.46.0 (bmcd 2.42.0, BMC-UI 4.3.0), and working from v2.46.1 (bmcd
2.42.1):

* **The board records why it started on temporary settings.** preinit writes
  the reason, with what the mount step printed and the related kernel lines, to
  `/etc/safemode.reason`, which lives in memory. `GET /api/bmc/storage` reports
  it. A normal start writes nothing.
* **Every page shows a banner**, including the page that asks for the first
  password. It gives the kernel's explanation, a link to this page, and a plain
  **Reboot** button. Press that first: a mount failure can be a one-off.
* **When the board qualifies, a second button, Repair settings storage.** It
  asks first, removes the volume that could not be mounted (`ubirmvol /dev/ubi0
  -N overlay`) and reboots, and the next boot creates a fresh volume. **This
  erases the saved settings for good**: network configuration, certificates,
  node names. They were not loading anyway, but after the repair they cannot be
  rescued. It is offered only on the built-in flash, only when a volume named
  `overlay` exists and nothing is mounted at `/mnt/overlay`; otherwise the
  banner says why not. On a v2.4 board the reboot power-cycles the four compute
  modules, so shut them down first. The board comes back as a factory unit:
  password `turing`, a new certificate.
* **Holding KEY1 at power-on is a different banner** (saved settings are not
  loaded; reboot without KEY1) and never offers the repair.
* **The kernel log keeps 128 KiB, not 16 KiB**, so the lines that explain a
  failed mount are still in `dmesg` when you look.

**Install v2.46.1, not v2.46.0.** In v2.46.0 the repair button was never
offered on a real board: the read-only root shows up as `/dev/root`, which the
daemon did not resolve, so it could not tell the board boots from the built-in
flash and refused. We found it on our own board right after flashing v2.46.0
and fixed it the same day. The banner and the plain Reboot are in both.

The repair endpoint takes JSON with `{"confirm": true}` and a valid login. It
is reachable before the factory password is changed, because a board in this
state is always on the factory password; that adds nothing new, since stock
SSH already accepts `root` / `turing`.

*What was tested, 2026-10-31, on our own v2.5 boards only: on a healthy board
there is no banner, a repair request is refused with 409 and runs nothing, and
a repair request with the wrong content type is refused with 415. A board that
is actually in this state, the banner on it, and the repair itself have **not**
been tried on hardware. The only board seen in this state is the reader's, and
what fixed it there was the SSH repair below.*

If you cannot use the buttons (a release before v2.46.1, no web interface), the
repair is the firmware's own first-boot path: when no `overlay` volume exists
at boot, `mount_overlay` creates a new one. Over SSH as root, first check that
this is your board's state:

```console
# mount | grep ' / '
overlay on / type overlay (...,upperdir=/tmp/safemode/upper,workdir=/tmp/safemode/work)
# dmesg | grep -i ubifs
UBIFS error (ubi0:2): ubifs_recover_leb: LEB 16 scanning failed
```

`upperdir=/tmp/safemode/upper` is the sign that the writable layer is in RAM.
Then, if a plain reboot did not help:

```console
# ubirmvol /dev/ubi0 -N overlay
# reboot
```

The settings in the damaged volume are already unreadable, so nothing readable
is lost. You can try a read-only rescue first, `mkdir /tmp/old && mount -t ubifs -o ro /dev/ubi0_2 /tmp/old`,
but expect it to fail the same way. After the reboot, set the password again,
check that `mount | grep /mnt/overlay` shows `ubifs`, and reboot once more to
confirm it persists. To check your flash, read its error counters:
`grep . /sys/class/mtd/mtd*/ecc_failures /sys/class/mtd/mtd*/corrected_bits /sys/class/mtd/mtd*/bad_blocks`.

Without SSH, install from an SD card from v2.42.0 with a `factory-reset.txt`
next to `install.txt`. A plain card install from v2.42.0 does **not** help: it
keeps the settings volume when its UBIFS superblock is intact, and here the
damage is deeper.

*2026-10-07: the SSH repair is confirmed on the reader's board as far as the
volume goes. After `ubirmvol` and a reboot, `/dev/ubi0_2` is mounted at
`/mnt/overlay` as `ubifs`, `/` uses `upperdir=/mnt/overlay/upper`, and the
kernel log shows UBI attaching with `corrupted PEBs: 0` and UBIFS creating a
fresh 26 MiB `overlay` with no errors. The flash counters were clean. Still to
be reported: that a newly set password survives the next reboot.*

### The reboot dialog told v2.4 owners their nodes keep running

**Affected firmware v2.9.0 through v2.45.0 (BMC-UI 3.9.0 through 4.2.0); fixed
in v2.46.0.** The Settings page's reboot dialog, and the notice about booting a
staged image, said the compute modules "keep running" through a BMC reboot. That is true of a v2.5, which has a latch on each node's power
rail. A v2.4 has none and the BMC drives the rails directly, so on a v2.4,
rebooting the BMC power-cycles all four nodes. Anyone who pressed
Reboot on a v2.4 with something running on the nodes had been told it was safe.

From v2.46.0 (BMC-UI 4.3.0) the dialogs say what applies to the board's
revision: on a v2.4 they tell you to shut the nodes down first. The repair
button above carries the same warning.

*The range is measured from the tags, 2026-10-31. The words entered BMC-UI in
`0918e3b`, 2026-09-09, and the first BMC-UI tag that contains it is v3.9.0
(v3.8.0 has no such line); the first firmware tag that pins v3.9.0 is v2.9.0.
v4.3.0 changes the dialogs and is pinned by v2.46.0, so v2.45.0 is the last
affected tag. That a v2.4 power-cycles its nodes on a BMC reboot is what the
firmware changelog and the daemon's documentation say; we have only v2.5
boards and did not test it.*

### The Network page broke on a board whose bridge is not br0

**Affected v2.35.0 through v2.44.0, the releases that have the address card;
fixed in v2.45.0.** A reader had split the board's bridge by hand long ago:
`/etc/network/interfaces` held `br-wan` on `ge0` and `br-lan` on `ge1`, and no
`br0`. After the upgrade the dashboard showed no address and `tpi info` printed
"Unknown" for it. The Network page said *"The last change could not be applied,
and the previous address was put back at once."* and *"The board's interface
file was written by hand and could not be read…"*, and every change failed at
once with *"Request failed with status code 500"*. A user report on Discord is
how I learned of it (2026-10-31).

The cause is that the daemon named `br0` everywhere: to read the address, to
change it, to restart the network. On a board with no `br0` there was nothing
to read and nothing to change, and the page had no sentence for that.

From v2.45.0 (bmcd 2.41.0, BMC-UI 4.2.0):

* **The address is read from the interface that carries it.** `br0` when it has
  an address, otherwise the interface holding the default route, under whatever
  name. The dashboard and `tpi info` show it, and the Network page lists every
  interface with an address, its MAC and which one has the default route.
* **A board without `br0` is told so.** The address card manages `br0` only; on
  your layout it turns read-only and says that changes go through
  `/etc/network/interfaces` over SSH, or by restoring the default layout. The
  change is refused with a 409 and a sentence, and nothing on the board is
  touched.
* **A hand-written file is replaced only if you say so.** The card asks first,
  and the old file is kept as `/etc/network/interfaces.hand-written.<time>`
  (the newest five are kept). The image's own stock file needs no confirmation
  and is not copied. Before this, confirming an address change rewrote the whole
  file with `lo` and `br0` only and kept nothing, so a second bridge, a VLAN or
  a `post-up` line was gone for good.
* **Errors say what failed.** The daemon's own message replaces the bare 500.
  The red banner now shows when the change failed and why, and goes away after
  ten minutes instead of staying for as long as the daemon remembers it.
* **Restoring the file by hand is noticed** without a reboot or a daemon
  restart.

If your board is split by hand, upgrade and nothing is undone: the page reads
your layout and leaves it alone. Change the address over SSH in your own file,
as you did before; the page will pick the change up. If you use the page's
Apply on a hand-written file, you will be asked first and you will have a copy.
Before v2.45.0 the only safe course was not to press Apply on such a board.

The board's `.local` name did not follow your layout in v2.45.0: it was still
bound to `br0`, which a split board does not have. From v2.46.0 it is bound to
one interface chosen by the order in [the mDNS entry](#mdns-ate-the-board) (the
bridge that carries the default route, on a typical split).

*The range is measured from the tags: v2.35.0 is the first firmware tag that
pins bmcd 2.38.0, which introduced `GET/PUT /api/bmc/network/address`
(v2.34.0 pins bmcd 2.37.0, which has no such endpoint), and v2.44.0 is the last
before the fix. Checked 2026-10-31. The cause comes from the report and from reading the
daemon; I have not seen the reporter's board.*

### The web interface skipped the image check on every module flash

**Affected BMC-UI 3.25.0 through 4.0.1, which is firmware v2.26.0 to v2.42.0;
fixed in v2.43.0.** Flashing a module from the web interface never checked the
image's CRC, whatever the "Skip CRC" box said. The interface always sent
`skip_crc`, true or false, and the daemon looked only at whether the key was
there, not at its value.

BMC-UI 4.1.0 sends `skip_crc` only when the box is ticked, and bmcd 2.39.0 reads
its value. `tpi` was not affected: it sends `skip_crc` only when asked.

If you flashed modules from the web interface on those releases and have any
doubt about an image, flash it again after upgrading, or compare the file with
its published checksum before you do. If you use `tpi`, nothing changes. In the
same release a sha256 given for an image already on the board (the SD card or
`local`) is verified; before, it was accepted and ignored, and only uploads and
URLs were checked.

*The range is measured from the tags: v2.26.0 is the first firmware tag whose
`bmc-ui.mk` pins BMC-UI v3.25.0, and v2.42.0 is the last, pinning v4.0.1.
Checked 2026-10-15.*

### Flashing a module from the SD card failed with 411

**Affected BMC-UI 3.25.0 through 4.0.1, firmware v2.26.0 to v2.42.0; fixed in
v2.43.0.** Choosing an image on the card and pressing flash was refused with
`411` and *Invalid `length` query parameter*. The interface sent the card's file
as if it were an upload, and the daemon rightly wanted a length. A user report
on Discord is how I learned of it.

From v2.43.0 the interface asks the daemon to read the file from the card
(`sdcard=1&file=<path>`), confined to the card, and the progress bar shows a
real percentage. The picker's Choose button also stays on screen with a long
filename, and a failed flash says why in words rather than raw JSON.

Before the fix the way round was the command line, which always worked:
`tpi flash --local /mnt/sdcard/<file> -n N`.

### Installing from the SD card reset the password, the certificate and the settings

**Affected every release up to and including v2.41.0; fixed in v2.42.0.** The
card is an installer, and the installer formatted the board's whole UBI
partition, so a card install was a factory reset: the root password went back
to `turing`, the board generated a new self-signed certificate, and the
network, NTP, fan and node settings were gone. The installer is upstream's, and
every release of this fork shipped it unchanged. A reader reported "password
reset back and new self signed cert" after an upgrade on Discord, which is what
a card install does. The `.tpu` upgrade always kept the settings.

From v2.42.0 the installer is this fork's own
([BMC-Installer](https://github.com/excavador-turing/BMC-Installer)). It keeps
the board's `overlay` volume when it can verify the volume is intact and that
the kernel will attach it, and refuses to keep anything the kernel's own UBI
checks would reject. Otherwise it erases as before and says why on the serial
console. A `factory-reset.txt` file on the card, or typing `ERASE` at the
prompt, forces the reset. A card written from v2.41.0 or earlier still erases.
[The install page](/guides/install/#from-an-sd-card-the-installer) has the
steps.

*Verified 2026-10-06 in simulation (the kernel's `nandsim` in CI), not yet
through an SD card on a physical board.*

### Naming a VLAN made the switch card refuse to check the layout

**Affected v2.33.0 to v2.38.0; fixed in v2.39.0
([#59](https://github.com/excavador-turing/BMC-Firmware/issues/59)).** Type
a name beside a VLAN in the switch card and *Try it* and *Apply* greyed out,
under the line *"This board cannot check a configuration before it is
applied."* Clear the name and they came back. A reader took the line at its
word and asked whether his board revision lacked the feature. It did not;
the daemon had refused the question.

The cause is a corner of how the daemon reads a request. `validate` and
`PUT` accept either a preset or a whole document, and the type that says
"either" makes the parser buffer the body before deciding. In the buffered
form a map key `"50"` is a string that never becomes the number the names
table is keyed by — so a document with no names read fine, and a document
with one name was refused as *"did not match any variant"*, on both
endpoints, from the day names existed. Reproduced on a board with the same
document twice: `names: {}` accepted, `names: {"1": "test"}` refused.

The daemon now reads the names by their wire form — string keys, parsed —
so both paths agree. A test feeds a named document through the "either"
type and fails on the old code with the reporter's exact message. Checked
on a board after the flash: the reporter's exact request answers 200. (A
key that is not a VLAN id at all still gets the generic "did not match any
variant" through the endpoint rather than a message naming the key; no
client sends one, and the earlier draft of this entry claimed otherwise.)

**And the line was wrong to say what it said.** The interface showed the
same sentence for a daemon with no validate endpoint and for a daemon that
had one and rejected the request; only the first means "cannot check". From
BMC-UI 3.38.0 a rejected request shows the daemon's own words instead —
*"The board refused the question rather than the layout: …"* — so the next
reader is told which it was.

### The password form would not accept typing

**Affected every release from v2.28.0 to v2.36.0; fixed in v2.37.0
([#48](https://github.com/excavador-turing/BMC-Firmware/issues/48)).** The
three boxes of the password form looked normal, focused normally, and
refused every character. Nothing was reported, because from the browser's
point of view nothing went wrong: the keystroke arrived and the interface
put the old value straight back.

The cause is one clause in the shared text field, which dropped the
change handler for password inputs. A React field that holds its own value
and cannot report a change is read-only by construction. The file input is
in the same clause for a real reason — its visible box is written by the
hidden one beside it — and password was swept in with it, in a commit that
predates this fork.

**What it cost.** The password card on the Access tab, from v2.28.0. And
from v2.33.0 the page a board still on its shipped password shows instead
of everything else, which means such a board could not be taken off that
password from a browser at all — only over SSH, with `passwd`. That is how
it was found and reported.

**Why nothing caught it.** It compiles, it lints, it renders, and the
page-length gate measures height. Logging in was unaffected, so the one
password box anybody used daily was the one that could not break: that form
reads the page on submit rather than holding state.

The interface's CI now types into every visible box of every tab in a real
browser and fails on one that does not keep what was typed. It was checked
against the unfixed component, where it names exactly those three boxes,
and against a real board before and after the fix — the demo build and the
bundle a board serves are different builds, and only the second one
answers for a board.

### Every board shipped with the same password, and kept it

**Fixed in v2.33.0.** A board leaves the factory as `root` /
`turing`. It is printed in the quick-start guide, it is identical on every
board anyone has bought, and nothing ever asked for it to be changed — on a
project whose own front page says [a board should not face the
internet](/guides/facing-the-internet/). Upstream has had an issue open
about it since 2023.

Until the password is changed, the board now answers **403 to every API call**
except logging in, reading the access card, and changing the password, and the
interface shows one page: the change. Not a warning banner — a banner is a
thing people close.

The test is the factory password, **not the first login**. `root`'s hash is
asked whether it still verifies the word `turing`, of `/etc/shadow` itself,
cached against that file's modification time. So a board whose password was
changed over SSH before anyone opened the interface is never asked, and a board
reset to factory defaults is asked again — which a flag saying "somebody has
been through the wizard" would get wrong in both directions.

**What it deliberately does not cover:** the on-board `tpi`. Refusing it would
protect nothing: anyone with a root shell on the board can change the password
directly. Since v2.54.0 it is exempt only with [the local
token](#anything-local-is-trusted). The threat this is for is a stranger who
can reach port 443 on the management LAN. `tpi` pointed at a factory board
*from another machine* is over the network, is refused, and says why.

It is also not the rest of the hardening: SSH still accepts that password until
key-only SSH lands.

### Reconnect wrote a second copy of the scrollback

**Affected every release up to BMC-UI 3.27.0; fixed in 3.28.0 (firmware
v2.31.0).** Pressing **Reconnect** kept the terminal, as it is meant to, and
then replayed the daemon's whole 16 KiB ring buffer underneath what was
already on screen — the same lines with the same kernel timestamps, twice:

```
[64064.315286] eth0: renamed from tmpe5b7c
[65264.283498] eth0: renamed from tmp5cff0
[61664.597477] eth0: renamed from tmpc8e55    <- the ring again, from the top
[62864.338706] eth0: renamed from tmp83239
```

It affected a board's own interface and the fleet alike, because one component
serves both.

The replay is there because the daemon forwards only what arrives *after* a
subscriber joins; without it, a console opened on a module that has been up
for hours shows nothing at all. It simply never asked whether the terminal
already held that output.

Clearing the terminal first would have fixed the duplication and cost the
thing the scrollback is for. The daemon keeps only the last 16 KiB and one
module boot is about 82 KB, so the terminal is the only place a full boot
survives. Instead the replay now works out where what it has already shown
ends inside the buffer it has just been handed, and writes only what follows:
a reconnect with nothing new writes nothing, one after a gap writes exactly
the gap, and when the module wrote more than the ring holds there is no
overlap and the whole buffer is written, because there is a hole either way.

**Redraw is unchanged** and still clears first. It answers a different
question: *show me what the module's screen says now*.

### A console that failed at random, and a board that never said why

**Affected every release from bmcd 2.30.0 to 2.36.2; fixed in 2.36.3
(firmware v2.30.0).** A serial console or an API call arriving through a proxy
would occasionally fail outright, on any board, with nothing in the daemon's
log and the board perfectly healthy either side of it. Reconnecting usually
worked, which is what made it look like a network fault.

OpenSSL will not resume a TLS session on a server that asks for client
certificates unless the context carries a session id context — and the refusal
is not a quiet cache miss. It is `internal_error`, fatal, sent before a byte
of HTTP is exchanged:

```
error:0A000115:SSL routines:ssl_get_prev_session:session id context uninitialized
```

That error is raised on the **server**, which never logged it. The only trace
anywhere was an alert the client could not explain.

It looked random because of who resumes. A proxy keeps one session per board
and offers it on the next connection it opens, so connections taken from the
pool were always fine and new ones were a coin flip. Measured on a gateway in
front of two boards: **8 of 28** new connections failed to one, **19 of 45**
to the other. Reproduced deterministically from the same host — 30 fresh
connections all succeeded, 30 offering back a saved session all failed.

Nothing about it was specific to a gateway. Any client that resumes a session
hit the same wall, and the fault arrived the day client certificates were
first offered, so it was present and invisible for six releases.

The acceptor now sets a session id context, derived from the client CA so that
replacing a board's trust anchor will not resume a session authenticated under
the old one.

### A module in flash mode looked exactly like dead hardware

**Fixed in bmcd 2.36.3 (firmware v2.30.0), by making it visible rather than by
changing the behaviour.** Flashing a module leaves the board's persisted USB
configuration at `Flashing(nodeN, …)`, and the daemon re-applies it on every
start — which holds that module's USB-boot pin high and stops it booting from
its own eMMC.

The module carries on running, because it is already booted. The failure
arrives at its **next** reboot, which can be weeks later, and by then nothing
connects the two. What you see is a module that is silent on the serial
console — not a byte, not even a bootloader banner, because the loader does
not use the console — unreachable on the network, with the board still
reporting its rail on. `tpi usb status` did not help: it prints the same route
for a normal configuration and for this one.

Twenty minutes went into exactly that on 2026-09-12, on a board where the
answer was sitting in the daemon's own database unexported.

`/metrics` now carries `bmcd_node_usb_boot_armed`, one sample per module.
Alert on it lasting more than a few minutes and the page reaches whoever armed
it while they still remember doing so; the
[metrics reference](/reference/metrics/#compute-modules) has the rule. Finish a flash
with `tpi usb device -n N` and it never arms at all.

### The board could stop checking for firmware, for ever

**Affected every release up to bmcd 2.34.0; fixed in 2.35.0.** The Firmware
page said *checking the sources now* and never stopped, with **Check now**
disabled beside it, and the board could not have found a new release if one
had appeared. Only restarting the daemon cleared it.

Opening the Firmware tab on a board whose cached listing had aged out was
enough to trigger it. One of our boards sat in that state for **three and a
half hours** on 2026-09-11 — `refreshing: true`, the timestamp frozen, and
**no fan-out process running at all**:

```
{'age_seconds': 13004, 'checked_at': '2026-09-11T19:12:35Z', 'refreshing': True}
# ps w — nothing
```

The claim that says "a refresh is running" was a flag taken before the work
and released by a guard when it finished. That is correct for a crash and
wrong for everything else: a task dropped before it starts constructs no
guard, and a blocking call that never returns never drops one. Either way the
flag stayed set and every later refresh returned early.

It is a **deadline** now, and a deadline cannot be lost: the claim expires
whether or not anything is left to release it.

Worth knowing even now it is fixed, because the normal case is slower than it
looks. A refresh asks four sources and takes between **75 and 230 seconds** on
this hardware, and the control is disabled for all of it.

### The TLS certificate was an expired fossil

**Fixed in v2.24.0.** `/etc/ssl/certs/bmcd_cert.pem` on the reference
board was issued **June 2025** and **expired July 2025**. It was RSA 4096, had
no subject-alternative name — which no browser has accepted since 2017 — and
lives on the overlay, so it survived every firmware upgrade this fork had
shipped up to that point.

Three things were wrong at once, and all three are covered by
[a certificate that does not rot](/features/a-certificate-that-does-not-rot/):
the generation script now issues EC P-384 with real names and **825 days** of
validity, reissues **30 days** before expiry rather than only when the file is
missing, and refuses to touch a certificate it did not issue. Fifteen
assertions cover it in CI.

Measured on both boards on **2026-09-11**, after the fork's own certificates
were replaced with ones from the estate's internal authority:

```
subject=CN=bmc-1.example.lan   issuer=CN=my-internal-ca
notBefore=Sep 11 10:55:09 2026 GMT   notAfter=Dec 10 10:55:09 2026 GMT
```

P-384, named, and inside its validity on both. The board also publishes
`bmcd_tls_certificate_expiry_timestamp_seconds`, so the next expiry is
something a scrape notices rather than a person.

### mDNS ate the board

**Affected v2.9.0 through v2.12.0; fixed in v2.13.0.** The `mdnsd` that
advertised `turingpi.local` leaked about **0.85 MB a minute** and did not
stop. On a board with 116 MB of RAM that was fatal in roughly ninety minutes:
userspace stopped answering, the kernel kept replying to ping for a while, and
only cutting the power brought it back. It happened twice on 2026-09-09.

The rate followed mDNS traffic rather than time, so a quiet network hid it
entirely and a busy one killed the board before lunch. That is why it read as
intermittent.

**The cause was the switch ports.** Every DSA port on this board — `node1`
through `node4`, `ge0`, `ge1`, `dsa` — carries the same MAC address, and
`mdnsd` bound all of them. It saw its own advertisement arrive from what looked
like another host with its name, declared a conflict, and reloaded its
configuration: **825 times in twelve seconds**, leaking on each one.

The fix is one line, binding it to the bridge instead:

```sh
MDNSD_ARGS="-i br0"
```

Measured after: **0 reloads in 90 seconds and 8 kB of growth**, against
956 kB/minute before. On an affected release, restarting the daemon is still a
complete and instant remedy:

```console
$ ssh root@<bmc> /etc/init.d/S50mdnsd restart
```

Measured on a board that had been up 36 minutes: available memory went from
54.4 MB back to 88.5 MB, and `mdnsd` from 36.0 MB back to 1.9 MB.

*Added 2026-10-31: that line named `br0`, so on a board with no `br0` (a bridge
split by hand into `br-wan` and `br-lan`) the `.local` name was not bound to
anything useful. Since v2.46.0 the interface is chosen when the daemon starts,
and it is still exactly one, for the reason above: `br0`, otherwise the bridge
that carries the default route, otherwise the first bridge, otherwise the
default-route device, otherwise `br0` as before. A check every five minutes
moves it if the default route came up late. Tested on our own v2.5 boards only,
and only the stock layout, where it still binds `br0`; a hand-split board has
not been tried.*

We introduced this. `turingpi.local` stopped resolving when avahi was dropped
for rootfs headroom, and `mdnsd` was chosen as the small replacement. We
compared the two on size alone. On a board with no swap and no watchdog, how a
long-running daemon behaves over hours deserved a look as well, and did not get
one.

:::note[How it was found, and why it took two outages]
The daemon was the obvious suspect and the wrong one. Five reproductions
drove `bmcd` on a workstation — 183,702 requests across every endpoint,
278,000 metrics scrapes, forced catalogue refreshes — and every one came
back clean, because `bmcd` was innocent.

What settled it was
[`bmcd_process_resident_bytes`](/guides/monitor-it/), added the night
before for exactly this. Board memory fell 0.88 MB a minute while the
daemon's own resident set sat at 18.7 MB and never moved. One flat line
ended the search, and the process table then took about a minute to
read.
:::

### `turingpi.local` stopped resolving

Dropping avahi for rootfs headroom also removed the board's mDNS
advertisement, and nothing replaced it. Since `tpi`'s default host is literally
`turingpi.local`, **every `tpi` command without `--host` failed** from v2.3.0
until v2.8.1 — including the one upstream's documentation tells you to run
first.

Fixed in **v2.8.1** with `mdnsd`, which does the same job without the D-Bus,
expat and libdaemon that made avahi expensive. `tpi` 1.1.1 also says so
plainly when the name does not resolve, which matters on the older firmware
where it never will.

### The command line did not work at all

Every command this fork added to `tpi` was broken from 1.1.0 to 1.2.0, and none
had ever been run against a board. The response unwrapper returned the API's
wrapper array instead of the result inside it; serde will build a struct from a
sequence by taking the elements as its fields in order, so the first thing every
command does — read `about` to check the daemon's version — failed with
*invalid type: map, expected a string*.

Behind that were four more: `firmware check` printed an empty version, `thermal`
printed raw JSON, every refusal printed as escaped JSON, and `firmware install`
had **never worked in any release** because its argument collided with the
`--version` flag.

All fixed by 1.2.2, each verified against a board. The examples on the
[command line](/reference/cli/) page are now real output.

### The firmware page froze

Two causes. The daemon polled its four firmware sources one after another and
held its cache lock for the whole 16 seconds, so a "check now" froze every
other reader. And the interface's *Check now* button **never sent the refresh
parameter** — it replayed the same request and got the daemon's half-hour
cache back, which is to say the one control whose purpose was to bypass that
cache was the only one that did not.

Fixed in bmcd 2.11.0 and BMC-UI 3.8.0. Measured after: 1 ms main-thread
response while a check runs, with the list readable and the page navigable.

### One failed request blanked the whole interface

The header's version panel is a suspense query mounted on every route, wrapped
in a bare `<Suspense>`. Suspense handles a promise that is *pending*; a
rejected one is thrown during render and passes straight through — so a single
failed `about` request unwound past the header, past the route and past the
root, none of which had a boundary.

Fixed in BMC-UI 3.8.0.
