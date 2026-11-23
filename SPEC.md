# Tarantula — Specification

> **One paragraph.** Tarantula is a web server **written in Silver**, with its own
> Silver dialects for the three places a web app lives: the **server dialect**
> (request/response, routing, `state`, cookies, sessions), the **client dialect**
> (Silver transpiled to JavaScript), and the **EML markup dialect** (`.eml` →
> HTML, with client components that compile to a JavaScript bundle). The goal is
> to replace the whole stack — PHP, Node, Bun, nginx, Apache, React, TypeScript,
> JavaScript — with **one language and one runtime**. Tarantula is also a second
> interpreter: the server itself interprets cached Silver server bytecode at
> request time, so an app needs no separate runtime install. Only Silver is
> supported; there is no "install any other language here" surface.

| | |
|---|---|
| **Status** | Specification. No implementation yet. |
| **Platforms** | Windows and Linux required; macOS later — **do not implement macOS yet**. |
| **Language** | Silver. Everything — server, transpilers, bundler, minifier — is Silver. |
| **Replaces** | PHP, Node, Bun, nginx, Apache, React, TypeScript, JavaScript, C# ASP.NET. |
| **Build** | `silverc tarantula.srp -o tarantula.exe --aot --optimize --cache-object` |

**How to read the labels in this document**

| Label | Meaning |
|---|---|
| *(decision)* | Settled by the owner. Implement it this way. |
| *(proposal)* | My recommendation, not yet approved. Implement it only after approval. |
| *(open)* | Needs an owner decision. See §16. |

**Other languages are named here only as policy/roadmap prose.** Silver code,
identifiers, comments, diagnostics, filenames and commit messages in this project
must not name them (`SILVER_REASON_OF_EXISTENCE.md` §11, `FORBIDDEN.md`).

**The comparison set.** Every page of the dialect reference shows each
construct twice: once in **Silver**, once in **the thing Tarantula replaces** —
so a reader sees the migration path, not just the syntax. The set is fixed:

| Tarantula topic | Compared against |
|---|---|
| Language syntax, types, control flow | TypeScript, JavaScript, PHP, C# |
| Server framework: routing, handlers, middleware | Node + Express, Bun, PHP, ASP.NET Core |
| Client framework: components, state | React, plain JavaScript |
| Markup and templates | PHP templates, React JSX |
| Client build tooling: bundling, transpiling, minifying | webpack, Vite, Rollup, esbuild |
| **Server configuration**: TLS, static files, MIME, cache headers, compression, proxying, rewrites, virtual hosts, logging | **nginx** (`nginx.conf`), **Apache** (`httpd.conf`, `.htaccess`) |

A construct with no counterpart in that set is stated as such — *"no
counterpart; this is a Silver-only capability"* — rather than reaching for
another language. The comparison blocks are for reading only: no foreign source,
configuration or library ever enters the Silver code.

---

## 1. What Tarantula is

A web server and web framework, both in Silver:

1. **A web server** — HTTP (and HTTPS) listener, routing, static file serving,
   request handling, response building, cookies, sessions, uploads, MIME.
2. **A web framework** — a routing table, a server dialect that gives a plain
   `.sr` file direct access to the request/response/state of the current call.
3. **A second interpreter** — server-side code is compiled once into cached
   bytecode that the server interprets per request. There is no separate runtime
   to install and no build step in the request path.
4. **A client-side compiler** — client code is written in Silver and transpiled
   to JavaScript, bundled, minified and served to the browser.
5. **A markup compiler** — `.eml` files compile to HTML, with components whose
   behaviour is Silver compiled into the client bundle.

*(decision)* — All five parts ship as one program, `tarantula`.

---

## 2. Goal and success bar

*(decision)* — One unified language covers what the replaced stack does.

The success bar, in the owner's words, is that Tarantula must **beat** the
replaced stack on **performance**, **features** and **convenience**.

Concretely, an AI implementing this should be able to point at each of these and
say "done":

| Capability | Replaces |
|---|---|
| Routing, request dispatch, response building | PHP routers, Node/Express, nginx rewrites |
| Templating / markup with components | React, JSX, Blade/Twig, Jinja |
| Client scripting in one language with the server language | TypeScript + JavaScript |
| Sessions, cookies, CSRF, uploads | PHP sessions, ASP.NET session/state |
| TLS termination, static assets, caching | nginx + Apache config |
| Single binary, no runtime install | PHP-FPM, node, Bun, ASP.NET runtime |

---

## 3. Scope and non-goals

### In scope

- HTTP/1.1 server, HTTPS (TLS), request parsing, keep-alive, bounded
  concurrency.
- Route table: static file routes **and** handler routes.
- Server dialect: `.sr` modules with request/response/state bindings.
- Client dialect: `.sr` client modules → JavaScript.
- EML dialect: `.eml` → HTML, with components.
- Static site config file **and** programmatic config.
- Cookie/session/crypto/MIME/upload support.
- Cache layer (see §9) for every artifact Tarantula produces.

### Non-goals / hard boundaries

- **Tarantula is not a Silver core project.** `silverc-rs/`, `silverc/` and
  `silveri/` must never gain web-specific surface. If a dialect feature can be
  expressed as a library on top of core Silver, it must be (§16, Proposal A).
- **No language interop inside Silver code.** No FFI into other languages, no
  mixed builds, no shelling out to another runtime. The Silver core projects
  must never gain interop; Tarantula is the one place where a *browser* is
  allowed to run JavaScript and to consume HTML/CSS — that is a client
  platform contract, not a source interop.
- **No C/C++ source, no shell scripts, no external linker/assembler**
  (`FORBIDDEN.md`). TLS is reached through the Windows/Linux system libraries
  the way every other OS feature is reached — direct DLL/`.so` exports, no
  `openssl` process, no `nginx` binary.
- **Not a general-purpose app server.** No arbitrary "install another language
  here" plugin surface — *(decision)* Silver only.

---

## 4. The four dialects

*(decision)* — "the same syntax as silver. it's a typed language. with string,
int, etc." The dialects are **additive**: a `.sr` file that uses no dialect
feature is ordinary Silver and compiles with `silverc` unchanged.

