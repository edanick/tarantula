# Client dialect — the folder

**Status:** MIXED — **IMPLEMENTED** in `tarantula/src/client.sr` as a bounded Silver -> JavaScript translator with an exact line subset; it caches, concatenates, minifies and serves one bundle, and folds in component `logic` paths discovered from `.eml` pages by `src/components.sr`. The full dialect, browser API, source maps, code splitting and the separate `transpiler/` front-end stay **PROPOSED**. See [03. silver to JavaScript mapping](<03. silver to javascript mapping.md#actual-implemented-mapping-srcclientsr>) and [06. the bundle](<06. the bundle.md#what-actually-ships>).

The client dialect is **Silver source that compiles to JavaScript**. A client module is an ordinary Silver file; Tarantula transpiles it, bundles it with the other client modules the page needs, minifies the result and serves **one** JavaScript file to the browser (`tarantula/SPEC.md` §4.3, §13).

The dialect is **additive**, like the server dialect: a `.sr` file that uses no dialect feature is ordinary Silver and compiles with `silverc` unchanged (`tarantula/SPEC.md` §4).

The Silver **underneath** the dialect is real and is documented in the [core folder](<../core/README.md>) — a dialect is an additive layer over exactly that language, so these pages never re-document core Silver, they link to it. The implemented translator in `src/client.sr` owns its own bounded front-end and does **not** reuse `transpiler/src/targets/javascript.sr`; that emitter and its non-Silver front-end are described below as design context. The browser API and the page wiring are still proposed or open.

Every API item below carries one of four labels. **EXISTING** — real today outside `tarantula/src`, with the file and exact member named. **IMPLEMENTED** — real today in `tarantula/src` (possibly a bounded slice). **PROPOSED** — introduced by the Tarantula specification, not implemented. **OPEN** — a spelling or shape the owner still has to approve (`tarantula/SPEC.md` §16). A label is never a guess: an EXISTING row names the source file and the member, and every EXISTING row was read out of this repository while these pages were written.

> **Read the gap first.** The JavaScript backend is a real code generator, but the front-end that feeds it is not a Silver parser: `transpiler/src/core/parser.sr` parses a dialect that is not Silver — `fn name(...)`, `let x = ...;`, `for (x in xs)`, `import name;` — and its own README lists the accepted forms the same way (`transpiler/README.md`, *Silver Syntax Supported*). Every "the backend today" column means **the emitter**, and every "needs work" row means the emitter is fine but the front-end, the bundler, or the dialect front-end is missing. The full warning is on [01. what is transpilable](<01. what is transpilable.md>).

This folder is the **client dialect** part of the Tarantula dialect reference, split the way `DOCS/` splits the language reference — **one page per feature** — and re-framed against the stack Tarantula replaces. Every page shows the same example in **TypeScript**, **JavaScript**, **PHP** and **C#** first, and in **Silver** last, so a reader coming from that stack sees the migration path and not only the syntax. The comparison set is fixed by `tarantula/SPEC.md` §"The comparison set": *language syntax, types, control flow* are compared against TypeScript, JavaScript, PHP and C#, and *client framework: components, state* against React and plain JavaScript — which is why the React idiom appears beside the plain one on the browser-API and events pages.

The sibling folders are [core](../core/README.md) — the Silver the dialects are written in — and [server](../server/README.md) — the other half of the split. The EML markup dialect has its own folder, [eml](../eml/README.md).

**This folder was audited against the official documentation** of the client stack Tarantula replaces: React (`react.dev/reference/react`, `react.dev/reference/react-dom`, `react.dev/learn`), the MDN Web APIs (`developer.mozilla.org/en-US/docs/Web/API`), webpack (`webpack.js.org/concepts/`, `webpack.js.org/configuration/`), Vite (`vite.dev/config/`, `vite.dev/guide/`), Rollup (`rollupjs.org/configuration-options/`) and esbuild (`esbuild.github.io/api/`). Every feature family in those sources was decided one by one — covered, missing, not applicable, or out of scope — and the two sections at the end of this file carry the result: **Coverage against the replaced stack** and **Not covered — and why**.

## The two dialects

The two dialects are the two sides of one split — the same language, two runtimes, one file each.

| Concern | Server dialect | Client dialect |
|---|---|---|
| Where the code runs | The server process, once per request | The browser, after the page loads |
| What a file is | A route handler, bound by the route table | A client module, referenced by a page or by a component's `logic` attribute |
| What the compiler produces | Cached Silver bytecode, interpreted per request | JavaScript, bundled and minified into one served file |
| Entry point | `public void handle()` — the route handler | Any exported function; there is no fixed entry name |
| The request | `request` — the in-flight request | **Does not exist.** There is no request in the browser |
| The response | `response` — the outgoing response | **Does not exist.** The browser writes to the DOM |
| Per-session state | `state int x = 1;` — a server-side slot, one per session | **Does not exist.** It is a compile error in the client dialect (`tarantula/SPEC.md` §8) |
| Where state lives | On the server, in the session store | **In the browser.** A client value lives in the page, and the server cannot trust it |
| Secrets | May live in the server process | **Must never appear in the bundle.** A secret that reaches the browser is a published secret |
| File extension | `.sr` | `.sr` — the same extension, the same language |
| What the other side gets | HTML | One minified `.js` file |

**The client's counterpart of `state` does not exist.** This is the single most important difference between the two dialects, and it is not a gap to be filled later — it is the design. `state` is a *per-session, server-side* slot: it lives in the server's session store, it is keyed by the session id in a cookie, and two sessions never see each other's values (`tarantula/SPEC.md` §8). A browser tab has no session, no session store, and no trustworthy identity. Client state lives where client code lives: in the page. A value the browser owns is a value the server treats as **input**, not as state — the same treatment every request value gets in the server dialect (see [11. security rules for handler code](<../server/11. security rules for handler code.md>)).

## The files

| Page | Covers |
|---|---|
| [01. what is transpilable](<01. what is transpilable.md>) | The transpilable table and the server-only table: what a client module may contain, what is a compile error, and what the emitter really does today. |
| [02. a client module](<02. a client module.md>) | The client module shape, what the emitter emits, what the bundler adds on top. |
| [03. silver to javascript mapping](<03. silver to javascript mapping.md>) | The type table, and how modules, classes, `match`, callbacks, interpolation, casts, naming and operators map. |
| [04. the browser api](<04. the browser api.md>) | OPEN: the shape the dialect needs, a proposed Silver spelling for each need, the questions it waits on, and talking to the server. |
| [05. events and callbacks](<05. events and callbacks.md>) | How a handler is attached, what a zero-argument callback type means for an event payload, and the spelling of an event name. |
| [06. the bundle](<06. the bundle.md>) | The pipeline, what is inside it, determinism, cache invalidation, the minifier to follow, and how bundlers compare. |
| [07. referencing client code](<07. referencing client code.md>) | The `script ( src = "…" )` forms, the asset path rules they obey, and the bundle's URL. |
| [08. client state](<08. client state.md>) | Where a page's data lives: `useState`, `useReducer`, and the field that replaces them. |
| [09. effects and the page lifecycle](<09. effects and the page lifecycle.md>) | Running code when the page loads, and undoing it: `useEffect`, `useLayoutEffect`. |
| [10. memo and derived values](<10. memo and derived values.md>) | `useMemo`, `useCallback`, `memo`, and the array builtins that replace them. |
| [11. refs and element handles](<11. refs and element handles.md>) | `useRef`, `useImperativeHandle`, and the nullable element handle. |
| [12. context and shared state](<12. context and shared state.md>) | `useContext`, `useSyncExternalStore`, and the object that replaces them. |
| [13. custom hooks](<13. custom hooks.md>) | Reusable client logic, and what happens to the rules of hooks. |
| [14. lists and keys](<14. lists and keys.md>) | Writing a list into the page, and what a `key` is for. |
| [15. controlled and uncontrolled inputs](<15. controlled and uncontrolled inputs.md>) | Whether the program owns an input's value, or the user does. |
| [16. error boundaries and suspense](<16. error boundaries and suspense.md>) | Catching a failure, and the gap the emitter has with exceptions. |
| [17. server rendering and hydration](<17. server rendering and hydration.md>) | The page the server writes, and the client that takes it over. |
| [18. finding elements](<18. finding elements.md>) | `querySelector`, `querySelectorAll`, `closest`, `matches`. |
| [19. creating and removing nodes](<19. creating and removing nodes.md>) | `createElement`, `appendChild`, `remove`. |
| [20. attributes and dataset](<20. attributes and dataset.md>) | `getAttribute`, `setAttribute`, and the `data-` view of the same names. |
| [21. class lists and styles](<21. class lists and styles.md>) | `classList`, inline styles, and the computed style. |
| [22. text content and markup](<22. text content and markup.md>) | `textContent` against `innerHTML`, and the rule that matters. |
| [23. event listeners and delegation](<23. event listeners and delegation.md>) | `addEventListener` and its four options, delegation, custom events. |
| [24. forms and form data](<24. forms and form data.md>) | `FormData`, and the two halves of a form. |
| [25. fetching the server](<25. fetching the server.md>) | `fetch`, and the question of how an answer reaches a Silver caller. |
| [26. storage and cookies](<26. storage and cookies.md>) | `localStorage`, `sessionStorage`, and the cookie that is not storage. |
| [27. history and routing](<27. history and routing.md>) | `pushState`, `popstate`, and the two halves of a route. |
| [28. timers and animation frames](<28. timers and animation frames.md>) | `setTimeout`, `setInterval`, `requestAnimationFrame`. |
| [29. observers](<29. observers.md>) | Mutation, intersection and resize observers. |
| [30. websockets](<30. websockets.md>) | `WebSocket`, and the server route it would need. |
| [31. workers and service workers](<31. workers and service workers.md>) | `Worker`, `ServiceWorker`, and the second artefact a worker is. |
| [32. focus, selection and the clipboard](<32. focus, selection and the clipboard.md>) | `focus`, `select`, and the permission-gated clipboard. |
| [33. urls and query strings](<33. urls and query strings.md>) | `URL`, `URLSearchParams`, and the address as input. |
| [34. scrolling and media queries](<34. scrolling and media queries.md>) | `scrollIntoView`, `matchMedia`, and the geometry. |
| [35. page lifecycle events](<35. page lifecycle events.md>) | `visibilitychange`, `beforeunload`, and the rest of the page's own events. |
| [36. the module graph and code splitting](<36. the module graph and code splitting.md>) | The graph the bundler walks, and the entry points. |
| [37. tree shaking and minification](<37. tree shaking and minification.md>) | Dropping the unused, squeezing the rest, and the minifier decision. |
| [38. source maps](<38. source maps.md>) | The map from the bundle back to the Silver. |
| [39. assets and static files](<39. assets and static files.md>) | Images, fonts and stylesheets, and the public folder. |
| [40. environment variables and define](<40. environment variables and define.md>) | `define`, the `VITE_` prefix, and Silver's `const`. |
| [41. public path and base paths](<41. public path and base paths.md>) | `publicPath`, `base`, and the prefix every asset URL carries. |
| [42. the dev server and hot reload](<42. the dev server and hot reload.md>) | The dev server, and why Tarantula's server is one. |
| [43. plugins and loaders](<43. plugins and loaders.md>) | The hooks a build does not have, and why. |
| [44. externals](<44. externals.md>) | What the bundle does not carry, and the host it leaves to. |
| [45. browser targets and compatibility](<45. browser targets and compatibility.md>) | How old a browser the bundle has to run in. |
| [46. content hashing and cache headers](<46. content hashing and cache headers.md>) | FNV-1, the content-hashed name, and the open bundle URL. |

## Coming from the replaced stack

The same constructs under the names the replaced stack uses. The middle column is the Silver spelling; the last column is what changes when you come from that stack.

| If you know this from | The Silver spelling is | The difference is |
|---|---|---|
| React `function Counter(props) { … }` | a client module: `mod export counter;` with exported functions | a Silver module is a file, not a component — there is no component tree and no render pass |
| React `props.count` | a named, typed parameter: `public void increment(int amount)` | there is no props object; the arguments *are* the parameters |
| React `useState(0)` and `setCount(n)` | a mutable binding in the client module: `int mut count = 0;` then `count++` | the value lives in the module, not in a component instance, and nothing re-renders — the client writes to the page |
| React JSX `<button onClick={handler}>{count}</button>` | `el.setText("42")` and `el.on("click", handler)` | markup is markup and behaviour is a Silver call — there is no JSX and no virtual DOM |
| React `useEffect(() => { … }, [])` | a module function the page's script calls once | there is no render cycle, so there is nothing to schedule an effect against |
| plain JavaScript `document.querySelector("#total")` | `dom.query("#total")` | PROPOSED; the call returns a nullable handle, so every call site must test it |
| plain JavaScript `el.textContent = "42"` | `el.setText("42")` | one Silver call replaces the property write |
| plain JavaScript `el.addEventListener("click", handler)` | `el.on("click", handler)` | the Silver handler is `void ()` — it takes no event object |
| React `onClick={handler}` | the same `el.on("click", handler)` | the replaced stack delivers the event to the handler; the Silver handler reads the payload from the element |
| webpack `entry: './src/main.tsx'` and `output.filename` | the `bundle.entry` list and the `bundle.output` key of the site file | the entry and the output are data values, not plugin callbacks |
| Vite `build.minify` and the dev server | the `bundle.minify` key; Tarantula's own server is the dev server | the minifier must know a JavaScript template literal — `projectMinify` does not |
| TypeScript `function add(a: number, b: number): number` | `int add(int a, int b)` | the type comes first, and the width is spelled out |
| TypeScript `const x: number = 5` and `let counter = 0` | `int x = 5;` and `int mut counter = 0;` | a Silver binding is immutable unless it says `mut` |
| TypeScript `` `total: ${count}` `` | `$"total: {count}"` | the interpolation literal has no emitter yet — the front-end must lower it into a `+` chain |
| the transpile step (`tsc`, `babel`) | Tarantula's own Silver-to-JavaScript emitter | the emitter exists, but its front-end does not parse Silver — the dialect needs a front-end of its own |

## Rules and edge cases

The table other agents rely on. Every row was verified against this repository while these pages were written; the feature that owns a row repeats it on its own page.

| Situation | Rule | Why it matters |
|---|---|---|
| A `.sr` file that uses no client-dialect feature | It is ordinary Silver and compiles with `silverc` unchanged | The dialect is additive (`tarantula/SPEC.md` §4) |
| `state` in a client module | A compile error | It is a per-session server-side slot; there is no session in the browser |
| A client module that imports a server module | A compile error | A server module reaches for `request`, `response`, `state`, `fs`, `net` or `threads`, none of which run in a browser |
| `crypto` in a client module | A compile error, and a loud one | A secret in the bundle is a published secret |
| `printline` in a client module | Maps to a console call (PROPOSED) | The emitter already emits `console.log(x)` for it |
| `print` in a client module | A compile error | Its emitter mapping is `process.stdout.write(...)`, a host-runtime call |
| A module-level binding | Becomes an upper-snake-case `const` in the bundle | The emitter's `emitGlobal`; a page that reads a global reads it under that name |
| Two modules that declare the same function name | They must not collide | The emitter's output is flat; the bundler gives each module its own scope |
| A user method named `add` or `append` | The emitter rewrites the call to `.push(...)` | `callExpr` maps `add`/`append` to `push` for **any** receiver, including a user class. Name the method something else, or the emitter must distinguish an array from a user object |
| A `match` with a binding, a guard or an enum pattern | The pattern does not match | The emitter compares the subject with `===` against an emitted expression; only literals work |
| A `match` with no matching arm | Yields `null` | The emitter's fallback is `return null;` — it is not a distinct wildcard arm |
| A string concatenation of two string variables | Stays a plain `+`, not a template literal | `isStringy` recognises literals and `.toString()` calls, not variables |
| A cast `(T)x` | Has no JavaScript form of its own | There is no cast node; the front-end must lower a cast to the call form the emitter recognises |
| `int64` above 2^53 | Not exact in the browser | The emitter emits a plain `number`, never a `BigInt` |
| A `char` outside the basic plane | Not one JavaScript unit | A char becomes a one-character string |
| `try` / `catch` / `throw` | Not emitted | An unsupported statement becomes a warning plus `// unsupported statement;` |
| A client class that extends another | The base class is dropped | `emitClass` reads neither `base_class` nor `interfaces` |
| A module with a `main` function | The emitter appends `main();` at the end of the file | The module then runs at load time in the browser |
| The same page requested twice | The same bundle bytes | Determinism (`tarantula/SPEC.md` §13) |
| A client source touched but not changed | The bundle is **not** rebuilt | The FNV-1 hash matches (`tarantula/SPEC.md` §9.2) |
| A client source changed | The bundle is rebuilt and the cache record rewritten | The FNV-1 hash differs |
| A `//` inside a template literal | Dropped by the existing minifier | `projectMinify` is a Silver-source minifier and does not know backticks |
| A `.js` file referenced by `src` | Served as-is, outside the bundle | It is not Silver; Tarantula does not touch it |
| A client `.sr` module referenced by `src` | Never served as a file | `.sr` files are not served by default (`tarantula/SPEC.md` §6) |

## Open questions

Every item here needs an owner decision. The first four are questions this dialect raises that the specification does not settle; item 5 is a question the specification itself flags (§17); the rest are the ones the gap between the existing backend and the dialect creates.

| # | Question | The options | What the decision changes |
|---|---|---|---|
| 1 | **The browser API's naming and shape.** The specification defines no DOM surface at all. | A Silver module in the bundle with plain-word methods *(proposal)* · B built-ins the emitter emits calls to · C a hybrid: a module for the DOM, built-ins for the host calls | The whole public surface of the client dialect. It also decides whether the bundle carries a runtime |
| 2 | **Sync or async.** Element access is synchronous; calling the server is not, and Silver has no `async`, no `await` and no task type. | A callback parameter *(the core Silver shape)* · B a promise-like Silver value with a `then` method · C the dialect bans the asynchronous operations | Whether the client dialect can talk to the server at all, and whether it needs a core-language concept |
| 3 | **The event payload.** A `void ()` handler has no parameter, so it cannot receive the event. | A the handler reads the payload from the element *(proposal)* · B the core language gains a one-argument function type `void (object)` · C the handle remembers the last event | Option B is a **core** language change: it lands in `silverc-rs/`, then `silverc/`, then `silveri/` (`AGENTS.md` feature order) and `PARITY.md` applies |
| 4 | **The event name spelling.** | A a plain string `"click"` · B an `events` module with an enum, the way the server dialect uses `requests.types` *(proposal)* | Whether a typo in an event name is a compile error or a runtime no-op |
| 5 | **A `.ts` client file.** The owner's notes put `script ( src = "abc.ts")` in a page; the client dialect source is Silver. | A refuse `.ts` *(proposal)* · B accept it and convert it with the existing reverse parser, `transpiler/src/reverse/typescript.sr` | Whether the client dialect is Silver-only, and whether the TypeScript round trip is allowed in a build |
| 6 | **The bundle's URL.** | A a stable name, `app.js` · B a content-hashed name, `app.8f3a2c1b.js` | The page's markup, the cache headers, and the cycle between the page and the bundle |
| 7 | **An inline `script () { }` block.** Its contents are client Silver, so they must be transpiled — but into what? | A inline in the HTML, as its own script element · B folded into the bundle | Whether the page and the bundle are two artifacts or one, and whether the cache invalidates them together |
| 8 | **The Silver front-end for the JavaScript emitter.** The emitter is real and good; the parser that feeds it parses a dialect that is not Silver (`fn`, `let`, `for (x in xs)`, `import name;`), so it cannot read the Silver this dialect is written in. | A Tarantula parses Silver with its own front-end and feeds the existing emitter · B the transpiler's parser is taught the Silver grammar · C the dialect uses the core compiler's own front-end and a new emitter | The single largest piece of work in the client pipeline, and whether the dialect depends on the transpiler project at all |
| 9 | **The minifier.** `projectMinify` in `silverc/std/project.sr` is a Silver-source minifier and does not know a backtick. | A a JavaScript-aware minifier in Silver *(proposal)* · B the emitter stops emitting template literals · C `projectMinify` gains a backtick rule | Whether the bundle can be minified safely, and whether a compiler-shared function changes for a web concern |
| 10 | **64-bit integers.** The emitter emits a plain `number`. | A `number`, and the dialect documents the 2^53 limit *(proposal)* · B `BigInt`, and the emitter grows a big-integer path | Whether a client can count past 9,007,199,254,740,991 exactly |
| 11 | **The client runtime.** Does the bundle carry a Silver runtime — a DOM shim, a server-call wrapper? | A none: the bundle is the modules and nothing else *(proposal)* · B a small runtime module in the bundle · C a runtime served separately and cached | The bundle's size, and how a page refers to the runtime |
| 12 | **`printline` and `debug`.** | A map them to console calls *(proposal)* · B forbid them and use a dialect-only spelling | Whether a client module stays close to ordinary Silver |
| 13 | **The bundle's exports shape.** How a page or a component reaches a module's names. | A one global object with a module map *(proposal)* · B one global per module · C nothing global: the page's own script calls into a registered entry point | How a page's markup and its script find each other, and whether a name is global or scoped |
| 14 | **Inheritance and operator overloading in the client.** The emitter drops both. | A the dialect bans them client-side *(proposal)* · B the emitter grows them | Whether a client class can extend another, and whether `operator +` means anything in the browser |

## Coverage against the replaced stack

Every feature family in the official documentation of the client stack Tarantula replaces, and what this folder says about it. **Covered** — there is a page for it. **Missing** — there is no page yet. **Not applicable** — Silver deliberately does not have it, and the reason is recorded. **Out of scope** — a third-party ecosystem concern, not a language, framework or browser feature.

### React — <https://react.dev/reference/react>, <https://react.dev/reference/react-dom>, <https://react.dev/learn>

| Feature family | Official documentation | Status | Page |
|---|---|---|---|
| State — `useState`, `useReducer` | <https://react.dev/reference/react/useState> | covered | [08. client state](<08. client state.md>) |
| Effects — `useEffect`, `useLayoutEffect` | <https://react.dev/reference/react/useEffect> | covered | [09. effects and the page lifecycle](<09. effects and the page lifecycle.md>) |
| Memoization — `useMemo`, `useCallback`, `memo` | <https://react.dev/reference/react/useMemo> | covered | [10. memo and derived values](<10. memo and derived values.md>) |
| Refs — `useRef`, `useImperativeHandle` | <https://react.dev/reference/react/useRef> | covered | [11. refs and element handles](<11. refs and element handles.md>) |
| Context — `useContext`, `useSyncExternalStore` | <https://react.dev/reference/react/useContext> | covered | [12. context and shared state](<12. context and shared state.md>) |
| Custom hooks, and the rules of hooks | <https://react.dev/reference/react/hooks> | covered | [13. custom hooks](<13. custom hooks.md>) |
| Lists, keys and reconciliation, `Fragment` | <https://react.dev/learn/rendering-lists> | covered | [14. lists and keys](<14. lists and keys.md>) |
| Props and children, lifting state, derived state, controlled and uncontrolled inputs | <https://react.dev/reference/react-dom/components/input> | covered | [15. controlled and uncontrolled inputs](<15. controlled and uncontrolled inputs.md>) |
| Error boundaries and `Suspense` | <https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary> | covered | [16. error boundaries and suspense](<16. error boundaries and suspense.md>) |
| Server rendering, hydration and hydration errors | <https://react.dev/reference/react-dom/server> | covered | [17. server rendering and hydration](<17. server rendering and hydration.md>) |
| Deferred work — `useTransition`, `useDeferredValue` | <https://react.dev/reference/react/useTransition> | not applicable | No concurrent rendering to prioritise — there is no render pass to interrupt |
| Portals — `createPortal` | <https://react.dev/reference/react-dom/createPortal> | not applicable | No virtual DOM and no component tree; a node is moved with the DOM calls on [19](<19. creating and removing nodes.md>) |
| Composition against inheritance | <https://react.dev/learn/thinking-in-react> | not applicable | A design guideline, not a runtime feature — Silver has classes and inheritance in core Silver, and the emitter drops the base class ([03](<03. silver to javascript mapping.md>)) |
| `useId`, `useDebugValue` | <https://react.dev/reference/react/useId> | not applicable | Tools for React's own accessibility wiring and developer tooling |
| `useOptimistic`, `useActionState`, `useEffectEvent`, `useInsertionEffect` | <https://react.dev/reference/react/hooks> | not applicable | Form-action and compiler-facing hooks, with no counterpart in a dialect that has no render pass |
| Developer tooling — React Developer Tools, the ESLint plugin for the rules of hooks | <https://react.dev/reference/eslint-plugin-react-hooks> | out of scope | Developer tooling for the replaced framework, not a language, framework or browser feature |

### DOM and browser APIs — <https://developer.mozilla.org/en-US/docs/Web/API>

| Feature family | Official documentation | Status | Page |
|---|---|---|---|
| Querying and traversing — `querySelector`, `querySelectorAll`, `closest`, `matches` | <https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector> | covered | [18. finding elements](<18. finding elements.md>) |
| Creating and removing nodes | <https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild> | covered | [19. creating and removing nodes](<19. creating and removing nodes.md>) |
| Attributes and `dataset` | <https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttribute> | covered | [20. attributes and dataset](<20. attributes and dataset.md>) |
| Class lists | <https://developer.mozilla.org/en-US/docs/Web/API/DOMTokenList> | covered | [21. class lists and styles](<21. class lists and styles.md>) |
| Styles — the inline style map and the computed style | <https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleDeclaration> | covered | [21. class lists and styles](<21. class lists and styles.md>) |
| The CSSOM — reading and writing rules inside a stylesheet | <https://developer.mozilla.org/en-US/docs/Web/API/CSS_Object_Model> | not applicable | CSS is served as-is (`tarantula/SPEC.md` §13); a client writes a style on an element, not a rule in a sheet |
| Text content against `innerHTML` | <https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent> | covered | [22. text content and markup](<22. text content and markup.md>) |
| Events — registration, the four listener options, delegation, custom events | <https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener> | covered | [05. events and callbacks](<05. events and callbacks.md>), [23. event listeners and delegation](<23. event listeners and delegation.md>) |
| Forms and `FormData` | <https://developer.mozilla.org/en-US/docs/Web/API/FormData> | covered | [24. forms and form data](<24. forms and form data.md>) |
| `fetch` | <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API> | covered | [25. fetching the server](<25. fetching the server.md>) |
| `AbortController` | <https://developer.mozilla.org/en-US/docs/Web/API/AbortController> | not applicable | There is no request object to cancel until the asynchronous shape is settled (open question 2) |
| `Storage` and cookies | <https://developer.mozilla.org/en-US/docs/Web/API/Storage> | covered | [26. storage and cookies](<26. storage and cookies.md>) |
| `History` and routing | <https://developer.mozilla.org/en-US/docs/Web/API/History> | covered | [27. history and routing](<27. history and routing.md>) |
| Timers and `requestAnimationFrame` | <https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame> | covered | [28. timers and animation frames](<28. timers and animation frames.md>) |
| Observers — mutation, intersection, resize | <https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API> | covered | [29. observers](<29. observers.md>) |
| `WebSocket` | <https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API> | covered | [30. websockets](<30. websockets.md>) |
| Workers and service workers | <https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API> | covered | [31. workers and service workers](<31. workers and service workers.md>) |
| `Clipboard`, `Selection`, focus | <https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API> | covered | [32. focus, selection and the clipboard](<32. focus, selection and the clipboard.md>) |
| `URL` and `URLSearchParams` | <https://developer.mozilla.org/en-US/docs/Web/API/URL_API> | covered | [33. urls and query strings](<33. urls and query strings.md>) |
| Scrolling | <https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView> | covered | [34. scrolling and media queries](<34. scrolling and media queries.md>) |
| Media queries and `matchMedia` | <https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia> | covered | [34. scrolling and media queries](<34. scrolling and media queries.md>) |
| Page lifecycle — `visibilitychange`, `beforeunload` | <https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API> | covered | [35. page lifecycle events](<35. page lifecycle events.md>) |
| `structuredClone` | <https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone> | not applicable | Silver has no deep-copy operation; a `struct` without methods is a value record and a `class` is a reference |

### Build tooling — webpack, Vite, Rollup, esbuild

| Feature family | Official documentation | Status | Page |
|---|---|---|---|
| Entry points and output | <https://webpack.js.org/concepts/entry-points/> | covered | [06. the bundle](<06. the bundle.md>), [36. the module graph and code splitting](<36. the module graph and code splitting.md>) |
| The module graph and code splitting | <https://webpack.js.org/guides/code-splitting/> | covered | [36. the module graph and code splitting](<36. the module graph and code splitting.md>) |
| Tree shaking | <https://webpack.js.org/guides/tree-shaking/> | covered | [37. tree shaking and minification](<37. tree shaking and minification.md>) |
| Minification | <https://webpack.js.org/configuration/optimization/minimize/> | covered | [06. the bundle](<06. the bundle.md>), [37. tree shaking and minification](<37. tree shaking and minification.md>) |
| `mode` — the production and development switch | <https://webpack.js.org/configuration/mode/> | covered | [37. tree shaking and minification](<37. tree shaking and minification.md>), [42. the dev server and hot reload](<42. the dev server and hot reload.md>) |
| Tree-shaking annotations — `sideEffects`, pure annotations | <https://webpack.js.org/configuration/module/#rulesideeffects> | covered | [37. tree shaking and minification](<37. tree shaking and minification.md>) |
| Source maps | <https://webpack.js.org/configuration/devtool/> | covered | [38. source maps](<38. source maps.md>) |
| Asset handling — images, fonts, CSS | <https://webpack.js.org/guides/assets/> | covered | [39. assets and static files](<39. assets and static files.md>) |
| Environment variables and `define` | <https://vite.dev/guide/env-and-mode> | covered | [40. environment variables and define](<40. environment variables and define.md>) |
| `publicPath` and base paths | <https://webpack.js.org/configuration/output/#outputpublicpath> | covered | [41. public path and base paths](<41. public path and base paths.md>) |
| The dev server and hot reload | <https://webpack.js.org/configuration/dev-server/> | covered | [42. the dev server and hot reload](<42. the dev server and hot reload.md>) |
| Plugins and loaders | <https://webpack.js.org/concepts/loaders/> | covered | [43. plugins and loaders](<43. plugins and loaders.md>) |
| Externals | <https://webpack.js.org/configuration/externals/> | covered | [44. externals](<44. externals.md>) |
| Target and browser compatibility | <https://webpack.js.org/configuration/target/> | covered | [45. browser targets and compatibility](<45. browser targets and compatibility.md>) |
| Caching and content hashing | <https://webpack.js.org/configuration/output/#outputfilename> | covered | [06. the bundle](<06. the bundle.md>), [46. content hashing and cache headers](<46. content hashing and cache headers.md>) |
| Workers and chunks | <https://webpack.js.org/configuration/output/#outputworkerchunkfilename> | covered | [31. workers and service workers](<31. workers and service workers.md>), [36. the module graph and code splitting](<36. the module graph and code splitting.md>) |
| Server rendering and hydration | <https://vite.dev/guide/ssr> | covered | [17. server rendering and hydration](<17. server rendering and hydration.md>) |
| `resolve` and `resolve.alias` | <https://webpack.js.org/configuration/resolve/> | not applicable | Silver resolves an import by file name; there is no alias table in core Silver and none is proposed |
| `preserveModules` | <https://rollupjs.org/configuration-options/#output-preservemodules> | not applicable | The specification asks for one served file (`tarantula/SPEC.md` §13); preserving the module structure means many |
| Module federation | <https://webpack.js.org/concepts/module-federation/> | out of scope | A build-system concern between separately deployed applications; one binary serves one site |

**47 covered · 0 missing · 10 not applicable · 2 out of scope** — 59 feature families, audited against the official documentation of React, the MDN Web APIs, webpack, Vite, Rollup and esbuild.

## Not covered — and why

The features the replaced stack has that Tarantula does not — yet, or deliberately. Each one carries the reason and the Silver decision, so the gap is visible rather than silent.

| Feature | Why it is not covered | The Silver decision |
|---|---|---|
| React's concurrent rendering — `useTransition`, `useDeferredValue`, `startTransition` | The replaced stack interrupts a render so a faster update can go through. Tarantula has no render pass: the client writes to the page and the write is done | **Not applicable.** No core-language or dialect feature is planned |
| React portals — `createPortal` | A component renders into another part of the tree, and there is no tree | **Not applicable.** A node is moved with the DOM calls on [19](<19. creating and removing nodes.md>) if a client needs it |
| The rules of hooks, and the lint plugin that enforces them | The rules protect a render pass. There is no render pass, so there is nothing to protect | **Out of scope** as tooling; the rules themselves disappear with the framework |
| The CSSOM — reading and writing rules inside a stylesheet | CSS is served as-is; the specification fixes no CSS processing (`tarantula/SPEC.md` §13) | **Not applicable.** A client writes a style on an element, not a rule in a sheet |
| `AbortController` — cancelling a request in flight | There is no request object to cancel until the asynchronous shape is settled | **Not applicable for now.** When the shape is settled, cancellation is a property of the request value, not a separate browser object |
| `structuredClone` — a deep copy across a message boundary | Silver's types are value records (`struct`) or references (`class`); there is no deep-copy operation | **Not applicable.** None is proposed |
| `resolve` and `resolve.alias` — an alias table for module names | An import resolves by file name in core Silver, and the declaration names the module | **Not applicable.** A module that needs another name imports the module it means |
| `preserveModules` — one output file per input file | The specification asks for **one** served file (`tarantula/SPEC.md` §13) | **Not applicable.** One bundle, one file |
| Lazily loaded chunks — `import()` | Silver has no dynamic import and no lazy module, and the one-file rule would have to be relaxed | **OPEN.** A dialect feature would have to be proposed; nothing is proposed yet |
| Hot reload — pushing a change into a running page | The replaced stack keeps the page's state across a change; the specification's answer is the cache — modification time, then the FNV-1 hash (`tarantula/SPEC.md` §9.2) | **Not planned.** A live-reload feature belongs to the server folder, not the client one |
| A plugin and loader surface — `module.rules` and `plugins` | A Silver file is already a module, the dialect is additive (`tarantula/SPEC.md` §4), and the specification proposes no plugin API | **Not applicable.** A gap in a dialect feature is a front-end gap, not a plugin gap |
| A JavaScript-aware minifier | The existing `projectMinify` is a **Silver-source** minifier and does not know a backtick | **OPEN** (open question 9): A a JavaScript-aware minifier in Silver · B the emitter stops emitting template literals · C `projectMinify` gains a backtick rule |
| The emitter's missing closure node | The JavaScript emitter has no lambda, so an anonymous function body, an array lambda and every callback have no JavaScript form today | **A front-end and emitter gap, not a dialect gap.** The mapping — an arrow function, with the captured locals snapshotted by value — is proposed on [05. events and callbacks](<05. events and callbacks.md>) |
| The emitter's missing `try` / `catch` / `throw` | An unsupported statement becomes a warning plus `// unsupported statement;`, and the emitter drops a class's base | **A front-end and emitter gap.** The exception form is EXISTING Silver (core Silver, [15. errors and exceptions](<../core/15. errors.md>)) |
| The browser target | The specification records no minimum browser version, and §16 does not settle one | **OPEN.** Reported to the specification; the emitter writes modern JavaScript and there is no down-level step |
| The public base path | The prefix every asset URL carries when a site is served from a sub-directory | **OPEN.** The server's configuration owns it — the site file's `public` key and the route table |
| The bundle's URL, and the bundle's source map | A stable name or a content-hashed name; and the map the specification's pipeline lists as OPEN | **OPEN** (open question 6, and the specification's pipeline table). The cache's FNV-1 hash is settled; the URL and the map are not |
