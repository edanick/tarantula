# Owner decisions applied

The owner settled these on 2026-11-23. They supersede the proposals in
`tarantula/SPEC.md` §16 for the questions named below.

| SPEC item | Decision | Where it is implemented |
|---|---|---|
| §16.5 — site config location | **Inside the `.srp` manifest.** A site's build manifest and its configuration are one file. | `src/config.sr`, `src/site.sr`; the demo site is `tests/site/main.srp` |
| §16.2b — EML text and header | **Bare text:** `title { My Title }`. A bare name in a block that is not followed by `(`, `{`, `;` or `,` is text on the parent, not a child element. The import header keeps the owner's spelling `import * from name;`. | `src/eml_markup.sr` |
| §16.4 — route `type` | **Packed string plus list alias.** `"POST|GET|DELETE"` and `"*"` work as written; `["POST","GET"]` resolves to the same method set. | `src/site.sr` → `routeConfig.fromNode` |

Everything else in §16 stays open and unimplemented. In particular: the
dialect front-end, the `state` keyword, the client dialect, the bytecode tier,
TLS, and the rest of the features in §11 are **not** part of this first slice.
The session store, session cookie and per-session CSRF token are implemented
in `src/session.sr` as a prerequisite for the later `state` keyword; they are
**not** a `state` implementation.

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
  sets. The three test binaries pin their own order; see the comment in
  `tests/all_tests.sr`.
- **Session ids are drawn one byte at a time.** On Windows,
  `crypto.randomBytes(n)` fills `n` real bytes, but a Silver `byte[]` slot is
  8 bytes wide, so `encoding.hexEncodeBytes` over the whole array sees only
  `ceil(n/8)` random bytes. `src/session.sr` calls `crypto.randomBytes(1)`
  repeatedly and hex-encodes each 1-byte array instead — verified to give 16
  independent random bytes on both core compilers. Without this workaround a
  128-bit id had only 16 bits of entropy.
- **Session cookie policy:** `HttpOnly` + `SameSite=Lax`, issued only when a
  session is first created; `Path=/`. `Secure` is left off while the server
  serves local HTTP. Expiry uses `time.now()` (platform monotonic clock) and
  defaults to 30 minutes.