| Dialect | File | Runs on | Transpiled? |
|---|---|---|---|
| Core Silver | `.sr` | server | no — compiled to bytecode/objects |
| Server dialect | `.sr` + dialect markers | server | no — compiled to cached bytecode |
| Client dialect | `.sr` | browser | **yes** — Silver → JavaScript |
| EML markup | `.eml` | browser | **yes** — EML → HTML |

### 4.1 Core Silver

Plain Silver. Used for shared logic, library code, and anything a route handler
imports. No dialect syntax required.

```silver
mod export pricing;

public int total(int[] prices) {
    int sum = 0;
    for (int i = 0; i < prices.length; i++) {
        sum += prices[i];
    }
    return sum;
}
```

### 4.2 Server dialect

A `.sr` file that handles HTTP. It gains:

- the current request and response, available as dialect bindings;
- `state` variables (see §8);
- route-local helpers.

*(proposal)* — the dialect surface is deliberately tiny and is expressed as
ordinary Silver wherever possible:

```silver
mod export register;

public void handle() {
    if (request.method == requests.types.POST) {
        string name = request.form("name");
        state int visits = 1;
        response.setStatus(201);
        response.json({ ok: true, name: name });
        return;
    }
    response.setStatus(405);
}
```

The request/response objects are **not new inventions**: `silverc/std/http_server.sr`
already provides `request` (with `method`, `path`, `version`, `body`),
`response` (`send`, `json`, `html`, `redirect`, `render`), `server` and
`headermap`. Tarantula **builds on** those modules; it must not fork or
re-implement them (`STANDARDS.md` §11 — one home per helper).

### 4.3 Client dialect

*(decision)* — "script is written in silver dialect (for client side) and is
being transpiled to javascript".

The client dialect is Silver source that compiles to JavaScript:

```silver
mod export counter;

public void increment(int amount) {
    count = count + amount;
    render();
}
```

*(correction)* — the existing transpiler target
`transpiler/src/targets/javascript.sr` is a **JavaScript emitter**, but the
front-end that feeds it (`transpiler/src/core/parser.sr`) is **not a Silver
parser** — it parses `fn`/`let`/`for (x in xs)`-shaped input. So there is no
working Silver → JavaScript path today: the emitter covers functions, classes,
enums, `if`/`while`, ternary, arrays and a fixed method list, but **not**
modules, closures, string interpolation, casts, `try`/`catch`, inheritance or
operator overloading. Two ways forward:

| Option | How | Cost |
|---|---|---|
| **A — Tarantula owns the Silver → JS path** *(proposal)* | Tarantula parses Silver itself (it needs a Silver front-end for the dialects anyway, §16.2) and emits JavaScript, reusing the existing emitter's rules where they fit. | One Silver front-end + emitter work in Tarantula; the existing emitter becomes a reference, not a dependency. |
| B — teach the `transpiler` project to read Silver | Make `transpiler/src/core/parser.sr` a Silver parser, then the existing 20 targets all gain a real Silver front-end. | A large change to a shared project; benefits every target, not just Tarantula. |

*(proposal)* — **A** for Tarantula's own needs, with B as the eventual goal.
Either way the bundling step (graph + dependency order + minify + emit) is new
work — no existing code does it.

*(open)* — §16: which of A and B.

### 4.4 EML markup dialect

*(decision)* — "it can use also just sr files to have pure server side files"
and "eml is being transpiled to html".

EML is the repo's markup language (`EML.md`): `element = name attrList?
( block | ";" )`, attributes comma-separated `Name="value"`, `()` optional.
Tarantula adds a small vocabulary on top:

| Element | Meaning |
|---|---|
| `component` | A reusable client component; its behaviour lives in a Silver file named by the `logic` attribute. |
| `server` | A block whose contents are **server-side** Silver: it runs per request, not at build time. |
| `page` | Document root; contains `head` and `body`. |
| `script` | Inline script block, or `src = "..."` for an external script. |
| `link` | Stylesheet reference — `link ( rel = "stylesheet", href = "style.css")`. |
| `head` / `body` / `title` | Standard document parts. |

*(decision)* — "it can use also just html and eml": a site may mix plain `.html`
files with `.eml` pages, and a page may pull in CSS through a `link` element.
"eml custom componenet, make it also possible ot import css" — CSS is
importable from a page; CSS is served as a static asset and is not processed
(§13).

```eml
component export my_custom_element (logic = "my_custom_element.sr") {
    div {
        button ();
    }
}
```

```eml
import * from my_custom_element;

server {
    // server-side Silver, evaluated per request
}

