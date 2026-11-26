# Owner decisions applied

The owner settled these on 2026-11-23. They supersede the proposals in
`tarantula/SPEC.md` §16 for the questions named below.

| SPEC item | Decision | Where it is implemented |
|---|---|---|
| §16.5 — site config location | **Inside the `.srp` manifest.** A site's build manifest and its configuration are one file. | `src/config.sr`, `src/site.sr`; the demo site is `tests/site/main.srp` |
| §16.2b — EML text and header | **Bare text:** `title { My Title }`. A bare name in a block that is not followed by `(`, `{`, `;` or `,` is text on the parent, not a child element. The import header keeps the owner's spelling `import * from name;`. | `src/eml_markup.sr` |
| §16.4 — route `type` | **Packed string plus list alias.** `"POST|GET|DELETE"` and `"*"` work as written; `["POST","GET"]` resolves to the same method set. | `src/site.sr` → `routeConfig.fromNode` |
| §8 / §16.1 — `state` spelling | **A — `state int x = 1;`**, as written in the notes. The alternatives B–E are rejected. | `src/state.sr` (runtime) and `src/dialect.sr` (lowering) |
| §16.2 — where the dialect front-end lives | **A — Tarantula owns the front-end.** It lowers dialect source to ordinary Silver; none of the core compilers change. | `src/dialect.sr` → `lowerStateInto` |
| §15 / §8 — handler invocation | **A bounded interpreter owned by Tarantula.** A matched `logic` route is lowered by `dialect.lowerStateInto`, cached under `<exe dir>/cache/<domain>/server/` with FNV-1 + size invalidation, and interpreted with a documented statement subset. No bytecode format, no full Silver compiler, no core-compiler change. | `src/handler.sr` → `loadInto`/`executeInto`; `src/dispatch.sr` → `handle` |
| §4.2 / §11 — request values | **One primitive-in/primitive-out helper module plus value expressions in the existing interpreter.** `src/request.sr` owns percent-decoding and the shared pair scanner; `request.query`, `request.form` and `request.header` are values in the already-supported statements, not new statement forms. Multipart, JSON bodies and string concatenation stay out of scope. | `src/request.sr`; `src/handler.sr` → `executeInto`; `src/dispatch.sr` |
| §7 / §11 — `cors` | **A site-level exact allow-list, answered before routing.** `cors` lives in the site manifest with `origins`, `methods`, `headers` and `credentials`; no key means no CORS headers (never `*`). An `OPTIONS` with `Origin` and `Access-Control-Request-Method` is short-circuited by the server (`204`/`403`). Per-route policy is deliberately not added. | `src/site.sr` → `readCors`; `src/security.sr` → `handlePreflightInto`/`applyInto`; `src/dispatch.sr` → `handle` |
| §7 / §12 — `security_headers` | **A fixed default set plus config overrides, applied to every response.** CSP, `X-Content-Type-Options`, framing and referrer policy are always emitted; a configured key replaces the default of that name and extra keys are added. HSTS is emitted only when a `tls` object is present. TLS termination itself is still out of scope. | `src/site.sr` → `readSecurityHeaders`; `src/security.sr` → `applyInto`; `src/dispatch.sr` → `handle` |
| §11 — error handling | **Safe static bodies plus site-configured pages, with a bounded 5xx body hook.** `error_pages` maps a code string to a bounded file read at config time; missing files fall back to a fixed safe body. `error_route` is an optional handler path used only for the 5xx dispatch emits today (`501`), interpreted against a probe response so only its body is reused. No JSON error shape, content negotiation, exception catcher or core std change. | `src/errors.sr` → `reasonPhrase`/`errorBody`/`loadPageInto`/`bodyFor`; `src/site.sr` → `readInto`; `src/dispatch.sr` → `handle`/`sendServerError` |
| §7 / §11 — `rate_limit` | **A fixed window in the server, keyed by a bounded client string, enforced before routing.** The site manifest carries `enabled`, `window_ms`, `max` and `key_header`; `siteConfig` holds the parsed policy, and `dispatch` owns one in-memory counter store per process. Keys, window, request count and key length are silently clamped. Excess requests get `429` with `Retry-After` and the configured or safe error body. In-memory and per-process — no distributed store, no token bucket, no sliding window, no quotas. | `src/ratelimit.sr` → `configureRateLimitInto`/`allowInto`/`clientKey`/`activeKeys`/`countFor`/`retryAfterSeconds`; `src/site.sr` → `readInto`; `src/dispatch.sr` → `configure`/`handle` |
| §11 — request ids | **A server-owned correlation id on every response and one bounded access line per request.** The site manifest carries `enabled`, `header`, `accept_incoming`, `log_file` and `log_enabled`; a safe inbound header is adopted only when opted in, otherwise 16 one-byte draws give a 32-hex id. `dispatch` begins the record before preflight/rate limiting and finishes exactly once through a private `routeRequest` status return, so `204`/`403`/`429`/`404`/`405`/`501`/handler answers all log with the same id. Std `log.sr`/`time.sr` are the model; their overwriting `toFile` is not used. No handler-facing `request.id()`, no id in error bodies, no spans or downstream propagation. | `src/tracing.sr` → `configureInto`/`beginInto`/`finishInto`/`headerName`; `src/site.sr` → `readInto`; `src/dispatch.sr` → `configure`/`handle`/`routeRequest` |
| §11 — health checks | **Two server-owned probes, answered before rate limiting and routing.** The site manifest carries a `health` object with `enabled`, `live_path`, `ready_path`, `live_body`, `ready_body`, `ready_status` and `ready`; `src/health.sr` parses it once into `siteConfig.health` and exposes only primitive/caller-owned helpers. Liveness is always 200; readiness is 200 while ready and the configured `ready_status` (503 by convention) when not. `dispatch` answers after security headers and request id but before the counter store, so probes are never rate-limited while still carrying the standard headers, `Cache-Control: no-store`, a `Content-Type` chosen from the body, and one access line. `session.begin` still runs first, so a first-visit probe may carry a `Set-Cookie`. No dependency checks, metrics endpoint, TLS or client dialect. | `src/health.sr` → `configureHealthInto`/`isHealthPath`/`healthBody`/`healthStatus`/`isReady`; `src/site.sr` → `readInto`; `src/dispatch.sr` → `configure`/`routeRequest`/`answerHealth` |
| §11 — metrics | **A fixed set of server-owned counters on a configured path, answered before rate limiting and never counting itself.** The site manifest carries a `metrics` object with `enabled`, `path`, `format` (`text`/`json`), `max_paths` and `per_path`; `src/metrics.sr` parses it once into `siteConfig.metrics` and exposes only primitive/caller-owned helpers. `dispatch` owns the one in-memory store, answers the path itself with security headers, request id, `Cache-Control: no-store` and a bounded fixed-format body, and records every other request exactly once at the end of `handle`. Scrapes are exempt from rate limiting and from the counters; health probes and preflights are counted. Counters are per process and reset on restart — no histograms, percentiles, Prometheus format, disk store, threads or distributed aggregation. | `src/metrics.sr` → `configureMetricsInto`/`isMetricsPath`/`metricPath`/`recordInto`/`snapshotInto`/`reset`/`renderMetrics`; `src/site.sr` → `readInto`; `src/dispatch.sr` → `configure`/`handle`/`routeRequest`/`answerMetrics` |
| §7 / §11 — `ranges` | **One `bytes=` range per request, answered by the server for static files only.** The `ranges` site key defaults to `true`; `site.sr` parses and adopts it. In `dispatch.sendAsset` a matching `If-None-Match` still answers `304` first, then a valid range answers `206` with `Content-Range` and `Accept-Ranges: bytes`, an impossible range answers `416` with `bytes */<total>` and the safe error body, and a malformed or multi-range header is ignored so the full `200` is served. The body is a clamped span of the body string the server holds; the header is capped at 256 characters and every number at 2147483647. No multipart bodies, TLS, handler ranges or client dialect. | `src/ranges.sr` → `parseRangeInto`/`isUnsatisfiable`/`rangeStatus`/`contentRange`/`sliceBody`; `src/site.sr` → `readInto`/`adopt`; `src/dispatch.sr` → `sendAsset` |
| §11 — `compression` | **Server-owned gzip on static responses, sent through a binary-safe byte path.** The site manifest carries `compression: { enabled, min_bytes, level, types }`; absent means off. `site.sr` parses and adopts it as `siteConfig.compression`; `dispatch.sendAsset` checks `If-None-Match` (304) and `Range` (206/416) **before** compression, so only a `200` static body can be gzipped. The decision needs a configured mime prefix, a body at least `min_bytes`, `Accept-Encoding` with the gzip token (≤512 chars, `gzip;q=0` rejects), and bounded config values (min_bytes ≤1 MiB, level 0..9, ≤32 types). Because a Silver string cannot carry NUL bytes, the gzip `byte[]` is appended to the latin1-encoded rendered header block and written with `net.sendBytesRaw(http_server.currentSocket(), bytes)`; `Content-Length` is rewritten to the compressed length, and `Content-Encoding: gzip` plus `Vary: Accept-Encoding` are added. No deflate variant, no q-value sorting, no compression of errors/partials/handler bodies. | `src/response_compression.sr` → `configureCompressionInto`/`shouldCompress`/`compressedBody`/`encodedLength`/`sendGzipBody`; `src/site.sr` → `readInto`/`adopt`; `src/dispatch.sr` → `sendAsset` |

