---
title: Send the logs to another machine
description: Send the logs of a Turing Pi 2 BMC to a syslog server, VictoriaLogs or an OpenTelemetry Collector, and know what is lost when the server is away.
slug: guides/send-the-logs
---

From firmware **v2.72.0** the board writes a system log, and it can send that
log to another machine. There it stays when the board restarts or breaks.

There are two ways to send: **syslog** and **OpenTelemetry**. Both are off until
you turn them on. You can use one of them or both at the same time.

The system log in this release is the work of
[@danste22](https://github.com/danste22). Thank you!

## What the board logs

The logs are in `/var/log`. There are four files:

| file | what is in it |
|---|---|
| `/var/log/syslog` | the messages of the kernel and of most programs |
| `/var/log/auth.log` | logins, and the audit lines: who changed what |
| `/var/log/kern.log` | the messages of the kernel only |
| `/var/log/bmcd.log` | the other lines of `bmcd`, the daemon that runs the web page and the API |

The lines from `auth.log` and `bmcd.log` are **not** in `syslog`.
`/var/log/messages` is another name for `syslog`.

Every change over the API writes one audit line, with the user and the address
it came from.

A file that reaches 128 KiB is renamed, and a new file starts. The board keeps
two old copies, for example `syslog.1` and `syslog.2`.

## Where the logs are kept

**In memory**, unless the board starts from an SD card that has a log partition.
Logs in memory are gone after a restart.

A log partition is 16 MiB, and the board makes it only when it starts from a
[card](/guides/install/#booting-from-the-card-without-installing):

| your card | where the logs are |
|---|---|
| You just wrote the firmware image to it, and this is the first start from it | a new 16 MiB partition on the card |
| It already has the settings partition (`overlay`) that an earlier firmware made | in memory. The board does not add a log partition and does not change the card |
| It has a log partition already | on that partition |
| The board starts from its own flash. A card may be in the slot | in memory. The board does not use the card for logs |

If the log partition cannot be made or mounted, the board keeps the logs in
memory and starts as usual.

To get a log partition on a card that you used before, write the firmware image
to it again. **This removes the settings on the card.** Copy what you need first.

To see where your logs are, log in over SSH:

```console
# grep ' /var/log ' /proc/mounts
```

`tmpfs` means memory. `/dev/mmcblk...` means the card.

## Choose a way to send

| | syslog | OpenTelemetry |
|---|---|---|
| protocol | UDP or TCP | OTLP over HTTP or HTTPS |
| what is sent | the whole system log | the lines of `bmcd` (audit lines too) and the kernel's messages |
| SSH logins and other programs | yes | no |
| encrypted | no | yes, with an `https://` address |
| the server is checked | no | yes, with `https://` |
| lines that can wait for the server | 10,000 (TCP) | 1,000, at most 512 KB, and the kernel's own buffer |
| test button | no | yes |

Use **syslog** if you have a syslog server, or you want every line of the board.
Use **OpenTelemetry** if the logs cross a network that you do not trust, or your
server speaks OTLP.

## Before you start

- Update the board to **v2.72.0** or newer.
- Change the factory password, if you did not do it yet.
- With `tpi` on your computer, you need **3.7.0** or newer for syslog and
  **3.6.0** or newer for OpenTelemetry. The `tpi` inside the firmware is new
  enough.
- The commands below use `--host turingpi.local`. Use the name or the address
  of your board. `logs.example` stands for your server.

## Send with syslog

### On the web page

1. Open the **Maintenance** page and find the card **Collector**.
2. Turn on **Send the system log**.
3. Enter the **Host**: a name, an IPv4 address such as `203.0.113.10`, or an
   IPv6 address in brackets such as `[2001:db8::1]`.
4. Set the **Port** (514 if your server does not say something else) and the
   **Protocol**. Choose TCP if your server takes it.
5. Press **Save**.

### With tpi

```console
$ tpi --host turingpi.local syslog set --enable \
    --collector logs.example --collector-port 514 --protocol tcp
$ tpi --host turingpi.local syslog show
```

Without `--collector-port` the port is 514. Without `--protocol` the protocol is
`udp`. `--host` is the board, `--collector` is your server.

The lines are sent in the RFC 5424 format.

If you set a server by hand in `/etc/default/syslogd` before, the board takes it
over once, as UDP. The board no longer reads that file after that.

### Example: VictoriaLogs

VictoriaLogs can receive syslog. You have to turn that on when you start it:

```console
$ docker run -d --name victorialogs \
    -p 9428:9428 -p 514:514/tcp -p 514:514/udp \
    -v ./victoria-logs-data:/victoria-logs-data \
    victoriametrics/victoria-logs:v1.52.0 \
    -storageDataPath=victoria-logs-data \
    -syslog.listenAddr.tcp=:514 -syslog.listenAddr.udp=:514
```

Then point the board at that machine, port 514. See the
[VictoriaLogs syslog documentation](https://docs.victoriametrics.com/victorialogs/data-ingestion/syslog/).

## Send with OpenTelemetry

The board needs the **full address** of the receiver, with its path.

| receiver | address |
|---|---|
| OpenTelemetry Collector | `http://logs.example:4318/v1/logs` |
| VictoriaLogs | `http://logs.example:9428/insert/opentelemetry/v1/logs` |

### On the web page

1. Open the **Maintenance** page and find the card **Log export
   (OpenTelemetry)**.
2. Press **Set up log export**.
3. Enter the **Address (full URL)**.
4. If you need them, add a **CA certificate** and **Headers**.
5. Leave **Send kernel messages too** on, if you want them.
6. Press **Save**.
7. Press **Send a test line**.

### With tpi

```console
$ tpi --host turingpi.local otlp set http://logs.example:4318/v1/logs
$ tpi --host turingpi.local otlp test
$ tpi --host turingpi.local otlp show
```

`otlp set` turns the export on. What you do not mention stays as it was. Use
`--no-kernel` to leave the kernel's messages out, and `--kernel` to send them
again.

With HTTPS, your own CA and a secret header:

```console
$ tpi --host turingpi.local otlp set https://logs.example:4318/v1/logs \
    --ca ca.pem --header Authorization
```

`tpi` asks for the value of the header and does not show what you type. For a
script, use `--header-file "Authorization=token.txt"`. The file must be private
to you (`chmod 600`).

- With a CA certificate, the board checks the server with **that CA only**.
  Without one, it uses its own list of CAs.
- The board never shows a header value again. A settings backup does not
  contain it.
- When you change the server, the port, `http` to `https` or the CA, the board
  removes the stored headers. Enter them again.
- Do not put a password or a token in the address. The board shows the address.

### Example: VictoriaLogs

VictoriaLogs takes OTLP on its normal port:

```console
$ docker run -d --name victorialogs -p 9428:9428 \
    -v ./victoria-logs-data:/victoria-logs-data \
    victoriametrics/victoria-logs:v1.52.0 \
    -storageDataPath=victoria-logs-data
$ tpi --host turingpi.local otlp set \
    http://logs.example:9428/insert/opentelemetry/v1/logs
```

Read the logs at `http://logs.example:9428/select/vmui`.

### Example: OpenTelemetry Collector

A small configuration that prints every record. Save it as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
exporters:
  debug:
    verbosity: detailed
service:
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [debug]
```

```console
$ docker run -d --name collector -p 4318:4318 \
    -v "$PWD/collector.yaml:/etc/otelcol/config.yaml" \
    otel/opentelemetry-collector:0.161.0
$ docker logs -f collector
```

Change the exporter to your own storage when it works.

## Check that it works

**Syslog.** There is no test button. Log in to the board over SSH and write a
line:

```console
# logger "test line from my board"
```

Look for that line on your server.

**OpenTelemetry.** Press **Send a test line**, or run `tpi otlp test`. The
command exits with code 1 if the server did not take the line. The test works
also while the export is off. On the server, look for `test record from bmcd`.

The card and `tpi otlp show` also give the numbers: how many records are
waiting, sent and dropped, the time of the last success, and the last error.

## When the server is away

The files in `/var/log` do not depend on the server. The board keeps writing
them.

### Syslog

- **With TCP**, lines wait in memory, up to 10,000. The board tries again after
  10 seconds, later at least once a minute. When the queue is full, new lines
  are not sent. The oldest 10,000 are kept.
- TCP syslog has no answer from the server. Some lines can be lost at the moment
  the connection breaks.
- **Only in v2.72.0:** after a restart of the board, the first line
  (`Booting Linux on physical CPU 0x0`) can arrive twice over TCP. No line is
  lost. v2.72.1 fixes this.
- **With UDP**, the board cannot know that the server is away. Lines sent then
  are lost. UDP can also lose lines while the board starts.
- Lines that wait are lost when the board restarts, or when you change the
  syslog settings or the board's name.

### OpenTelemetry

The board tries again when it cannot connect, when the server does not answer in
time, when it refuses the certificate check, and on the answers 429, 502, 503
and 504. It waits longer each time, up to about a minute.

- **Kernel messages** wait in the kernel's own buffer. They are not lost when
  `bmcd` restarts. A restart of the board empties that buffer. If the server is
  away for very long, the kernel writes over old messages, and the board counts
  them as dropped.
- **Lines of `bmcd`** wait only in memory, up to 1,000 records or 512 KB. When
  the queue is full, the oldest go first, and audit lines go last. **They are
  lost** if `bmcd` or the board restarts while the server is away.
- **On other error answers**, for example 401, 403 or 404, the board does not
  send those records again. It drops them and counts them. Check the address and
  the headers with a test line.
- A redirect is not followed. Give the final address.

### What we measured

On a v2.5.2 board, with a server that was away for a short time:

| firmware | what waited | what arrived |
|---|---|---|
| v2.72.0-rc.1, OpenTelemetry only | 1400 kernel messages | all, once and in order |
| v2.72.0-rc.2, both on: syslog over TCP | 2000 lines and 400 kernel messages | all lines, once and in order |
| v2.72.0-rc.2, both on: OpenTelemetry | 400 kernel messages | all, once and in order |
| v2.72.0-rc.2, 13,000 lines over syslog, more than fit in the queue | the first 9,994 of them | those 9,994, once and in order |

The full queue used about 6 MB of the board's memory.

## Security

- **Syslog is not encrypted, and the server is not checked.** Anyone on the
  network path can read the lines, or take the place of the server. Use it only
  on a network that you trust.
- **A name typed at a failed login is in the log.** If somebody types a password
  in the name box, the password is in the log, and on your server.
- The logs also show user names, addresses and what was changed. Limit who can
  read them on the server.
- **With OpenTelemetry, use `https://`.** With `http://`, anyone on the network
  path can read the lines and the headers.

## Turn it off

On the web page, turn off **Send the system log** or **Send the logs**, and save.
With `tpi`:

```console
$ tpi --host turingpi.local syslog set --disable
$ tpi --host turingpi.local otlp off
```

Both keep your settings for the next time. The board keeps writing the files in
`/var/log`.
