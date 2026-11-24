# Server dialect — the folder

**Status:** MIXED — the Silver underneath is EXISTING. IMPLEMENTED in `tarantula/src` today: site config, static files and `.eml` pages, the FNV-1 artifact cache, routing and **bounded** handler invocation, `request.query`/`request.form`/`request.header` (including text-only multipart), sessions/CSRF and per-session `state`, security headers with CORS, configured error pages and the bounded 5xx body hook, fixed-window rate limiting, request ids with an access log, server-owned health and metrics endpoints, single-range static responses, gzip on static responses, the bounded client bundle with auto-discovered component logic, and a **bounded per-route middleware chain** that stops on the first step that writes a response. The rest of `tarantula/SPEC.md` §11 stays PROPOSED — notably `requests.types`, `request.params`, JSON bodies, TLS, WebSockets, HTTP/2 and graceful shutdown. This folder is still the dialect reference; see [05. build and run](<../05. build and run.md>) for the current inventory.

The Silver **underneath** the dialect is real and is documented in the [core folder](<../core/README.md>) — a dialect is an additive layer over exactly that language, so these pages never re-document core Silver, they link to it. Every API item below carries one of four labels: **EXISTING** (real today outside `tarantula/src`, with the file and exact member named), **IMPLEMENTED** (real today in `tarantula/src`, possibly a bounded slice), **PROPOSED** (introduced by the Tarantula specification, not implemented), **OPEN** (a spelling or shape the owner still has to approve — `tarantula/SPEC.md` §16). A label is never a guess: an EXISTING row names the source file and the member, and every EXISTING row was read out of this repository while these pages were written.

This folder is the **server dialect** part of the Tarantula dialect reference, split the way `DOCS/` splits the language reference — **one page per feature** — and re-framed against the stack Tarantula replaces. Every page shows the same example in **TypeScript**, **JavaScript**, **PHP** and **C#** first, and in **Silver** last, so a reader coming from that stack sees the migration path and not only the syntax. The comparison set is fixed by `tarantula/SPEC.md` §"The comparison set": *server framework — routing, handlers, middleware* is compared against Node + Express, Bun, PHP and ASP.NET Core, and *server configuration* against nginx and Apache.

Where the dialect documentation and the implementations disagree — or where a documented member exists in only one place — the page carries the finding exactly as it was verified, instead of presenting it as fact. The verified corrections are kept exactly as they were: that `response.json(object)` is a stored no-op that sends nothing, that `response.status(int)` chains and knows only four reason phrases, that `response.render(string)` is pure and writes no socket, that the supported read path for a request header today is `http_server.requestHeader(name)`, and that `request.headers` is the existing `headermap` field.

## The files

