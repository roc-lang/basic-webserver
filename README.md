[![Roc-Lang][roc_badge]][roc_link]

[roc_badge]: https://img.shields.io/endpoint?url=https%3A%2F%2Froc-lang.org%2Fbadge%2Froc.json
[roc_link]: https://github.com/roc-lang/roc

[Latest release](https://github.com/roc-lang/basic-webserver/releases/latest) ·
[Documentation](https://roc-lang.github.io/basic-webserver/) ·
[Examples](https://github.com/roc-lang/basic-webserver/tree/main/examples)

# Basic Web Server for Roc

`basic-webserver` is a cross-platform [Roc platform](https://www.roc-lang.org/platforms)
for conventional HTTP request/response applications and typed server-sent
events. It is designed for JSON and HTML APIs, SQLite-backed applications,
server-rendered forms, webhooks, bounded uploads, and small services deployed
behind a reverse proxy.

The Rust host uses [Hyper](https://hyper.rs) and [Tokio](https://tokio.rs).
Applications provide three functions:

- `init!` validates startup configuration and returns `Server.Config` plus an
  immutable application context;
- `respond!` handles each request, potentially concurrently with other
  handlers; and
- `shutdown!` runs once after the server has stopped accepting and draining
  work.

Durable mutable state belongs in SQLite or an external service. The platform
does not route requests through a global mutable application model.

## Quick start

Start from [`examples/hello-web.roc`](examples/hello-web.roc): download it,
run `roc hello-web.roc`, and open <http://127.0.0.1:8000>. Every example's
header pins the platform release and Roc version it was tested with.

`Server.default_config` listens only on `127.0.0.1:8000`. Use
`Server.Config.with_listen` to choose another address. See
[`examples/`](https://github.com/roc-lang/basic-webserver/tree/main/examples)
for request bodies, forms, SQLite, outbound HTTP, commands, files, TCP, and
error handling.

## Runtime contract

Every resource has a finite default limit (connections, concurrent and queued
handlers, SSE responses, request target, headers, and body size, drain and
shutdown deadlines) so overload has deliberate behavior. The
[API documentation](https://roc-lang.github.io/basic-webserver/) for
`Server.Config` lists the current values.

When every handler and queue slot is occupied, new requests receive HTTP 503.
Applications can change these limits with the `Server.Config` builders and can
narrow an individual body limit with `request.body().with_limit(...)`.
Request-target and header limits are checked before host-native routing or Roc.
Decoded header bytes use `name + value + 32` bytes per ordinary field for both
HTTP versions, so HTTP/2 HPACK compression does not weaken the resource bound.
The request-head timeout is an idle-progress deadline, not a total deadline:
each newly received head byte resets it. A trickling client can therefore keep
one bounded connection slot occupied as long as it continues making progress;
the finite connection limit and request-head byte budgets bound aggregate
memory and concurrency, but deployments that require a total request-head
deadline should enforce one at their reverse proxy or load balancer.

The listener accepts HTTP/1.1 and cleartext prior-knowledge HTTP/2. It does not
terminate TLS or perform public protocol negotiation; production deployments
normally put a reverse proxy or load balancer in front. Ordinary responses are
complete in-memory values, while request bodies can be consumed as bounded
streams. The host validates response fields and owns framing for both protocol
versions; see the [response design](design.md#response-validation-and-framing).

Typed SSE sources run one finite Roc transition at a time and park without a
worker between events. The host owns timers, backpressure, cancellation,
streaming Brotli, and HTTP/1.1 or HTTP/2 framing. Initial source failures occur
before response commitment. See the [typed SSE guide](docs/sse.md).

Eligible responses of at least 1 KiB are compressed automatically when the
client accepts Zstandard, Brotli, or gzip. The host negotiates quality weights,
emits `Vary: Accept-Encoding`, leaves range and already encoded responses
unchanged, and streams compressed native files without buffering them in
memory. At equal quality weights, it prefers Zstandard, then Brotli, then gzip.
In-memory responses larger than 8 MiB are left as identity to bound the
temporary compressed copy. Applications can set `Cache-Control: no-transform`
to opt a response out. Compressed request bodies are not decoded automatically.

Every handler receives an owned reference to the immutable context produced by
`init!`. `StopAfter` outcomes and OS termination signals begin graceful
shutdown. The host stops accepting work, drains active handlers within the
configured deadline, and then invokes `shutdown!`. A drain or hook timeout
forces exit because it is unsafe to destroy context still used by Roc code.

An error returned by `respond!` is inspected and logged with request context,
then converted to a generic HTTP 500 response. Errors from `init!` and
`shutdown!` are logged before the process exits. A Roc `crash` or stack
overflow exits the whole server process.

### Operational telemetry

Access logging and metrics are opt-in host facilities configured during
`init!`. The host observes a request through response-body end-of-stream,
failure, or drop, so one terminal event covers Roc responses, native files,
overload, early rejection, disconnect, and shutdown. End-of-stream means that
the response body reached its terminal producer state; representation frames
have been handed to Hyper, not confirmed on the physical network.

`Server.json_lines_access_log` writes structured JSON Lines to standard error
through a finite non-blocking queue. The default target policy logs no target;
the optional path policy includes a length-bounded parsed path without its
query string. Bodies, credentials, cookies, arbitrary headers, peer identity,
user agents, and client-supplied request or trace identifiers are never
included. Shutdown gives the queue one second to drain and does not wait
indefinitely for a blocked standard-error sink.

`Server.open_metrics` installs one native exact OpenMetrics route. Its labels
come only from finite host enums: unknown methods collapse to `_OTHER`, Roc
fallback uses one route class, and raw targets or other network-controlled
values are never labels. The endpoint reports terminal request outcomes,
duration, response representation bytes, active/high-water connections,
requests, Roc handlers, handler queueing, native file transfers, rejection
reasons, and dropped access-log events.

## Platform facilities

The platform exposes typed modules for:

- bounded inbound request bodies and server lifecycle;
- typed SSE sources and event constructors;
- pooled outbound HTTP and HTTPS requests;
- pooled SQLite connections, transactions, and prepared statements;
- finite command execution with time and output limits;
- filesystem, environment, path, stdout/stderr, TCP, time, and sleep effects;
- HTML construction, URL handling, and multipart form parsing.

`UnixTime` provides the POSIX wall-clock effect and normalized timestamps,
including nanosecond precision and instants before the Unix epoch. Calendar
systems, time zones, and text formatting are deliberately left to the Roc
package ecosystem. The time-using examples demonstrate converting
`UnixTime.Timestamp` values with
[`roc-gregorian`](https://git.sr.ht/~jwoudenberg/roc/tree/main/item/gregorian).

Outbound HTTP calls default to a 30-second total deadline and an 8 MiB response
body. At most 64 calls run and 256 wait for admission. The shared client pools
connections, performs no hidden retries, and uses WebPKI roots for HTTPS.

Commands execute an exact program and argument list without shell expansion.
They default to a 30-second deadline and 1 MiB each of captured stdout and
stderr. At most eight commands run and 32 wait for admission.

The generated [API documentation](https://roc-lang.github.io/basic-webserver/main/)
contains the complete types, builders, limits, and error tags.

## Supported targets

The platform builds and runs these targets in CI:

| Roc target | Operating system | Architecture |
| --- | --- | --- |
| `x64mac` | macOS | x86-64 |
| `arm64mac` | macOS | ARM64 |
| `x64musl` | Linux (musl) | x86-64 |
| `arm64musl` | Linux (musl) | ARM64 |
| `x64win` | Windows | x86-64 |

Other targets are not currently supported. Windows support uses the UCRT
supplied with Windows 10 and 11; applications do not require a separate Visual
C++ runtime installation. Windows library sources, build commands, hashes, and
licenses accompany the platform bundle in `targets/x64win/PROVENANCE.json` and
`targets/x64win/licenses/`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, verification, testing,
documentation, benchmarking, generated glue, and release workflows. Questions
and early design discussions are welcome in the [Roc Zulip
chat](https://roc.zulipchat.com).