| §11 — uploads | **A bounded, text-only multipart parser with server-generated temp files.** The `uploads` site block carries `enabled`, `max_body_bytes`, `max_files`, `max_parts`, `temp_dir` and `max_part_bytes`; `src/upload.sr` parses parts into caller-owned parallel arrays and rejects with short fixed errors (413 for size/count overflow, 400 for malformed), and `src/dispatch.sr` pre-parses before routing, saving file parts under `<siteRoot>/<tempDir>/`. The client filename is a sanitized label only; the stored name is `upload-<index>-<fnv1>.<ext>`. `request.form(name)` prefers the FILE part's text (FIELD next, urlencoded fallback). The transport reads one 8192-byte chunk and Silver strings drop NUL, so the body/part limits are clamped to 8192 and `fileValue` is TEXT only — no large-file or arbitrary-binary claim, no continuation read, no core std change. | `src/upload.sr` → `configureUploadsInto`/`boundaryFromContentType`/`parseMultipartInto`/`fieldValue`/`fileValue`/`fileName`/`saveFilePartsInto`/`multipartErrorStatus`; `src/site.sr` → `readInto`/`adopt`; `src/handler.sr` → `executeInto` value resolution; `src/dispatch.sr` → `routeRequest` |
| §7.2 / §11 — middleware | **A bounded per-route chain over the existing handler interpreter.** A top-level `middleware` object carries `enabled`, `default_steps` and `max_steps` (≤32); a route carries its own `middleware` array. `src/middleware.sr` concatenates site-default then route steps, drops exact duplicates (first wins), caps the chain, loads each file with `handler.loadInto` into the same cache directory as handlers and interprets it with `handler.executeInto` against the same request/response. The first step whose `handlerProgram.responded` is set stops the chain and the route handler does not run; a status/header-only step is non-terminal. The interpreter gained one bounded condition form, `if (<string local> == "<literal>")`, for header guards. No `next` callback, async hook, request rewriting before routing, exception middleware or general expression evaluator. | `src/middleware.sr` → `configureMiddlewareInto`/`buildChainInto`/`runChainInto`/`chainAnswered`/`chainExecuted`/`chainError`; `src/site.sr` → `readInto`/`adopt`/`routeConfig.fromNode`; `src/handler.sr` → `executeConditional`; `src/dispatch.sr` → `configure`/`routeRequest` |
| §4.4 / §13 / 15 step 6 — components | **Auto-discovered component logic joins the one client bundle.** `src/eml_markup.sr` already inlines a component's markup into the HTML and collects its `logic` value; `src/components.sr` scans the site root's `.eml` files once at startup, deduplicates logic paths (first occurrence wins, pages visited in sorted filename order) and hands them to `client.buildBundleExtraInto` as extra sources appended after `client.sources`. Unsafe (`..`, absolute, drive, long) paths are refused; bounds are 256 entries, 256 KiB per page, 512 components, 128 chars per path. Names are derived from the logic stem because `emlResult` carries paths only. The optional `components` block can disable or cap discovery; the bundle is byte-identical when no components exist. No properties, typed slots, events, shadow DOM, tree shaking, source maps or file watching. | `src/components.sr` - `configureComponentsInto`/`discoverInto`/`componentLogicPaths`/`componentCount`; `src/client.sr` - `buildBundleExtraInto`; `src/site.sr` - `readInto`/`adopt`; `src/dispatch.sr` - `configure` |
| §12 / §15 step 7 / §16.6 — TLS / HTTPS | **Honest partial slice only: parse and validate the site's `tls` config, keep HSTS, set `Secure` on the session cookie — no handshake, no HTTPS listener.** A compile probe on both compilers found no Silver-callable, cross-platform TLS path (no secur32/SSPI or libssl module; custom `nativeModules` compile on both, but the self-host compiler emits an MZ PE even with `--os linux`, only `silverc-rs` produced an ELF importing `libssl.so.3`, `std/loader` is Windows-only, and Schannel would need unproven CERT_CONTEXT/SCHANNEL_CRED/SecBuffer pointer plumbing). Core projects untouched; no fake TLS markers. | `src/tls_config.sr` → `configureTlsInto`/`tlsConfigured`/`tlsValid`/`tlsDiagnostic`; `src/site.sr` → `readInto`/`adopt`; `src/dispatch.sr` → `configure`; `src/session.sr` → `configureCookieSecurity`/`beginSecure`; `src/security.sr` (existing HSTS) |
| 4.3 / 13 / 15 step 5 - client dialect | **Proposal A - Tarantula owns a bounded Silver -> JavaScript front-end; the separate `transpiler/` project is untouched.** A `client` site block lists at most 32 relative `.sr` sources plus `bundle_path` and `minify`. `src/client.sr` translates an exact line subset (module/import skips, typed functions, literal declarations/assignments, `++`, `+= <integer>`, `return;`, `printline`, `if`/`else`/`}`, and `document.getById("<id>").text = <value>;`); every other line is skipped and counted, never silently miscompiled. Sources are cached by FNV-1 + size, concatenated in config order with one `\n`, minified outside string literals only, and built once at startup. `dispatch` serves the in-memory result at `bundle_path` with `application/javascript`, an FNV-1 `ETag`, `Cache-Control: public, max-age=0`, `If-None-Match`/`304`, the normal headers/request id/logging, and **no rate limiting**. No file watching, no graph/tree shaking, no source maps, no classes, loops, closures or expression evaluator. | `src/client.sr` - `configureClientInto`/`buildBundleInto`/`bundleContentType`/`bundleEtag`; `src/site.sr` - `readInto`/`adopt`; `src/dispatch.sr` - `configure`/`routeRequest`/`answerBundle` |
The rest of §16 stays open and unimplemented. In particular: the bytecode tier
and a TLS **handshake/listener** are **not** part of this slice; only the
configuration/validation half of TLS is (row §12 / §15 step 7 / §16.6 above).
Only the error-handling part of §11 listed in the table above is implemented. The
`state` keyword is implemented with the
bounded subset documented in [the state page](<server/06. state.md>): typed
`int`/`string`/`bool` slots, one per session, with literal initializers and
write-backs at return points. Handler **invocation is now implemented** as a
bounded interpreter (`src/handler.sr`): the lowered source is cached and
interpreted per request, so a matched `logic` route answers with the handler's
response instead of `501`. Request values are now readable too: `request.query`,
`request.form` and `request.header` are value expressions in that interpreter,
backed by `src/request.sr` and by the std `http_server.requestHeader` accessor.
A full expression evaluator (including string concatenation), exception
handling in handlers, JSON bodies and a bytecode tier remain
deliberately unimplemented. Multipart uploads are implemented as a bounded,
text-only slice: `src/upload.sr` parses parts and writes text file parts under
server-generated names; the transport's single 8192-byte read and the Silver
string NUL limitation are documented hard caps, not claimed away. The exact
executed subset is listed in
[a handler file](<server/01. a handler file.md>). Security response headers and
CORS are now implemented as described above, including the preflight
short-circuit. Error handling is now implemented as described above: safe
default 4xx/5xx bodies, bounded site-configured error pages and a bounded 5xx
body hook. Rate limiting is now implemented too: a bounded fixed-window
counter store enforced before routing, with `429` and `Retry-After` on excess
requests; its counters are in memory and per process only. Request ids are now
implemented too: a generated or safely adopted 32-hex id on every response and
one bounded `<id> <method> <path> <status> <durationMs>ms` line per request,
on every exit path including preflights. The `tls` key is now **parsed,
bounds-checked and validated**: certificate/key paths are resolved against the
site root and must exist and be readable, a startup diagnostic names a bad
path, and a usable config sets `Secure` on the session cookie. HSTS is still
emitted when the object is present. There is **no TLS listener, certificate
load into a TLS provider or handshake**, so the site still serves plain HTTP on
`port`; §16.6 records why. Health checks are now implemented too: two
server-owned probes answered before rate limiting and routing, with security
headers, a request id, a no-store cache policy and one access line each; they
are deliberately not rate-limited. Metrics are now implemented too: a bounded
set of in-process counters and timings on a configured path, with the same
headers and request id, exempt from rate limiting and from their own counters.
JSON error bodies, quotas and distributed tracing are still
out of scope. Single-range partial content is now implemented too: static
answers may return `206` or `416` with `Content-Range` and `Accept-Ranges`,
while `304` keeps precedence and unparsable headers are treated as absent.
Only one range per request is supported - there is no multipart answer.
The client dialect is now implemented too, as the bounded Silver -> JavaScript
line subset in the table above: sources are cached by FNV-1 + size, concatenated
in config order, minified outside string literals and served once at startup as
one JavaScript file with an `ETag` and `If-None-Match` support. Unsupported
lines are skipped and counted, never silently miscompiled, and `transpiler/` is
untouched.

