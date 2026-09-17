# sake wiki

**sake** is a personal IRC bouncer, forked from [soju](https://soju.im) by
emersion. It inherits soju's IRCv3 support (multi-client handling, chat
history playback, message tags, and more), while adding quality-of-life
features inspired by ZNC: per-account/per-network source IP binding,
`certfp import`/account-wide default certificates, self-signed certificate
acceptance, relaxed network uniqueness constraints for bouncer chaining, and
a self-service web admin panel.

Source: <https://github.com/TehPeGaSuS/sake>

## Pages

- **[[Installation]]** — build, install, quickstart, systemd
- **[[Differences from soju]]** — what sake adds on top of upstream soju
- **[[Web Admin Panel]]** — the `/admin/` self-service panel
- **[[Command Line Reference]]** — `sake` binary flags
- **[[Configuration]]** — the sake config file, all directives
- **[[IRC Service]]** — `BouncerServ` commands (network/channel/certfp/sasl/user management)
- **[[sakectl]]** — the `sakectl` remote-control tool

## Quickstart

```
make
sudo make install
sakectl user create -username <username> -admin -password <password>
```

See [[Installation]] for the full walkthrough, including a minimal config
file and client-connection instructions.