page {
    head {
        title { My Title }
    }
    body {
        script () {
            // client-side Silver, compiled for the browser
        }

        script ( src = "abc.js");
        script ( src = "abc.ts");
        script ( src = "abc.sr");
    }
}
```

*(proposal)* — a `server { }` block holds Silver that is **not** emitted into the
HTML; it is compiled with the page and runs when the page is requested. The
`logic` attribute of a `component` names the Silver file that provides the
component's client behaviour; the component's markup is emitted into the HTML
and the client bundle carries the behaviour.

*(correction)* — the base EML grammar has **no text content and no file
header**. `EmlNode.text` is always `""` and the grammar has no text node, so
`title { My Title }` parses as two stray elements (`My`, `Title`), and
`import * from my_custom_element;` at the top of a file parses as stray
elements too. The two examples above therefore need **dialect additions**:

| Gap | What the dialect must add |
|---|---|
| Text content | a text form inside an element — `title { My Title }` must carry the string `My Title`, not two child elements |
| File header | a header form for the file's imports, so `import * from my_custom_element;` is one header line and not three stray elements |

*(open)* — §16: the spelling of both (an attribute form, a bracket form, a
quoted-string form), and the fact that these two gaps are on the critical path
for the owner's own example markup.

---

## 5. Project layout and file conventions

*(decision)* — the cache lives next to the executable; the site config is a
file; `.sr` files are modules by default.

### 5.1 Repository layout

`tarantula/` is its own project with its own git repo, like every other Silver
project in the tree (`AGENTS.md`):

```
tarantula/
├── SPEC.md                 # this file
├── tarantula.srp           # project manifest (entry, sources, type: app)
├── compiler_driver.sr      # entry point
├── src/
│   ├── site.sr             # static + programmatic configuration
│   ├── router.sr           # route table, matching, dispatch
│   ├── server.sr           # HTTP/HTTPS listener, request lifecycle
│   ├── session.sr          # session store, cookie handling
│   ├── state.sr            # `state` lowering + per-session state slots
│   ├── cache.sr            # cache folder, invalidation, artifact store
│   ├── dialect.sr          # server/client dialect front-end
│   ├── eml.sr              # EML → HTML
│   ├── components.sr       # component registry + client bundle graph
│   ├── bundle.sr           # JS bundling + minification
│   └── assets.sr           # static file serving, MIME
├── docs/                   # dialect reference (see §16 note below)
├── tests/
└── build/
```

### 5.2 File → URL mapping

*(decision)* — "files in the url don't take an extension for example index.eml,
about.eml http://localhost/ is index automatically / and about.eml is
localhost/about".

| File | URL |
|---|---|
| `index.eml` | `/` |
| `about.eml` | `/about` |
| `contact.eml` | `/contact` |
| `index.sr` (a page) | `/` |
| `style.css` | `/style.css` — assets keep their extension |
| `app.js` | `/app.js` |

*(decision)* — "sr files don't get served by default they are only modules to
be imported by they can be turned into an end point by the srp config eml
files get served by default like public however it can be configured to be able
to turn it off."

### 5.3 Entry project

*(decision)* — "main.srp is served by default if the server wasn't launched with
a parameter for another srp file."

```
tarantula.exe                      # serves main.srp
tarantula.exe sites/shop.srp       # serves the named project
```

---

## 6. Serving rules

*(decision)*, from the notes:

- `.eml` files are **served by default**, like files under the public folder.
- `.sr` files are **not served by default**. They are modules, importable by
  other code. A `.sr` file becomes an endpoint only when the site config names
  it as a route.
- Everything under the public folder is served.
- The public folder defaults to `public` and is configurable.
- Plain `.html` files are served too — a site may mix `.html` and `.eml`.

*(open)* — see §16: the exact precedence between "auto-served `.eml`", the
public folder, and explicit routes when two of them match the same path.

---

## 7. Static configuration

*(decision)* — "being able to config it staticly with a file, programmatically".
The owner's example (comments stripped — they were notes, not part of the
format):

```silver
{
    domain: "mywebsite.com",
    auto_serve_eml: false,
    routes: [
        {
            path: "register",
            type: "POST",
            logic: "register.sr"
        },
        {
            path: "product",
            type: "POST|GET|DELETE",
            logic: "product.sr"
        },
        {
            path: "post/new",
            type: "*",
            logic: "api/new-post.sr"
        }
    ]
    public: "public"
}
```

### 7.1 Keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `domain` | string | `localhost` | Host this site answers for. *(decision)* — "optional for multiple websites on 1 server". |
| `public` | string | `public` | Folder whose files are served. *(decision)* — "public is root by default but users can change it if they want public to be separate and sr files in some api folder or backend". |
| `auto_serve_eml` | bool | `true` | Serve `.eml` files automatically. *(decision)* — "if not included it's automatically served (true by default)". |
| `routes` | route[] | `[]` | Explicit endpoints (see §7.2). |
| `port` | int | `8080` | *(proposal)* — listener port. |
| `tls` | object | none | *(proposal)* — certificate/key paths, HTTPS (§12). |
| `session` | object | *(proposal)* — cookie name, secret, lifetime. |
| `cache` | string | `cache` | *(decision)* — cache folder, next to the executable (§9). |
| `etag` | bool | `true` | *(proposal)* — answer `304` when the client's copy is current. |
| `ranges` | bool | `true` | *(proposal)* — answer partial content for range requests. |
| `cors` | object | none | *(proposal)* — allowed origins, methods, headers, credentials. |
| `security_headers` | object | the defaults in §12 | *(proposal)* — CSP, HSTS, framing, referrer policy, `X-Content-Type-Options`. |
| `metrics` | object | none | *(proposal)* — the path the counters are served on. |
| `rate_limit` | object | none | *(proposal)* — requests per window, per client key. |
| `shutdown` | object | the defaults | *(proposal)* — drain timeout for a graceful stop. |
| `upstream` | upstream[] | `[]` | *(proposal)* — named backend groups a route may proxy to. |

*(open)* — §16: whether this block lives inside the project manifest (`.srp`)
or in a separate site file. *(proposal)* — a **separate site file** parsed by
Tarantula's own `site.sr`, so the Silver compilers stay free of web surface
and the config can be swapped per site without touching the build manifest.

### 7.2 Route table

| Field | Type | Meaning |
|---|---|---|
| `path` | string | URL path without a leading slash. Nested paths allowed (`post/new`). |
| `type` | string | HTTP methods this route accepts: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `*` for any. *(decision)* — the owner's spelling packs several with `\|`. |
| `logic` | string | The `.sr` file that handles the route. |
| `public` | bool | *(proposal)* — serve the file itself instead of running a handler. |
| `middleware` | string[] | *(proposal)* — the middleware chain this route runs, before the handler. |
| `upstream` | string | *(proposal)* — the named backend group this route proxies to instead of handling it itself. |
| `websocket` | bool | *(proposal)* — the route accepts a WebSocket upgrade. |

*(decision)* — the request-type test in a handler is written as:

```silver
if (request.method == requests.types.GET) {
    // ...
}
```

*(proposal)* — `requests.types.GET` is the canonical spelling: a `requests`
module with a `types` enum (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`,
`OPTIONS`) that a route's `type` string is resolved against, so a route
declared `"POST|GET|DELETE"` and a handler comparing
`request.method == requests.types.GET` cannot drift apart.

*(open)* — §16: the `type` spelling itself (`"POST|GET|DELETE"` vs a list
`["POST","GET"]`).

### 7.3 Programmatic configuration

*(decision)* — configuration must also be possible in code, not only from a
file. *(proposal)* — the same config object is a first-class value, so a host
program can build it, mutate it, and hand it to the server:

```silver
import * from tarantula;

void main() {
    tarantula.site site = tarantula.site.read("sites/shop.srp");
    site.routes.add(tarantula.route { path = "health", type = "GET", logic = "health.sr" });
    tarantula.server.listen(site, 8080);
}
```

---

## 8. State and sessions

*(decision)* — "in the logic you can have states, variables, etc. to have a
state variable you have: `state int x = 1;`".

*(proposal)* — semantics of `state`:

