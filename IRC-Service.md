# IRC Service (BouncerServ)

sake exposes an IRC service called **BouncerServ** to manage the bouncer.
Commands can be sent via regular private messages
(*/msg BouncerServ `<command>` [args...]*). Commands may be written in full or
abbreviated form, for instance **network** can be abbreviated as **net** or just
**n**.

Commands are parsed according the POSIX shell rules. In particular, words can
be quoted (via double or single quotes) and a backslash escapes the next
character.

### help [command]
 Show a list of commands. If *command* is specified, show a help message for
 the command.

### network create **-addr** `<addr>` [options...]
 Connect to a new network at *addr*. *-addr* is mandatory.

 *addr* supports several connection types:

 - *[ircs://]`<host>`[:port]* connects with TLS over TCP
 - *irc+insecure://`<host>`[:port]* connects with plain-text TCP
 - *irc+unix:///`<path>`* connects to a Unix socket

 For example, to connect to Libera Chat:

	```
	net create -addr irc.libera.chat
	```

 Other options are:

 **-name** `<name>`
  Short network name. This will be used instead of *addr* to refer to the
  network.

 **-username** `<username>`
  Connect with the specified username. By default, the nickname is used.

 **-pass** `<pass>`
  Connect with the specified server password.

 **-realname** `<realname>`
  Connect with the specified real name. By default, the account's realname
  is used if set, otherwise the network's nickname is used.

 **-certfp** `<fingerprint>`
  Instead of using certificate authorities to check the server's TLS
  certificate, check whether the server certificate matches the provided
  fingerprint. This can be used to connect to servers using self-signed
  certificates. The fingerprint format is SHA512. An empty string
  removes any previous fingerprint.

  The following command can be used to fetch the certificate fingerprint
  of an IRC server:

		```
		openssl s_client -connect irc.example.org:6697 -verify_quiet </dev/null | openssl x509 -fingerprint -sha512 -noout -in /dev/stdin
		```

 **-nick** `<nickname>`
  Connect with the specified nickname. By default, the account's username
  is used.

 **-auto-away** true|false
  Enable or disable the auto-away feature. If the feature is enabled, the
  user will be marked as away when all clients are disconnected from the
  bouncer. By default, auto-away is enabled.

 **-enabled** true|false
  Enable or disable the network. If the network is disabled, the bouncer
  won't connect to it. By default, the network is enabled.

 **-ignore-limit** true|false
  Ignore the max networks limit for this command.
  Only admin users can ignore the limit.

 **-source-ip** `<ip>`
  (sake) Bind the upstream connection for this network to the given
  local IP address, overriding the account's default source IP (see
  *user create*'s *-source-ip*). Only admin users can set this.

 **-tls-insecure** true|false
  (sake) Skip TLS certificate verification entirely for this network's
  upstream connection. Useful for self-signed servers where pinning a
  single fingerprint via *-certfp* isn't practical, at the cost of
  losing protection against a different or spoofed certificate. Prefer
  *-certfp* when possible.

 **-connect-command** `<command>`
  Send the specified quoted string as a raw IRC command right after
  connecting to the server. This can be used to identify to an account
  when the server doesn't support SASL.

  For instance, to identify with *NickServ*, the following command can be
  used:

		```
		"PRIVMSG NickServ :IDENTIFY <password>"
		```

  The flag can be specified multiple times to send multiple IRC messages.
  To clear all commands, set it to the empty string.

### network update [name] [options...]
 Update an existing network. The options are the same as the
 *network create* command.

 When this command is executed, sake will disconnect and re-connect to the
 network.

 If *name* is not specified, the current network is updated.

### network delete [name]
 Disconnect and delete a network.

 If *name* is not specified, the current network is deleted.

### network quote [name] `<command>`
 Send a raw IRC line as-is to a network.

 If *name* is not specified, the command is sent to the current network.

### network status
 Show a list of saved networks and their current status.

### channel status [options...]
 Show a list of saved channels and their current status.

 Options:

 **-network** `<name>`
  Only show channels for the specified network. By default, only the
  channels in the current network are displayed.

### channel create `<name>` [options...]
 Join a new channel.

 Joining a channel should usually be done with a simple join from the client,
 but this command can be used to join another user to a channel when used with
 *user run*.

 Options are:

 **-detached** true|false
  Attach or detach this channel.

  A detached channel is joined but is hidden by the bouncer. This is
  useful to e.g. collect logs and highlights in low-interest or
  high-traffic channels.

 **-relay-detached** `<mode>`
  Set when to relay messages from detached channels to the user with a BouncerServ NOTICE.

  Modes are:

  **message**
   Relay any message from this channel when detached.

  **highlight**
   Relay only messages mentioning you when detached.

  **none**
   Don't relay any messages from this channel when detached.

  **default**
   Currently same as **highlight**. This is the default behaviour.

 **-reattach-on** `<mode>`
  Set when to automatically reattach to detached channels.

  Modes are:

  **message**
   Reattach to this channel when any message is received.

  **highlight**
   Reattach to this channel when any message mentioning you is received.

  **none**
   Never automatically reattach to this channel.

  **default**
   Currently same as **none**. This is the default behaviour.

 **-detach-after** `<duration>`
  Automatically detach this channel after the specified duration has elapsed without receving any message corresponding to **-detach-on**.

  Example duration values: **1h30m**, **30s**, **2.5h**.

  Setting this value to 0 will disable this behaviour, i.e. this channel will never be automatically detached. This is the default behaviour.

 **-detach-on** `<mode>`
  Set when to reset the auto-detach timer used by **-detach-after**, causing it to wait again for the auto-detach duration timer before detaching.
  Joining, reattaching, sending a message, or changing any channel option will reset the timer, in addition to the messages specified by the mode.

  Modes are:

  **message**
   Receiving any message from this channel will reset the auto-detach timer.

  **highlight**
   Receiving any message mentioning you from this channel will reset the auto-detach timer.

  **none**
   Receiving messages from this channel will not reset the auto-detach timer. Sending messages or joining the channel will still reset the timer.

  **default**
   Currently same as **message**. This is the default behaviour.

### channel update `<name>` [options...]
 Update the options of an existing channel. The options are the same as the
 *channel create* command.

### channel delete `<name>`
 Leave and forget a channel.

### device-certificate status
 Show a list of saved device certificates.

### device-certificate create [options...]
 Create a new device certificate.

 Options are:

 **-fingerprint** `<fingerprint>`
  The device certificate fingerprint, as a hex-encoded SHA-512 hash of the
  certificate. Optional, defaults to the current TLS client certificate,
  if any.

 **-label** `<label>`
  A short name for the device certificate, used for display.

### device-certificate delete `<fingerprint>`
 Delete a device certificate.

### certfp generate [options...]
 Generate self-signed certificate and use it for authentication (via SASL
 EXTERNAL).

 Generates a 3072-bit RSA private key by default.

 Note, reconnection to the upstream network is required to use the newly
 generated certificate.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.
  Mutually exclusive with *-default*.

 **-default**
  (sake) Set this as the calling user's account-wide default
  certificate, instead of a per-network one. Any network that enables
  SASL EXTERNAL (see *sasl set-external*) without a certificate of its
  own falls back to this default. Mutually exclusive with *-network*.

 **-key-type** `<type>`
  Private key algorithm to use. Valid values are: *rsa*, *ecdsa* and
  *ed25519*. *ecdsa* uses the NIST P-521 curve.

 **-bits** `<bits>`
  Size of RSA key to generate. Ignored for other key types.

### certfp import [-network name | -default] `<path-or-https-url>`
 (sake) Import an existing certificate and private key (PEM, concatenated
 in a single file - the same format as ZNC's *user.pem*, e.g. produced by
 *openssl req -nodes -newkey rsa:4096 -keyout cert.pem -x509 -out cert.pem*)
 instead of generating a new one, and use it for SASL EXTERNAL
 authentication.

 The argument is either a local file path readable by the sake process, or
 an *https://* URL.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.
  Mutually exclusive with *-default*.

 **-default**
  Set this as the calling user's account-wide default certificate
  instead of a per-network one. See *certfp generate*'s *-default*.

### certfp fingerprint [options...]
 Show SHA-1, SHA-256 and SHA-512 fingerprints for the certificate
 currently used with the network, or the account's default certificate.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.
  Mutually exclusive with *-default*.

 **-default**
  (sake) Show the calling user's account-wide default certificate
  instead of a per-network one.

### sasl status [options...]
 Show current SASL status.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.

### sasl set-plain [options...] `<username>` `<password>`
 Set SASL PLAIN credentials.

 Note, reconnection to the upstream network is required to apply the new
 settings.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.

### sasl set-external [options...]
 (sake) Enable SASL EXTERNAL authentication, using either the network's own
 certificate (see *certfp generate*/*certfp import*) or the account's
 default certificate if the network has none of its own.

 Note, reconnection to the upstream network is required to apply the new
 settings.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.

### sasl reset [options...]
 Disable SASL authentication and remove stored credentials.

 Note, reconnection to the upstream network is required to apply the new
 settings.

 Options are:

 **-network** `<name>`
  Select a network. By default, the current network is selected, if any.

### user status [username]
 Show a list of users on this server. Only admins can query this information.

 If *username* is specified, statistics are only displayed for this user.

### user create -username `<username>` -password `<password>` [options...]
 Create a new sake user. Only admin users can create new accounts.
 The *-username* and *-password* flags are mandatory.

 Options are:

 **-username** `<username>`
  The bouncer username. This cannot be changed after the user has been
  created.

 **-password** `<password>`
  The bouncer password.

 **-disable-password**
  Disable password authentication. The user will be unable to login.

 **-admin** true|false
  Make the new user an administrator.

 **-nick** `<nick>`
  Set the user's nickname. This is used as a fallback if there is no
  nickname set for a network.

 **-realname** `<realname>`
  Set the user's realname. This is used as a fallback if there is no
  realname set for a network.

 **-enabled** true|false
  Enable or disable the user. If the user is disabled, the bouncer will
  not connect to any of their networks, and downstream connections will
  be immediately closed. By default, users are enabled.

 **-max-networks** `<max-networks>`
  Set a limit on the number of enabled networks this user can use. A limit
  of 0 means no network, and -1 means to default to the global
  *max-user-networks* configuration value.

 **-source-ip** `<ip>`
  (sake) Bind all of this user's upstream connections to the given local
  IP address by default (like ZNC's bindhost), unless overridden per
  network with *network create*/*network update*'s *-source-ip*. Only
  admin users can set this.

### user update [username] [options...]
 Update a user. The options are the same as the *user create* command.

 If *username* is omitted, the current user is updated. Only admins can
 update other users.

 Not all flags are valid in all contexts:

 - The *-username* flag is never valid, usernames are immutable.
 - The *-nick* and *-realname* flag are only valid when updating the current
   user.
 - The *-admin*, *-enabled* and *-max*networks_ flags are only valid when
   updating another user.

### user delete `<username>` [confirmation token]
 Delete a sake user.

 Only admins can delete other users.

### user run `<username>` `<command...>`
 Execute a command as another user.

 Only admins can use this command.

### server status
 Show some bouncer statistics. Only admins can query this information.

### server notice `<message>`
 Broadcast a notice. All currently connected bouncer users will receive the
 message from the special *BouncerServ* service. Only admins can broadcast a
 notice.

### server debug `<true|false>`
 Enable/disable debug logging (this will leak sensitive information).
 This overrides any value passed to sake in *-debug*.