## Implementation notes (deviations forced by the current toolchain)

These are not owner decisions; they are facts a reader needs to know.

- **Cache invalidation:** the cache stores FNV-1 plus byte size. The core
  exposes no file mtime to Silver source, so the size is the cheap first
  check and FNV-1 is the authoritative check. The contract's requirement —
  never rebuild when the bytes did not really change — holds.
- **Module file name:** `src/eml_markup.sr` is named that way because the
  module name comes from the file name, and importing a std module also named
  `eml` would self-import. It builds on `silverc/std/eml.sr`'s `EmlNode` and
  `EmlDocument`.
- **No cross-module class returns in production paths.** The bootstrap
  compiler mis-indexes fields on a class returned by a cross-module free
  function and faults when a module-global instance crosses a boundary. Every
  production module therefore exposes an `...Into` function that fills a
  caller-owned instance. This is why `config`, `site`, `router` and `assets`
  have both forms.
- **Unique function names across modules.** Two modules exporting a function
  with the same name and arity collide in dispatch. Keep every exported
  function name unique within the project.
- **Import order is significant** on the bootstrap compiler for some module
  sets. The sixteen test binaries pin their own order; see the comment in
  `tests/all_tests.sr`.
- **Session ids are drawn one byte at a time.** On Windows,
  `crypto.randomBytes(n)` fills `n` real bytes, but a Silver `byte[]` slot is
  8 bytes wide, so `encoding.hexEncodeBytes` over the whole array sees only
  `ceil(n/8)` random bytes. `src/session.sr` calls `crypto.randomBytes(1)`
  repeatedly and hex-encodes each 1-byte array instead — verified to give 16
  independent random bytes on both core compilers. Without this workaround a
  128-bit id had only 16 bits of entropy.