| Rule | Value |
|---|---|
| Scope | One value **per session**, not per request and not global. |
| Initialization | `state int x = 1;` initializes on first access in that session; the initializer runs once per session. |
| Lifetime | Until the session ends (cookie expiry or explicit destroy). |
| Isolation | Sessions never see each other's state. |
| Server-side only | `state` is meaningless in the client dialect and is a compile error there. |
| Storage | Server-side store keyed by session id; the session id travels in a cookie. |
| Type | Typed exactly like a normal variable — `state int`, `state string`, `state SomeClass`. |

*(open)* — §16: the alternatives to this spelling, for approval — the owner's
request was "come up with react and php, node, bun alternatives in the docs of
tarantula for my approval". §16 lists the candidates.

---

## 9. Caching

*(decision)* — "everything is cached and refreshed based on modification date
and hash"; "caching works from everything to html, javascript, components";
"it caches everything to html and js (and only validates based on fnv1 hash and
modification time first that the file really did change and only then it
refreshes it)".

### 9.1 Cache location

*(decision)* — "i want the cache to be currently in the root with the
executable for example where tarantula.exe is i want to have cache/ and there
there is a sub folder for each website".

```
<directory containing tarantula.exe>/
└── cache/
    ├── mywebsite.com/
    │   ├── pages/           # compiled HTML
    │   ├── client/          # client bundle + transpiled JS
    │   ├── components/      # compiled component markup + behaviour
    │   └── server/          # compiled server-side artifacts
    └── localhost/
        └── ...
```

### 9.2 Invalidation

*(decision)* — modification date **and** FNV-1 hash; the file must *really* have
changed before anything is rebuilt.

*(proposal)* — the check, in order:

1. Compare the source's **modification time** against the cached record. Same
   mtime → the artifact is still valid; serve it.
2. mtime differs → recompute the source's **FNV-1 hash** and compare it with
   the recorded hash. Same hash → the content did not really change (a touch,
   a checkout, a re-save); serve the cached artifact.
3. Hash differs → the artifact is stale → rebuild, write the new artifact and
   a new record (mtime + hash).

*(decision)* — the hash is FNV-1. In Silver: `hash.fnv1(data)` is FNV-1
(multiply then XOR); `hash.fnv1(data, 1)` selects the FNV-1a variant
(`DOCS/230. djb2 fnv1 hashing.md`). The cache stores the **FNV-1** hash.

### 9.3 What is cached

| Artifact | Rebuilt when |
|---|---|
| `.eml` → HTML | the `.eml` source, or any file it imports, changes |
| Client `.sr` → JavaScript | the client source, or any file it imports, changes |
| Client bundle (JS) | any file in the bundle graph changes |
| Component markup + behaviour | the component's `.eml` or `logic` file changes |
| Server-side compiled artifact | the handler source, or any file it imports, changes |

*(decision)* — "for the server side code it doesn't need transpilation the
server is using silver dialect for server side and it compiles the code to byte
code of the silver server dialect files for jit interpretation by the server.
(the server can just quickly read short optimized silver server code that got
cached into those object like files similar to php compilation but better and
faster) (make sure they are refreshed by modification and fnv1 cache)".

*(proposal)* — server-side artifacts are produced by the **existing** build
machinery, not by a new format:

- `--cache-bytecode` already produces cached, tree-mirroring `.srbc` bytecode
  files plus a `project.sbcr` record, invalidated by mtime + hash
  (`DOCS/250. compiler flags.md`, `OVERHAUL.md`);
- `--cache-object` already produces per-target `.o` objects (COFF / ELF /
  Mach-O) — the "object like files" the notes ask for;
- `silveri` already reads `.sr`, `.srbc` and `.o` tiers.

So: server-side modules are compiled once into the cached tier, and the server
**interprets** the cached bytecode per request (the "interpreter 2 in one"
behaviour). Nothing new needs to be invented for the artifact format; what is
new is that Tarantula **drives** that pipeline itself instead of shelling out.

*(open)* — §16: bytecode tier vs object tier as the default server-side tier.

---

## 10. Execution model and build

*(decision)* — "it's both a web server, interpreter 2 in one"; "it's a hybrid 3
modes compilation and interpreted language".

| Mode | What runs | Where |
|---|---|---|
| **AOT** | The Tarantula program itself | Compiled to native x86-64, launched by the OS |
| **Server-side interpreted** | Route handlers, `.sr` server code | Server-side Silver bytecode, cached (§9), interpreted by the server per request |
| **Client-side transpiled** | Client scripts and components | Silver → JavaScript → browser |

*(decision)* — "it's compile with silverc -i --aot --optimized --cache-object".

*(correction)* — the real flag is `--optimize`, not `--optimized`
(`DOCS/250. compiler flags.md`). The canonical build is:

```
silverc tarantula.srp -o tarantula.exe --aot --optimize --cache-object
```

`--aot` is the default pipeline, so `--aot` may be omitted; it is written out
here because the mode choice is load-bearing for this project.

*(decision)* — "it must work on windows and linux, with later mac os support but
don't implement it yet." The macOS backend stays unwritten; the shared code
must not assume Windows.

---

## 11. Feature checklist

*(decision)* — "it must have cookies, sessions, crypto, routing and routes,
being able to config it staticly with a file, programmatically, error handling,
all requests types like post, get, delete, update, etc., response codes, and
everything else a web server must have".