| Page | Covers |
|---|---|
| [01. a handler file](<01. a handler file.md>) | The whole handler file shape: the module header, the entry point, the request→response flow, and exactly which lines are dialect-only. |
| [02. the request object](<02. the request object.md>) | Every request field and method: `method`, `path`, `version`, `body`, `headers`, `query`, `form`, `jsonBody`, `cookies`, `params`. |
| [03. the response object](<03. the response object.md>) | `send`, `json`, `html`, `redirect`, `render`, `status`, `header`, `setStatus`, `setHeader`, `addHeader`, `cookie`. |
| [04. routing](<04. routing.md>) | The route table, path matching, method matching, the `"*"` wildcard, the packed-vs-list `type` question. |
| [05. site configuration](<05. site configuration.md>) | Every config key, the static site file, the programmatic form. |
| [06. state](<06. state.md>) | `state int x = 1;` — scope, initialization, lifetime, isolation, typing, and the spelling alternatives awaiting approval. |
| [07. sessions and cookies](<07. sessions and cookies.md>) | The session store, the cookie API, the CSRF token. |
| [08. errors and status codes](<08. errors and status codes.md>) | The status code table, the handler try/catch, the error shape, and what never reaches the client. |
| [09. server lifecycle and concurrency](<09. server lifecycle and concurrency.md>) | Listen, the accept loop, bounded concurrency, `serve`/`serveBounded`, and the threading rules. |
| [10. server configuration equivalents](<10. server configuration equivalents.md>) | The nginx / Apache / Silver three-way comparison, one concern at a time. |
| [11. security rules for handler code](<11. security rules for handler code.md>) | Untrusted input, bounds, path containment, secrets, CSRF, headers. |
| [12. middleware and the request pipeline](<12. middleware and the request pipeline.md>) | The pipeline before the handler, the `middleware` list, the "already answered" stop signal. |
| [13. route parameters and wildcards](<13. route parameters and wildcards.md>) | `:name` and `*name` segments, `request.params`, the wildcard's string shape. |
| [14. query string parsing](<14. query string parsing.md>) | `request.query(name)`, the split at the first `?`, and the missing percent-decoder. |
| [15. form and multipart parsing](<15. form and multipart parsing.md>) | `request.form(name)`, the URL-encoded case, and why multipart is a different job. |
| [16. json bodies](<16. json bodies.md>) | `request.jsonBody()`, the silent `json.parse`, and the `response.json` no-op. |
| [17. request and response headers](<17. request and response headers.md>) | `request.header(name)`, `response.setHeader`, the case rules, `set` against `add`. |
| [18. content negotiation](<18. content negotiation.md>) | The `Accept` header, the `Vary` rule, and the 406. |
| [19. file uploads](<19. file uploads.md>) | Multipart parts, the temp-file rule, and why the client file name is never a path. |
| [20. static files and index resolution](<20. static files and index resolution.md>) | The `public` folder, the file-is-the-URL mapping, and why there is no listing. |
| [21. conditional requests and etags](<21. conditional requests and etags.md>) | The `ETag`, `If-None-Match`, the 304, and the strong-versus-weak form. |
| [22. range requests](<22. range requests.md>) | `Range`, `Content-Range`, the 206 and the 416. |
| [23. websockets](<23. websockets.md>) | The EXISTING `ws` module, its documented limits, and the missing upgrade path. |
| [24. server sent events](<24. server sent events.md>) | The event-stream format, and the streaming member the response surface lacks. |
| [25. http2](<25. http2.md>) | The pseudo-headers, the missing reason phrase, and the ALPN dependency. |
| [26. graceful shutdown](<26. graceful shutdown.md>) | Stop accepting, drain, close — and the order that matters. |
| [27. health checks and readiness](<27. health checks and readiness.md>) | Liveness against readiness, and the health route as an ordinary route. |
| [28. rate limiting and quotas](<28. rate limiting and quotas.md>) | The four algorithms, the partition key, and the bounded counter store. |
| [29. cors](<29. cors.md>) | The preflight, the exact origin match, `Vary: Origin`, and the credentials rule. |
| [30. security headers](<30. security headers.md>) | CSP, HSTS, `nosniff`, framing, referrer — the server's, not the handler's. |
| [31. request ids and tracing](<31. request ids and tracing.md>) | The id the server owns, and the join between the log line and the answer. |
| [32. metrics](<32. metrics.md>) | The counters the server owns, and the restricted metrics endpoint. |
| [33. environment variables and config layering](<33. environment variables and config layering.md>) | The EXISTING `env` module and the four-layer merge order. |
| [34. file watching and live reload](<34. file watching and live reload.md>) | The polling watcher, built on the cache's own mtime-then-hash rule. |
| [35. background work and cron](<35. background work and cron.md>) | The interval job, the shared-state rule, and the shutdown that stops it. |
| [36. upstream groups and load balancing](<36. upstream groups and load balancing.md>) | The group, the balance methods, and the route field that names it. |

The sibling folders are [core](../core/README.md) — the Silver the dialects are written in — and the client-dialect and EML-markup pages that follow.

## Coming from the replaced stack

The same constructs under the names the replaced stack uses. The middle column is the Tarantula spelling; the last column is what changes when you come from that stack.