- **Session cookie policy:** `HttpOnly` + `SameSite=Lax`, issued only when a
  session is first created; `Path=/`. `Secure` is left off by default while the
  server serves local HTTP; `dispatch.configure` turns it on only when
  `tls_config` reports a present, enabled and readable `tls` config. The bit
  lives in a small global instance (`sessionCookiePolicy`) and is changed
  through a method, because a primitive module global cannot be assigned.
  `beginWithCookie` keeps its signature and reads that policy; `beginSecure`
  takes an explicit bool for tests. Expiry uses `time.now()` (platform
  monotonic clock) and defaults to 30 minutes.
- **First access uses absent-vs-default probes.** `state.stateInt`/`StateString`/`StateBool`
  cannot tell a stored `0`, `""` or `false` from an unwritten slot using the
  plain `getValue*` functions, so `src/session.sr` exposes three tiny
  `hasValue*` probes backed by parallel name arrays. The initializer is stored
  only when the probe says "absent".
- **The lowerer emits write-backs, not assignments at the accessor.** The
  accessor reads a slot once; mutations of the local are persisted by a
  `state.setState<Type>(...)` line inserted before every `return;` and before
  the function's final `}`. Indentation for those lines is taken from the
  first declaration. Unsupported `state` lines are copied through unchanged.
