---
title: BMC-UI
description: 'Every BMC-UI release and what changed in it: 62 entries, newest v4.18.0, taken from the repository''s own CHANGELOG.md.'
slug: changelog/bmc-ui
tableOfContents: false
---

The web interface the board serves.

Newest release **v4.18.0**, 30 December 2026. 62 in total. Each entry is this repository's own [CHANGELOG.md](https://github.com/excavador-turing/BMC-UI/blob/hive/CHANGELOG.md) where it has one, and the release note where it does not — fetched by `just refresh-changelog`, so this page and the repository cannot disagree.

<details class="note" open>
<summary>v4.18.0 — 30 December 2026</summary>

**Added**

- A Collector card on Maintenance. It turns remote logging on or off, and
  sets the host, the port, and UDP or TCP. The card says the accepted
  limits: the lines are plaintext, a name typed at a failed login is in
  that log, and UDP can lose boot lines. On a daemon without
  `GET /api/bmc/syslog` the card is hidden. The card is in all six languages.
  By [@danste22](https://github.com/danste22), thank you.

</details>

<details class="note">
<summary>v4.17.0 — 29 December 2026</summary>

**Added**

- A "Log export (OpenTelemetry)" card on Maintenance. It sends the board's logs
  to an OpenTelemetry collector or to VictoriaLogs over OTLP/HTTP. The export is
  off until you turn it on. You set the address, a CA certificate and headers,
  and can send a test line. The card shows what was sent and the last error.
  Header values are never shown again. On a board without this feature the card
  is hidden. For the idea
  [#22](https://github.com/excavador-turing/BMC-Firmware/discussions/22).

</details>

<details class="note">
<summary>v4.16.1 — 28 December 2026</summary>

**Fixed**

- The newer tabs of the Switch page now show each node's own name (set under
  Power Control) beside its port, as the Ports tab does: traffic and its data
  flow, errors and drops, MAC addresses and their port filter, and limits and
  priority. Thank you to maximede, who reported it on Discord.
- The dialogs that restart the BMC said that only the web page, the API and the
  consoles go away. On every board the nodes also lose their network for about
  half a minute, and the text says so now, also in the dialog that repairs the
  settings storage. On a Turing Pi 2 v2.4 with firmware v2.65.0 or newer the
  nodes normally keep their power, but this is not certain: shut them down first
  if a power loss would do harm. Thank you to maximede, who reported this too.
- A dialog could keep the text for an unknown board revision until the page was
  loaded again, after the board gave no revision once. It asks again now.

</details>

<details class="note">
<summary>v4.16.0 — 28 December 2026</summary>

**Added**

- **SSH keys and the password on every board at once.** The fleet page has a
  new page, "Keys and password". Choose the boards, then add a key, remove a key
  or change the password on all of them. Every board gives its own result, and
  the boards that are not done stay selected for a second try. A warning names
  the boards that would lose their last key. For the idea
  [#29](https://github.com/excavador-turing/BMC-Firmware/discussions/29); thank
  you to danste22 ([@danste22](https://github.com/danste22)), who made it a part
  of the plan for hardening
  ([#173](https://github.com/excavador-turing/BMC-Firmware/discussions/173)).

**Changed**

- The settings of automatic certificates (ACME) say which key the certificate is
  asked for: the one the board already uses. The key the board makes itself is
  ECDSA P-384, and a certificate authority that allows only RSA refuses it.
  Idea by KellenRenshaw ([@KellenRenshaw](https://github.com/KellenRenshaw),
  [#46](https://github.com/excavador-turing/BMC-Firmware/discussions/46)).
  Thank you.
- The tab "Errors & drops" of the Switch page says why the RX drops of GE0 and
  GE1 can go up slowly: about one every 30 seconds is harmless when your own
  switch sends LLDP packets. Measured and suggested by logic
  ([@logic](https://github.com/logic),
  [discussion 283](https://github.com/excavador-turing/BMC-Firmware/discussions/283)).
  Thank you.

**Fixed**

- **A refused sign-in stays on the login page.** A later bmcd answers 401 or
  400 when `POST /bmc/authenticate` refuses the credentials or cannot read
  the body. The interface treated any 401 as a dead session, reloaded the
  login page, and hid "Invalid username or password". A refused login now
  stays on the form. A bmcd that still answers 403 is unchanged. Any other
  401 still ends the session.
  By danste22 ([@danste22](https://github.com/danste22),
  [#101](https://github.com/excavador-turing/BMC-UI/pull/101)). Thank you.

**Security**

- Another website can no longer show the fleet page in a frame. The page of a
  single board had this protection already.

</details>

<details class="note">
<summary>v4.15.0 — 27 December 2026</summary>

**Added**

- **The Switch tab shows a minute of traffic per port**, error counters and
  learned MAC addresses by VLAN. It also offers port speed settings and,
  on supported firmware, a timed trial for per-port rate limits and
  priorities. Boards with hardware active-backup support also offer
  failover between ge0 and ge1 and show which uplink is active. The traffic
  graph keeps earlier readings when a port disconnects and reconnects.
  Limits below 10 Mbit/s on GE0 or GE1 require an explicit acknowledgement.
  The page warns about pause frames and sustained UDP traffic under large rate
  mismatches. By BolverBlitz ([@BolverBlitz](https://github.com/BolverBlitz),
  [#94](https://github.com/excavador-turing/BMC-UI/pull/94)). Thank you.
- The Switch page keeps the open tab in its address, so a refresh or a bookmark
  comes back to the same tab.
- While a change waits to be confirmed, the other tabs of the Switch page say so
  and lead to it.
- The two limit columns are called "Into the switch" and "Out of the switch".
  "Upload" and "Download" meant the opposite in the traffic view on GE0 and GE1.

</details>

<details class="note">
<summary>v4.14.0 — 26 December 2026</summary>

**Added**

- Local firmware uploads calculate and fill in the SHA-256 checksum in the
  browser. You can paste an expected checksum to verify the file before
  uploading it. By BolverBlitz ([@BolverBlitz](https://github.com/BolverBlitz),
  [#95](https://github.com/excavador-turing/BMC-UI/pull/95)). Thank you.
- Automatic certificates (ACME) in the certificate card on the Security page.
  The board gets its certificate from your own certificate authority and renews
  it by itself. You can turn it on, change the settings, renew now and turn it
  off, and see when it last worked and why it failed. While it is on, you
  cannot upload or remove a certificate. It needs bmcd v2.57.0 or
  newer; on an older one nothing of it shows.

##### Dependencies

- `@noble/hashes` 2.5.1, new

</details>

<details class="note">
<summary>v4.13.0 — 25 December 2026</summary>

**Added**

- An "SSH keys" card on the Security page. It lists the keys that may log in as
  `root` over SSH, and adds and removes them. It needs bmcd v2.56.0 or newer.
  On an older one the card says that the firmware is too old.

</details>

<details class="note">
<summary>v4.12.0 — 25 December 2026</summary>

**Added**

- The certificate card on the Security page links to the guide on using your
  own certificate authority.

**Fixed**

- The fleet page now says when a board still has its factory password, and
  leads to the form that changes it. Before, it said the board did not answer
  or a tab could not be shown.

**Removed**

- An unused data hook for node power, with a wrong type.

</details>

<details class="note">
<summary>v4.11.0 — 24 December 2026</summary>

**Changed**

- **API types the generated schema already describes are aliases of it.**
  Hostname, the NTP clock, the TLS certificate and access state follow
  `schema.d.ts`. `APIResponse` is declared once. `factory_password` and the
  chrony source stay local until the next `api:refresh`, because the pinned
  document does not name them yet. Nothing on the page changes.
- **A refusal is read in one place.** Toasts and the switch's validate prompt
  both use `daemonReason`: problem+json `detail`, then the legacy
  `response[0].result`, then a string body. The address check now catches a
  refusal the same way the switch does, and shows that sentence. A legacy
  envelope still shows the same words.
- **The switch and the address share one pending change.** One apply body,
  one debounce, one countdown, and one parser for unix seconds and the
  daemon's time object. The countdown uses `counting_from` when the payload
  has it, and otherwise `applied_at`, and it ticks once a second while a
  change is pending. An out-of-range window disables Apply on the switch, as
  it already did on the address. The switch no longer pulls that window into
  range.
- The fleet's board cards and tabs follow the active language and the same
  formatting as the board pages. Uptime, promotion time, slots and ports use
  the shared formatters, and the tabs are taken from the sidebar navigation so
  their order and labels match. A board opened from the fleet now starts on
  Dashboard, the first page of the sidebar, not on Power Control.
- **The legacy envelope, an upload, a reboot, a byte count and the query
  client each exist once.** `legacyGet`, `legacySet` and `guardedGet` are the
  `opt=` calls and the "this daemon has no …" check. Both uploads post the
  file through one helper. A reboot still closes its dialog before the
  request. Byte sizes use `bytesLabel`. Locale strings that were a copy of
  English are left out, so a change to `en.ts` shows through. The fleet still
  does not retry a failed read, and the board application still does. The
  reboot dialog stays its own component, because its button is the loading
  button.

**Fixed**

- **Signing in waits as long as the board may make it wait.** While someone is
  guessing passwords, bmcd lets a login from a new address wait its turn, for
  up to a minute. The page gave up after 15 seconds and lost its place in the
  line. It now waits 75 seconds. Any other login answers as fast as before.
- **The Temperature card no longer speaks of a fan the board does not have.**
  On a board with no fan it can control, the marks under the temperature were
  headed "Fan steps up at", beside a card saying there is no such fan. They are
  headed "Temperature thresholds" there. A board with no thermal sensor is told
  that its fan runs at the last setting only when it reports a fan. Translated
  in every locale.

**Security**

- **axios 1.22.0.** It fixes two security notices of the library that carries
  the page's requests. The one that matters in a browser: a request path that
  starts with a backslash or a tab could go to another host. The pages build
  their paths from fixed text, so no way to use this is known here.

##### Dependencies

- `axios` 1.20.0 to 1.22.0
- `proxy-from-env` 2.1.0, removed

</details>

<details class="note">
<summary>v4.10.1 — 24 December 2026</summary>

Five fixes. Daniel Steinhauf ([@danste22](https://github.com/danste22)) wrote
three of them: the factory password page, the clock offset, and the config
export. A fourth finishes the password change at the login page, and the fifth
answers a question from "Tea, Earl Grey, Hot" (Discord) about the case fan.
Thank you both.

**Fixed**

- **Changing the factory password leaves the gate and shows the board.** The
  change itself succeeded, and the daemon's next read of `/bmc/access` reports
  `factory_password: false`, but the page kept the cached access document, so
  the gate stayed up. A reread that failed was treated as success too: the
  form cleared and the page said the password had changed while the gate was
  still up. The change now rereads `/bmc/access` and only then counts as
  done. If that read fails, or the board still reports the factory password,
  the form stays filled and the page says the password was saved but could
  not be reloaded. Login already selected the Info page, and that page
  appears once the gate is gone.
- **After a password change the login page says why it is there.** The board
  drops every session when the password changes, this browser's included, so a
  page that signed in with a password is sent to log in again. That page now
  says "Password changed. Sign in with the new password." in every language,
  and the board refusing the old session is not reported as an error. Behind a
  gateway, where the operator stays signed in, nothing changes. The note under
  the password form no longer says that open sessions keep working.
- **A clock offset of a few microseconds no longer reads as "-0.0 ms".** The
  Time card multiplied `offset_seconds` by 1000 and rounded to one decimal, so
  `-3.077e-6` seconds became "-0.0 ms". It now uses `offsetReading`, and the
  locale string carries the unit (`µs` for microseconds) in every language.
  The synchronised / not synchronised / unknown state is one component, shared
  with the health card.
- **The config export no longer offers an "include the metrics token" switch.**
  The daemon ignores `secrets` and an export has no secrets key, so the
  switch changed nothing. The parameter and the warning that the file was a
  credential are gone with it.
- **The Cooling page says so when the board has no fan it can control.** A fan
  on a 2-pin header has 12 V and ground and nothing else, so the board
  describes no cooling device, and the Fan Control card was a title over
  nothing. It now says that the board reports no fan it can control, and that a
  fan on a 2-pin header runs at full speed where the BMC cannot see it. The
  card waits for the board's answer before it says this. Translated in every
  locale. Thanks to "Tea, Earl Grey, Hot" (Discord), who asked why the case fan
  was not registered.

</details>

<details class="note">
<summary>v4.10.0 — 9 December 2026</summary>

The name you gave each node now shows beside its number wherever a page
chooses or lists nodes. Suggested by maximede (Discord), with a mock-up. Thank
you.

**Added**

- **Node names next to node numbers on Console, Flash Node, USB and Switch.**
  People name their nodes under Power Control, Edit ("rk1-ubuntu-node-01"),
  and remember them by those names, but the pages that choose or list a node
  showed only "Node 1" to "Node 4", so choosing the right one meant keeping the
  mapping in your head. The node picker on Console, Flash Node and USB now
  shows each node's name under its number, and the Switch page shows it beside
  `node1` to `node4`, as it already says "this board" beside `bmc`. A node
  without a name, or whose name only repeats the default "Node N", stays as it
  was; a board that does not answer the node information leaves plain
  numbers. Thanks to maximede (Discord) for the idea and the mock-up.

</details>

<details class="note">
<summary>v4.9.1 — 25 November 2026</summary>

A notice when the console looks like the wrong speed, and the install dialog no
longer lets a second install start. Both come from a report by DingoDogz
(Discord). Thank you.

**Added**

- **The Console says when its output looks like the wrong speed, and shows each
  node's speed.** A module whose console runs faster than the node's stored
  speed shows replacement characters and control bytes, and nothing on the page
  said why. The speed is a node setting under Power Control, Edit; a node with
  none stored runs at 115200, which is wrong for an RK1 (1500000). When a high
  share of the last 4 KiB of output is unreadable, a notice above the terminal
  says "This looks like the wrong console speed. RK1 uses 1500000, CM4 and most
  others 115200.", names the speed this node is set to, and links to Power
  Control. The speed is also shown beside the reader state, with a link to
  change it. Translated in every locale. Thanks to DingoDogz (Discord) for the
  report.

**Fixed**

- **A second press of "Continue" no longer starts a second install, and the
  install dialog closes when it is answered.** The install confirmation stayed
  open until the board answered, its progress was behind the backdrop, and its
  "Continue" stayed enabled, so pressing it again was the natural thing to do.
  The second press sent a second `firmware_install` while the first was still
  writing the spare slot; a daemon without the staging lock (before bmcd 2.51.0)
  lets it in, and two updaters on one volume leave nothing staged. A
  single-flight gate now refuses the second install, the dialog closes at once,
  and the page shows the progress (with a bar), a failure that stays until
  dismissed, and the "Staged" notice with "Reboot to apply" in the panel above.
  The buttons read "Install" and "Do not install". Cancelling a staged update
  stays its own button with its own confirmation.
- **The upload dialog can be closed while the image uploads and is written.**
  The upload runs in the page-wide flash state, so closing the dialog touches
  nothing; the same progress, or the failure, is shown beside the list. Keep the
  page open until it is done: reloading or closing the tab ends the upload. The
  install likewise needs the page open for its answer. Thanks to DingoDogz
  (Discord) for the report.

</details>

<details class="note">
<summary>v4.9.0 — 25 November 2026</summary>

A button to cancel a staged firmware update, and two fixes. All three come from
Daniel Steinhauf ([@danste22](https://github.com/danste22)): he asked for the
cancel, and found and measured the other two on a board in Safari 26.6.2. Thank
you, Daniel.

**Added**

- **"Cancel staged update" on the Firmware page**
  ([BMC-Firmware#124](https://github.com/excavador-turing/BMC-Firmware/issues/124),
  asked for by Daniel Steinhauf, [@danste22](https://github.com/danste22)).
  Next to "Reboot to apply" in the notice that an update is staged, with a
  confirmation that names the version and says what stays: the board keeps
  running the firmware it runs, and the image already written to the spare slot
  stays there until the next install replaces it. It posts
  `opt=set&type=firmware_unstage` (bmcd 2.51.0), shows the board's own words if
  it is refused (an install still writing, or the new firmware being checked on
  its first boot), and reads the slots again whatever the answer was.
  - **The dialog closes when it is answered, not when the board has.** The
    request carries its own 15 s timeout, and its error lands on the page where
    it can be read. A dialog that stayed open over a pending request left the
    error toast behind its backdrop when the board had stopped answering
    (BMC-Firmware#121 describes it for the power switch).

**Changed**

- The upload dialog's text says what to do when an update is already staged:
  cancel it first. It used to say only that the board refuses.

**Fixed**

- **Every request has a limit, so a lost board shows within seconds and a
  change that got no answer says so**
  ([#71](https://github.com/excavador-turing/BMC-UI/pull/71),
  [BMC-Firmware#121](https://github.com/excavador-turing/BMC-Firmware/issues/121)).
  No request had a timeout, so a board that dropped off the network was found
  when the browser gave up on the connection, 80 seconds in Safari, and a
  power change sent in that time stayed pending: it could still reach the board
  later, or never, and the page could not say which. Reads now time out after
  8 seconds, the reads a page repeats every few seconds after 5, state changes
  after 15, firmware installs, configuration imports, storage repairs and the
  backup after 2 minutes, and the update check after 30; uploads have no limit.
  The "board stopped answering" banner looks at the first request that failed,
  not the last of its retries, so it appears about ten seconds after the board
  goes. A change that got no answer is reported as "The board did not answer.
  The change may or may not have been applied", for 20 seconds, instead of as a
  failure, and the toast is raised above dialogs: it used to come up behind the
  blurred backdrop of the confirmation, where it could not be read. A refusal
  from the board still shows the board's own words. While an upload, a firmware
  install, a node flash or a backup is running, the page never reloads itself
  when the board answers again after being flagged lost: the banner shows, and
  the operation's own result decides.
- **The serial console shows its last line**
  ([#72](https://github.com/excavador-turing/BMC-UI/pull/72),
  [BMC-Firmware#125](https://github.com/excavador-turing/BMC-Firmware/issues/125)).
  The line with the cursor showed only its top part and the console could not
  be scrolled further. The terminal's fit addon sizes it from its parent's
  height and takes off only the terminal's own padding, and the parent carried
  a border and padding, so one row too many was fitted and the last one ran
  under the clipped edge. The frame now carries the border and padding and the
  element the terminal is opened in has none. A browser check in CI measures it
  at a desktop's width and a phone's.

</details>

<details class="note">
<summary>v4.8.1 — 24 November 2026</summary>

**Fixed**

- **Console node selector: the selected node stays readable on hover**
  ([#69](https://github.com/excavador-turing/BMC-UI/pull/69)). Hovering the
  selected segment of the node picker turned its text to the page foreground
  colour, dark on the dark selected background in the light theme and light on
  light in the dark theme. The selected segment now keeps its own colours on
  hover. The picker is shared, so the Console, Flash Node and USB pages are all
  fixed.

</details>

<details class="note">
<summary>v4.8.0 — 24 November 2026</summary>

Thanks to Daniel Steinhauf ([@danste22](https://github.com/danste22)) for the
security review
([BMC-Firmware#95](https://github.com/excavador-turing/BMC-Firmware/issues/95),
[#97](https://github.com/excavador-turing/BMC-Firmware/issues/97),
[#100](https://github.com/excavador-turing/BMC-Firmware/issues/100),
[#110](https://github.com/excavador-turing/BMC-Firmware/issues/110)) and for the
fixes in this release: [#63](https://github.com/excavador-turing/BMC-UI/pull/63),
[#62](https://github.com/excavador-turing/BMC-UI/pull/62),
[#65](https://github.com/excavador-turing/BMC-UI/pull/65) and
[#64](https://github.com/excavador-turing/BMC-UI/pull/64). His commits are kept
under his authorship; #63 and #64 landed as
[#66](https://github.com/excavador-turing/BMC-UI/pull/66) and
[#67](https://github.com/excavador-turing/BMC-UI/pull/67), with a commit of
ours on each.

**Changed**

- **The power switch waits for the board's answer**
  ([#62](https://github.com/excavador-turing/BMC-UI/pull/62), BMC-Firmware#97).
  The switch moved, toasted success and closed its dialog before the board had
  answered, so a refused change looked like a success. The switch, the toast
  and the dialog now follow a successful answer; a refusal puts the switch back
  and shows the board's message. A failed change is reported once, by the query
  client, in the board's own words (in the fleet the toast names the board), and
  the USB page no longer toasts a failure twice.
- **A change made offline fails at once** (#62). TanStack Query held a change
  while the browser reported itself offline and sent it when it came back,
  possibly minutes later, when nobody asked for it any more. It is sent
  straight away now, and fails straight away.
- **Logout ends the token on the board**
  ([#64](https://github.com/excavador-turing/BMC-UI/pull/64), BMC-Firmware#100).
  Signing out used to clear the browser's storage and leave the token valid
  until it expired, so a copy of it kept working. It now sends
  `POST /api/bmc/logout` first, and clears the session whatever the answer, so
  an older board (404 or 405) or one that cannot be reached still signs the
  user out. A 401 clears the session without asking the board, which is what
  follows a password change. This needs a bmcd with the logout route
  ([bmcd#72](https://github.com/excavador-turing/bmcd/pull/72)); against an
  older one it signs out locally.
- **State changes go as POST** (#64). Every `opt=set`, the firmware and flash
  upload handles and the backup are sent as POST with the same query string,
  because a board that refuses state changes on GET would otherwise refuse
  them. An older board answers a POST with 405 and the identical request is
  sent once more as GET; any other failure is the board's answer and is not
  retried. Against an older board that costs one extra round trip.
- **Building needs Node 26**
  ([#63](https://github.com/excavador-turing/BMC-UI/pull/63), BMC-Firmware#95).
  `.nvmrc` and `devbox.json` move from Node 24 to 26, and so do
  `Dockerfile.fleet` (`node:26-alpine`), `devbox.lock` and the README. The
  built interface behaves the same. `npm audit fix` refreshes the lockfile, and
  i18next goes to 27 and react-i18next to 18.

**Fixed**

- **A failed node flash or firmware upload no longer also logs an unhandled
  promise** ([#65](https://github.com/excavador-turing/BMC-UI/pull/65),
  BMC-Firmware#110). The failure was reported (the progress panel and the
  toast) and then surfaced a second time as `Uncaught (in promise)` in the
  console. Nothing visible changes but the console error.
- **A backup from an older board is never a page.** On a board older than
  bmcd#72 a POST to `/api/bmc/backup` does not get a 405: the daemon routes the
  backup on GET only, so the request fell through to the interface's own page
  and was answered 200 with `index.html`, which the new POST would have saved
  as `tp2-backup-....tar.gz`. The backup now accepts the POST answer only if it
  is a gzip archive and otherwise asks again with GET; if what comes back still
  is not an archive, the button reports an error instead of saving it. This is
  our fix on top of #64.

</details>

<details class="note">
<summary>v4.7.0 — 20 November 2026</summary>

LACP on the Switch page: ge0 and ge1 can be bundled into one 802.3ad bond. It
is [@danste22](https://github.com/danste22)'s work
([#58](https://github.com/excavador-turing/BMC-UI/pull/58)), carried on as
[#60](https://github.com/excavador-turing/BMC-UI/pull/60) with his two commits
kept under his authorship, and review fixes on top. Thank you, Daniel.

**Added**

- **LACP on the Switch page** (thanks [@danste22](https://github.com/danste22),
  [#58](https://github.com/excavador-turing/BMC-UI/pull/58)). The board's
  `flat-lag` and `trunk-lag` presets are in the list, and an LACP switch beside
  VLAN filtering and spanning tree bundles ge0 and ge1 into `bond0`. With LACP
  on, ge0 and ge1 are locked as empty slaves, `bond0` carries the uplink VLANs,
  and spanning tree is off. The running view shows an LACP badge. The switch at
  the other end needs LACP on both ports, and the description says so. The draft
  logic moved out of `SwitchConfig.tsx` into `switchDraft.ts`, with tests.
- **Replacing a hand-written network file.** LACP needs `bond0` declared in
  `/etc/network/interfaces`. When the board answers that the file was written
  by hand, the page says so and shows "Replace my hand-written network file";
  Apply stays off until it is ticked, then sends `replace_hand_written`. The
  board keeps a copy of the old file. A `bond0` the board did not create is
  explained rather than retried.
- The LACP switch appears only on a board that shows it can do LACP (a preset
  that uses it, or LACP already running), so a daemon from before bmcd's LACP
  support does not get a control it would refuse. Turning LACP off on a flat
  layout gives back the flat layout: spanning tree follows VLAN filtering, as in
  the board's presets.

**Changed**

- **The API types are generated from bmcd v2.45.0,** the first daemon with LACP
  ([bmcd#56](https://github.com/excavador-turing/bmcd/pull/56), also
  [@danste22](https://github.com/danste22)'s, from
  [bmcd#50](https://github.com/excavador-turing/bmcd/pull/50)).
  `bmcd-release.txt` and `src/lib/api/schema.d.ts`, with `npm run api:refresh`.
  The hand-written switch types in `src/lib/api/get.ts` now follow the
  generated ones (`SecondUplink`, the port membership, `SwitchDocument`, the
  preset's `preset` field), so a change in the daemon's document shows up as a
  type error here.

</details>

<details class="note">
<summary>v4.6.1 — 20 November 2026</summary>

The API types now follow bmcd v2.44.0, the daemon the next firmware ships.
Nothing in the interface changes.

The pin in `bmcd-release.txt` has to be the bmcd release the firmware pins, and
the firmware is moving to 2.44.0, so the pin moves with it and the types are
regenerated. The only difference in `src/lib/api/schema.d.ts` is the
description of `uart_baud`, which now says that `null` clears a node's stored
console speed and goes back to the default; bmcd 2.44.0 is the first daemon
that does that.

bmcd 2.44.0 carries fixes from outside contributors, and they are thanked in
its release notes and in the firmware's: [@cloudlabworks](https://github.com/cloudlabworks)
(a forgotten session token no longer counts as a wrong password,
[bmcd#39](https://github.com/excavador-turing/bmcd/pull/39); the toolchain
note, [bmcd#40](https://github.com/excavador-turing/bmcd/pull/40)) and
[@danste22](https://github.com/danste22) (durable config writes,
[bmcd#48](https://github.com/excavador-turing/bmcd/pull/48) →
[#51](https://github.com/excavador-turing/bmcd/pull/51); the BMC's VLAN on
`br0 self`, [bmcd#49](https://github.com/excavador-turing/bmcd/pull/49) →
[#52](https://github.com/excavador-turing/bmcd/pull/52)).

**Changed**

- **The API types are generated from bmcd v2.44.0.** `bmcd-release.txt` and
  `src/lib/api/schema.d.ts`, with `npm run api:refresh`.

</details>

<details class="note">
<summary>v4.6.0 — 14 November 2026</summary>

Each node has its own console speed in Power Control, and the Console page names
the shared `/dev/ttyNodeN` devices. The API types now follow bmcd v2.43.0.

**Added**

- **A console speed for each node.** Power Control now shows each node's
  serial speed beside its name and module name, and Edit offers it as a select
  of the common rates: 9600, 19200, 38400, 57600, 115200 (the default, shown
  as "115200 baud (default)" while nothing is stored), 230400, 460800, 921600,
  1000000 and 1500000. It saves through the same `node_info` call as the
  names, as `uart_baud`, and only when the speed was changed, so a node with
  none stored stays unset until somebody chooses one. A speed stored by hand
  that is not in the list is added to that node's select rather than replaced
  by the nearest listed one. The Fleet's Power Control tab is the same
  component and gets the field with it. In the demo, Save is refused and the
  toast says it is a demo; before, that call came back as a 200 and the form
  closed as if it had saved. bmcd has stored `uart_baud` for a long time but
  ignored it; a bmcd that applies it as the port's real speed is what makes
  the field take effect. Reported in BMC-Firmware#76.
- **The Console page names the local console devices.** Under "The
  line-oriented alternative", a note says that on the BMC itself
  `/dev/ttyNodeN` is the node's shared console (N is the node number), shows
  exactly what the page shows, and that a tool such as microcom or picocom can
  open it, with `microcom -s 115200 /dev/ttyNode1` as the example. It also
  says the speed is set in the node's settings, not by the tool. The devices
  come with the same bmcd change as the speed.
- **A gate for both.** `npm run baud-field-test` drives the demo build at a
  desktop and a phone width: the default shows for every node, the select
  offers the ten rates in order, a chosen speed reaches the form for that node
  only, the demo's Save refuses and stays in Edit, and the Console note is
  there.

</details>

<details class="note">
<summary>v4.5.0 — 1 November 2026</summary>

Choosing a node is one click: Console, Flash Node and USB show the four nodes
side by side instead of in a dropdown.

**Changed**

- **Choosing a node is one click.** Console, Flash Node and USB picked one of
  four modules from a dropdown: open it, then choose. They now share a
  `NodePicker`, a horizontal radio group (`role="radiogroup"`, named by its
  visible label, one tab stop, arrows move and choose, Space and Enter choose)
  that fits four options on one row at a phone's width. The value, the
  `?node=` preselection and every API call are unchanged. A new gate,
  `npm run node-picker-test`, drives the demo build with real mouse and key
  events.

</details>

<details class="note">
<summary>v4.4.0 — 1 November 2026</summary>

The firmware page keeps checking until the list arrives, the update badge
installs the version it names, an upload installs directly on a board without
an SD card, and the (i) links reach turingpi.xyz.

This release reads `mounted` on the SD card in `GET /api/bmc/info`, which
bmcd 2.42.2 sends. On an older daemon the page falls back to comparing the
card's size with the BMC's own volume, and the daemon's own refusal still
offers "Install directly instead".

**Fixed**

- **The (i) notes still pointed at the dead docs host.** `InfoNote` built every
  "Read more" link from the site's old address, which answers a
  Cloudflare 502 and will not be redirected, so each (i) on the Firmware, Fan,
  Console and Nodes pages led to an error. 3.31.0 says it fixed this host and
  missed `InfoNote`. It now uses `https://turingpi.xyz`.

  The two Console notes also named the wrong page: their anchors live on
  `/why/a-console-to-every-module/`, not on the feature page, so the link
  landed at the top instead of at the note. Every path `InfoNote` is given
  answers 200 on `turingpi.xyz`.

  ESLint now rejects the old host in any string or template literal under
  `src/`, so a third copy cannot come back unnoticed.

- **The firmware page no longer gives up on a slow catalogue and sticks.**
  Seen on a board running v2.44.0: "Update available · v2.46.1" in the slots
  panel, a list with only v2.44.0, v2.1.0 and v2.0.5, "checking the sources
  now" that never changed and a greyed-out Check now, until the page was
  reloaded. The page polled the catalogue for two minutes, on the strength of
  a 16 s refresh measured with one source; building the fork's release list
  alone takes 170 s on a real board, and the daemon allows a refresh ten
  minutes. It now keeps asking while the daemon says it is refreshing, for up
  to eleven minutes, backing off from every 2 s to every 5 s after 30 s and
  every 10 s after two minutes, and not at all while the tab is hidden. If it
  does give up it says "Still checking — the list may be out of date. Reload
  later." and Check now works again; pressing it starts a fresh eleven
  minutes.
- **Uploading a `.tpu` to a board with no SD card no longer fails with a toast
  and nothing else.** The dialog always asked the daemon to park the image on
  the card, and a card-less board refuses ("/mnt/sdcard is not mounted…").
  When the board has no card the dialog now says so and installs directly:
  written to the spare slot and staged for the next boot, confirmed with the
  same reboot warning (by board revision) as the slots panel's Reboot button.
  With a card nothing changes: the image is parked and appears in the list.
  From bmcd 2.42.2 the Info storage list says whether the card is mounted
  (`mounted` on the "SD card" entry) and the dialog uses that exactly; before
  it, the dialog goes by whether that entry's size is the BMC's own volume.
  Where that is wrong, or unreadable, the daemon's refusal now stays in the
  dialog until dismissed, with "Install directly instead" beside it. A card
  that is not mounted is no longer drawn as a second storage row on the Info
  page (its sizes are the BMC's) nor given a usage line in the SD card
  picker.
  Upload errors in general persist in the dialog rather than only as a toast,
  and a finished upload refreshes the list and the slots panel (so "Next boot"
  shows what was staged).
- A refused install shows the daemon's reason after "Nothing has been
  staged." (already staged, unknown source), not only the generic line.

**Added**

- **The "Update available" badge installs the version it names.** It comes
  from the cheap update check, which knows of a release long before the
  catalogue has listed it. Pressing it opens the same confirmation as the
  list's Install button, which says which source and repository it installs
  from and, when the list does not have the version yet, that too. The source
  is the GitHub source whose location is the repository the check named, and
  no other: another source listing the same version string does not count.
  If no configured source is that repository the badge is information only,
  with a line saying why. What the dialog shows is fixed when the badge is
  pressed and is what is sent, even if the list refreshes underneath; it never
  asks the updater to allow a downgrade unless the list says the version is
  older and the dialog says so. It is disabled while an install, an upload or
  a flash runs, or an update is already staged.
- The demo can show both: `?card=none` is a board with no SD card (as bmcd
  2.42.2 reports it), and `?firmware=stale` is a board running v2.44.0 whose update check offers
  v2.46.1 and whose list does not have it (and says it is checking for the
  first 25 seconds). Written changes to the captures, not captures.
- The generated API types are now from bmcd v2.42.2 (they were v2.42.0); the
  card question reads `mounted` from them instead of a local type.

</details>

<details class="note">
<summary>v4.3.0 — 31 October 2026</summary>

This release needs bmcd 2.42.0 for `GET /api/bmc/storage` and
`POST /api/bmc/storage/repair`. On an older daemon the question gets a 404 and
the interface shows nothing new.

**Added**

- **A banner on every page when the board's settings will not survive a
  reboot.** A board whose settings storage could not be mounted runs on
  factory defaults, and everything looks normal until the next power cut puts
  back whatever you had changed, the password included. The banner says so
  above every page, and on the page that asks for a first password, with the
  daemon's own detail under a "Details" disclosure and a link to the known
  faults page. A board started with KEY1 held (safemode) gets its own, shorter
  banner: saved settings are not loaded, reboot without KEY1 to use them.
  The question is asked once per page load, never polled.
- **A plain reboot, first.** The daemon only knows that the mount failed, and
  that can be a one-off, so the banner offers the Settings page's Reboot
  beside the repair and recommends trying it before anything else. It is
  offered even where the repair is not, because the daemon's reason there
  ("there is no settings volume to remove; reboot the BMC to recreate it")
  points at it.
- **Repair settings storage, which erases what is saved on the volume.**
  Where the daemon says the volume that could not be mounted can be removed,
  the banner offers a button that asks first. The settings saved on that
  volume (network configuration, certificates, node names, app data) are not
  loading now, but they are still there, and the repair erases them for good:
  they cannot be recovered. The board then comes back on factory settings
  (password `turing`). On a Turing Pi 2 v2.4 the reboot also power-cycles all
  four nodes, so shut them down first. After the confirmation the page waits
  for the board exactly as the Reboot button does. Where it cannot be
  repaired from here, the banner shows the daemon's reason instead. A refusal
  shows the daemon's own message. The request is sent as `application/json`,
  which the daemon requires.
- **The reboot dialog no longer tells v2.4 owners their nodes keep running;
  on v2.4 they are power-cycled.** A Turing Pi 2 v2.4 has no latch on its node
  power rails, which the BMC drives directly, so any BMC reboot power-cycles
  all four nodes; a v2.5 has latches and its nodes keep running. The Settings
  reboot dialog and its note, the dialog that reboots to start a staged
  firmware, the banner's reboot and the repair dialog now choose their
  warning by the board revision, and say both when the revision is unknown.
- The demo can show both banners: `?storage=broken` (a settings volume that
  could not be mounted, repairable) and `?storage=keyhold` (KEY1 held at
  power-on); `?board=v2.4` shows a v2.4 revision for the reboot dialogs. The
  fixtures are written, not captured.
- The generated API types are now from bmcd v2.42.0 (they were v2.36.0), and
  the storage banner is typed from them.
- Unit tests for the banner's decisions (`src/lib/api/storageView.test.mjs`).

</details>

<details class="note">
<summary>v4.2.0 — 31 October 2026</summary>

This release needs bmcd 2.41.0 for the new fields. On an older daemon the
page behaves as before: a missing field is read as "the board has its bridge,
nothing else is listed", never as an error.

**Fixed**

- **The dashboard shows the board's address on any bridge layout.** A board
  with its interfaces split by hand (`br-wan` and `br-lan`, no `br0`) showed
  an empty IP on the dashboard. With more than one interface carrying an
  address, the dashboard now lists each as `name address`, the one with the
  default route first.
- **A failed apply no longer sits on the Network page in red for ever.** The
  banner stayed for as long as the daemon remembered the revert. It now shows
  the time of the failure and the daemon's reason, and goes away after ten
  minutes.
- **A refused change says why.** Applying, confirming or reverting an address
  showed axios's "Request failed with status code 500"; it now shows the
  daemon's own message. Reverting had no error message at all.

**Added**

- **The Network page tells a board without `br0` what it is looking at.** It
  manages `br0` only; on a board without it the card is read-only and says so,
  lists the interfaces the board has, and points to SSH (or the default
  layout) for changes.
- **Every interface, with its addresses, MAC and default route,** listed
  read-only under the address form.
- **A hand-written interfaces file is replaced only after you agree.** The
  card explains that a confirmed change replaces the whole file and keeps a
  copy as `/etc/network/interfaces.hand-written.<time>`, asks before
  applying, and afterwards says where the old file was kept.
- The demo can show these layouts: `?layout=split` (no `br0`) and
  `?layout=handwritten` (a hand-written file), with documentation addresses.
- Unit tests for the card's decisions (`npm test` now runs every
  `src/lib/api/*.test.mjs`).

Reported by a user on Discord.

</details>

<details class="note">
<summary>v4.1.0 — 14 October 2026</summary>

**Fixed**

- **"Skip CRC" left unticked still skipped the check, on every node flash,
  since v3.25.0.** The interface sent `skip_crc=false` when the box was
  empty, and the daemon only asks whether the word `skip_crc` is present, not
  what it says, so verification was switched off whether you ticked the box
  or not. The interface now sends `skip_crc=1` only when the box is ticked,
  and the check runs otherwise. This needs bmcd 2.39.0 (firmware with it) to
  take full effect; on an older daemon the flash behaves as before.
- **Flashing a node from the SD card works.** Choosing an image on the card
  and pressing flash was refused with "Invalid `length` query parameter",
  because the interface asked the daemon to fetch the card path as though it
  were an upload. It never worked since the picker arrived in v3.25.0. The
  interface now asks the daemon to read the file from the card itself, and the
  progress bar shows a real percentage when the daemon reports the image's
  size (bmcd 2.39.0). Reported by a user on Discord.
- **The "Choose" button in the SD card picker is always visible.** A long
  filename widened the table until the button was pushed out of the dialog.
  Long paths now wrap, and the size, state and button columns keep their width.
- **A failed flash now says why in words.** The daemon's answer was shown as
  raw JSON (`{"response":[{"result":"..."}]}`); the message inside it is shown
  instead.

**Added**

- Unit tests for the flash request (`npm test`), and an SD card listing with a
  long filename in the demo.

</details>

<details class="note">
<summary>v4.0.1 — 6 October 2026</summary>

**Fixed**

- **A browser that kept an old copy of the interface now rescues itself after
  an upgrade.** A reader on the Turing Pi Discord upgraded to firmware v2.40.0
  and found the upgrade page, the password page and the node list broken, with
  nodes shown as off, until they cleared the browser's cache. The browser had
  kept the old page, which asked for files the new firmware no longer has. When
  a page piece fails to load, the interface now reloads itself once, which
  fetches the current page, and carries on where you were. If the reload does
  not help, it does not try again and a banner says the interface was updated
  and offers a Reload button, in all six languages. This covers the board, the
  fleet and the demo. A page already stuck in a browser from before this
  release cannot do this itself; one reload of the page (or clearing the cache)
  gets it onto this version once.
- **The fleet's web server tells browsers what to keep.** The page itself is
  now revalidated on every visit, so a new release shows up without clearing
  anything; the numbered files under `/assets/` are cached for a year, with one
  clear instruction instead of two; and a file that is not there is a plain
  "not found" rather than the page. (The board's own server is fixed
  separately, in bmcd.)

</details>

<details class="note">
<summary>v4.0.0 — 3 October 2026</summary>

The whole interface was redesigned by
[Sven van Ginkel (@svenvg93)](https://github.com/svenvg93) in
[#46](https://github.com/excavador-turing/BMC-UI/pull/46) — thank you, Sven.
A major version because two addresses are gone: bookmarks to `/nodes` and
`/about` now land on the "page not found" screen. Nothing the interface asks
the daemon changed.

**Changed**

- **The interface is stock shadcn/ui now, on Base UI, with a sidebar.** It
  was shadcn in name only: the generated components had been rewritten into
  pill-shaped lime buttons, colours were written out by hand (about 250
  `neutral-*`, `amber-*` and `dark:` classes), and cards, tables, callouts and
  tabs were bare `div`s. Now:
  - **Theme.** shadcn's neutral theme as CSS variables, so light and dark come
    from one set of tokens, plus one colour of our own, `warning`, for the
    amber facts that are neither an error nor nothing. Inter is still
    self-hosted: the CLI's Google-font import was taken back out.
  - **Components.** Every `ui/` component is the `base-nova` registry version
    on `@base-ui/react`; all eleven `@radix-ui/*` packages and `vaul` are gone.
    Sections are `Card`s, warnings are `Alert`s, statuses are `Badge`s, and
    confirmations are `AlertDialog`s, which on a phone are the same dialog
    rather than a second, drawer form of it.
  - **Navigation** is shadcn's `sidebar-03` block: Board, Configuration and
    System, with a breadcrumb above every page. It replaces the three-width
    header and the tab strip, and is a sheet on a phone. The fleet keeps its
    own layout, with its board and tab rows as `Tabs`.
  - **Kept on purpose.** Field names (every form reads its values by `name`),
    the fix for [BMC-Firmware#48](https://github.com/excavador-turing/BMC-Firmware/issues/48)
    (a controlled password box must pass `onChange` through; see
    `TextField.tsx`), the fleet's board prefix on toasts, and three toasts at
    once.
  - **One behaviour change.** The "confirm within N s" box on the address and
    switch cards appears once there is an edit to time, not before.
  - **Size.** `dist/` is 1,796,200 B, up from 1,648,790 (+8.9 %). JS
    +90 KB, because Base UI and floating-ui weigh more than the Radix
    packages they replace. CSS 60 KB → 117 KB (18 KB gzipped), from shadcn's
    class vocabulary across thirty components. `npm run screens`: no new
    faults. `npm run type-test`: 30 inputs, every one keeps what is typed.
  - **Old addresses are dropped on purpose.** `/nodes` and `/about` have no
    redirect: bookmarks to `/nodes` and `/about` now 404; Power Control and
    the Dashboard replace them. An unknown address shows the 404 page.

</details>

<details class="note">
<summary>v3.38.0 — 23 September 2026</summary>

**Changed**

- **A refused validate request shows the daemon's words, not "this board
  cannot check".** The switch card showed one sentence for two different
  failures: a daemon with no validate endpoint, and a daemon that has one and
  rejected the request as malformed. Only the first means "cannot check"; the
  second says why in its body. A reader who named a VLAN got the sentence
  ([BMC-Firmware#59](https://github.com/excavador-turing/BMC-Firmware/issues/59))
  and went looking at his board revision, when the daemon had refused the
  request over how it reads names — fixed in bmcd 2.38.3. From now on a
  rejected request reads _"The board refused the question rather than the
  layout: …"_ with the daemon's reason, so the next reader is told which it
  was.

</details>

<details class="note">
<summary>v3.37.0 — 22 September 2026</summary>

**Changed**

- **Installing a firmware image now says what it is doing, and for how
  long.** The daemon does the whole install inside one request — download
  the image, check its sum, write it to the spare slot, arm the next boot —
  and answers only when it is done. Until now the page showed a greyed
  Install button for the whole of that and nothing else, and a reader on
  Discord wondered whether to refresh (he did not need to; nothing is armed
  until the board says staged, and now the page says that too). The
  candidate's button reads _Installing…_ and a status line beneath the list
  gives "about 26 s, now at N" — the same shape as the reboot banner, and the
  number is measured the same way: a real install on board B, v2.37.0 from
  GitHub, 26 s wall on 2026-09-23. Past it the line says the board is still
  working and that a slow link takes longer, rather than looking stuck.

</details>

<details class="note">
<summary>v3.36.0 — 22 September 2026</summary>

**Fixed**

- **The password form would not accept typing, in any of its three boxes.**
  The shared `Input` dropped the caller's `onChange` for `type="password"`,
  and a controlled React field with `value` and no way to report a change is
  read-only: every keystroke was reverted, silently, with markup that looks
  perfect. It hit the password card on Access **and the factory-password
  page a board shows before it will do anything else** — so a board on its
  shipped password could not be taken off it from the browser at all. Login
  was unaffected, which is why this survived: it reads the DOM on submit
  rather than holding state.

  Reported as [BMC-Firmware#48](https://github.com/excavador-turing/BMC-Firmware/issues/48)
  and present since the Tailwind move (#6). The file input keeps its own
  handler for a real reason — the visible box is written by the hidden one
  beside it — and password never belonged in that clause. `defaultValue` is
  now passed only to an uncontrolled field, which is the same family of
  mistake one step removed.

**Added**

- **A gate that types.** `npm run type-test` drives the demo build over the
  DevTools protocol, types into every visible text box on every tab, and
  reads the value back; CI fails on a box that does not keep what was typed.
  Nothing existing could have caught this — it builds, it lints, it renders,
  and the screens gate measures height. Run against the unfixed component it
  reports the three password boxes and nothing else; the probe types a value
  each field can actually hold, because a `number` box refusing a word is
  not a fault and a gate that cries wolf gets switched off.

</details>

<details class="note">
<summary>v3.35.0 — 21 September 2026</summary>

**Added**

- **The demo can be _used_, not only read, on the one card whose subject is
  time passing.** Every write in the demo is refused -- a captured board
  cannot be changed -- and for the address card that made the feature
  unshowable: apply, a window running, a confirmation that must arrive over
  the new address, and the old address coming back by itself are a sequence,
  and a fixture can only hold one frozen frame of it. The demo now answers
  `validate`, `PUT`, `confirm` and `revert` from a state machine it keeps in
  memory (`src/demo/address.ts`), so a reader can apply an address, watch the
  countdown, keep it -- or say nothing and watch the board put the old one
  back.

  **The card is unchanged.** The interface still keeps no copy of the
  daemon's rules: the new file is the demo's stand-in for the _board_, the
  thing on the other side of the wire, and it exists only under
  `VITE_DEMO=1`. Its refusals and warnings are `address_document.rs`'s own
  words, so what the demo says is what a board would say. Nothing persists; a
  reload starts again from the captured fixture.

</details>

<details class="note">
<summary>v3.34.1 — 21 September 2026</summary>

**Fixed**

- **The demo build was broken by a fixture that was not JSON.** The capture
  script read the firmware version with a pattern that wanted a `v`, the
  board it captured from reported `local`, and `captured.json` got an empty
  field. v3.34.0 shipped it; the board bundle is unaffected, the demo could
  not build. The script now takes the version as it is.

</details>

<details class="note">
<summary>v3.34.0 — 21 September 2026</summary>

**Added**

- **The BMC's address, from the Network tab.** An _Address_ card beside
  Hostname: what the bridge has now (the DHCP lease, or the fixed address),
  DHCP or Static as two pills, and for static the address with its prefix,
  the gateway, the resolvers and a search domain. Every rule is the board's
  (`POST /network/address/validate` as you type); the card only checks that
  what was typed has the shape of an address. **Apply** and **Try it** work as
  they do for the switch: the address goes on the board and is not kept until
  a confirmation reaches it -- _at the new address_, which means this page,
  reloaded there -- or the board puts the old one back by itself. Needs bmcd
  2.38.0; on an older daemon the card is not shown. Asked for from the
  Discord on 2026-09-21 by a user who had done it over SSH -- and whose board
  then had no resolver, which is the next item.

- **The Time card says what chrony thinks of each source**: selected,
  combined in, excluded, unreachable, refused for reporting itself
  unsynchronised, or -- the case that actually happened -- _unresolved_: a
  name chrony was given and never managed to look up, because the board has
  no working resolver. Stratum, how many of the last eight polls answered, the
  offset, and which ones are yours. When nothing is selected it says what the
  states mean. "NOT synchronised" alone sent a user to Discord with nothing to
  act on; his `chronyc sources` was empty. Needs bmcd 2.38.0.

**Changed**

- **"Reset network" is now "Reset the switch chip"**, because that is what it
  does -- `rtl_reset()` -- and it never touched the address. The confirmation
  says what it costs: every port drops for a moment.

**Fixed**

- **A countdown that could not count.** The daemon serialises a moment as
  `{secs_since_epoch, nanos_since_epoch}`, and the switch card did
  `new Date(...)` on it -- an Invalid Date, a countdown of NaN. One converter
  in the API layer takes either form; both cards use it.

- **The Time and Hostname boxes are no longer blank on a second visit.** Both
  cards seeded their text box from `""` and relied on a "value changed"
  re-seed to fill it once the query answered. When the answer was already in
  the cache at mount -- any return to the tab within the query's stale window
  -- nothing had changed, so nothing fired, and the box stayed empty until a
  refresh cleared the cache. Reported from a 2.4 board on 2026-09-21: "the
  Time box is blank; refresh loads the server I saved". Reproduced in the demo
  on the hostname card (first visit `turingpi`, away and back: blank) and gone
  after seeding the draft from the query.

</details>

<details class="note">
<summary>v3.33.0 — 20 September 2026</summary>

**Fixed**

- **The demo shows the switch and the Security tab.** Both hid themselves on
  a daemon that answers 404 to `/api/bmc/network/switch` and `/api/bmc/access`
  -- which is exactly what the demo answered, because `capture-fixtures.sh`
  only knew the legacy `?type=` reads. It captures the four path-style
  endpoints now (the switch document and its presets, the certificate the
  board serves, who may reach it), and the adapter serves them; every write on
  a path-style endpoint, and the validate call -- a judgement only the daemon
  can make -- is refused with the demo's own problem+json. The sanitiser
  learned what those captures carry: the board's name, the estate's domain,
  its CA name and two fingerprints; the leak guard hunts those too.

  Fixtures re-captured from a board on firmware v2.33.0.

</details>

<details class="note">
<summary>v3.32.0 — 20 September 2026</summary>

**Changed**

- **Which module: four pills, not a drop-down.** Console, USB and Flash each
  opened with a list that unfolded to show four fixed entries, one of them
  already chosen -- a click and a scan to answer a question the page could
  have asked in one row. The three tabs now share one `NodePicker`: Node 1
  to 4 side by side, the chosen one green, keyboard-reachable as a radio
  group. The flash form still reads the module by field name; a hidden
  input carries it where the select used to.

</details>

<details class="note">
<summary>v3.31.0 — 20 September 2026</summary>

**Fixed**

- **The fleet says which version of itself it is.** `Dockerfile.fleet` has
  taken a `BMC_UI_VERSION` build argument since the image existed, and the
  release workflow has been passing the tag into it all along — but it was set
  as a plain `ENV`, and **Vite only puts `VITE_`-prefixed variables into the
  bundle**. So the value arrived at the build and stopped there.

  The cost was not cosmetic: the deployed fleet sat **two releases behind**
  with nothing on the page able to say so. It is in the header now, beside the
  name.

- **The fleet has a footer, and a mark of its own.** It is a separate entry
  point built from this same tree and never renders the board's root route, so
  it had no logo, no version and no footer — which also meant the upstream
  copyright notice, which is there for a legal reason, was missing from one of
  the two things this repository ships. The footer is now a shared component
  used by both.

- **The docs link pointed at a dead host.** The site's old address has not
  answered for some time; the documentation is at `turingpi.xyz`.

</details>

<details class="note">
<summary>v3.30.0 — 20 September 2026</summary>

**Added**

- **The confirm window is settable, beside the buttons it belongs to.** The
  daemon has accepted `window_s` per apply since the switch landed — 10 to 300
  seconds — and publishes its own default and range; `tpi` has `--window`. The
  card sent neither, so every apply, **including Try it**, silently got 30
  seconds.

  Thirty is enough to watch a preset take effect and too short to check a
  layout you made by hand, which is exactly when Try it is worth using.

  The bounds come from the board's published limits, never from a number in
  this page, and an untouched control sends no `window_s` at all so the board
  keeps deciding. An out-of-range value greys the button out rather than being
  sent to be refused, and the Apply confirmation quotes the number it will
  actually use.

**Changed**

- **Network, Security and Settings each fit a laptop window now.** Measured on
  one of our boards at 1280×800, where a tab has 744 px of usable height:
  Network was 1149 px, Access 1670, Settings 942. **All three are 800 px** — no
  scroll.

  The cause was shared: every tab stacked full-width cards down a 1280 px
  screen, so pages made of three or four short cards scrolled while half the
  window stayed empty. `TabView` takes a `columns` prop and lays them out in
  two columns at `xl`, where a column is still wide enough for a form. Below
  `xl` nothing changes — two columns at 768 px would be two cramped ones.

- **The hostname moved to Network, and Access became Security.** A board's
  name is a network fact: it is how you reach it, it is in the certificate's
  subject-alternative names, and it is what the board advertises over mDNS. It
  sat on a different tab from the addresses it belongs with.

  With it gone, the honest name for what is left — the password, the trusted
  proxy, the certificate — is **Security**. That name was considered and
  rejected one release ago for the good reason that a hostname is not a
  security setting; moving the hostname is what makes it right.

- **Addresses are one line per interface**, not three definition rows. The
  device, its address and its MAC are one fact about one thing.

- **Installing a certificate is behind a disclosure.** Two PEM boxes were
  250 px of a card whose everyday job is answering _what certificate does this
  board serve, and when does it expire_.

- **The switch's link column reads `1 Gb`**, not `1000 Mb/s · full duplex` —
  which was most of the table's width and pushed it into a horizontal
  scrollbar inside a column. Half duplex still shows, in amber, because a
  gigabit port that negotiated half is a bad cable.

**Changed**

- **The fleet's chrome on a phone: 301 px to 121 px.** Measured on the demo
  build at 390×844, a board inside the fleet spent **more than a third of the
  viewport** on three stacked rows — a header with a three-line subtitle, the
  board switcher wrapped to two lines, and ten tabs wrapped to four — before
  the first thing anybody came to look at.

  Both rows now **scroll rather than wrap**. That is not only about height: a
  row that wraps moves every tab sideways when a board is added, which is how
  somebody ends up on Settings having aimed at Network. The subtitle is
  orientation rather than instruction, and is kept where there is room for it.

  Desktop is unchanged at 137 px, which it already was: the fleet has its own
  header and never rendered the board's, so it did not pay the 182 px the
  board tab bar used to cost. That is worth saying because the ticket assumed
  otherwise — the fleet's problem was the phone, and only the phone.

**Security**

- **A board still on the password it shipped with shows one page and nothing
  else.** Every board leaves the factory as `root` / `turing`, which is
  printed in the quick-start guide and identical on every board anyone has
  bought — so a board that has not had it changed is a board anybody who can
  reach it can administer.

  The daemon refuses everything but logging in and changing it, so without
  this page the interface would render every tab as an error and leave the
  operator to work out why. Not a banner over the ordinary interface: a banner
  is a thing people close.

  The page asks for the current password like any other change, which on this
  board is the published one. That is one more field to type and it keeps a
  single code path, rather than a "first time" route that skips a check.

  It says, because it is one account: the new password is also the SSH
  password for the board.

  The strings are English in every locale, for the reason the `access` strings
  already are — this is the page that tells somebody their board is open to
  anyone who can reach it, and a guessed translation of that is worse than a
  sentence they can look up.

  A board on an older daemon sends no `factory_password` at all, and nothing
  changes for it: that daemon refuses nothing, so a page saying otherwise
  would simply be false.

**Added**

- **A page-length gate in CI.** `scripts/screens.py` measures every tab at
  1280×800 and 390×844 on every pull request and fails on a header over
  64 px, a tab over two screens, or a horizontal scrollbar at phone width.
  Console is exempt: a terminal is meant to be tall.

  Against the **demo build**, so no board is involved — the captured fixtures
  answer, and a card whose endpoint they lack hides itself exactly as it does
  on an older board. That also means the gate undercounts Access and Network
  by the access, certificate and switch cards, which is said in the script
  rather than left for somebody to discover; capturing those endpoints from a
  board closes it.

  A baseline holds what is over the line today and is checked **both
  directions**, so a fault that gets fixed and left in the baseline fails too.
  It keys on the fault, never on the pixel count: a baseline holding numbers
  would fail on a one-pixel move, and a gate that cries every day gets
  switched off.

  `npm run screens` runs it locally; `npm run screens -- --record` re-records.

**Changed**

- **The Firmware tab shows the newest release per source, not three.** Four
  sources at three rows each was twelve rows of catalogue; the question the
  page exists to answer is _is there something newer than what I am running,
  and where from_. Each source now shows its newest, with **show all N**
  opening the rest of that source in place. Nothing on offer changed, only how
  much of it is open at once — and a source that returned an error still shows
  the error where its row would be, because an empty list and an unreadable
  one are different answers.

**Added**

- **An Access tab: what this board is called, and who may reach it.** The
  hostname, the password and trusted proxy, and the certificate this board
  serves, moved out of Settings into a tab of their own between Network and
  Firmware. Reading one of the three usually means reading the next.

  "Security" was considered and rejected: a hostname is not a security
  setting, and a tab whose name is wrong for a quarter of what it holds is a
  tab people do not look in.

**Changed**

- **Settings is a page again: 3014 px to 942 px** at 1280×800, four screens to
  just over one. Three cards went to Access, and **Firmware sources stopped
  being rendered on two tabs** — the same editor was on Settings and on
  Firmware, and it only ever belonged where the sources are used. What is left
  is time, the fan, backup and restore, and the two buttons that touch the
  whole board.

- **One header bar, with the tabs inside it: 126 px back on every page.**
  Measured on one of our boards at 1280×800, the logo block was 128 px and the
  tab strip beneath it another 54 px, so every tab began 182 px down and a
  laptop showed 618 px of content out of 800. It is now 56 px, and the tabs are
  in it.

  The board's name and firmware version stay — they are how you know which
  window you are typing into — on one line beside the logo rather than under
  it. The active tab is underlined rather than drawn as a tab, because inside
  a header bar there is no strip for it to be part of.

  Between `md` and `xl` the strip stays: seven tabs plus the board's name do
  not fit beside each other at 768 px, and tabs that wrap are worse than tabs
  on a row of their own. Below `md` nothing changes at all — logo, name,
  hamburger, tabs in the drawer.

- **The switch table is editable, and it is the only table on the Network
  tab.** Presets fill it; they are no longer the only thing you can ask for.

  Pick Flat, Split or Trunk and the cells populate from the board's own
  expansion. Then change any of them: each port's untagged VLAN is one box,
  its tagged VLANs a comma-separated list, and spanning tree and VLAN
  filtering are switches under the table. There is no Custom mode to enter,
  because there is no mode — **the table is the configuration and a preset is
  a starting point.**

  **The board judges every edit, and this page judges none of them.** The
  whole table goes to `POST .../network/switch/validate` as you type; a
  refusal disables Apply and is shown in the board's own words, and each
  warning sits beside the port it is about. The one judgement the client makes
  is whether what you typed is a number, because that is about text rather
  than about switches. A copy of the board's rules in here would eventually
  disagree with the board, and the way that disagreement surfaces is a board
  nobody can reach.

  **Try it** applies a change with no intention of keeping it. Watch what you
  reach the board by, see whether it still works, and let the window run out.
  For a hand-made layout it is the only honest dry run: the alternative is
  finding out by being locked out.

  **VLANs can be named** — a word beside each number, carried in the document
  the board persists. A table of bare numbers is not a layout anybody can read
  a year later.

  **One table, not two.** Link state and VLAN membership were separate panels
  about the same seven ports, so answering _is node 3's cable in, and which
  network is it on_ meant matching names between them. They are now one row
  per port: link, negotiated rate, untagged, tagged — with traffic and error
  counters one click away. The unprobed-port alarm moved with them, and the
  table still renders on a board whose daemon has no switch configuration at
  all, because link state is the older feature and the one people arrive
  looking for.

  **The BMC's own row cannot be given a tagged VLAN.** The board refuses such
  a document; a box you cannot type in says so before it has to.

  Under Confirm, one line about where a confirmation has to come from: the
  browser you reach this board with, never a shell on the board itself. The
  daemon refuses the latter outright.

**Added**

- **The switch on the Network tab: what it is doing, and how to change it.**
  The most-asked feature on the public roadmap, and the one with the sharpest
  failure — a wrong VLAN on the BMC's own port takes the board off the
  network, and the thing you would use to undo it is this page.

  So the card never applies anything it keeps. An apply puts the change on the
  switch and starts a window; confirming is a second request, and the fact
  that it arrives at all is the proof that the new configuration works. If the
  page cannot reach the board there is nothing to press, the board puts the
  old configuration back by itself, and the next load says _your change at
  12:03 was put back because it was not confirmed in time_.

  **The countdown does not start until the uplink forwards**, and the card
  says which of the two it is waiting on. Spanning tree holds a port for its
  own delay before it passes traffic, so a countdown started at the apply
  would be counting down to a revert nobody could prevent.

  The table shows all seven ports as they sit on the board, coloured by the
  VLAN each is untagged in, with the BMC's own row marked. Colours are
  assigned by order of appearance rather than by VLAN number, because the
  numbers are the operator's and under Split they are internal ones nobody
  should be reading.

  **The card never expands a preset itself.** The board returns each preset's
  full table and this shows it. A client that computed its own would
  eventually disagree with the board about what a preset means, and that
  disagreement is a board nobody can reach.

  Six locales. Needs a daemon with `/bmc/network/switch`; on an older board
  the card hides itself rather than appearing broken.

**Added**

- **The page notices when the board goes away, and notices when it comes
  back.** Until now neither happened. Every polling query uses
  `refetchInterval: (query) => (query.state.error ? false : N)`, which stops
  the interval **permanently** on the first error — so a BMC reboot silenced
  every query and nothing resumed when the board returned. A reboot the page
  itself started ended at a toast, and the tab held stale data until somebody
  reloaded it.

  A banner above the header now says which of two things is happening, because
  only one of them has a number. A reboot this page asked for takes about 48
  seconds — measured, from the upgrade guide's cost table — and says so, with
  a count. A board that stops answering on its own says that instead, with no
  countdown, because nobody promised one.

  The count is a hint and says so when it passes: a board taking longer is
  still coming back, and presenting 48 seconds as a deadline would turn a slow
  reboot into an apparent failure.

  When the daemon answers again the page reloads itself and reports how long
  it took, once. That is also how the number on the upgrade guide gets checked
  by everyone who updates.

  **Only a request that got no response counts as the board being gone.** A
  query that fails with a status is a board that answered: endpoints are
  allowed to refuse, and treating that as a dead board would put an outage
  banner over a healthy one.

  **And coming back is judged by the shape of the answer, not its status.**
  bmcd serves this interface from the same listener and falls back to
  `index.html` for a path it does not route, so a half-started daemon can
  answer 200 with a page of HTML. Reloading on that lands on a page whose
  first real query fails — the very fault this removes.

  Six locales. The demo is excluded: its reboot answers with a refusal wrapped
  in a 200, which the mutation reads as success, so without the guard the
  exhibit would raise a banner and eventually reload itself.

**Changed**

- **The console says why it failed, instead of listing three possibilities.**
  A browser exposes nothing about a failed WebSocket handshake — no status, no
  reason, close code 1006 and silence — so the hint named the certificate as
  the likely cause and left the other two for the reader to weigh.

  It does not have to guess. After a socket that never opened, one request to
  the same origin, for the console's own ring buffer, separates all three: an
  answer proves this origin, this session and this daemon's console support
  are all fine, which leaves only a certificate the browser will not open a
  socket to. A 401 is a refused session. Anything else is an unreachable
  board.

  One sentence is shown, with the fix that matches it. The probe runs only
  after a failure, so a console that works costs nothing extra.

  **A 200 is not enough to say the daemon is fine.** bmcd serves the interface
  from the same listener and falls back to `index.html` for a path it does not
  route, so a daemon without the console endpoints answers the probe with the
  interface's own page and a 200. The shape decides, not the status —
  otherwise a board with a perfectly good certificate would be reported as
  untrusted.

  Six locales. The demo never opens a socket, so it cannot reach the probe.

**Added**

- **A certificate card on Settings.** What the board serves over HTTPS, and a
  form to replace it with your own. Asked for twice in the Turing Pi Discord
  by people running their own CA, who want a board a browser opens without a
  warning — and a serial console that works, since a click-through certificate
  exception does not extend to the console's WebSocket.

  The card leads with **where the certificate came from**, because that looks
  like a label and is really a question of who renews it. The board reissues
  its own 30 days before expiry and needs nobody. It never touches an
  installed one — deliberately, since replacing an operator's certificate with
  a self-signed one at boot would turn a working deployment into a browser
  warning — so an installed certificate's expiry is a date somebody has to
  diarise, and the card says so in those words.

  It shows the names the certificate asserts, because those are the reason a
  browser accepts or refuses it, and the fingerprint, because it is the only
  field that tells two certificates with the same subject apart.

  Two mistakes are caught before the request: a certificate box that holds no
  certificate, and one that holds a private key as well. The second is the
  dangerous one — it is what `openssl` writes when told to put both in one
  place, and sending it would put the key in a field the board treats as
  public and echoes back.

  A change takes effect on the next connection. Nothing restarts and no
  session is dropped, including the one making the change.

  Needs bmcd with `/bmc/tls/certificate`. On an older board the card hides
  itself rather than appearing broken, by checking the shape of the answer
  rather than its status — an older daemon serves `index.html` for a path it
  does not route, so the status is 200 and the body is a page of HTML.

  Not in the demo: its fixtures are captured from a real board, never written,
  and there is no board running this daemon yet.

</details>

<details class="note">
<summary>3.29.0 — 13 September 2026</summary>

**Added**

- **A node armed for USB boot says so, on its own liveness line.** A module
  whose USB-boot pin is held will not boot from its own eMMC, and from outside
  that is indistinguishable from dead hardware: silent on the serial console,
  off the network, and the board still reporting its rail on. The note leads
  the liveness line, in red, ahead of power state and link state, because both
  of those read perfectly normal in this failure.

  The USB selector on the same card already showed `Flash` for that node. A
  select says what you may _set_, not what is _wrong_, and says nothing about
  the consequence or the remedy; the note beside the warning names both.

**Changed**

- **A toast names the board it is about.** With a fleet on one screen,
  "Flashing started" told you an operation began somewhere, and a notification
  from one board was indistinguishable from the same notification from
  another. Toasts raised inside a board's scope now carry that board's name.

</details>

<details class="note">
<summary>3.28.0 — 12 September 2026</summary>

**Fixed**

- **Every reconnect wrote a second copy of the scrollback.** Pressing
  Reconnect kept the terminal, as it is meant to, and then replayed the
  daemon's whole 16 KiB ring buffer underneath what was already there. Seen on
  both interfaces on 2026-09-12 — five lines of `eth0: renamed from ...`, then
  those same five lines again, carrying the same kernel timestamps.

  The replay exists because the daemon forwards only what arrives after a
  subscriber joins, so without it a console opened on a module that has been
  up for hours shows nothing at all. It just never asked whether the terminal
  already had that output.

  Clearing the terminal first would have fixed the duplication and cost the
  thing the scrollback is for: the daemon keeps only the last 16 KiB, and one
  boot is about 82 KB, so the terminal is the only place a full boot survives.
  Instead the replay now works out where what it has already shown ends inside
  the buffer it has just been handed, and writes only what follows — so a
  reconnect with nothing new writes nothing, and a reconnect after a gap
  writes exactly the gap.

  Live frames count as shown too, so output that arrived over the socket is
  not replayed back a second time either.

  Redraw is unchanged and still clears first: it means "show me what the
  module's screen says now", which is a different question.

</details>

<details class="note">
<summary>3.27.0 — 12 September 2026</summary>

**Fixed**

- **The fleet's serial console connects.** It was one gate away: the
  certificate path was already wired end to end, and the interface refused
  before trying.

**Added**

- **Settings can say who may get in.** The access card: how you arrived, the
  password for the local account, and the certificate authority a proxy must
  hold to name you — the first time either half was visible from the
  interface, let alone changeable there.

</details>

<details class="note">
<summary>3.26.0 — 11 September 2026</summary>

**Changed**

- **The temperature moved to Board Health.** It was filed under Settings,
  inside the fan card — a reading beside a control — so somebody asking "is
  this board hot?" opened the tab called Board Health, found five other
  numbers, and concluded the board could not tell them. It now sits with
  uptime, load, memory and the clock, and shows the trip point that explains
  the fan's step, because a step with no reason beside it reads as arbitrary.

**Fixed**

- **The console hint names what actually breaks it.** A browser will not open
  a WebSocket to a certificate it does not trust, and the exception you
  granted by clicking through on the page does not extend to that connection.
  The hint led with a rejected token and a daemon too old to serve the
  endpoint; both are possible and neither is what people hit.

</details>

<details class="note">
<summary>3.25.0 — 11 September 2026</summary>

**Added**

- **Choose an image off the SD card.** A 2 GB image is usually already on the
  board's own card, and installing it meant typing its path from memory into a
  field and finding out minutes later whether you had. The picker lists what is
  there, marks what can be written to a module, and says why the rest cannot.

**Fixed**

- A button on the flash page that had never worked.

</details>

<details class="note">
<summary>3.24.0 — 11 September 2026</summary>

**Changed**

- **Installing firmware asks in a modal**, not in a confirmation that appeared
  below the version list where the reader was not looking.

</details>

<details class="note">
<summary>3.23.0 — 11 September 2026</summary>

**Added**

- **The fleet can drive a board, not just describe one.** It shipped as an
  overview — tiles, versions, uptime, nothing you could press — and a status
  page is not what removes the need to open eight tabs. First pass at parity
  with the board's own interface.

**Fixed**

- **Stop escaping the daemon's messages twice**, which rendered `&#x2F;` where
  a slash belonged on the Firmware page.

</details>

<details class="note">
<summary>3.22.0 — 11 September 2026</summary>

**Added**

- **The fleet: one interface over every board**, and the image and chart that
  deploy it. A board that can reflash four computers should not face the
  internet; the fleet is the thing that is exposed instead, and it holds no
  credential of its own.

**Changed**

- **The site is not told what shipped; it looks.** The demo the site serves is
  built from the latest release rather than committed by hand.

</details>

<details class="note">
<summary>3.21.0 — 11 September 2026</summary>

**Fixed**

- **The four modules fit the demo frame too.** The same one-screen fix as
  3.20.0, in the frame the site embeds.

</details>

<details class="note">
<summary>3.20.0 — 11 September 2026</summary>

**Added**

- **A release tells the site**, so a new interface reaches turingpi.xyz
  without anyone remembering.

**Changed**

- **The four modules fit on one screen.** The node cards had grown past the
  height a laptop has.

**Fixed**

- **The demo answers from fixtures instead of a board**, so the interface on
  the site is the real bundle with captured data behind it rather than a
  build that tries to reach hardware that is not there.

</details>

<details class="note">
<summary>3.19.0 — 10 September 2026</summary>

**Removed**

- **The red maskrom warning on the flash page**. It said the daemon writes to
  whichever module is in maskrom first and reports success, whatever the picker
  says. That was true and is not any more.

  Proven on the board on 2026-09-10 before removing it: with **two** modules in
  maskrom at once, flashing node 2 left node 4 answering `talosctl` with the
  cluster's certificate authority while node 2 rejected it as unknown — a node
  that was overwritten cannot present the cluster CA, and one that was not
  cannot fail to. The write landed where it was aimed.

  It was meant to be removed in the change that fixes this, and a warning
  that is no longer true is worse than no warning: it teaches people to ignore
  the red ones.

  The component, its use, and its three strings in all six locales are gone.

</details>

<details class="note">
<summary>3.18.0 — 9 September 2026</summary>

**Changed**

- **The API types are generated from the daemon's own document**.
  Twenty-three hand-written interfaces became aliases onto
  `src/lib/api/schema.d.ts`, produced by `openapi-typescript` from the
  `openapi.json` that bmcd 2.28.0 publishes. `npm run api:refresh` regenerates
  it from the release named in `bmcd-release.txt`.

  Proven load-bearing rather than decorative: renaming one field in the
  generated file fails the build in twelve places across two components.

- **The hooks stay hand-written**, deliberately. Which endpoint uses a suspense
  query and which must not is a decision with a reason — a suspense query that
  throws takes the whole route to its error component, which is how a single
  failed `about` used to blank the interface. Only the types changed.

- **Numeric readings are now handled as absent-or-null, not merely null.** The
  generated types are stricter than the hand-written ones were, because
  `schemars` cannot distinguish a field always sent as `null` from one omitted
  when empty: both are `Option<T>` in Rust. Rather than assert a guarantee the
  document does not make, the interface treats both as "no reading" — which is
  what it already did at runtime, through `Number.isFinite`. That is not a type
  guard, so the compiler could not see it; `isReading` is.

**Added**

- **CI regenerates the types and fails on any difference**, catching both a
  hand edit to a generated file and a pin moved without regenerating. Neither
  would fail `tsc`; the types would simply describe an API the board no longer
  serves.

**Fixed**

- **`quality.yml` now runs on pushes to `hive`, not only on pull requests.**
  This fork pushes straight to the branch, so lint, build and tests had not
  been running in CI here at all. `Tag and Build` looks like a safety net and
  is not: it is fenced to `github.repository == 'turing-machines/BMC-UI'` and
  triggers on `main`. Only `Release` ran, on tags, by which point the release
  is already public.

</details>

<details class="note">
<summary>3.17.0 — 9 September 2026</summary>

**Removed**

- **The Metrics token card** from Settings, with its query, its rotate
  mutation and its strings in all six languages. `/metrics` moved
  to its own listener on port 9110 and takes no credential, so there is no
  token to show, reveal, copy or rotate.

  A card offering to rotate a credential that no longer guards anything would
  be worse than no card: it would imply a protection that is not there.

</details>

<details class="note">
<summary>3.16.0 — 9 September 2026</summary>

**Changed**

- **The standing explanations move behind an (i)**. Every page
  carried paragraph-length notes between its controls — what an eraseblock is,
  why the fan's duty table is not linear, why the console's reader state is
  about the BMC rather than the module, why the REST writer cannot send a
  Ctrl-C. They were true, and an operator on the Firmware page at two in the
  morning is not there to learn about UBI.

  Each is now one sentence in a popover beside the reading it explains, with a
  link to the full version on the docs site. Seven notes in total, across board
  health, the fan, node liveness, the firmware slots, the scrape credential and
  both console pages.

- **Warnings and confirmations deliberately did not move.** A maskrom warning,
  a "this cuts power to the modules" dialog and a reset-network confirmation
  are information needed at the moment of deciding, and putting them behind a
  click would be hiding them rather than tidying them. The rule is: standing
  explanation beside a reading becomes an (i); consequence of a button stays
  where it is.

  The fan's governor note also stays inline, because it now renders only on a
  daemon that cannot hold a step — where it is a live caveat about the slider
  directly beneath it, not a standing fact.

**Added**

- A small popover of our own rather than a new Radix dependency. The firmware
  image size is a CI gate, and this is one pattern: a button, a panel, Escape
  and outside-pointerdown to dismiss, focus returned to the trigger.

</details>

<details class="note">
<summary>3.15.0 — 9 September 2026</summary>

**Changed**

- **The fan slider now sits behind an explicit Override switch**.
  The step, the duty and the governing trip are the read-only default. Turning
  Override on pauses the kernel's governor, and the card says so in plain
  words, including that the daemon will hand the fan back on its own above the
  board's hottest active trip.

  The slider was a control that lied. The governor is `step_wise` and took the
  fan back within a poll of any change, so a person dragged it to 6, watched it
  return to 4, and filed the report about it. Turning the switch on
  does not move the fan: the step it is on becomes the step it is held at, so
  the only thing that changes is who decides it.

- **The switch appears only where a step would actually hold** — where the
  daemon reports both a governor it can pause and the state of that governor.
  On an older daemon the plain slider and its note stay exactly as they were.
  A switch that did not hold would be worse than the slider, because the
  slider at least sits under a note admitting the governor undoes it.

- **The header says `governor paused` while a fan is held**, where it
  otherwise says `automatic`.

</details>

<details class="note">
<summary>3.14.0 — 9 September 2026</summary>

**Changed**

- **Install OS is red** (the colour rule). Writing an OS image overwrites
  whatever the module was booting from and is the most destructive action in
  this interface. It was lime, which here is the colour of Save.

- **The confirmation dialog commits in red**, matching the reboot dialog it
  sat beside. Every caller of it is confirming something consequential —
  flashing a module, resetting the network, restoring a config, renaming the
  board — which is why they ask at all, so a lime Continue was the wrong
  colour at the moment of commitment. Both the desktop dialog and the mobile
  drawer.

**Fixed**

- **The firmware sources editor no longer breaks at 390 px**. The
  location field's 16 rem minimum forced it onto its own line and left the
  delete button orphaned below. Small screens now stack one field per row with
  delete as a trailing icon on the label's row, and `sm:contents` dissolves
  that wrapper above `sm` so the desktop layout is the single flex row it
  always was.

</details>

<details class="note">
<summary>3.13.0 — 9 September 2026</summary>

**Fixed**

- **After an upload the interface offered a reboot that would have done
  nothing**. The browser's upload was changed to _park_ the image on
  the SD card rather than install it, but the completion path still spoke the
  language of the old upload-and-stage flow: it opened a modal saying "to
  finalize the upgrade, a system reboot is necessary" and offered to do it.

  Nothing is staged after a park, so that reboot applied nothing. Worse, it
  taught the operator that parking and installing were one step when the whole
  point of the change was to separate them.

  The modal is gone, along with the reboot mutation and the two strings behind
  it in all six locales. The success message now says what happened: the image
  is on the SD card and listed in the version list, where installing it is a
  separate choice.

</details>

<details class="note">
<summary>3.12.0 — 9 September 2026</summary>

**Fixed**

- **The interface told you the compute modules would lose power, and they do
  not**. Two live places said it, in all six languages: the reboot
  confirmation on Settings, and the modal shown after a firmware upload
  finishes. It is upstream's text, from a board where a BMC reboot did cut the
  node rails; this fork's does not, which is one of the things it exists for.

  Measured before changing it. The BMC rebooted at 13:11 UTC to take v2.12.0
  and the four modules never left `Ready` — their last transition was 12:39,
  the earlier power cut. So the modules ride a BMC reboot, and the interface
  now says what actually happens: the modules keep running, and this UI, the
  API and the consoles go away for about half a minute.

  A dead `info.rebootModalDescription`, carrying the same claim, is removed
  from all six locales.

**Added**

- **The Settings reboot says when a firmware is staged**. Rebooting
  from there applies a staged image exactly as the Firmware tab's button does,
  and nothing on the page said so — you could reboot for an unrelated reason
  and silently take an update you had forgotten was waiting. Now the button
  carries an amber line naming the version, and the confirmation repeats it.

  Only an explicit `update_staged === true` warns. The field is three-valued,
  and "the boot environment could not be read" is not a reason to claim an
  update is pending.

</details>

<details class="note">
<summary>3.11.0 — 9 September 2026</summary>

**Added**

- **The console replays the module's scrollback when you open it**.
  It used to open blank however long the module had been running: the daemon
  forwards only bytes that arrive _after_ a subscriber joins, and the panel
  asked for nothing on connect. Meanwhile bmcd held the last 16 KiB the whole
  time and already served it.

  The panel now reads that buffer and writes it into the terminal _before_
  attaching the websocket, so history sits above live output rather than
  below it. Reading is free: the daemon copies the buffer rather than draining
  it, checked against a board, so this takes nothing away from the socket.

- **A Redraw button.** Clears the terminal and writes the daemon's buffer back,
  which is the answer to "how do I redraw the screen". Clear and Reconnect keep
  their old meanings, so the three buttons now do three different things:
  wipe it, show what the module's screen says, open a new socket.

  Redraw costs local scrollback beyond the daemon's 16 KiB. That is the trade a
  redraw is, and the alternative -- appending a second copy below the first --
  is not what the word means.

  Two details of that endpoint are unlike every other one here and are noted in
  the code: it answers under the key `uart` rather than `result`, and its
  `node` parameter is 0-based, matching the websocket's.

</details>

<details class="note">
<summary>3.10.1 — 9 September 2026</summary>

**Changed**

- **Reset network is red and confirms first** (the colour rule). It was
  lime, which in this interface means _safe to press_ — and on a headless
  board reached over that same network it is the control most able to end the
  session using it. The confirmation says exactly that, rather than asking
  "are you sure".

  One rule everywhere: lime is safe, red is consequential and confirms.

</details>

<details class="note">
<summary>3.10.0 — 9 September 2026</summary>

**Added**

- **A red warning on the flash page for v2.5 boards**. The page
  offers a node picker and an Install button; on v2.5 the daemon **ignores the
  picker** when more than one module is in maskrom — it writes to whichever
  enumerates first and reports success. The board this fork is
  developed on is a v2.5.2.

  This is the one operation on the whole backlog that destroys data, so the
  warning **fails open**: if the query that reads the board revision fails, a
  general caution is shown rather than nothing. It appears only on v2.5, since
  a warning that is always on is one nobody reads, and it goes in the same
  change that fixes the daemon.

- The rollback slot shows the version a reboot would land on, when bmcd 2.19.0
  reports one. Older daemons still say "not readable", which is what the board
  actually knows.

</details>

<details class="note">
<summary>3.9.3 — 9 September 2026</summary>

**Fixed**

- **The Firmware page's two-second poll is bounded.** While the daemon reports
  `refreshing`, the page re-reads the catalogue every two seconds — and if that
  flag ever stuck, the page polled a 116 MB board for as long as the tab stayed
  open. A tab left on this page overnight became a load generator, which is
  one of the plausible contributors to the board wedging on 2026-09-09.
  Sixty polls now, two minutes, comfortably longer than the slowest
  refresh measured (16 s); after that the page stops asking and shows what it
  has. bmcd 2.18.0 fixes the sticking flag itself; this is the other half.

</details>

<details class="note">
<summary>3.9.2 — 9 September 2026</summary>

**Changed**

- **Each source lists its newest three versions, always; the rest sit behind
  "show N more".** The list used to show only versions newer than or equal to
  the running one, which left a card with nothing in it but a "show 3 older"
  link the moment the board ran something no source offered yet — exactly the
  state right after a release is cut and before it is published. The relation
  badge on each row already says what it is; hiding the row said nothing.
  Expanding is per source, so opening the mirror's long list does not unfold
  the fork's three.

</details>

<details class="note">
<summary>3.9.1 — 9 September 2026</summary>

**Fixed**

- **The USB route selector on the node cards printed its label through its
  value.** `SelectTrigger` always floats its label as a caption above the value
  and reserves the top of a 48 px trigger for it; shrinking the trigger to sit
  in a row of buttons left the caption on top of "Device". Reported from a
  screenshot of the live board. The component gains a `hideLabel` mode that
  keeps the label for assistive technology and draws no caption, and the
  trigger is wide enough for "not routed here".

**Added**

- **A Notes link beside Install** for every candidate from a GitHub source,
  opening the release page in a new tab, so what changed can be read before
  deciding to install it. Only where a page exists: a mirror directory and an
  SD card have nothing to read, and a link to nowhere is worse than none.

</details>

<details class="note">
<summary>3.9.0 — 9 September 2026</summary>

**Changed**

- **Seven tabs, ordered by what a person is doing**: Overview, Nodes,
  Console, Network, Firmware, Settings, About. The old eight mixed what you
  _look at_ with what you _do_, and four of them — Nodes, Console, USB, Flash
  Node — were about the same four objects with no path between them.
- **Info becomes Overview and changes nothing.** Storage, board health, and
  that is all. The metrics token, the fan and a REBOOT button moved to
  Settings; a destructive reboot at the foot of an information page is the
  wrong neighbourhood.
- **The upload form parks the image instead of installing it**. It
  used to _be_ the install, which made it a second path that bypassed the
  version list — someone could upload one image and install another with the
  page never showing which. It now writes to the SD card and the image appears
  in the list like every other candidate.
- **A parked image can be installed from the list.** The row was disabled with
  a hint explaining why; the daemon takes a local image through the transfer
  endpoint, so it is live now. Only the running version is still not
  installable, because there is nothing to do.

**Added**

- **A Settings tab**, in the order identity, behaviour, credentials
  and sources, then the two things that touch the whole board.
- **Hostname** as a control, behind a confirmation that says what it
  costs: the name is the metrics `instance` label, so a Prometheus history does
  not follow the board across a rename, and renaming back does not undo it.
- **Time**: the server list with the clock's state live underneath,
  polling, so a server that does not answer shows up in seconds rather than at
  the next page load. It says outright when the firmware is too old to accept a
  list — a setting saved and never read is the one failure showing the servers
  cannot reveal.
- **Configuration backup**. Including the metrics token is an
  explicit choice with the consequence beside it, because it makes the file a
  credential. An import reports per field, never as one verdict: it is not
  transactional, and a single "done" would hide a hostname that took and
  sources that did not.
- **Console, Flash and USB route on every node card**. The first two
  carry `?node=N`, validated in a non-lazy route file because a lazy route
  holds only its component. The USB selector sits on a node's card but is not
  per-node — the board has one bus — so every card that does not hold it says
  which one does, instead of showing a control that looks broken.
- **Reboot to apply, on the staged notice**. The notice named the one
  action it implied and made you go to another page to take it.
- **Why the fan is on the step it is on**. The governor is
  `step_wise`, so the step follows the highest `active` trip the board is
  above, and the display now says which. Shown only when the daemon reports the
  trips; nothing here is a table of assumed temperatures.
- **The footer identifies the fork.** Upstream's notice stays — BMC-UI is
  GPL-2.0 and the attribution is required — with the fork's beside it and links
  to the organisation and the documentation. Nothing in the interface said
  which one it was, so a screenshot in a bug report was indistinguishable from
  upstream's.

</details>

<details class="note">
<summary>3.8.0 — 9 September 2026</summary>

**Fixed**

- **"Check now" never checked**. `useFirmwareAvailableQuery` sent no
  `refresh`, and the button called `refetch()` — which replays the same request
  and gets the daemon's half-hour cache back. The one control whose entire
  purpose is to bypass that cache was the one control that did not. Its own doc
  comment already described the intended behaviour; it had never been
  implemented.

  It now sends `refresh=1`, and because the daemon answers at once and
  re-polls behind itself (bmcd 2.11.0), the page polls every two seconds while
  `refreshing` is set and stops when it clears. The spinner is on the button;
  the list underneath stays readable and scrollable.

- **A failing `type=about` blanked the entire application.** `BasicInfo` is a
  `useSuspenseQuery` mounted in the header of _every_ route, wrapped in a bare
  `<Suspense>`. Suspense handles a promise that is _pending_; one that is
  _rejected_ is thrown during render and passes straight through — so a single
  failed request unwound past the header, past the route, and past the root,
  none of which had a boundary. A daemon that is briefly busy should cost the
  header, not the page someone is working on.
- The `about`, `nodes` and `usb` routes had a `pendingComponent` but no
  `errorComponent`, so they had the same hole. `info`, `network` and `console`
  already had one.
- **The header and the About page named the firmware version "daemon"**.
  Read from the board: `about` reports `version` = `v2.8.1-rc1`, the
  **firmware**, and `bmcd_version` = `2.12.0`, the daemon. The firmware release
  was shown under the daemon's name on every page, and the daemon's own version
  was not shown anywhere. About now names both, and `Build version` appears only
  when it differs from the daemon version rather than repeating the row above
  it.

**Added**

- `ErrorBoundary`, the one class component in the application, because catching
  a render error requires a class. Local rather than a dependency: it is twenty
  lines and the alternative was a package on the critical path of every page.
- The catalogue's `refreshing` and `age_seconds` from bmcd 2.11.0. Both are
  optional, so an older daemon that never sends them behaves as before.
- New strings in all six locales, not only English.

</details>

<details class="note">
<summary>3.7.0 — 8 September 2026</summary>

**Added**

- Pick a version to install: the firmware page lists what every configured
  source offers, with how each compares to the running version and how much is
  known about its integrity, and sources are editable in place.

**Changed**

- Node 24, TypeScript 6, Vite 8, ESLint 10, and all twenty advisories cleared.
- The release is a tarball with `SHA256SUMS`; upstream's auto-release is inert.

</details>