| If you know this from | The Tarantula spelling is | The difference is |
|---|---|---|
| Node + Express `app.get('/product/:id', handler)` | a `routes` entry with `path` and `type` in the site file | the route table is data, not code; one entry lists several methods |
| PHP's front controller and its `$_SERVER['REQUEST_URI']` dispatch | the same route table, read by `tarantula/src/router.sr` | no manual dispatch, and no superglobals |
| ASP.NET Core `[HttpGet("product/{id}")]` | `path: "product/:id"` in a route entry | the path pattern is a string in a data file, and the method is a separate field |
| Node + Express `req.query.q`, `req.body.name`, `req.params.id` | `request.query("q")`, `request.form("name")`, `request.params["id"]` | one named accessor per value; the raw body is never parsed for you |
| PHP `$_GET`, `$_POST`, `$_COOKIE`, `$_SERVER` | the same `request` accessors | Silver has no superglobals |
| ASP.NET Core `HttpRequest.Form["name"]`, `HttpRequest.Query["q"]` | `request.form("name")`, `request.query("q")` | the accessor names the source it reads |
| Node + Express `res.status(201).json({ ... })` | `response.setStatus(201);` then `response.send("{ ... }");` | statements, not a chain — and no object stringifier exists yet |
| PHP `http_response_code(201); header(...); echo json_encode(...)` | the same statement pair | the dialect never writes to a global output buffer |
| Node + Express `req.session.views`, PHP `$_SESSION['views']`, ASP.NET Core `HttpContext.Session` | `state int views = 0;` | one keyword, typed like a normal variable, per session on the server |
| Node + Express `res.cookie('sid', v)`, PHP `setcookie(...)` | `response.cookie(...)` over the EXISTING `cookie` class | nothing attaches a cookie to a response today — the serializer exists, the writer does not |
| Node + Express error middleware, PHP `set_exception_handler`, ASP.NET Core `UseExceptionHandler` | `try` / `catch` in the handler, then `log.error(...)` | the "never leak the detail" rule lives in the contract, not in a framework hook |
| Node + Express `app.use(express.static('public'))` | the `public` key of the site file | the server serves the folder; there is no static middleware to mount |
| nginx `server { listen 80; server_name ...; }` | the site file's `domain`, `port` and `public` keys | one file per site, in a data format the server reads — not a configuration language |
| Apache `<VirtualHost *:80>` | the same site file | the virtual host and the site file are the same unit |
| nginx `listen 443 ssl;`, Apache `SSLEngine on` | the `tls` key of the site file | the server terminates TLS itself, through the platform's own library |

## Rules and edge cases

The table other agents rely on. Every row was verified against this repository while these pages were written; the feature that owns a row repeats it on its own page.

