---
title: Use both cables of a board
description: 'Plug both RJ45 jacks of a Turing Pi 2 into one switch without a loop: an LACP bond or spanning tree, how to set up each, and the speed of a bond.'
slug: guides/use-both-cables
---

A Turing Pi 2 has two RJ45 jacks, `ge0` and `ge1`. This guide is for you if you own a board, run this firmware, and want to plug in both cables. The guide tells you which of three arrangements to pick and how to set up each one. The guide also gives the speeds that we measured with a bond.

## Pick an arrangement

The board bridges its two jacks and its four modules in one network. Two cables from the board into the same network make a loop. A loop floods the network until something breaks the loop. Each of the three arrangements below prevents the loop in a different way.

The arrangements use these terms:

- A preset is a named switch configuration. The board applies a preset as one change.
- `flat` is the preset that a board ships with. In `flat`, all ports share one network.
- LACP is the Link Aggregation Control Protocol (IEEE 802.3ad). An LACP bond makes two cables act as one link.
- Spanning tree (STP) is a protocol that lets a bridge find a loop and block one cable.

| | An LACP bond | Spanning tree | Two switches, no link between them |
|---|---|---|---|
| Both cables carry traffic | Yes | No. Spanning tree blocks one cable, and that cable waits. | Yes, but they are two networks |
| A cable fails | Traffic moves to the other cable. We lost no ping. | Traffic moves after about 30 seconds | Only that network is lost |
| What the other end needs | LACP on two ports of one switch | One switch that runs spanning tree | Nothing |
| How you get the arrangement | The `flat-lag` preset | The `flat` preset with spanning tree turned on | The `split` preset |

The bond works from firmware v2.52.0. Spanning tree works from firmware v2.61.0. We tested spanning tree only with a switch that also runs spanning tree.

If your switch can do LACP, use the bond. If your switch cannot do LACP, use spanning tree. If you have two switches that do not connect, use `split`. The `split` preset puts the BMC on one switch and the modules on the other. [Segment the network](/guides/segment-the-network/) describes `split`.

## Set up an LACP bond

The board and the switch each send small LACP messages on both cables. When each side hears the other side, the two cables join one bond.

You need these items:

- Firmware v2.52.0 or later on the board.
- A switch that can do LACP on two ports.
- `tpi` 1.11.0 or later, on a machine other than the board. `tpi` is the command-line tool for the board. [The command line](/reference/cli/) tells you how to install `tpi`.

On your own machine, `tpi` connects to `turingpi.local` by default. Use `--host` to give a different name or address.

Do the steps in this order:

1. Plug `ge0` into a port of the switch. Leave `ge1` unplugged until step 4. Before the board and the switch both have the bond, two cables can make a loop.
2. Apply the preset to the board. Run this command on your machine:

   ```sh
   tpi network switch apply --preset flat-lag --window 180
   ```

   The board does not keep the change yet. The window is the time, in seconds, that you have to confirm the change. If you do not confirm in the window, the board puts the previous configuration back. A window of 180 seconds gives you time to change the switch too. The board starts the countdown when the bond forwards traffic, not when you apply. To be safe, count the 180 seconds from the apply. The command prints a token. You need the token in step 5.

   In our tests, the board stayed reachable on one cable while the switch had no bond yet.

   In the web interface, you can apply the preset as follows. Open the Switch page and press Edit. Choose `flat-lag` in the list "Start from a preset…". Press Apply. In the dialog, set "Confirm within" to 180, and press Continue.
3. On the switch, put the two ports in one 802.3ad bond. Choose "active" LACP mode and a layer 2 and 3 hash. Set a one-second LACP rate if the switch has this setting. The board asks the switch for an LACP message every second. On a MikroTik, this command makes the bond:

   ```
   /interface bonding add slaves=etherA,etherB mode=802.3ad lacp-rate=1sec transmit-hash-policy=layer-2-and-3
   ```

   Replace `etherA` and `etherB` with your two ports. Then put the bond into your bridge in place of the two ports.