| Capability | Notes | Silver module to build on |
|---|---|---|
| Cookies | set/get/clear, attributes, secure/httpOnly/sameSite | `silverc/std/cookies.sr` |
| Sessions | id, lifetime, storage, destroy | new (`src/session.sr`) |
| Crypto | hashing, signing, encryption, random bytes | `silverc/std/crypto.sr`, `silverc/std/hash.sr` |
| Routing | static + handler routes, path params, method matching | new (`src/router.sr`) |
| Static config | file-based | new (`src/site.sr`) |
| Programmatic config | code-based | new (`src/site.sr`) |
| Error handling | 4xx/5xx pages, uncaught-handler failures, error route | `silverc/std/exception.sr` |
| Request types | GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS | new |
| Response codes | all standard codes + custom | `silverc/std/http_server.sr` |
| MIME | content type from extension, magic bytes | `silverc/std/mime.sr` |
| Uploads | multipart parsing, size limits, temp files | new |
| Query string / form / JSON body | parsing | `silverc/std/http_server.sr`, `silverc/std/json.sr` |
| Static assets | public folder, caching headers | new (`src/assets.sr`) |
| Logging | request log, error log | `silverc/std/log.sr` |
| Middleware | a chain that wraps the handler: parsing, auth, logging | new (`src/middleware.sr`) |
| Route parameters | `/post/:id` style parameters, wildcards, optional segments | new (`src/router.sr`) |
| Query / form / multipart parsing | query string, urlencoded forms, multipart uploads | new (`src/request.sr`) |
| Content negotiation | `Accept` driven variant selection | new |
| Conditional requests | `ETag`, `If-None-Match`, `304` | new |
| Range requests | `Range` and partial content | new |
| Compression | gzip/deflate on the response | `silverc/std/compression.sr` |
| Reverse proxy | proxy a route to an upstream backend | new (`src/proxy.sr`) |
| WebSockets | an upgrade a route accepts | new |
| Server-sent events | a long-lived text/event-stream response | new |
| HTTP/2 | the protocol upgrade | new |
| CORS | allowed origins and credentials | new |
| Security headers | CSP, HSTS, framing, referrer policy | new (`src/security.sr`) |
| Rate limiting | requests per window per client | new |
| Request ids | a correlation id on every request and log line | new |
| Metrics | counters and timings, served on a path | new |
| Health checks | a liveness and a readiness endpoint | new |
| Graceful shutdown | drain in-flight requests, then stop | new |
| Background work | scheduled jobs alongside the server | new (`src/worker.sr`) |

*(proposal)* — every row above reuses the existing std module named in the
right-hand column. A row that needs new code gets a new module in `src/`, not a
fork of an std module (`FORBIDDEN.md`: one home per module).

---

## 12. Security

*(decision)* — "http (for local testing), https, ssl, make sure there are many
functionalities related to security".

| Area | Requirement |
|---|---|
| Transport | HTTP for local testing; HTTPS/TLS for anything else. |
| TLS | Terminated by the server through the platform's TLS library (system DLL / `.so` export) — never by an external `openssl` process or an external reverse proxy (`FORBIDDEN.md`). |
| Secrets | Server secret for session signing and CSRF tokens; never in a source file, never in a diagnostic, never in the cache (`NOT_CAUSING_ISSUES.md` NCI-21). |
| Passwords | Password hashing via the std crypto module, never a home-grown scheme. |
| CSRF | Token per session, verified on state-changing routes. |
| Cookies | `HttpOnly`, `Secure`, `SameSite` defaults; session cookie scoped to the path it needs. |
| Input | Every request value is untrusted input: bounded size, bounded parse depth, explicit error on malformed input (`NOT_CAUSING_ISSUES.md` §"Input formats"). |
| Headers | Response headers set explicitly (CSP, `X-Content-Type-Options`, framing, referrer policy) — no defaults left to chance. |
| Errors | Internal details never reach the client; the detail goes to the log. |
| Paths | Public-folder paths are canonicalized and proven to stay inside the public folder (`NOT_CAUSING_ISSUES.md` NCI-8). |

*(open)* — §16: TLS library choice per platform, and whether HTTP redirects to
HTTPS by default.

---

## 13. Client-side pipeline

*(decision)* — "it can use also just html and eml and it has client sided eml
components (alternative to react) (using a javascript minified bundle that is
sent to the client)"; "has interoperability with css, silver web client
dialect"; "everything is written in Silver all of the transpilers, etc. the
bundler that gets transpiled to javascript (the client side stuff)".

### 13.1 Pipeline

```
.sr client source ──transpile──► JavaScript ──bundle──► one .js file ──minify──► served
.eml markup       ──compile───► HTML (with component markup inlined)
.css              ──copy──────► served as-is
```

| Stage | Implementation |
|---|---|
| Silver → JavaScript | **new work** — see §4.3. The existing `transpiler/src/targets/javascript.sr` is an emitter whose front-end does not parse Silver; its rules are the reference for what the output should look like. |
| Bundle | new (`src/bundle.sr`) — dependency graph, deterministic order, one output |
| Minify | the compiler's existing minifier (`projectMinify` in `silverc/std/project.sr`) is a **Silver-source** minifier — it does not know JavaScript. A JS-aware minifier is new work. |
| EML → HTML | new (`src/eml.sr`), building on `silverc/std/eml.sr` |
| CSS | served as a static asset; no CSS processing, no preprocessor |

*(decision)* — "the bundler that gets transpiled to javascript (the client side
stuff)" is Silver. Everything in this pipeline is Silver code.

*(proposal)* — the bundle output must be **deterministic**: same inputs ⇒
byte-identical bundle, so the cache (§9) stays valid and diffs stay readable.
*(correction)* — this mirrors `NOT_CAUSING_ISSUES.md` invariant **NCI-12**
("output depends only on inputs"); `PARITY.md` does **not** contain that rule —
it holds the portable-core parity contract (three engines, same observable
semantics). Determinism of a bundle is therefore a **new** rule for Tarantula
and has to be written down as one.

---

## 14. Repo constraints that apply to this project

*(decision — from `AGENTS.md`, `FORBIDDEN.md`, `OBSOLESCENCE.md`)* — this
project lives inside the Silver repo and inherits its rules.

| Rule | Concretely |
|---|---|
| Implementation order | `silverc-rs/` → `silverc/` → `silveri/`. A feature needing compiler support lands in `silverc-rs/` first, then `silverc/`, then `silveri/` — never Silver-source-only with the compiler left behind. |
| Three-way parity | Any change to language surface must land equivalently in all three implementations (`PARITY.md`). |
| No interop in the core | `silverc-rs/`, `silverc/`, `silveri/` never gain web-specific or foreign-language surface. |
| No C/C++ source, no shells | No `.c/.cpp/.h`, no `.ps1/.bat/.sh`; OS features through direct DLL/`.so` exports only. |
| No duplicated projects | One home per module; a std module is used, never vendored into `tarantula/src/`. |
| Layout | Binaries → `tarantula/build/`; test output → `tarantula/tests/output/`; nothing loose at the repo root. |
| Tests | Descriptive names, no `test_`/`tNN_` prefixes (`AGENTS.md` naming rules); root `tests/` stays the language-wide corpus. |
| Commits | One commit per logical change, in `tarantula/`'s own git repo; source files only (docs and test files do not trigger commits). |
| Docs | A new public surface (dialect keyword, module, route API) gets a `tarantula/docs/` page in the same change (`STANDARDS.md` §8). |
| Style | `i++` over `i = i + 1`; one `==` for string equality; no prefixed builtin clones; casts over helper functions. |

