# Differences from soju

sake is a fork of [soju](https://soju.im) and inherits all of its IRCv3
support, multi-client handling and chat history playback. On top of that,
sake adds:

- **Per-account/per-network source IP binding** (like ZNC's bindhost) — set a
  default bind address for a user's upstream connections
  (`user create/update -source-ip <ip>`), overridable per network
  (`network create/update -source-ip <ip>`). Admin-only, to prevent IP abuse
  on shared/hosted instances. See [[sake]].
- **`certfp import [-network name | -default] <path-or-https-url>`** — bring
  your own client certificate (PEM, concatenated cert+key, the same one-file
  format as ZNC's `user.pem`, e.g. produced by
  `openssl req -nodes -newkey rsa:4096 -keyout cert.pem -x509 -out cert.pem`)
  instead of always generating a fresh one with `certfp generate`. Accepts a
  local file path or an `https://` URL.
- **Per-account default SASL EXTERNAL certificate**
  (`certfp generate -default` / `certfp import -default` /
  `sasl set-external`) — set once, then any network that enables SASL
  EXTERNAL without its own certificate falls back to it automatically. Also
  settable from the [[Web Admin Panel]]'s account page.
- **`-tls-insecure`** per network (`network create/update -tls-insecure
  true|false`) — skip TLS certificate verification entirely, for self-signed
  servers where pinning a fingerprint via `-certfp` isn't practical.
- Removed the `UNIQUE(user, addr, nick)` database constraint — allows
  connecting to the same address with the same nick under different network
  names (bouncer chaining).
- **Bouncer-level per-network ignore list** (`ignore add/list/delete
  [-network name] <mask>`) — messages from a matching `nick!user@host`
  hostmask are still recorded in history, but never relayed live to any
  connected client. Applies once at the bouncer regardless of how many
  clients are attached, unlike a per-client ignore list which each client
  would need to configure separately.
- **Auto-away disabled by default** for new networks (`-auto-away` on
  `network create`/`network update`) — soju defaults to marking you away when
  all clients disconnect; sake leaves it off unless you opt in.
- **Self-service web admin panel** (see [[Web Admin Panel]]), in the spirit
  of ZNC's webadmin module — a web UI for account/network/channel management
  that soju itself only exposes through the `BouncerServ` IRC service (see
  [[sake]]), including channel detach/reattach/relay behavior and
  per-network connect commands, which soju already supported via
  `BouncerServ` but had no graphical equivalent for.

For the full command reference (including all of the above), see [[sake]].
