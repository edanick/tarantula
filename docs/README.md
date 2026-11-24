# Tarantula reference

> The dialect reference for **Tarantula** — the web server written in Silver.
> Four folders, one per dialect, one page per feature, in the same shape as
> `DOCS/`: the same example shown in every language, with Silver last and
> deepest.

| Folder | The dialect | Status |
|---|---|---|
| [`core/`](<core/README.md>) | **Core Silver** — the language the dialects are written in | EXISTING — every claim verified against the repo |
| [`server/`](<server/README.md>) | **Server dialect** — request/response, routing, `state`, sessions | MIXED — the slices listed in the folder README are IMPLEMENTED; the rest stays PROPOSED |
| [`client/`](<client/README.md>) | **Client dialect** — Silver transpiled to JavaScript for the browser | IMPLEMENTED as a bounded translator and bundle; the wider browser API stays PROPOSED |
| [`eml/`](<eml/README.md>) | **EML markup dialect** — `.eml` → HTML, with components | MIXED — the base EML is EXISTING and the implemented dialect slices are IMPLEMENTED; conditionals, loops, slots and form controls stay PROPOSED |

---

## How a page reads

Every page is **one feature**. It shows **the same example** in every language,
comparisons first and Silver last — the `DOCS/` house order:

```markdown
# <Feature title>

**Status:** EXISTING / IMPLEMENTED / PROPOSED / OPEN — one line

<one line: what the feature is>

## TypeScript
```typescript
<the SAME example>
```

## JavaScript
```javascript
<the SAME example>
```

## PHP
```php
<the SAME example>
```

## C#
```csharp
<the SAME example>
```

## Silver

<optional prose: the rule in plain words>

```silver
<the SAME example>
```

### <finer point>
- rule bullets
```

A page may end with a `## Rules` or `## Notes` section. Each folder's
`README.md` carries the folder index, the **"Coming from the replaced stack"**
migration table, the shared **"Rules and edge cases"** table, and the open
questions that belong to that dialect.

## The comparison set

Comparisons are against **the stack Tarantula replaces** — never against a
language nobody here is migrating from:

| Topic | Compared against |
|---|---|
| Language syntax, types, control flow | TypeScript, JavaScript, PHP, C# |
| Server framework: routing, handlers, middleware | Node + Express, Bun, PHP, ASP.NET Core |
| Client framework: components, state | React, plain JavaScript |
| Markup and templates | plain HTML, PHP templates, React JSX |
| Client build tooling: bundling, transpiling, minifying | webpack, Vite, Rollup, esbuild |
| Server configuration: TLS, static files, MIME, cache headers, compression, proxying, rewrites, virtual hosts, logging | nginx (`nginx.conf`), Apache (`httpd.conf`, `.htaccess`) |

A construct with no counterpart in that set is stated as such — *"no
counterpart; this is a Silver-only capability"* — rather than reaching for
another language.

## The labels

Every API item carries one:

| Label | Meaning |
|---|---|
| **EXISTING** | Real today outside `tarantula/src` — core Silver, std, or a named existing project module. |
| **IMPLEMENTED** | Real today in `tarantula/src` — possibly a deliberately bounded slice. |
| **PROPOSED** | Introduced by `tarantula/SPEC.md`, not implemented. |
| **OPEN** | A spelling or shape the owner still has to approve (`SPEC.md` §16). |

## House rules

- No foreign-language name inside a `silver` or `eml` block — not in a
  comment, not in a string, not in an identifier. Comparison blocks name their
  language only through their fence tag.
- Silver code follows `REQUIRED_CODE_STYLE.md` and `STANDARDS.md`: `i++` never
  `i = i + 1`; whole-string `==`; casts `(T)x` over helper functions; method
  form `value.method(...)` over free-function form.
- The pages describe what the code **does**, never what it was meant to do
  (`STANDARDS.md` §8).

## The specification

`tarantula/SPEC.md` is the source of truth for the design: the four dialects,
the site configuration, the caching model, the security contract, the build
command, and the open decisions the owner still has to make. The pages here
document the language the specification defines.

## Still to write

`05. build and run.md` is now written and current; the other two below are still unwritten.

| Page | Covers |
|---|---|
| `05. build and run.md` | The build command, the cache folder, running the server, TLS |
| `06. security.md` | The security contract as it applies to a running site |
| `07. deployment.md` | Shipping a site: config, assets, cache, the reference server |
