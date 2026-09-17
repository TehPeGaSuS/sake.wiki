# Configuration

sake reads its configuration from a single file (default: `/etc/sake/config`,
override with `-config <path>`), one directive per line. See [[Installation]]
for a minimal example to get started.

sake reloads the configuration file, the TLS certificate/key and the MOTD
file when it receives the `HUP` signal. The `listen`, `db` and `log`
directives cannot be reloaded.

The config file has one directive per line.

Example:

```
listen ircs://
tls cert.pem key.pem
hostname example.org
```

The following directives are supported:

### listen `<uri>`
 Listening URI (default: ":6697").

 The following URIs are supported:

 - *[ircs://][host][:port]* listens with TLS over TCP (default port if
   omitted: 6697)
 - *irc://localhost[:port]* listens with plain-text over TCP (default port
   if omitted: 6667, host must be "localhost")
 - *irc+insecure://[host][:port]* listens with plain-text over TCP (default
   port if omitted: 6667)
 - *unix://`<path>`* listens on a Unix domain socket
 - *https://[host][:port]* listens for HTTPS connections (default port: 443)
   and handles the following requests:
  - */socket* for WebSocket
  - */uploads* (and subdirectories) for file uploads
 - *http://localhost[:port]* listens for plain-text HTTP connections
   (default port: 80, host must be "localhost") and handles requests like
   *https://* does
 - *http+insecure://[host][:port]* listens for plain-text HTTP connections
   (default port: 80) and handles requests like *https://* does
 - *http+unix://`<path>`* listens for plain-text HTTP connections on a Unix
   domain socket and handles requests like *https://* does
 - *wss://[host][:port]* listens for WebSocket connections over TLS (default
   port: 443)
 - *ws://localhost[:port]* listens for plain-text WebSocket connections
   (default port: 80, host must be "localhost")
 - *ws+insecure://[host][:port]* listens for plain-text WebSocket
   connections (default port: 80)
 - *ws+unix://`<path>`* listens for plain-text WebSocket connections on a Unix
   domain socket
 - *ident://[host][:port]* listens for plain-text ident connections (default
   port: 113)
 - *http+prometheus://localhost:`<port>`* listens for plain-text HTTP
   connections and serves Prometheus metrics (host must be "localhost")
 - *http+insecure+prometheus://[host]:`<port>`* listens for plain-text HTTP
   connections and serves Prometheus metrics
 - *http+pprof://localhost:`<port>`* listens for plain-text HTTP connections
   and serves pprof runtime profiling data (host must be "localhost"). For
   more information, see: <https://pkg.go.dev/net/http/pprof>.
 - *unix+admin://[path]* listens on a Unix domain socket for administrative
   connections, such as sakectl (default path: /run/sake/admin)

 If the scheme is omitted, "ircs" is assumed. If multiple **listen**
 directives are specified, sake will listen on each of them.

### hostname `<name>`
 Server hostname (default: system hostname).

 This should be set to a fully qualified domain name.

### title `<title>`
 Server title. This will be sent as the *ISUPPORT NETWORK* value when clients
 don't select a specific network.

### icon `<url>`
 Server icon. Can be set to either a local path (in which case an HTTP
 listener must be set up) or a full *https://* URL. This will be sent as the
 *ISUPPORT draft/ICON* value when clients don't select a specific network.

### tls `<cert>` `<key>`
 Enable TLS support. The certificate and the key files must be PEM-encoded.

### db `<driver>` `<source>`
 Set the database location for user, network and channel storage. By default,
 a *sqlite3* database is opened in "./sake.db".

 Supported drivers:

 - *sqlite3* expects *source* to be a path to the SQLite file
 - *postgres* expects *source* to be a space-separated list of *key=value*
   parameters, e.g. *db postgres "host=/run/postgresql dbname=sake"*. Note
   that *sslmode* defaults to *require*. For more information on connection
   strings, see:
   <https://pkg.go.dev/github.com/lib/pq#hdr-Connection_String_Parameters>.

### message-store `<driver>` [source]
 Set the database location for IRC messages. By default, *db* is used.

 Supported drivers:

 - *db* stores messages in the database. A full-text search index is used to
   speed up search queries.
 - *fs* stores messages on disk, in the same format as ZNC. *source* is
   required and is the root directory path for the database. This on-disk
   format is lossy: some IRCv3 messages (e.g. TAGMSG) and all message tags
   are discarded.
 - *memory* stores messages in memory. For each channel/user, only the
   latest 4K messages are kept in memory, older messages are discarded. This
   driver is very basic and doesn't support features such as the
   *chathistory* extension and search.

 (*log* is a deprecated alias for this directive.)