*(decision)* — "document specific Tarantula Silver features (silver web server
dialect) in tarantula docs". So `tarantula/docs/` holds the dialect reference:
one page per feature, in the `DOCS/` style — what it is, exact syntax, worked
example, rules and edge cases. The reference must be written as the dialect
actually behaves, never as it was meant to behave.

---

## 15. Implementation order

*(proposal)* — the order a first implementation should follow, smallest slice
first, each slice ending with a runnable server:

1. **Config + static serving.** Read the site file, serve the public folder,
   serve `.eml` → HTML, correct MIME types. No routes yet. *Proves: HTTP
   listener, path mapping, cache.*
2. **Routing + handlers.** Route table, method matching, handler invocation,
   response codes, error handling. *Proves: the server dialect's core.*
3. **Server-side caching.** Compile handlers into the cached tier, invalidate
   by mtime + FNV-1, interpret per request. *Proves: "interpreter 2 in one".*
4. **State + sessions.** `state` lowering, session store, cookie handling,
   CSRF. *Proves: the dialect's state model.*
5. **Client dialect.** Silver → JavaScript → bundle → minify → serve.
6. **Components.** `.eml` component markup + `logic` behaviour + bundle graph.
7. **Security pass.** TLS, headers, secrets, input bounds, path containment.

*(decision)* — the dialect front-end choice (see §16) decides where steps 3–6
live, so it is the first decision to make.

---

## 16. Open decisions — need owner approval

Each item below is either something the notes explicitly asked for proposals on,
or a point where the notes are ambiguous enough that implementing it without
approval risks wasted work.

### 16.1 `state` — alternatives to the spelling *(the owner's explicit request)*

*(decision)* — the spelling is `state int x = 1;`. The owner's request: "come
up with react and php, node, bun alternatives in the docs of tarantula for my
approval".

| Option | Spelling | Reads like | Note |
|---|---|---|---|
| **A — `state`** *(decision, as written)* | `state int x = 1;` | PHP session variables | Plain, one keyword, typed exactly like a normal variable. |
| B — `session` | `session int x = 1;` | ASP.NET session state | Says *where* the state lives, but collides with the session object name. |
| C — `client` | `client int x = 1;` | React `useState` | Says *who* owns it, but "client" is wrong — it is server-side per session. |
| D — `persist` | `persist int x = 1;` | — | Says *how long*, not *whose*. |
| E — `ctx` | `ctx int x = 1;` | — | Shortest, but hides both facts. |

*(proposal)* — keep **A**. It is the shortest spelling that carries both facts
(type + scope) without borrowing another ecosystem's word, and it fits
Silver's "plain words" rule. The alternatives belong in `tarantula/docs/` as a
rejected-options note, which is what the owner asked for.

### 16.2 Where the dialect front-end lives

The server dialect needs `state`, and the client dialect needs to know what is
client-side. Two ways to get there:

| Option | How | Cost |
|---|---|---|
| **A — dialect front-end in Tarantula** *(proposal)* | Tarantula parses the dialect syntax itself and lowers it to **ordinary Silver** (e.g. `state int x` → a slot in the session object), then hands ordinary Silver to `silverc`/`silveri`. The core compilers change not at all. | A new lexer/parser in `tarantula/src/dialect.sr`. Follows the `transpiler/` precedent (a project with its own front-end). Keeps `PARITY.md` intact. |
| B — dialect keywords in the core compiler | `silverc`/`silverc-rs`/`silveri` learn `state` and the client-dialect markers. | Every core compiler changes; `PARITY.md` then requires all three to implement it; the core language grows web-specific surface the notes explicitly forbid ("all silver core projects must never have interop", §3). |

*(proposal)* — **A**. It satisfies the "no web surface in the core" boundary and
keeps the dialect a single project to maintain.

*(open)* — the same choice decides the Silver → JavaScript path (§4.3): if
Tarantula owns a Silver front-end (option A), it can also own the
Silver → JavaScript emitter and the bundler, in one place. That makes A a
single, self-contained piece of work rather than two.

### 16.2b The EML text-content and file-header gaps

*(correction, from §4.4)* — the base EML grammar carries **no text content**
(`EmlNode.text` is always `""`) and **no file header**. The owner's own markup
example needs both:

| Gap | The owner's example needs | Candidate spellings |
|---|---|---|
| Text content | `title { My Title }` to carry the string `My Title` | a quoted-string form, a text marker, a `text = "..."` attribute |
| File header | `import * from my_custom_element;` to be one header line | a header block, an attribute on the root element, a leading comment form |

*(proposal)* — one mechanism for both: **a quoted string inside an element is
its text**, and a quoted string before the first element is a header directive.
One rule, two uses. The full candidate list, and the reasons for and against
each, are in `docs/eml/README.md` (*Open questions*, items 1, 2 and 13).

| Gap | Candidates |
|---|---|
| Text content | A a dedicated `text` element — `title { text("My Title") }` · B a positional string in the attribute list — `title ("My Title")` · **C a quoted child element — `title { "My Title" }`** *(the proposal)* · D a leaf without a trailing `;` is text |
| File header | A a header region before the first element · B the imports are ordinary elements · **C a quoted string before the first element** *(the proposal)* · D the imports live in the site config |

*(open)* — the owner decides the spelling. This one is on the critical path:
without it the owner's own example markup does not parse.

### 16.3 Server-side artifact tier

| Option | Cache holds | Notes |
|---|---|---|
| A — bytecode tier | `.srbc` + record | The server **interprets** bytecode per request — matches "compiles the code to byte code … for jit interpretation by the server" and "interpreter 2 in one". |
| B — object tier | `.o` (COFF/ELF/Mach-O) | Native code, faster, but then the server is a native-code loader rather than an interpreter, and it is per-target. |

*(proposal)* — **A** as the default, with **B** available for hot modules later.
Both tiers already exist; the choice is which one the server drives by default.

### 16.4 Route `type` spelling

*(decision)* — the owner's spelling packs methods with `|`:
`"POST|GET|DELETE"`, and `"*"` means any.