| Situation | Rule | Why it matters |
|---|---|---|
| `response.json(object)` | Sends **nothing** today. It is a stored no-op, because there is no object stringifier to delegate to. | Format the JSON as text and call `send()` |
| `request.path` | Carries the **query string** — `"/post/new?id=7"` arrives whole | Split it, or use `request.query(...)` |
| `request.body` | The raw text after the header block; no decoding | Decode it yourself, or use `request.form(...)` / `request.jsonBody()` |
| `response.status(400)` | The reason phrase is `"OK"` — the existing member only knows `404`, `500`, `405` and `301` | The dialect's `setStatus` needs a full phrase table |
| `response.render(body)` | Writes **nothing** to the socket; it only builds the text | It is the pure, testable core of a response |
| A second `send()` | Writes a **second** response on the same socket | One response per request |
| `headermap.get` / `headermap.set` | The name is **lower-cased** first — header names match case-insensitively | `get("Content-Type")` and `get("content-type")` are the same key |
| `cookies.parse(...).get(name)` | The name is compared **case-sensitively** — the cookie map is not the header map | Cookie names are case-sensitive; do not mix the two habits |
| `cookie.serialize()` | Emits `name=value` then `Path`, `Domain`, `HttpOnly`, `Secure`, `SameSite`, `Max-Age`, in that order; `Path` defaults to `"/"` | The attribute order is fixed by the existing module |
| A cookie with `maxAge` below zero | `Max-Age` is **omitted** — a session cookie | `maxAge` starts at `-1` |
| The response header block | Always ends with `Connection: close` — keep-alive is **not** implemented | One request per connection |
| An oversized request | The existing transport reads at most **8192 bytes**; the request arrives truncated | Bound the size; do not trust a length field |
| A malformed request | The request fields stay `""` — the parser does not throw | An empty method is a request to reject, not to serve |
| `serve(port, handler)` | Never returns — it is an infinite accept loop | Use `serveBounded` in a probe or a test |
| `serveBounded(port, handler, n)` | Exactly `n` accept attempts, then the listening socket closes and the call returns | The test path |
| `acceptOnce()` | One accept, one request, one response, one close — the server is **single-threaded** today | Concurrency is a proposal, not a fact |
| `listenNow()` | Arms a **30-second** receive timeout that every accepted client inherits | A silent client cannot hang the accept loop forever |
| `headermap.set` | Removes **every** existing entry for the name, then adds one | `add` is the append form |
| `headermap.serialize()` | Every entry becomes `Name: value\r\n`, with the first letter of the lower-cased key capitalized | The wire format is fixed by the existing module |
| `state` outside the server dialect | A compile error — `state` is meaningless client-side | `state` is server-only by definition |
| `state` in the core compilers | Not a Silver keyword; a `.sr` file that uses it does not compile with `silverc` unchanged | The dialect front-end lowers it first (`tarantula/SPEC.md` §16.2) |
| A `state` initializer | Runs **once per session**, not once per request | A counter needs `state int n = 0;` and then `n++` |
| Two sessions at once | They never see each other's state | The isolation is logical; the store still needs a barrier |
| `catch (Exception e)` | The caught type must be **imported** or the instance is unresolved and `e.message` reads garbage | `import {Exception} from exception;` |
| An uncaught exception in a handler | The request fails and the client gets **nothing** — wrap anything the outside world can break | [15. errors](<../core/15. errors.md>) |
| `shared int x = 0;` | Module level only; one machine word (`int`, `int64`, `uint`, `uint64`); `x = x + 1` is refused | `THREAD_SAFETY.md` §3.4 |
| A site file that is not valid Silver | It is **not** a Silver module — it is a data format read by `tarantula/src/site.sr` | A Silver compiler rejects a non-empty object literal |
| A route `type` of `"*"` | Matches **any** method | The owner's spelling for "any" |
| A path that matches but a method that does not | **405**, with an `Allow` header — not a 404 | The client must be able to tell the two apart |
| A route with a `logic` file | Lowered by `src/dialect.sr`, cached by `src/handler.sr` and interpreted with a bounded statement subset | The full dialect (full expressions, `try`/`catch`, JSON accessors) is PROPOSED; `request.query`/`form`/`header` do work; unsupported lines are skipped and counted |
| A route with a parameter segment | `src/router.sr` captures `:name` and `*name` into a `routeMatch` | `request.params` is PROPOSED — a handler cannot read the captures today |
| `json.parse` on a malformed body | **Silent** — the parser's `expect()` advances only on a match and does nothing otherwise, so a malformed body parses into a partial value (`silverc/std/json.sr` → `class JsonParser` → `expect`) | The dialect has to add a validating parse that raises `JsonException` |
| `JsonException` | The class **exists** (`silverc/std/exception.sr` → `class JsonException`) but the JSON module **never raises it** | The catch is written against the accessor the dialect will have — see [16. json bodies](<16. json bodies.md>) |
| `ws.socket.send` | Sends an **unmasked** frame; RFC 6455 requires a client-to-server frame to be masked (`silverc/std/ws.sr`, `FRAME FORMAT`) | The protocol module is usable but not RFC-clean — see [23. websockets](<23. websockets.md>) |
| A `304` answer | Carries **no body** | One response per request, and the body of a 304 is empty |
| A `206` answer | Carries `Content-Range` and the slice's length | The client tells 206 and 200 apart by the status |
| `request.query(name)` on a **repeated** name | The **first** value | There is no array-valued accessor — see [14. query string parsing](<14. query string parsing.md>) |

## Coverage against the replaced stack

Every feature family the replaced stack has, checked against the official documentation of the product that has it. **covered** — a page in this folder already answers it. **added** — a page was written for it in this pass. **not applicable** — Silver deliberately does not have it, and the reason is on the page. **out of scope** — a third-party ecosystem concern, not a web-server feature.

