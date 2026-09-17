# Command-Line Reference

sake is a user-friendly IRC bouncer. It connects to upstream IRC servers on
behalf of the user to provide extra features.

- Multiple separate users sharing the same bouncer, each with their own
  upstream servers
- Sending the backlog (messages received while the user was disconnected from
  the bouncer), with per-client buffers

To connect to the bouncer, use the bouncer username and password. To use a
client which doesn't support the *soju.im/bouncer-networks* IRC extension,
setup one connection per server configured in sake, and indicate the network
name in the username: "`<username>`/`<network>`". Then channels can be joined and
parted as if you were directly connected to the upstream server.

For per-client history to work on clients which don't support the IRCv3
*chathistory* extension, clients need to indicate their name. This can be done
by adding a "@`<client>`" suffix to the username.

When joining a channel, the channel will be saved and automatically joined on
the next connection. When registering or authenticating with NickServ, the
credentials will be saved and automatically used on the next connection if the
server supports SASL. When parting a channel with the reason "detach", the
channel will be detached instead of being left.

If a network specified in the username doesn't exist, and the network name is a
valid hostname, the network will be automatically added.

When all clients are disconnected from the bouncer, the user is automatically
marked as away by default.

sake will reload the configuration file, the TLS certificate/key and the MOTD
file when it receives the HUP signal. The configuration options *listen*, *db*
and *log* cannot be reloaded.

Administrators can broadcast a message to all bouncer users via
`/notice $<hostname> <text>`, or via `/notice $* <text>` if the connection
isn't bound to a particular network. All currently connected bouncer users
will receive the message from the special **BouncerServ** service.



## Command-line flags

**-h, -help**
 Show help message and quit.

**-config** `<path>`
 Path to the config file. If unset, a default config file is used.

**-debug**
 Enable debug logging (this will leak sensitive information such as
 passwords).
 This can be overriden at run time with the service command
 *server debug*.

**-listen** `<uri>`
 Listening URI (default: ":6697"). Can be specified multiple times.



See also: [[Configuration]], [[IRC Service]].