| Option | Spelling |
|---|---|
| **A — packed string** *(decision, as written)* | `"POST\|GET\|DELETE"`, `"*"` |
| B — list | `["POST","GET","DELETE"]` |
| C — one route per method | several route entries sharing a `path` |

*(proposal)* — **B**. `|` is already Silver's bitwise-or operator and a
stringly-typed packed list invites drift; a list maps straight onto a
`requests.types` enum and onto a method-matching loop. The packed form stays
supported as an alias if the owner prefers it.

### 16.5 Site config location

*(open)* — §7: inside the `.srp` manifest, or a separate site file.

*(proposal)* — a separate site file parsed by `tarantula/src/site.sr`, so a
server can serve several sites from one binary and the compilers stay free of
web surface. The build manifest keeps only build facts (`entry`, `sources`,
`type`, `output`).

### 16.6 TLS provider

*(open)* — the platform TLS library per OS (Windows: the platform TLS stack
exports; Linux: the system TLS library export). *(proposal)* — the same
direct-export rule as every other OS feature, decided when the security pass
starts, not before.

### 16.7 What the coverage audit raised

*(proposal)* — the dialect reference was audited against the **official
documentation** of the stack being replaced (§"The comparison set"). The audit
found no missing *feature family* — every family is either documented or
deliberately absent — but it raised the decisions below, which the pages
record as open rather than guessing.

| # | Decision | Raised by | Why it matters |
|---|---|---|---|
| 1 | **The browser target** the client bundle is compiled for | client audit | The bundle is one file; the target decides which syntax it may use. |
| 2 | **The public base path** a site is served under | client audit | A site served from `/app/` needs the bundle and every asset URL rewritten — and the base path is where that rewrite is decided. |
| 3 | **Source maps** for the client bundle | client audit | The emitter has no source-map support today; a debuggable bundle needs one. |
| 4 | **Code splitting** against the one-file rule | client audit | §13.1 says one bundle per page; the replaced stack splits by route. Either the rule bends or the gap is recorded. |
| 5 | **A plugin or loader surface** | client audit | The replaced stack's build step is extensible; Silver's is not. The proposal is deliberately to stay unextensible — but that must be a decision, not an omission. |
| 6 | **A WebSocket route** in the route table | client/server audits | §7.2 has no field for it. |
| 7 | **A worker artifact** — background work and the bundle | client/server audits | Neither the route table nor the bundle has a place for it. |
| 8 | **The expression grammar in markup** | eml audit | The base EML has no expressions; conditionals, loops and helper calls all need one. |
| 9 | **Component property names and their types** | eml audit | The attribute list is the whole of a component's inputs, and every value is a string today. |
| 10 | **`meta` in the dialect vocabulary** | eml audit | The dialect names eight elements; `meta` is not one of them, although the base grammar accepts the name. |
| 11 | **The text/header mechanism** | eml audit | §16.2b — reconciled: the specification now proposes the quoted-child form and lists the candidates; the folder README keeps the full comparison. |
| 12 | **A validating JSON reader** for request bodies | server audit | `json.parse` does not validate — `JsonParser.expect()` advances only on a match and silently does nothing otherwise, so a malformed body parses into a partial value. `jsondocument.parseDocument` is the validating reader and raises `FormatException`. |

---

## 17. Corrections and clarifications applied to the original notes

*(proposal)* — every change made to the owner's original note text, with the
reason, so the owner can veto any of them.

| Original | Change | Why |
|---|---|---|
| `silverc -i --aot --optimized --cache-object` | `--optimize` (not `--optimized`); `-i` → the manifest path; explicit `-o` | The real flag is `--optimize` (`DOCS/250`). |
| `resuts.types.GET` | `requests.types.GET` | Typo; also proposes the canonical module name (§7.2). |
| `script ( src = "abc.ts")` in an EML page | kept, marked as a client-dialect source | A `.ts` client file is not a Silver dialect file — kept only if the client dialect accepts it; flagged in §16. |
| `// comments` inside the config example | comments removed, keys documented in a table | The notes say the comments were "just for explanation to you". |
| "it must beat all of them in performance" | kept as a goal, made into the success bar in §2 | A goal needs a checkable form. |
| "interop is allowed here" | restated: no interop in Silver **source**; a browser running JavaScript and consuming HTML/CSS is a client-platform contract | Keeps the note's intent while staying inside `FORBIDDEN.md` and `OBSOLESCENCE.md`. |
| "silveri, interpreter 2" | restated as: the server interprets cached Silver bytecode | Names the mechanism precisely. |
| cache "in the current folder where the executable is" | pinned to `<exe dir>/cache/<site>/…` | The notes state this twice; §9.1 makes it exact. |
| "fnv1 hash" | pinned to `hash.fnv1(data)` (FNV-1) and the mtime-then-hash check order | `hash.fnv1(data, 1)` is the FNV-1a variant — the distinction matters for a cache key. |
| "similar to php compilation but better and faster" | mapped onto the existing `--cache-bytecode` / `--cache-object` tiers | The repo already has both; inventing a third format would duplicate a home. |
| "one unified universal standard" | restated as the goal in §2 with a capability table | Vague goals produce vague work. |
| "it must work on windows, linux, mac" (top note) vs "windows and linux, with later mac os support but don't implement it yet" (later note) | the **later, more specific** note wins: Windows + Linux now, macOS later and **not implemented yet** | The two notes conflict; the later one is the deliberate scope cut. |

**Corrections this document made to itself** (found while the dialect reference
was being written — see `tarantula/docs/`):

| Claim in an earlier revision | Corrected to | Why |
|---|---|---|
| "reuse `transpiler/src/targets/javascript.sr`, which already transpiles Silver to JavaScript" | the emitter exists; **its front-end does not parse Silver** — so a Silver → JS path is new work (§4.3, §16.2) | `transpiler/src/core/parser.sr` parses `fn`/`let`/`for (x in xs)`, not Silver. Verified by reading the parser. |
| "This mirrors `PARITY.md`'s 'output depends only on inputs' rule" | the rule lives in `NOT_CAUSING_ISSUES.md` **NCI-12**; `PARITY.md` holds the three-engine parity contract (§13.1) | `PARITY.md` says three engines must *agree*, not that an artifact must be byte-stable. Bundle determinism is a **new** rule. |
| the EML examples (`title { My Title }`, `import * from …;`) | flagged as needing **text content** and a **file header** — the base grammar has neither (§4.4, §16.2b) | `EmlNode.text` is always `""`; `title { My Title }` parses as two stray elements today. |
| "reuse the compiler's existing minifier (the one used for `.qs` bundles)" | the existing `projectMinify` is a **Silver-source** minifier — a JS-aware minifier is new work (§13.1) | It does not know JavaScript. |
| "the client dialect reuses … 20 target languages" | dropped | The 20 targets share one front-end that is not a Silver parser. |

