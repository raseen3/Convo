# Convo

My attempt at making an XMPP server.

## Architecture 

Monorepo service-oriented.

![architecture visualization](architecture.png)

### Shared Packages

These are internal library packages imported by both servers - not separate running services.

- **DNS resolver** handles all protocol-specific lookups: SRV records for XMPP server discovery, MX records for email routing, and A/AAAA records for both. Both servers need DNS constantly; centralizing it lets you add caching, retries, and timeouts in one place.

- **TLS & certs** wraps your TLS library with STARTTLS support (both XMPP and SMTP use it), certificate loading, and optional ACME auto-renewal. One place to fix a cipher suite bug.

- **SASL auth** implements authentication mechanisms — PLAIN, SCRAM-SHA-256, and optionally OAUTH2. XMPP C2S, SMTP submission, and IMAP all negotiate SASL; sharing this avoids implementing SCRAM three times.

- **User store** is your central database layer — accounts, passwords (hashed), domain configuration, and aliases. A user `alice@example.com` is the same record whether she's logging into XMPP or IMAP.

- **Rate limiter** enforces connection and message rate limits per IP and per account, used by both servers to prevent abuse.

- **Telemetry** provides structured logging, metrics (Prometheus-style), and distributed tracing. One package, consistent observability across both services.

### XMPP-specific packages

- **C2S handler** manages client TCP connections — TLS negotiation, XML stream opening, feature advertisement (`<stream:features>`), and demultiplexing incoming stanzas to the router.

- **S2S federation** handles server-to-server connections. This is where federation lives — Dialback authentication, routing stanzas to remote XMPP servers, and accepting inbound federated traffic.

- **Stanza router** is the core dispatch logic: given a stanza (`<message>`, `<presence>`, `<iq>`), route it to a local session, queue it for a disconnected user, forward it via S2S, or hand it to an extension handler.

- **Extensions** are XEP implementations — Multi-User Chat (MUC), Message Archive Management (MAM), and PubSub. These are the "interesting features" of XMPP and should be pluggable modules against a common interface.

### Email-specific packages

- **SMTP server (inbound)** accepts incoming connections on port 25 — handles EHLO, STARTTLS, AUTH, and the DATA phase. It also enforces SPF/DMARC policy on inbound mail using the shared DNS resolver.

- **SMTP client (outbound)** manages the sending queue — persisted job queue, exponential backoff on failed deliveries, MX lookup via the shared DNS resolver, and DKIM signing via the anti-spam package.

- **IMAP server** is the retrieval layer for mail clients — folders (mailboxes), flags (`\Seen`, `\Answered`), IDLE for push delivery, and SEARCH. This is the most complex email component after SMTP.

- **Anti-spam / DKIM** handles DKIM signing on outbound messages, DKIM verification on inbound, and content-based spam scoring (SpamAssassin-style heuristics, or you can shell out to an existing tool).

### Folder Structure

```
/
├── cmd/
│   ├── xmppd/          ← XMPP server binary entry point
│   └── emaild/         ← Email server binary entry point
│
├── internal/
│   ├── shared/
│   │   ├── dns/
│   │   ├── tls/
│   │   ├── sasl/
│   │   ├── store/      ← User/domain DB layer
│   │   ├── ratelimit/
│   │   └── telemetry/
│   │
│   ├── xmpp/
│   │   ├── c2s/
│   │   ├── s2s/
│   │   ├── router/
│   │   └── extensions/
│   │       ├── muc/
│   │       ├── mam/
│   │       └── pubsub/
│   │
│   └── email/
│       ├── smtp/
│       │   ├── server/ ← inbound
│       │   └── client/ ← outbound queue
│       ├── imap/
│       └── antispam/
│
├── config/             ← YAML/TOML config schemas
├── migrations/         ← DB schema migrations
└── docs/
```
The `internal/` directory (a Go convention, but the pattern applies anywhere) enforces that shared packages can't be imported by external consumers — only your own binaries. This keeps the boundary clean.

Practical advice on order:
Build `shared/store`, `shared/tls`, and `shared/sasl` first — everything depends on them. Then build the XMPP C2S handler against that foundation. By the time you start on email, you'll be importing shared packages you already trust, and the email work becomes mostly protocol-specific logic rather than infrastructure.