- **Test binaries are one per concern.** `tests4.srp` holds the state runtime
  and lowering checks, `tests5.srp` holds the handler load/cache/interpret
  checks, `tests6.srp` holds the request-value checks and `tests7.srp` holds
  the security/CORS checks, so that the module set stays small; the first
  three manifests are unchanged. `tests9.srp` holds the rate-limit checks, `tests10.srp` holds the tracing checks, including a fresh nested log directory, `tests11.srp` holds the health checks, `tests12.srp` holds the metrics checks, `tests13.srp` holds the byte-range checks, `tests14.srp` holds the compression checks and `tests15.srp` holds the client-dialect checks. The Rust bootstrap compiler currently cannot resolve project
  modules from a `tests/` entry (it fails on the test manifests, including the
  pre-existing three), so these suites are compiled and run with the
  self-hosted compiler only. The server itself builds with both. `tests16.srp`
  holds the component registry/discovery and extra-source checks; `tests18.srp`
  holds the middleware checks; `tests19.srp` holds the TLS config validation
  and Secure-cookie checks.
- **Security and CORS cross no module boundary badly.** `security.sr` exports
  only `applyInto` and `handlePreflightInto`, each taking a caller-owned
  `response` and `siteConfig` plus primitive strings. `dispatch.handle` copies
  its module singleton into a local before the call. The preflight check runs
  before routing, and the response still carries the security headers because
  `handlePreflightInto` calls `applyInto` internally before writing a status.
- **Header name casing and the `403` reason phrase are std facts.** The std
  headermap lowercases a name on storage and capitalizes only its first letter
  on serialize, so the raw response spells `Content-security-policy`. The std
  `response.status(n)` knows only 404/500/405/301, so a refused preflight is
  rendered as `403 OK` and a missing-logic route as `501 OK`. Neither core
  module is modified; HTTP names are case-insensitive and the numeric status
  is correct. `errors.reasonPhrase` is a docs/tests table only — it never
  rewrites the status line.
- **Error pages cross no module boundary badly.** `src/errors.sr` exports only
  primitives and caller-owned instances: `errorPages` is a pair of parallel
  arrays filled by `loadPageInto` and copied into a dispatch local with its
  own `adopt`. `bodyFor` never sees a module-global instance. The error route
  is interpreted against a `response(-1)` probe, so only its `lastBody` is
  reused and it cannot write a second wire response.
- **Portable bounded file reads.** `fs.file.size` exists in the self-host std
  but **not** in the Rust std; a Rust-built server faults at startup when it
  calls it. `errors.readBounded` uses `fs.read`, checks `raw.length` before
  materializing a string, and caps a configured page at 64 KiB. Both servers
  were built and smoke-tested with a real `error_pages` file.