---

## 18. Cross-references

| Document | What it governs |
|---|---|
| `AGENTS.md` | Project layout, build/test commands, commit policy, feature order |
| `SPEC.md` | The Silver language itself |
| `DOCS/` | One page per language feature — the language reference |
| `STANDARDS.md` | Code standards every new module must follow |
| `REQUIRED_CODE_STYLE.md` | `i++`, whole-string `==` checks |
| `FORBIDDEN.md` | No C/C++, no shells, no interop, no "script" wording, one home per module |
| `OBSOLESCENCE.md` | Replace other languages; never interoperate with them |
| `PARITY.md` | Three-way implementation parity contract |
| `MEMORY.md`, `MEMORY_ISSUES_FIXES_REGRESSION.md`, `memory safety/*` | Memory-safety rules for any code written in this project |
| `SILVER_REASON_OF_EXISTENCE.md` | Layering: private terse guts, public full-word wrappers |
| `EML.md` | The EML markup language Tarantula extends |
| `OVERHAUL.md` | Compiler flags, cache tiers, threading contract |
| `NOT_CAUSING_ISSUES.md` | Normative machine-safety and security contract |
| `THREAD_SAFETY.md` | Threading rules for the server's concurrency |
| `silverc/std/http_server.sr`, `cookies.sr`, `crypto.sr`, `mime.sr`, `eml.sr`, `html.sr`, `json.sr`, `hash.sr` | The std modules this project builds on |
| `transpiler/src/targets/javascript.sr` | The JavaScript **emitter** — the reference for the client dialect's output shape. Its front-end is not a Silver parser (§4.3) |
| `tarantula/docs/` | The dialect reference — written; see §19 |

---

## 19. Where the dialect reference goes

*(decision)* — "document specific Tarantula Silver features (silver web server
dialect) in tarantula docs".

`tarantula/docs/` holds one page per dialect feature, in the `DOCS/` style:
what it is, the exact syntax, a worked example, the rules and the edge cases —
each page documenting **Silver** with the equivalent in **the stack being
replaced** for comparison (the comparison set above), each API item labelled
**EXISTING**, **PROPOSED** or **OPEN**.

**Layout — four folders, one per dialect, one page per feature**, in the same
shape as `DOCS/`: the same example shown in every language, comparisons first
and **Silver last**, with the deepest detail. Each folder's `README.md` carries
the index, the **"Coming from the replaced stack"** migration table — *"if you
know this from X, the Tarantula spelling is Y, and the difference is Z"* — the
shared **"Rules and edge cases"** table, and that dialect's open questions.

| Folder | Pages | Covers |
|---|---|---|
| `docs/core/` | 30 + `README.md` | The Silver the dialects are written in — variables, functions, classes, visibility, modules, enums, structs, tuples, arrays, dictionaries, control flow, match, operators, nullability, errors, strings, interpolation, built-ins, plus the standard-library surfaces a web project needs (type narrowing, conversions, math, dates, regex, JSON, encoding and hashing, callbacks, events, async, threads, and the OS regions and the preprocessor). Core Silver is real; every claim is verified against the repo. |
| `docs/server/` | 36 + `README.md` | A handler file, the request and response objects, routing, the site configuration, `state`, sessions and cookies, errors and status codes, server lifecycle and concurrency, **the nginx / Apache configuration equivalents**, security rules, plus middleware, route parameters, query/form/multipart parsing, JSON bodies, headers, content negotiation, uploads, static files, conditional requests, ranges, WebSockets, SSE, HTTP/2, graceful shutdown, health checks, rate limiting, CORS, security headers, request ids, metrics, env and config layering, file watching, background work, and upstream groups. |
| `docs/client/` | 46 + `README.md` | What is transpilable and what is not, a client module, the Silver → JavaScript mapping, the browser API, events and callbacks, the bundle, referencing client code, plus the React feature set (state, effects, memo, refs, context, custom hooks, lists and keys, controlled inputs, error boundaries, server rendering), the browser platform (finding elements, nodes, attributes, classes and styles, text, events, forms, fetching, storage, history, timers, observers, WebSockets, workers, focus and clipboard, URLs, scrolling), and the build tooling (module graph, tree shaking, source maps, assets, env vars, base paths, dev server, plugins, externals, targets, content hashing). |
| `docs/eml/` | 38 + `README.md` | The base EML language, attribute values, the EML API, the dialect elements, components, pages, server-side blocks, client-side blocks, the emitted HTML, serving and URLs, plus text content, escaping and entities, boolean attributes, classes and ids, data attributes, accessibility, head metadata, resource links, script inclusion, semantic elements, forms, tables, media, SVG, embedded content, templates and slots, custom elements and shadow DOM, conditionals, loops, partials, layout inheritance, component properties, children and slots, helpers, output buffering, template caching, fragments, and the file header. |

`docs/README.md` is the index over the four folders and states the page
anatomy and the comparison set.

**Coverage audit (2026-11)** — each folder was audited against the **official
documentation** of the stack being replaced. Every feature family is either
documented or deliberately absent; no family was left uncovered.

| Folder | Families audited | Covered | Deliberately absent | Out of scope |
|---|---|---|---|---|
| `core/` | 62 | 31 | 25 | 6 |
| `server/` | 46 | 38 | 4 | 4 |
| `client/` | 59 | 47 | 10 | 2 |
| `eml/` | 54 | 38 | 12 | 4 |

The **"Not covered — and why"** table in each folder's `README.md` lists every
deliberate absence and every gap, so a missing feature is visible rather than
silent. The decisions the audit raised are in §16.7.

**Still to write** (the operating manual, once the decisions in §16 are made):

| Page | Covers |
|---|---|
| `docs/05. build and run.md` | The build command, the cache folder, running the server, TLS |
| `docs/06. security.md` | The security contract as it applies to a running site |
| `docs/07. deployment.md` | Shipping a site: config, assets, cache, the reference server |
