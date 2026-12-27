---
title: Your own certificate
description: Install your own HTTPS certificate on the Turing Pi 2 BMC from the interface, the command line or the API, and what the board will refuse.
slug: guides/your-own-certificate
---

The board serves HTTPS from the moment it boots, with a certificate it issued
itself. Your browser does not trust it, because nothing told your browser to.
This page is how to get from there to a green padlock — and why the obvious
answer, Let's Encrypt, is the wrong tool for a board like this one.

## What the board serves by default

When nobody has installed a certificate, the board issues its own:

| | |
|---|---|
| key | EC P-384 |
| names | the board's hostname, its `.local` name, and every address it holds |
| valid for | 825 days |
| renewed | 30 days before it expires |
| replaced | never, if you installed the certificate yourself |

825 days is not a rule about public certificates. It is the longest
**any** certificate may be valid before Apple's platforms reject it, public or
private, and it has been since 2019. Publicly trusted certificates are capped
far lower — 398 days today, and heading to 47 — but that cap does not apply to
a certificate your own authority issued.

Accepting the browser's warning works for every tab except one. **The serial
console will still refuse to connect**, because a click-through exception is
not applied to WebSocket handshakes, and the console is a WebSocket. That is
[a known fault](/reference/known-faults/), and everything below fixes it
as a side effect.

## Trust your own authority, once

If you already run a certificate authority — [step-ca][step], your router's,
your own `openssl` one — this is the shortest path and it needs nothing from
the board:

1. Import your CA's **root certificate** into your browser or operating
   system trust store. Once, per machine.
2. Every certificate that CA issues is now trusted there, for any name at
   all: `bmc.lan`, `bmc.home.arpa`, anything. No warning, and the console
   connects.

Nobody outside is asked to verify anything, because there is nobody outside:
your trust store decides, and you are the authority. This is what the people
running this fork's own boards do — the estate has an internal CA, the boards
carry certificates from it, and the gateway in front of them is told to trust
exactly that CA and nothing else.

It is worth doing even if you never install a certificate on the board,
because it is also what makes the fleet's connection to each board verifiable.

## Put your certificate on the board

Trusting your CA is only half of it: the board still has to serve a
certificate that CA issued. Generate one on your own machine, where the key
already is —

```console
$ step ca certificate bmc-1.lan bmc.crt bmc.key
```

— and install it on the board.

Three ways, and they do the same thing:

* **The Security page**, under *Install your own* — paste the certificate and
  its key.
* **`tpi tls install --cert cert.pem --key key.pem`**, from any machine that
  can reach the board.
* **`PUT /api/bmc/tls/certificate`** with the two PEMs in a JSON body.

The board checks that the pair matches, that the certificate is valid now,
that it is marked for server authentication and that it names this board — and
refuses with the reason if any of that is wrong, having written nothing.

**It takes effect on the next connection, with no restart.** Open sessions are
not dropped, including the one that installed it.

**A certificate from a public CA comes with intermediates** (Let's Encrypt's
`fullchain.pem`, for example): install the leaf followed by its intermediates
in one PEM, and the board serves the whole chain. Since v2.62.1 it keeps that
chain across a reboot. Before, it served only the leaf after the BMC
restarted, and curl and `tpi` refused it.

:::tip[The key is never written to a log]

This takes a JSON body on its own path rather than the legacy
query-string interface, which records every mutating call. `tpi tls reset`
puts the board back on a certificate it issues itself.
:::

Whatever you install is what the board serves. Every key type is covered by a
test that performs a real handshake against the real acceptor, over both
protocol versions — RSA, EC P-256, P-384 and P-521, and Ed25519 — so this is
not a promise, it is a thing that is checked on every release. And the
self-signed generator will not touch a certificate it did not issue, so
installing yours is safe from it.

## Let it renew itself

*From firmware v2.69.0.*

A private CA can issue short-lived certificates, and many people who run one
do: [step-ca][step] defaults to **24 hours**. Renewing that by hand is not a
plan.

ACME is a protocol, not a company. A private CA speaks it on your own network
and issues from your own root. Give the board the address of your CA's ACME
directory, and it gets its certificate there and renews it by itself. It is
off until you turn it on.

**What you need**

* A CA with ACME, for example step-ca or OpenBao, and the **https** address of
  its directory.
* The CA's **root certificate**, as PEM. The board trusts nothing else when it
  talks to the CA.
* The CA must reach the board **on port 80**. It fetches a small file there to
  check that the name belongs to the board (the HTTP-01 check).