- **The rate limiter crosses no module boundary badly.** `src/ratelimit.sr`
  exports only primitives and caller-owned instances: `configureInto` fills a
  caller-owned config, `allowInto` mutates a caller-owned store, and the tests
  read counters through `activeKeys`/`countFor`. `rateState.adopt` deep-copies
  the three parallel arrays so the local `dispatch` mutates is independent of
  its module singleton on either core compiler. The module clock is the
  `time.now()` value the caller passes in — there are no timers or threads.
- **A configured `window_ms` is used as written up to 24 hours.** The only cap
  is 86400000 ms; a configured 60000 ms survives parsing unchanged, so
  `Retry-After` is the ceiling of 60000/1000, i.e. 60. The other rate-limit
  bounds are unchanged: 1024 keys, 100000 requests and 128-character keys.
  An earlier 8192 ms cap silently shortened a configured minute to 8.192 s
  (`Retry-After: 9`); it was removed in the follow-up commit. As with other
  statuses the core does not phrase, the wire line reads `429 OK`.
- **Module globals are read-only.** A primitive counter cannot be assigned to
  a global; `src/handler.sr` keeps its unsupported-line counter in a global
  *instance* and mutates it through a method (the `session.sr`/`http_server.sr`
  pattern). Indexing an array field of a module global also faults on the
  self-host compiler: `dispatch.configure` reads the route list from its
  local `loadedSite`, never from `currentSite`.
- **Request values cross no class boundary.** `src/request.sr` exports only
  primitive-in/primitive-out functions; the bounded interpreter reads the
  request's `path`, `method` and `body` fields into typed locals at the top of
  `executeInto` and stores only those strings in its runtime. `request.query`
  and `request.form` use the raw target/body; `request.header` deliberately
  calls `http_server.requestHeader(name)` (the supported in-flight read) rather
  than re-parsing a detached header block. The pure `headerValue(block, name)`
  helper exists for tests and captured blocks. Decoding is bounded (8192 input
  and output characters, 128 pairs) and malformed escapes are copied literally.
- **`from` is a reserved identifier.** Naming a method-local variable `from`
  compiles on the self-host compiler but the Rust compiler rejects it; use a
  plain name such as `sourceIndex`.
- **`fs.createDir` is a silent no-op on the self-host compiler.** The
  Rust-compiled binary creates directories normally. `src/handler.sr` walks
  the cache path one segment at a time (`ensureDir`) so the Rust build can
  persist `<exe dir>/cache/<domain>/server/`; on the self-host build the writes
  silently fail but lowering and interpretation still work, so the server
  answers correctly. The portable handler tests place their cache in the
  existing `tests/output/` directory.
- **The rate-limit config function was renamed to free the shared name.**
  `ratelimit.configureInto` became `ratelimit.configureRateLimitInto` so the new
  `tracing.configureInto` is the only export with that name/arity in the
  project. The unique-name rule above still applies: a same-name same-arity
  export in two modules is unsafe even when both call sites are qualified.
- **Tracing crosses no module boundary badly.** `src/tracing.sr` exports only
  `configureInto`, `beginInto`, `finishInto` and `headerName`, each taking a
  primitive or a caller-owned `traceConfig`/`traceRecord`/`response`. `dispatch`
  copies its module singleton into a local before every call, adopts the record
  back into a fresh local before `finishInto`, and uses a same-module private
  `routeRequest` so every exit path passes through one finish call.
- **Health crosses no module boundary badly.** `src/health.sr` exports only
  `configureHealthInto`, `isHealthPath`, `healthBody`, `healthStatus` and
  `isReady`, each taking a primitive or a caller-owned `healthConfig`. `dispatch`
  adopts its module singleton into a local before the calls and `answerHealth`
  returns the written status so the single `finishInto` logs the probe. Paths
  are normalized on both sides so leading slashes and a query suffix do not
  change the match; an absent or empty string keeps the documented default so a
  partial config cannot blank a path or body. Probes are placed after the
  security/request-id headers and before the rate-limit counter store, so they
  get the standard headers and an access line without consuming an allowance.
  `session.begin` still runs first and may emit a `Set-Cookie` on a first visit.
- **Metrics cross no module boundary badly.** `src/metrics.sr` exports only
  `configureMetricsInto`, `isMetricsPath`, `metricPath`, `recordInto`,
  `snapshotInto`, `reset` and `renderMetrics`, each taking a primitive or a
  caller-owned `metricConfig`/`metricSnapshot`/`metricStore`. `dispatch` owns
  one policy and one counter store as module singletons, copies both into
  locals before every cross-module call, and adopts the updated store back with
  a same-module call. The four parallel per-path arrays are deep-copied by
  `adopt`, bounded by `max_paths` (≤1024), and the body is bounded to <8 KiB.
  `routeRequest` marks a caller-owned hit flag when it answers a scrape, so
  `handle` records every other request exactly once and never the scrape; both
  consecutive live scrapes report identical totals. Health probes and
  preflights are real requests and are counted. The store is in memory per
  process — no disk, no shared state, no locks or background writers.
