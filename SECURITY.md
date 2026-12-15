# Security

## Read this before you expose the port

**Authentication is one RDP user name and one password, and it is optional on
loopback.** From 0.2.0 the server can require Network Level Authentication
(NLA, CredSSP): the client gives the user name and password **before** it sees
the desktop. Releases before 0.2.0 had no authentication at all.

How it is decided:

1. **No `--auth-user` (or `auth_user` in the configuration file) means no
   password.** Anything that completes the TLS handshake gets a live view of
   your Mac's screen and can move your mouse and type on your keyboard. The
   server allows that only on a loopback address — the default `127.0.0.1` —
   where only programs on this Mac can connect.
2. **Any other address refuses to start without a password.**
   `--bind-addr 0.0.0.0` with no `--auth-user` exits with an error that says
   what to do. That is deliberate, and there is no flag to switch it off.
3. **With a password, every client must give it.** Set it once with
   `mac-rdp-server --auth-user NAME --set-password`. It is read without echo
   and stored in the macOS Keychain (generic password, service
   `mac-rdp-server`, account `NAME`). It is never accepted as a command-line
   argument or from the configuration file, because both end up in places
   other people can read: shell history, `ps`, backups.

What the password is **not**:

- It is **not your macOS account.** The RDP account is a separate name and a
  separate secret, used for nothing else. Do not reuse your Mac password.
- It is **not hardened against guessing yet.** Nothing limits how many
  passwords a client may try, and there is no delay or lockout after a wrong
  one (F-108). Choose a long password.
- It is **not strong cryptography by itself.** Without a Windows domain,
  CredSSP falls back to NTLM, which is weak on its own. It runs inside the TLS
  connection, so watching the local network is not enough to recover it; see
  the certificate section below for what TLS does not protect against.

Every accepted login gives one `info` line in the log with the client address
and the user name, and every rejected one a `warn` line with the reason. The
password is never logged, at any level.

**Never expose this server to the internet**, with or without a password. Do
not forward port 3389 on your router, do not put it behind a public load
balancer, do not run it on a cloud VM with a public IP. RDP on a public address
is scanned and brute-forced continuously, and this server does not yet slow a
brute-force attempt down.

## Reaching your Mac from elsewhere, safely

Use SSH port forwarding and leave the server on `127.0.0.1`:

```sh
# on the client machine
ssh -L 3389:127.0.0.1:3389 you@your-mac
# then point the RDP client at 127.0.0.1:3389
```

SSH gives you stronger authentication than one password, and a transport whose
identity you can actually check.

## The TLS certificate

On first run the server generates a self-signed certificate and key in
`~/Library/Application Support/mac-rdp-server/`. The private key is written
with mode `0600` (owner only); there is a unit test asserting that.

Because the certificate is self-signed, every client will warn you that it
cannot verify the server's identity, and you will click through that warning.
That means the transport is encrypted but **not authenticated**: on a hostile
network, something in the middle can present its own certificate and you would
not be able to tell. Such a machine in the middle would also see the NTLM
exchange of the login, which is enough to attack the password offline. On a
home LAN that is an acceptable trade. On a café network it is not — use the SSH
tunnel instead.

## What the server can do to your Mac

Both of these are granted by you, in System Settings, and can be revoked there:

- **Screen Recording** — the server reads the contents of the display it is
  capturing. Everything visible on that display goes to the connected client,
  including whatever is on screen when you are not looking.
- **Accessibility** — the server injects keyboard and mouse events as if you
  had typed and clicked them. A connected client can do anything you can do at
  the keyboard, including authorising things with your logged-in session.

If you revoke either permission, the server degrades instead of crashing: it
serves an explanatory placeholder image, or logs input instead of injecting it.

## Logging

`MAC_RDP_LOG=trace` logs **every key** the client sends, which includes
passwords typed over the connection. That is why keystroke contents are logged
at `trace` and never at `debug` or above. Do not run at `trace` while typing
secrets, and do not paste a trace log into an issue without reading it first.

## Reporting a vulnerability

Please report security issues **privately**, not as a public issue:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private security advisory).

Include what you did, what happened, and which version (`mac-rdp-server
--version`). You will get an acknowledgement; this is a one-person hobby
project, so please allow some days.

Out of scope, because they are documented above rather than discovered:

- no password on a loopback address when `--auth-user` is not given;
- unlimited password attempts (F-108), and NTLM being weak without a domain;
- the self-signed certificate not being verifiable;
- the screen and input capabilities that the two macOS permissions grant.

In scope, and worth reporting: reaching the desktop without the password when
one is configured, the server starting on a non-loopback address without one,
the password appearing in a log or anywhere outside the Keychain, anything
reachable on the default `127.0.0.1` binding that a local unprivileged process
should not be able to do, memory-safety faults, a parser crash from a malformed
PDU, the private key being written readable by other users, or the server
injecting input after a client has disconnected.

## Supported versions

Only the latest release gets fixes. There are no long-term support branches.