### file-upload `<driver>` [source]
 Set the database location for uploaded files.

 File upload requires setting up an HTTP listener (see *https://* and
 *http+insecure://* URIs in the *listen* directive).

 Supported drivers:

 - *fs* stores uploaded files on disk. *source* is required.
 - *http* stores uploaded files through an external HTTP service. *source* is
   required and must be an HTTP URL. When receiving a file, sake will send an
   HTTP POST request to that URL, sending the file as is in the HTTP request
   body; additionally sending the uploader sake username in the
   *Soju-Username* header. The HTTP server must respond with an HTTP 201 on
   success, with the *Location* header being set to the URL of the uploaded
   file.

### http-origin `<patterns...>`
 List of allowed HTTP origins for WebSocket listeners. The parameters are
 interpreted as shell patterns, see **glob**(7).

 By default, only the request host is authorized. Use this directive to
 enable cross-origin WebSockets.

### http-ingress `<url>`
 External URL on which HTTPS listeners are exposed.

 By default, this is *https://`<hostname>`*.

### accept-proxy-ip `<cidr...>`
 Allow the specified IPs to act as a proxy. Proxys have the ability to
 overwrite the remote and local connection addresses (via the PROXY protocol,
 the Forwarded HTTP header field defined in RFC 7239 or the X-Forwarded-\*
 HTTP header fields). The special name "localhost" accepts the loopback
 addresses 127.0.0.0/8 and ::1/128.

 By default, all IPs are rejected.

### accept-proxy-unix true|false
 Allow proxy connections over Unix domain sockets. This is useful when
 running sake behind a reverse proxy such as Nginx and using Unix domain
 sockets for the upstream connections. Note that any local user with
 write permissions on the sake socket will be able to forge their
 connection origin when this option is enabled.

 By default, proxy headers received over Unix domain sockets are untrusted.

### max-user-networks `<limit>`
 Maximum number of enabled networks per user. By default, there is no limit.

### motd `<path>`
 Path to the MOTD file. The bouncer MOTD is sent to clients which aren't
 bound to a specific network. By default, no MOTD is sent.

### upstream-user-ip `<cidr...>`
 Enable per-user IP addresses. One IPv4 range and/or one IPv6 range can be
 specified in CIDR notation. One IP address per range will be assigned to
 each user and will be used as the source address when connecting to an
 upstream network.

 This can be useful to avoid having the whole bouncer banned from an upstream
 network because of one malicious user.

### disable-inactive-user `<duration>`
 Disable inactive users after the specified duration.

 A user is inactive when the last downstream connection is closed.

 The duration is a positive decimal number followed by the unit "d" (days).
 For instance, "30d" disables users 30 days after they last disconnect from
 the bouncer.

### message-expiry `<duration>`
 Automatically delete messages older than the specified duration.

 The duration is a positive decimal number followed by the unit "d"
 (days). For instance, "30d" deletes messages with timestamps older than
 30 days. Messages are deleted once per day.

 Note: When using *db sqlite* and *message-store db*, SQLite does not
 automatically reclaim disk space after deletion. Run *VACUUM* manually
 to reclaim space.

 By default, messages are kept indefinitely.

### enable-user-on-auth true|false
 Enable users when they successfully authenticate.

 This can be used together with *disable-inactive-user* to seamlessly
 disable and re-enable users during lengthy inactivity.

 When external authentication is used (e.g. *auth oauth2*), bouncer users
 are automatically created after successful authentication.

### auth `<driver>` ...
 Set the authentication method. By default, internal authentication is used.

 Supported drivers:

 **auth internal**
  Use internal authentication.
 **auth http** `<url>`
  Use external HTTP basic authentication. An HTTP POST request is made
  against the URL, passing the user credentials in an Authorization Basic
  header. The credentials are considered valid on HTTP 200; invalid on
  HTTP 403; and any other error code means an error occured.
 **auth oauth2** `<url>`
  Use external OAuth 2.0 authentication. The authorization server URL must
  be provided. The client ID and client secret can be provided as username
  and password in the URL. The authorization server must support OAuth 2.0
  Authorization Server Metadata (RFC 8414) and OAuth 2.0 Token
  Introspection (RFC 7662).
 **auth pam**
  Use PAM authentication.

### client-cert-auth true|false
 Enable/disable client certificate authentication. By default, client
 certificate authentication is disabled because it bypasses external
 authentication methods and because it needs additional HTTP server
 configuration.

 When used behind a TCP reverse proxy, client certification authentication
 needs the PROXY protocol to be used with *PP2*SUBTYPE*SSL*CLIENT*CERT*
 support. When used behind an HTTP reverse proxy, client certificate
 authentication needs the *Client-Cert* header field to be populated (RFC
 9440).

 Warning, enabling this option without proper HTTP reverse proxy support
 can result in broken setups where users can login but cannot upload files.



See also: [[Command Line Reference]], [[Web Admin Panel]].
