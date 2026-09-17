# Web Admin Panel

sake ships a self-service web admin panel, mounted at `/admin/` on any
`http://`/`https://` listener already configured via `listen` (see
[[sake]]). Every user can manage their own account and networks;
users with the `Admin` flag can additionally manage any other user's account
and networks.

```
listen http+insecure://localhost:8080
```

Then browse to `http://localhost:8080/admin/login` and sign in with any
existing user's credentials (create one with `sakectl user create` first, see
[[Installation]]).

## Pages

- `/admin/` — dashboard listing your networks
- `/admin/networks/new`, `/admin/networks/{id}` — add/edit/delete a network:
  address, nick/username/realname, server password, SASL PLAIN or EXTERNAL
  (paste a client certificate as a concatenated PEM, like ZNC's `user.pem`,
  or rely on your account's default certificate), a server TLS pinning
  fingerprint, source IP and TLS-insecure (admin-only), and connect commands
  (raw lines sent right after connecting, e.g. to identify with NickServ)
- `/admin/networks/{id}/channels/{id}` — add/edit/delete a channel: join key,
  detached state, and the relay-while-detached / reattach-on / auto-detach-on
  message filters plus auto-detach-after timeout
- `/admin/account` — change your own nick, realname, password, your
  account-wide default SASL EXTERNAL certificate, and view/disconnect your
  currently connected clients (live session list: client name, network,
  nick, address, connected-for)
- `/admin/users` — **admin-only**: list, create, edit and delete any user

Everything the panel can do is also available as `BouncerServ` IRC commands
(see [[sake]]) — the panel and the IRC service operate on the exact
same underlying data, so changes made in one show up immediately in the
other. The one exception is the live session list on `/admin/account`,
which has no `BouncerServ` equivalent today.

## Security notes

- Sessions are signed, `HttpOnly` cookies. The signing key is generated on
  first run and persisted at `webadmin-secret` next to your config file
  (`0600` permissions) so restarts don't invalidate open sessions.
- All state-changing requests are protected by a CSRF token derived from the
  session cookie.
- Login attempts are rate-limited per source IP + username (5 failures per
  5 minutes triggers a 1 minute lockout).
- Password checks go through the same configured `auth` driver as SASL PLAIN
  (internal, PAM, HTTP, OAuth2), so policy stays consistent between the panel
  and IRC login.

## Certificates: pinning vs. identity

The network form has two certificate-related fields that are easy to
conflate:

- **Pinned server TLS certificate** (`certfp` on the network) pins the
  upstream *server's* certificate as an alternative to CA validation — for
  self-signed servers. It has nothing to do with logging in.
- **Client certificate for SASL EXTERNAL** identifies *you* to the network
  and its services. The fingerprint shown once one is set is what you'd
  register with `/msg NickServ CERT ADD <fingerprint>`.

See [[Differences from soju]] for more on the account-wide default
certificate and `certfp import`.