* Names that the CA can resolve, IP addresses, or both. Your CA must allow
  them.
* A CA that accepts the board's key. The board asks for a certificate for the
  key it already uses, and the key it makes itself is **ECDSA P-384**. A CA
  that allows only RSA refuses it.

**Turn it on** in the certificate card of the Security page, or with `tpi`:

```console
$ tpi --host bmc-1.lan tls acme set \
    --directory https://ca.lan/acme/acme/directory \
    --ca root.pem \
    --name bmc-1.lan --name 192.168.1.20 \
    --wait
```

`--wait` stays until the CA has answered, and prints the end date of the new
certificate or the reason why there is none.

| Your case | Add |
|---|---|
| your CA asks for an account key (External Account Binding) | `--eab-key-id ID --eab-key-file FILE`; the file must be private to you (`chmod 600`) |
| you installed a certificate yourself before | `--replace-installed`; without it the board keeps yours |

**After that**

* The board renews when about two thirds of the lifetime are over: after 16 to
  17 hours for a 24-hour certificate, after 60 to 65 days for a 90-day one.
* It keeps its key, does not restart, and does not drop open sessions.
* If the CA is away, the old certificate stays, the page shows the error, and
  the board tries again: after a minute, then less often, but at least once an
  hour unless the CA asks for more time.
* `tpi tls acme show` prints the settings, the last error and the time of the
  next attempt. `tpi tls acme renew --wait` asks for a new certificate now.
* `tpi tls acme off` turns it off. The certificate in use stays.

:::note[OpenBao]

ACME on a `pki` mount needs three things: `config/acme` with `enabled=true`,
`config/cluster` with the address of the mount in `path`, and the response
headers `Last-Modified`, `Location`, `Replay-Nonce` and `Link` allowed on the
mount. The directory is then `https://…:8200/v1/<mount>/acme/directory`.
:::

[Kellen Renshaw](https://github.com/KellenRenshaw) described the OpenBao setup
that shaped this, in
[discussion 46](https://github.com/excavador-turing/BMC-Firmware/discussions/46),
and suggested saying which key the board uses. machinchose asked for
automatic certificates on Discord. Thank you both.

## Why not Let's Encrypt

Let's Encrypt **can** issue a certificate for a device that only exists on
your LAN. You need a public domain you own, and the DNS-01 challenge: a client
writes a `TXT` record under `_acme-challenge.your-name.example.com`, Let's
Encrypt reads it from public DNS, and issues. The name is allowed to point at
a private address; Let's Encrypt never connects to the board.

So it is possible, and for a home service it is often the right thing. For a
board management controller it is not, for three reasons:

**The board would hold a credential that can edit your DNS zone.** On a device
that can reflash four computers, where anything that gets root can read it. A
DNS credential is not a small secret; it is the one that can be used to obtain
certificates for everything else you own.

**Your board's hostname becomes public.** Every publicly trusted certificate
is published in Certificate Transparency logs, which anyone can search. A
management controller is not a thing to announce.

**Hiding the name means a wildcard**, and then the wildcard's private key — the
one that covers every service under your domain — is sitting on the board.

The 47-day lifetimes arriving for public certificates apply only to this
route. They are a good reason to automate; they are not a reason to put a
public certificate on a BMC.

## What this fork decided against

The board making its own key and emitting a certificate signing request, so
the private key never leaves it, was designed and then **dropped**. The
reasoning is worth having, because it sounds like the obvious next step:

- A CA-signed certificate matters in exactly one place — a browser talking to
  a board directly. Everywhere else, the gateway in front of the boards is
  already told which CA to trust, so it verifies each board without any
  public trust being involved.
- For that one place, trusting your CA once in the browser is the whole fix,
  and costs nothing to build.
- What it would have cost is a signing service with standing access to every
  board, to save an operator a manual step they take about once a year.

Installing your own certificate, and renewing it over ACME against your own
CA, are the two things that were kept.

[step]: https://smallstep.com/docs/step-ca/

<div class="tp-next">
<a href="/features/a-certificate-that-does-not-rot/"><b>What the board issues itself →</b><span>The certificate that does not rot, with its measurements.</span></a>
<a href="/features/who-may-reach-this-board/"><b>Who may reach this board →</b><span>The password, and the proxy a certificate can name.</span></a>
<a href="/reference/known-faults/"><b>Why the console refuses →</b><span>The fault this page fixes as a side effect.</span></a>
<a href="/roadmap/"><b>Vote on what is missing →</b><span>The ideas that are open, and their votes.</span></a>
</div>