| Feature family | The official documentation | Status | Page |
|---|---|---|---|
| Middleware and the request pipeline | [Express routing](https://expressjs.com/en/guide/routing.html) · [ASP.NET Core middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/) | **added** | [12](<12. middleware and the request pipeline.md>) |
| Route parameters and wildcards | [Express routing](https://expressjs.com/en/guide/routing.html) | **added** | [13](<13. route parameters and wildcards.md>) |
| Query-string parsing | [Node `url`](https://nodejs.org/docs/latest/api/url.html) | **added** | [14](<14. query string parsing.md>) |
| Form and multipart parsing | [PHP file uploads](https://www.php.net/manual/en/features.file-upload.php) | **added** | [15](<15. form and multipart parsing.md>) |
| JSON bodies | [Node `http`](https://nodejs.org/docs/latest/api/http.html) | **added** | [16](<16. json bodies.md>) |
| Request and response headers | [Node `http`](https://nodejs.org/docs/latest/api/http.html) | **added** | [17](<17. request and response headers.md>) |
| Status codes and reason phrases | [Node `http`](https://nodejs.org/docs/latest/api/http.html) | covered | [08](<08. errors and status codes.md>) |
| Content negotiation | [Apache content negotiation](https://httpd.apache.org/docs/current/content-negotiation.html) | **added** | [18](<18. content negotiation.md>) |
| Cookies | [PHP cookies](https://www.php.net/manual/en/features.cookies.php) | covered | [07](<07. sessions and cookies.md>) |
| Sessions | [PHP sessions](https://www.php.net/manual/en/features.sessions.php) | covered | [07](<07. sessions and cookies.md>) |
| CSRF | [Express middleware](https://expressjs.com/en/resources/middleware/) | covered | [07](<07. sessions and cookies.md>) |
| File uploads and size limits | [PHP file uploads](https://www.php.net/manual/en/features.file-upload.php) | **added** (the limit is configuration) | [19](<19. file uploads.md>) · [10](<10. server configuration equivalents.md>) |
| Static file serving and `index` resolution | [nginx core](https://nginx.org/en/docs/http/ngx_http_core_module.html) | **added** | [20](<20. static files and index resolution.md>) |
| Extensionless URLs and rewrites | [nginx rewrite](https://nginx.org/en/docs/http/ngx_http_rewrite_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| MIME types | [nginx core](https://nginx.org/en/docs/http/ngx_http_core_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| ETag / conditional requests (`If-None-Match`, `304`) | [nginx core](https://nginx.org/en/docs/http/ngx_http_core_module.html) | **added** | [21](<21. conditional requests and etags.md>) |
| Range requests | [nginx core](https://nginx.org/en/docs/http/ngx_http_core_module.html) | **added** | [22](<22. range requests.md>) |
| Compression (gzip/deflate) | [nginx gzip](https://nginx.org/en/docs/http/ngx_http_gzip_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| Cache headers and `Cache-Control` | [nginx headers](https://nginx.org/en/docs/http/ngx_http_headers_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| Reverse proxying | [nginx proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| Upstream groups and load balancing | [nginx upstream](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) | **added** | [36](<36. upstream groups and load balancing.md>) |
| WebSockets | [Bun WebSockets](https://bun.sh/docs/runtime/http/websockets) | **added** | [23](<23. websockets.md>) |
| Server-Sent Events | [Bun server](https://bun.sh/docs/runtime/http/server) | **added** | [24](<24. server sent events.md>) |
| HTTP/2 | [nginx HTTP/2](https://nginx.org/en/docs/http/ngx_http_v2_module.html) | **added** | [25](<25. http2.md>) |
| Keep-alive and timeouts | [nginx core](https://nginx.org/en/docs/http/ngx_http_core_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| Graceful shutdown | [nginx core](https://nginx.org/en/docs/http/ngx_http_core_module.html) | **added** | [26](<26. graceful shutdown.md>) |
| Health checks and readiness | [ASP.NET Core health checks](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks) | **added** | [27](<27. health checks and readiness.md>) |
| Rate limiting and quotas | [ASP.NET Core rate limiting](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit) | **added** | [28](<28. rate limiting and quotas.md>) |
| CORS | [ASP.NET Core CORS](https://learn.microsoft.com/en-us/aspnet/core/security/cors) | **added** | [29](<29. cors.md>) |
| Security headers (CSP, HSTS, `nosniff`, framing) | [nginx headers](https://nginx.org/en/docs/http/ngx_http_headers_module.html) | **added** | [30](<30. security headers.md>) |
| Request IDs and tracing | [Apache `mod_unique_id`](https://httpd.apache.org/docs/current/mod/mod_unique_id.html) | **added** | [31](<31. request ids and tracing.md>) |
| Structured access logging | [nginx log](https://nginx.org/en/docs/http/ngx_http_log_module.html) | covered | [10](<10. server configuration equivalents.md>) |
| Metrics | [nginx stub status](https://nginx.org/en/docs/http/ngx_http_stub_status_module.html) | **added** | [32](<32. metrics.md>) |
| Environment variables and config layering | [ASP.NET Core configuration](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/) | **added** | [33](<33. environment variables and config layering.md>) |
| File watching and live reload | [Bun runtime](https://bun.sh/docs/runtime) | **added** | [34](<34. file watching and live reload.md>) |
| Templating and partials | [PHP templating](https://www.php.net/manual/en/language.variables.templating.php) | covered — the markup dialect's folder | [eml/](../eml/README.md) |
| Error pages and problem details | [ASP.NET Core error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling) | covered | [08](<08. errors and status codes.md>) |
| Background work and cron | [Bun cron](https://bun.sh/docs/runtime/cron) | **added** | [35](<35. background work and cron.md>) |
| A directory listing | [nginx autoindex](https://nginx.org/en/docs/http/ngx_http_autoindex_module.html) | not applicable — a deliberate departure | [20](<20. static files and index resolution.md>) |
| PHP-style superglobals | [PHP superglobals](https://www.php.net/manual/en/language.variables.superglobals.php) | not applicable — Silver has no superglobals | [02](<02. the request object.md>) |
| Multi-process serving (`cluster`, PHP-FPM) | [Node `cluster`](https://nodejs.org/docs/latest/api/cluster.html) | not applicable — one process, a bounded worker pool | [09](<09. server lifecycle and concurrency.md>) |
| HTTP/3 and QUIC | [nginx HTTP/3](https://nginx.org/en/docs/http/ngx_http_v3_module.html) | not applicable — deferred, not a gap | [25](<25. http2.md>) |
| The test runner | [Node `test`](https://nodejs.org/docs/latest/api/test.html) | out of scope — a toolchain concern | — |
| The client bundler | [Bun bundler](https://bun.sh/docs/bundler) | out of scope — the client dialect's folder | [client/](../client/README.md) |
| The diagnostics channel | [Node `diagnostics_channel`](https://nodejs.org/docs/latest/api/diagnostics_channel.html) | out of scope — a library-observability API | — |
| The package manager | [Bun install](https://bun.sh/docs/pm/cli/install) | out of scope — a toolchain concern | — |

**covered 13 · added 25 · not applicable 4 · out of scope 4.**

## Not covered — and why

The features the replaced stack has and this dialect does **not** — yet. Each one is listed so the gap is visible rather than silent, with the Silver decision on it.

**Current-status note:** this table records the original design gaps. Rate limiting, request ids, metrics, multipart parsing and the server-owned health probes in the rows below are now IMPLEMENTED in `tarantula/src`; the Status line at the top of this folder and [05. build and run](<../05. build and run.md>) are the current inventory.

| Feature | Who has it | Why the dialect does not | The decision |
|---|---|---|---|
| A **streaming body** | Node `stream`; Bun's `ReadableStream`; ASP.NET Core's `WriteAsync` | The response surface is **string-only**: `response.send(string body)` and `response.render(string body)` are the only body paths (`silverc/std/http_server.sr` → `class response`) | **gap** — the response surface needs a byte path; the missing member is named on [24. server sent events](<24. server sent events.md>) |
| A **JSON serializer** | Every one of them | `response.json(object)` is a stored **no-op** — `json.stringify` is a runtime crasher on both compilers and `object` locals do not parse, so there is nothing to delegate to (`silverc/std/http_server.sr`, `BEHAVIOR`) | **gap** — open question 9 on [03. the response object](<03. the response object.md>) |
| A **reason-phrase table** | Every one of them | The EXISTING `response.status(int code)` knows four phrases (`404`, `500`, `405`, `301`) and renders everything else as `OK` | **gap** — open question 8 on [03. the response object](<03. the response object.md>) |
| **Keep-alive** | Every one of them | The EXISTING `render()` always writes `Connection: close` — one request per connection | **gap** — the setting is PROPOSED on [10. server configuration equivalents](<10. server configuration equivalents.md>) |
| A body **larger than 8192 bytes** | Every one of them | The EXISTING transport reads one fixed chunk: `net.recvRaw(client, 8192)` (`silverc/std/http_server.sr` → `acceptOnce()`), so an oversized request arrives truncated | **gap** — the transport work is named on [15. form and multipart parsing](<15. form and multipart parsing.md>) |
| **Multipart parsing** | Node's `multer`; Bun's `formData()`; PHP's `$_FILES`; ASP.NET Core's `ReadFormAsync` | Nothing parses a multipart body, and the transport cannot carry one | **gap** — [19. file uploads](<19. file uploads.md>) |
| **Percent-decoding** | Every one of them | The standard library has **no** URL codec: `silverc/std/encoding.sr` has base64, base64url, hex, UTF and the Latin-1 codecs, and no URL codec | **gap** — the dialect has to do it; [14. query string parsing](<14. query string parsing.md>) names the rule |
| A **validating JSON parse** | Every one of them | `json.parse` is **silent** on malformed input: the parser's `expect()` advances only on a match and does nothing otherwise (`silverc/std/json.sr` → `class JsonParser` → `expect`). The `JsonException` class exists (`silverc/std/exception.sr`) but the JSON module never raises it | **gap** — [16. json bodies](<16. json bodies.md>) |
| **TLS termination** | nginx `ssl_*`; Apache `mod_ssl`; Bun's `tls` option | The platform TLS provider per OS is still **OPEN** (`tarantula/SPEC.md` §16.6) | **gap** — the configuration is PROPOSED on [10. server configuration equivalents](<10. server configuration equivalents.md>) |
| **HTTP/2** | nginx `http2 on`; Apache `mod_http2`; Bun's `http2: true` | The dialect speaks HTTP/1.1 only, and HTTP/2 needs a multiplexing transport and ALPN | **gap** — [25. http2](<25. http2.md>) |
| **Reverse proxying** and **upstream groups** | nginx `proxy_pass` and `upstream`; Apache `mod_proxy` and `mod_proxy_balancer` | The route table fixes four fields and names no proxy field (`tarantula/SPEC.md` §7.2) | **gap** — [10](<10. server configuration equivalents.md>) and [36](<36. upstream groups and load balancing.md>) |
| **Server-Sent Events** | Every one of them | No streaming member on the response | **gap** — [24. server sent events](<24. server sent events.md>) |
| **Rate limiting** | nginx `limit_req`; Apache `mod_limit_req`; ASP.NET Core's rate limiting middleware | The specification asks for "everything else a web server must have" (§11) and fixes no key and no surface | **gap** — [28. rate limiting and quotas](<28. rate limiting and quotas.md>) |
| A **request id** | nginx `$request_id`; Apache `mod_unique_id`; ASP.NET Core's `TraceIdentifier` | The dialect generates no id per request | **gap** — [31. request ids and tracing](<31. request ids and tracing.md>) |
| **Metrics** | nginx `stub_status`; Apache `server-status`; ASP.NET Core's metrics | The server keeps no counters | **gap** — [32. metrics](<32. metrics.md>) |
| A **middleware pipeline** | Express `app.use`; ASP.NET Core's `Use` | Implemented as a bounded chain of dialect `.sr` files before a logic handler; a written response stops the chain. No `next` callback or async hook. | **bounded implementation** — [12. middleware and the request pipeline](<12. middleware and the request pipeline.md>) |
| A **directory listing** | nginx `autoindex on`; Apache `Options +Indexes` | A listing is a disclosure of the folder's contents | **deliberate departure** — no counterpart; [20. static files and index resolution](<20. static files and index resolution.md>) |
| **PHP-style superglobals** | `$_GET`, `$_POST`, `$_COOKIE`, `$_SERVER` | Silver has no superglobals and no implicit globals | **deliberate departure** — named accessors replace them; [02. the request object](<02. the request object.md>) |
| **Multi-process serving** | Node `cluster`; PHP-FPM's process pool; nginx's `worker_processes` | The dialect is one process with a bounded worker pool, and the threading contract is `THREAD_SAFETY.md` | **deliberate departure** — [09. server lifecycle and concurrency](<09. server lifecycle and concurrency.md>) |
| **Server push** | nginx `http2_push` | The browser's own push API replaced it | **deliberate departure** — no counterpart |
| **Transparent content negotiation** (RFC 2295) | Apache `mod_negotiation` | An experimental protocol no browser asks for | **deliberate departure** — no counterpart; [18. content negotiation](<18. content negotiation.md>) |
| **Multi-variant files on disk** (`MultiViews`) | Apache's `foo.en.html` / `foo.fr.html` | The file **is** the URL in the dialect (`tarantula/SPEC.md` §5.2) | **deliberate departure** — [20. static files and index resolution](<20. static files and index resolution.md>) |
| **HTTP/3 and QUIC** | nginx `http3`; Bun's `http3: true` (experimental) | HTTP/2 is the first target; QUIC needs a UDP listener the dialect has no surface for | **deliberate deferral** — not a gap the specification owns |
| **A full-text search engine**, **a message queue**, **an ORM** | Bun's `bun:sqlite`; PHP's extensions; the wider ecosystem | They are libraries, not web-server features | **out of scope** — third-party concerns |

## Open questions

Every item here needs an owner decision. The first six are the items `tarantula/SPEC.md` §16 leaves open that touch this reference; the last four are shapes this reference has to fix that the specification does not settle. Of the first six, the five that belong to this folder's shared questions are below — item 6 (where the dialect front-end lives) is owned by [06. state](<06. state.md>), which owns the keyword that front-end lowers. The last four are owned by [03. the response object](<03. the response object.md>) (the status spelling, the reason-phrase table, the JSON serializer) and by [09. server lifecycle and concurrency](<09. server lifecycle and concurrency.md>) (the session store's concurrency shape).

Middleware questions 11 and 12 are now settled by the implementation: a middleware file's function header is not an entry-point name the server looks up (the bounded interpreter reads its lines), and both a site-wide `default_steps` list and a per-route `middleware` array are supported. The remaining open question from this pass is the **validating JSON parse** — the dialect needs a parser that raises `JsonException` instead of the EXISTING silent one — on [16. json bodies](<16. json bodies.md>).

| # | Question | The options | What the decision changes |
|---|---|---|---|
| 1 | **§16.1 — the `state` spelling.** The owner asked explicitly for the alternatives to be put in the docs for approval. | A `state int x = 1;` *(the decision as written)* · B `session int x = 1;` · C `client int x = 1;` · D `persist int x = 1;` · E `ctx int x = 1;` | The one keyword the whole dialect is named after. The proposal is to keep A. |
| 2 | **§16.4 — the route `type` spelling.** | A the packed string `"POST\|GET\|DELETE"` *(the decision as written)* · B the list `["POST","GET","DELETE"]` · C one route entry per method | The route-table format, the site-file format, and how a route's `type` resolves against `requests.types`. The proposal is B, with A kept as an alias. |
| 3 | **§16.5 — the site config location.** | A a separate site file parsed by `tarantula/src/site.sr` *(proposal)* · B a section of the `.srp` manifest | Where the configuration in [05. site configuration](<05. site configuration.md>) lives, and whether one binary can serve several sites. Must be settled before the first implementation slice. |
| 4 | **§16.6 — the TLS provider per platform.** | The platform TLS library reached through the same direct-export rule as every other OS feature — Windows: the platform TLS stack exports; Linux: the system TLS library export. | Whether HTTPS can be turned on at all, and what the `tls` key of the site file names. Decided when the security pass starts, not before. |
| 5 | **§6 — the precedence between the three ways a path can be served.** | Explicit route first *(proposal)* · the auto-served `.eml` first · the public folder first | Which handler runs when two of them match the same path. It changes what *Routing* means in the edge cases. |
