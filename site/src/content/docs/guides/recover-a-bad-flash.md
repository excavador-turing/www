---
title: Recover a bad flash
description: 'Get a Turing Pi 2 BMC back after a bad firmware flash: what the board undoes by itself, and the recovery paths for when it cannot.'
slug: guides/recover-a-bad-flash
---

What to do when a firmware update goes wrong, in the order the board itself
tries them.

## First: it probably already recovered

A new image boots tentatively. If the daemon does not answer, or a compute
module's switch port is missing, or the image is not the one that was staged,
the board reboots **onto the version it had** and writes down why.

This is what that looks like on a board that has just refused an image:

```console
$ tpi firmware list
running v2.8.0
last boot  FAILED: staged v0.0.1 but this image reports v2.8.1-rc1
```

and in full, from the board's own log:

```
23:29:54 postupdate: tentative boot; checking this image before making it permanent
23:29:57 postupdate: bmcd answered after 3s
23:29:57 postupdate: switch ports present: node1 node2 node3 node4
23:29:57 postupdate: FAILED: staged v0.0.1 but this image reports v2.8.1-rc1
23:29:57 postupdate: rolling back to the volume named rootfs by rebooting
```

About 35 seconds, and the compute modules kept running throughout (on a v2.5;
a v2.4 power-cycled them while the rollback went through U-Boot, and a rejected
image of v2.62.0 or later rolls back by kexec, which spares them if the old
firmware is v2.65.0 or later, not yet tested on a v2.4). There is
nothing to do except find out why the image was bad.

The log is `/mnt/overlay/postupdate.log`, and it survives the rollback it
describes — both firmware images mount that volume, which is the whole reason
the note is written there instead of `/var/log`, which is a tmpfs.

## If the board comes up but forgets its settings at every reboot

If the password is `turing` and the certificate is new after every reboot, the
settings volume may be damaged and the board is running from RAM.

**From v2.46.1, start in the web interface.** Every page, the factory-password
page included, then carries a banner that says the board is not keeping its
settings, with the kernel's explanation under *Details*. (Install v2.46.1, not
v2.46.0: the repair button was never offered on a real board in v2.46.0.)

1. Press the banner's plain **Reboot**. A mount failure can be a one-off, and
   this costs nothing. On a v2.4 board a BMC reboot power-cycles the four
   compute modules, so shut them down first.
2. If the banner is still there after the reboot, press **Repair settings
   storage** and confirm. It removes the volume that could not be mounted and
   reboots; the next boot makes a new one. **This erases the saved settings for
   good** (network configuration, certificates, node names). They were not
   loading, but after the repair nobody can read them. The board then comes
   back with the password `turing` and a new certificate.
3. Set the password again and reboot once more, to check it persists.

The button is offered only where it is safe: the built-in flash, with a volume
that exists. Otherwise the banner says why not. A board started with **KEY1**
held gets a different banner, which never offers the repair: reboot without
KEY1 to use your settings.

If you are on an earlier release, or cannot reach the interface, use SSH. Over
SSH, `mount | grep ' / '` shows `upperdir=/tmp/safemode/upper`, and
`dmesg | grep -i ubifs` shows a UBIFS error. Remove the volume and let the
firmware make a new one:

```console
# ubirmvol /dev/ubi0 -N overlay
# reboot
```