4. Plug `ge1` into the second port of the bond.
5. Confirm the change before the window ends. Run this command on the same machine as in step 2:

   ```sh
   tpi network switch confirm <token>
   ```

   Replace `<token>` with the token that the apply command printed. In the web interface, the Keep it button confirms the change. Do not send the confirmation from a shell on the board. The board refuses that confirmation, because that confirmation crossed no switch port.

If the window ends before you confirm, the board puts the previous configuration back. The board then has no bond. Unplug `ge1` immediately. If you cannot reach the board after that, remove the bond on the switch. Then start again from step 2.

To check the result, run this command:

```sh
tpi network switch show
```

The output must contain "uplink is bond0 (LACP)". For more detail, run this command in a shell on the board, for example over SSH:

```sh
cat /proc/net/bonding/bond0
```

In the output, `ge0` and `ge1` have the same aggregator ID.

From firmware v2.67.0, the board also shows the switch port at the other end of each cable, if your switch speaks LLDP:

```sh
lldpcli show neighbors
```

Both cables must go to the same switch. Your switch also lists the board on both ports.

### What the bond gives you

**One conversation stays on one cable.** The board and the switch each choose a cable for each pair of MAC and IP addresses. One transfer between two modules never runs faster than one cable, which is 1 Gbit/s. Several transfers between different pairs of modules can spread over both cables.

**A failed cable lost no ping in our test.** We disabled one switch port for about four seconds. During the test, we sent a ping to a board every half second. All 14 pings got an answer. The cable rejoined the bond about ten seconds later.

**The bond is one bridge port.** A bond cannot loop, so the presets that use a bond keep spanning tree off.

## Use spanning tree instead

Use spanning tree when the switch at the other end cannot make a bond. Spanning tree on the board needs firmware v2.61.0 or later.

Firmware before v2.61.0 accepted the spanning-tree setting, but the setting protected nothing. The switch chip passed spanning-tree messages through the board and did not show the messages to the bridge. Only an upstream switch that runs spanning tree saw the messages and kept the network safe. Firmware v2.61.0 adds a kernel patch that sends the messages to the bridge. On firmware before v2.61.0, do not rely on spanning tree on the board to protect a second cable.

Spanning tree is off in every preset except `trunk` with a redundant second uplink. That preset has always asked for spanning tree. From v2.61.0, the request takes effect. [Segment the network](/guides/segment-the-network/) describes `trunk`.

For the `flat` preset, you turn spanning tree on yourself. Do the steps in this order:

1. Keep only one cable plugged in. With spanning tree off, two cables to one switch can make a loop.
2. Turn spanning tree on. Use one of these two ways:

   - **In the web interface.** Open the Switch page and press Edit. If the board does not run `flat`, choose `flat` in the list "Start from a preset…". Turn on the setting "Spanning tree (STP)". Press Apply. In the dialog, press Continue.
   - **From a file.** The `flat` preset is a small JSON document. The first command below writes that document to the file `flat-stp.json`, with `"stp": true`. The first command needs the `jq` tool. The second command applies the file.

     ```sh
     tpi network switch presets --json | jq '.presets[] | select(.name=="flat") | .document | .stp=true' > flat-stp.json
     tpi network switch apply --table flat-stp.json --window 180
     ```

   The board does not keep the change yet.
3. Confirm the change before the window ends. In the web interface, press Keep it. With `tpi`, run `tpi network switch confirm <token>` on a machine other than the board. Step 5 of the bond procedure gives the details.
4. Check that spanning tree is on. In the web interface, the Switch page shows "STP on". With `tpi`, run this command:

   ```sh
   tpi network switch show --table
   ```

   The output must contain `"stp": true`.
5. Plug in the second cable. The board now protects the second cable itself.

Do not plug in the second cable before step 5. If the window ends before you confirm, the board puts the previous configuration back, with spanning tree off.