- **Ranges cross no module boundary badly.** `src/ranges.sr` exports only
  `rangeSpec` (filled by a caller through `parseRangeInto` or copied with its
  own `adopt`) and primitives. `dispatch.sendAsset` receives a LOCAL copy of
  `siteConfig` from `routeRequest`, so neither `currentSite` nor any other
  module singleton crosses a boundary. Every private helper is prefixed
  `range`/`ranges` (`rangeText`, `rangeDigits`, `rangeDashAt`,
  `rangeMaxHeaderChars`, `rangeMaxValue`) for the same global-name reason as
  the metrics helpers below. `rangeText` uses `substr(start)` then
  `substr(0, count)`; the two-argument form disagrees between the compilers.
  The 206/416 status lines read `206 OK`/`416 OK`, and `errors.errorBody(416)`
  has no phrase entry, so its body is `<h1>416 Error</h1>` — neither core std
  module is changed.
- **Private helpers collide too.** `maxBodyChars()` in the new metrics module
  silently rebound the same-named 1024-character helper in `health.sr` on the
  self-host compiler, truncating health bodies at 8000 instead of 1024 and
  failing an existing health test. All new private helper names in `metrics.sr`
  are prefixed (`metricsPathChars`, `metricsBodyChars`, `metricsBounded`,
  `metricsNormalizedPath`); the unique-name rule applies to private functions
  as well as exports, even when every call site is qualified.
- **The id header is set before routing, not only at finish.** `response.send()`
  serializes immediately, so a CORS preflight that answers `204`/`403` would
  miss a header added afterwards. `handle` sets the configured header right
  after `beginInto`; `finishInto` writes the same value again on the in-memory
  response, and headermap.set replaces rather than appends.
- **The access line is deliberately narrow.** Paths are the raw target
  (query included) truncated to 256 characters with control characters
  replaced, methods to 16, ids to 64 safe characters, and the file stops at
  1 MiB. Nothing reads the request body, headers, cookies, CSRF token or
  config values. `std log.sr`'s `toFile` overwrites the file and its default
  sink is stdout, so this module uses `eprintln` plus a guarded read/rewrite
  instead; neither std module was changed.
- **The log directory is created by a segment walk through a tiny shim.**
  `emitting` a line first calls `ensureTraceLogDir`, which walks each parent
  segment of a validated relative path (no `..`, no drive/absolute prefix, no
  control characters). `src/std/dirshim.sr` issues the raw `CreateDirectoryA`
  on Windows and delegates to `fs.createDir` elsewhere. The shim lives under a
  `std` path component because the Rust compiler grants raw win32 imports only
  to std sources, while the self-host compiler silently drops the same call
  from its std `fs` module (probed on both). This mirrors the self-host
  compiler's own `objcache.objMakeDir` pattern; no core file was changed.
- **Client cache reads are guarded by `fs.exists`.** The self-host compiler's
  `fs.readString` raises an unhandled exception on a **missing** file (the Rust
  compiler returns `""`), so `client.buildBundleInto` only calls
  `cache.isFresh` when the record, artifact and `.rejected` sidecar all exist.
  A missing file is a cold build, never an exception. The sidecar stores the
  rejected-line count next to the artifact so the count is stable on a cache
  hit; without it a cached rebuild would report `0` and stop being
  deterministic.
- **Every client helper name is prefixed.** `jsScanner.jsAccept`/`jsEmit`/
  `jsOutput` and the free functions `clientSlice`, `clientSplitLines`,
  `clientIsLiteral`, `clientCollapseLine`, `clientMinifyInto`,
  `clientSourcePathValid` and `clientJoin` are unique project-wide, because the
  self-host compiler treats private names as global (the `maxBodyChars()`
  collision documented above). No `transpiler/` source was touched.
- **Component discovery crosses no module boundary badly.** `site.sr` keeps the
  optional `components` object as a raw `configNode` (it does NOT import
  `components.sr`, which would pull the EML modules into every test binary);
  `dispatch.configure` passes that node and a caller-owned `componentRegistry`
  into `components.configureComponentsInto`/`discoverInto` and copies the
  returned `string[]` of logic paths straight into `client.buildBundleExtraInto`.
  `componentRegistry.adopt` deep-copies the three parallel arrays. No
  module-global instance is passed into a cross-module call, and the bundle
  result is adopted back through a same-module method.
