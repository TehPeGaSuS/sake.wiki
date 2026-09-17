# Installation

## Dependencies

Go, BSD or GNU make, a C89 compiler (optional, for SQLite), scdoc (optional,
for man pages).

## Building and installing

```
make
sudo make install
```

This installs the `sake`, `sakectl` and `sakedb` binaries, man pages, and a
default config at `/etc/sake/config` (see `config.in` in the repository for
the template).

For local development, skip `make install` and just run:

```
go run ./cmd/sake -config /path/to/sake.conf
```

Run the test suite with `go test ./...`.

## Minimal configuration

```
db sqlite3 /var/lib/sake/main.db
listen ircs://
listen unix+admin:///run/sake/admin
listen http+insecure://localhost:8080
```

- `listen ircs://` — TLS IRC listener for your clients (needs a `tls <cert>
  <key>` directive, or terminate TLS at a reverse proxy and use
  `listen irc://localhost` instead).
- `listen unix+admin://...` — required for `sakectl` and `sakedb`.
- `listen http+insecure://localhost:8080` — enables the [[Web Admin Panel]]
  at `/admin/`. Only bind this to `localhost` unless you're terminating TLS
  in front of it.

See [[Configuration]] for the full list of directives.

## Creating your first user

```
sakectl user create -username <username> -admin -password <password>
```

(or, before sake is running, `sakedb create-user <username> -admin`.)

Then start sake directly, or via `systemd` using the `contrib/sake.service`
unit file in the repository, and reload the config later with `SIGHUP`.

If you're migrating from ZNC, `contrib/znc-import` can import users, networks
and channels from a ZNC config file.

## Connecting a client

To connect to the bouncer, use the bouncer username and password.

- If your client supports the `soju.im/bouncer-networks` IRC extension, just
  connect with your username/password — networks show up automatically.
- Otherwise, set up one connection per network in your client, with the
  network name in the username: `<username>/<network>`. If the network
  doesn't exist yet and the name looks like a hostname, it's created
  automatically on first connect.
- To connect from multiple clients at once with correct per-client history,
  append a client name: `<username>/<network>@<client>`.
- Part a channel with the reason `detach` to detach it (stay joined, hidden)
  instead of actually leaving.

See [[IRC Service]] (`/msg BouncerServ help`) or the [[Web Admin Panel]] for
network/channel management.