The board takes part as a normal bridge. When the switch also runs spanning tree, the board and the switch elect a root. The board forwards on one cable and blocks the other cable. To see this, run this command in a shell on the board:

```sh
bridge -d link
```

In the output, one of `ge0` and `ge1` has the state `forwarding`. The other has the state `blocking`.

A confirmed setting survives a reboot of the BMC. We rebooted a board that had spanning tree turned on from a file. After the reboot, spanning tree was on and the switch was the root. The board forwarded on one cable and blocked the other cable.

Spanning tree has two costs:

- **A cable failure takes about 30 seconds to heal.** Before the blocked cable forwards, it passes through two states, listening and learning. Each state lasts one forward delay. The default forward delay is 15 seconds. The board uses the forward delay of the root. In our test, we disabled the switch port of the forwarding cable. The board then did not answer pings for 30 seconds.
- **A port waits about 30 seconds after its link comes up.** During the wait, the port passes no traffic. The bridge treats every port the same way, so the four module ports wait too. For example, a module that restarts gets its network about 30 seconds later. A reboot of the BMC can cause the same wait on every port. Plan reboots of the BMC for a time when this wait is acceptable.

## How fast is it

We measured a bond on two boards at the same time. This is the setup:

- **Hardware:** eight compute modules, four on each of two boards. Each board has both jacks in a bond to one managed 1 GbE switch (a MikroTik CRS326).
- **Traffic:** `iperf3` between pods of one Kubernetes cluster. The cluster uses Cilium with native routing and no encryption, so the numbers include the cluster network.
- **Pairs:** first, we tried all sixteen pairs between the two boards, one pair at a time. We then chose the four pairs that spread best over the cables.
- **Runs:** the four modules on board A each sent one transfer to a different module on board B, at the same time. Each run of four transfers lasted 20 seconds. We made three runs.
- **Counters:** we read the byte counters of each jack on both boards before and after each run.

| | Result |
|---|---|
| One transfer, module to module | 940 Mbit/s (the limit of one module's port) |
| Four transfers at once, total, released v2.61.0, three runs | 1.70, 1.69 and 1.67 Gbit/s |
| Four transfers at once, total, release candidate, three runs | 1.85, 1.70 and 1.83 Gbit/s |
| One cable of each bond, released v2.61.0 | about 880 to 965 Mbit/s |
| The other cable of each bond, released v2.61.0 | about 720 to 790 Mbit/s |

We made two sets of runs. The first set used a release candidate. In its first run, both cables of both boards were almost full at the same time: 948 to 969 Mbit/s each. The second set used the released v2.61.0 on both boards. Its totals are a little lower, and one cable of each bond ran fuller than the other.

The total stays below the 2 Gbit/s that two cables can carry for two reasons. First, one transfer stays on one cable, as described above. Second, three of the four transfers shared one cable into board B. Our results for the sixteen pairs show that no choice of four such pairs prevents this. Transfers that share a cable do not share its 1 Gbit/s evenly. In the first run of the released image, one transfer got 176 Mbit/s and another 758 Mbit/s.

Expect about 1.7 Gbit/s in total from four parallel transfers, and 940 Mbit/s from one.

## Sources

- The firmware changelog has the entries for v2.52.0 (the bond) and v2.61.0 (spanning tree): [BMC-Firmware](/changelog/firmware/).
- The kernel patch for spanning-tree messages is `net-dsa/0018` in the [BMC-Firmware repository](https://github.com/excavador-turing/BMC-Firmware). The tracker issue of the patch is [#191](https://github.com/excavador-turing/BMC-Firmware/issues/191).
- Daniel Steinhauf ([@danste22](https://github.com/danste22)) wrote the hardware link aggregation in the switch driver.
- We measured on 2026-12-15. The first set of speed runs and the spanning-tree tests used a local build of a release candidate of v2.61.0. The second set of speed runs used the released v2.61.0. The bond failover test used firmware v2.60.0.