- **Component helpers are prefixed too.** `emlcompJoin`, `emlcompPathValid`,
  `emlcompNameFromLogic`, `emlcompCompare`, `emlcompSort`, `emlcompAdd` and
  `emlcompContains` (the last lives in `client.sr`) are unique project-wide for
  the same private-names-are-global reason. `componentDef`/`componentRegistry`
  are the caller-owned data shapes; `emlResult.components` is read only from a
  freshly compiled local, as `assets.servePage` already does.
- **`def` is a reserved word on the self-host compiler.** A local named `def`
  makes the statement-leading type name look like an unknown keyword
  (`unknown keyword "componentDef"`, even though the class name is fine).
  Component locals use `item`. `shared` is also a keyword; the comparator's
  overlap length is `emlcompShared`.
- **Discovery order is sorted, not filesystem order.** `fs.listDir` returns
  enumeration order, which is not stable, so `.eml` page names are sorted with
  a character-code comparator before compiling. The first occurrence of a logic
  path wins; the resulting bundle is byte-identical across runs. Configured
  sources are deliberately NOT deduplicated — only extras are — so
  `buildBundleInto` (which calls the new function with an empty array) keeps
  its exact old output.
- **Middleware crosses no module boundary badly.** `src/middleware.sr` exports
  only primitives and caller-owned `middlewareConfig`/`middlewareChain`
  instances. `dispatch` copies its policy singleton into a local before
  `buildChainInto`, and passes only locals (site root, cache dir, route step
  array, the chain, the request and the response) to the module. The chain
  owns its `handlerProgram[]`; `runChainInto` reads `responded` on the local
  step it just executed, never through a cross-module returned object.
- **Middleware dedup uses a string array, not `handlerProgram` fields.** On the
  self-host compiler a pushed class is a value copy, so reading `.path` back
  out of `chain.steps` inside `middleware.sr` did not see the loaded path and
  duplicates survived. `buildChainInto` now deduplicates against its own
  `string[]` of accepted paths; the same value-copy rule means tests inspect
  a directly loaded `handlerProgram`, not one read back from the chain.
- **Every new middleware helper is prefixed `mw...`.** `mwStepPathValid`,
  `mwContains` and `mwMethodCondition` (the latter in `handler.sr`) are unique
  project-wide because private names are global on the self-host compiler.
- **The header guard needed one bounded condition form.** The handler
  interpreter originally understood only `if (request.method == "<VERB>")`, so
  a middleware like `if (token == "")` would have run its body
  unconditionally. `executeConditional` now also accepts
  `if (<string local> == "<literal>")`; the original method form is untouched
  and tried first. This is not a general expression evaluator.
- **The TLS probe failed, so no handshake is claimed (§16.6).** A scratch
  `.srp` declared `secur32.dll` and `libssl.so.3` through `nativeModules`; both
  core compilers compiled calls to `AcquireCredentialsHandleW`,
  `InitializeSecurityContextW`, `AcceptSecurityContext`, `DecryptMessage`,
  `EncryptMessage`, `QueryContextAttributesW`, `TLS_server_method`,
  `SSL_CTX_new`, `SSL_accept`, `SSL_read` and `SSL_write`, and both Windows
  outputs carry those import names. But `silverc-rs --os linux` produced a real
  ELF importing `libssl.so.3`, while the self-host compiler produced an MZ PE
  even with `--os linux` (reproduced on a trivial `hello.sr`), and `std/loader`
  is Windows-only. There is no Silver-callable SSPI/Schannel certificate setup
  (PFX import, CERT_CONTEXT, SCHANNEL_CRED, SecBufferDesc) in any core module.
  Nothing in this slice emits a fake `Content-Encoding`-style TLS marker, and
  no core file was changed to make the probe pass.
- **TLS config crosses no module boundary badly.** `src/tls_config.sr` exposes
  only `tlsConfig` (filled by `configureTlsInto`, copied by its own `adopt`)
  plus primitives and caller-owned instances; `site.readInto` fills a local
  field, `dispatch.configure` adopts it into another local before reading it,
  and `session.configureCookieSecurity` takes only a bool. Every private
  helper is prefixed `tls` (`tlsPathSafe`, `tlsPathMaxChars`, `tlsJoin`,
  `tlsReadable`, `tlsAbsolute`, `tlsField`, `tlsVersionMaxChars`) because
  private names are global on the self-host compiler.
- **Certificate paths are readable files, not certificates.** The
  validator checks existence and non-empty content through portable `fs.exists`
  + `fs.read` (the same guard `errors.readBounded` uses, because `fs.file.size`
  is missing from the Rust std). It does **not** parse PEM/DER, verify a key,
  or load anything into a TLS provider — there is no provider to load into.
  The smoke fixtures under `tests/site/certs/` are plain readable placeholders
  and are explicitly not usable certificates.
- **`render("")` carries no stored body.** std `response.render(body)` renders
  its argument, so unit tests check status/headers via `render("")` and read a
  step's sent body from its caller-owned `handlerProgram.lastBody`. On the
  wire the body is the one `send` wrote.