Then set the password again and reboot once more to check it persists. The
details, and the route without SSH, are in
[the known-faults entry](/reference/known-faults/#the-board-forgets-everything-at-every-reboot).
What is tested: the SSH repair, on the reader's board, where the volume mounted
again with no errors (that a new password survives the next reboot is the last
check, not yet reported); and, on healthy v2.5 boards, that the web repair is
refused. The banner and the web repair have not been seen on a board that is
really in this state.

## If an update is staged and you have changed your mind

```console
$ tpi firmware unstage
```

The next boot is a normal one on the current image, and the staged image is
never taken. The command clears the one-shot boot variable and removes the
notes of the staged update. With nothing staged it says so. The board refuses
it while an install is still writing, and while a new image is being checked on
its first boot; try again later. The **Cancel staged update** button on the
Firmware page does the same. Both need firmware v2.58.0 or newer.

## If the board answers but the interface is wrong

Reinstall over it. Any candidate can be installed, including one older than
what is running:

```console
$ tpi firmware list --all
$ tpi firmware install v2.8.1 --yes
$ tpi reboot
```

The gate will check the result exactly as it checks any other image.

## If the board does not answer at all

Establish what kind of "not answering" it is, because the remedies differ.

**Does it reply to ping?** If yes, the kernel is running and userspace is not.
If no, check your route before you check the board — a whole subnet going
quiet is much more often a firewall window or a missing route than four
machines failing at once.

**Are the compute modules still up?** They are on the board's switch and it
keeps forwarding once configured, so they usually are. If the modules answer
and the BMC does not, nothing you are running is at risk and you have time.

From a machine on the same fabric:

```console
$ ping -c2 <bmc>
$ for p in 22 80 443; do nc -z -w3 <bmc> $p && echo "$p open" || echo "$p closed"; done
```

If the kernel answers and every port is closed, there is no remote path back
in. The board needs its power cut. Since v2.67.0 a v2.5 board has a hardware
watchdog, which resets a board that hangs completely. It does not help here
while the rest of the system still runs, because it does not notice a single
dead service — see
[what is and isn't fixed](/reference/known-faults/#the-watchdog-does-not-see-everything-and-is-off-on-a-v24).

## If you gave the board an address you cannot reach

The address card should make this impossible: an address goes on the bridge
and is kept only when you confirm from it, and a wrong one is put back by
itself. This section is for the two ways round that — a file edited by hand
over SSH, or a card change confirmed from an address that then stopped being
reachable (a VLAN change on the router, a moved cable).

The board has a **safe mode**, documented by upstream: hold **KEY1** for five
seconds while powering on, or after releasing **BMC_RESET**, and it boots
with every change on the overlay set aside — factory network settings, so
DHCP on `br0`, SSH on, the factory password — without deleting anything. A
plain reboot afterwards brings the overlay back exactly as it was.
([Failsafe boot](https://docs.turingpi.com/docs/turing-pi2-bmc-failsafe-boot),
upstream's page.)

From safe mode, over SSH, the file the boot path reads is on the overlay:

```console
$ mount_overlay
$ vi /mnt/overlay/upper/etc/network/interfaces   # fix it, or delete it for DHCP
$ reboot
```

Deleting it is the image's default, which is DHCP. Do not edit
`/etc/resolv.conf` on this image to fix a resolver: it is a link into memory
and is empty at every boot. The resolvers belong in the stanza, where the
address card puts them, and the boot path writes them from there.

## If the board will not boot at all

The SD card is the recovery path. Every release publishes a `.img` alongside
the `.tpu`:

```console
$ curl -LO https://github.com/excavador-turing/BMC-Firmware/releases/download/v2.9.2/tp2-bmc-firmware-sdcard-v2.9.2.img
$ curl -LO https://github.com/excavador-turing/BMC-Firmware/releases/download/v2.9.2/SHA256SUMS
$ sha256sum -c SHA256SUMS --ignore-missing
```

Write it to a card, put the card in the board, and power it on. Verify the
checksum first — this is the image that runs when nothing else does.

:::caution[The card is an installer; before v2.42.0 it erased the settings]
The card boots the installer, which asks for confirmation (type `CONFIRM`
on the serial console, or press POWER, RESET or KEY1 three times in a
row). **From v2.42.0 it keeps the password, the certificate and the
settings** when it can verify they are intact, and otherwise erases and
says why on the serial console. A card from v2.41.0 or earlier **erases
all user data**: the password returns to `turing`, the certificate is
regenerated, and the network, NTP, fan and node settings are gone. To force
a reset with a new card, put `factory-reset.txt` next to `install.txt`, or
type `ERASE` at the prompt.

To boot from the card *without* installing, delete or rename `install.txt`
on the card's first (FAT) partition first. The NAND is then untouched, and
so are its settings. See
[Installing on your own board](/guides/install/#from-an-sd-card-the-installer).
:::

:::caution[Cutting power hard-cuts the compute modules]
Everything above this section leaves the modules running. Pulling the
board's power does not. If they are running anything that would rather be
shut down cleanly, do that first.
:::
