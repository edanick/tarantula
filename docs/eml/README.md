# EML markup dialect — the folder

**Status:** MIXED — the base EML language and its API are **EXISTING**. **IMPLEMENTED** in `src/eml_markup.sr` (with `assets.sr` and `components.sr`): the `page`/`head`/`body`/`title` emitter, `link` and `script src` elements, component markup inlining plus logic discovery, bare text content, the `import * from …;` header line, HTML escaping of text and attributes, and FNV-1 caching of the compiled page. Still **PROPOSED** or **OPEN**: conditionals, loops, slots, form controls, SVG handling, output buffering, a `meta` rule, executable `server { }` blocks and transpiled inline `script () { }` blocks.

EML is the repo's markup language: `EML.md` is its specification and `silverc/std/eml.sr` is a working parser and emitter with a full API. The **dialect** is what Tarantula adds on top of it — `component`, `server`, `page`, `script`, `link`, `head`, `body`, `title` — and a compiler that turns a `.eml` file into an HTML document with a client bundle beside it (`tarantula/SPEC.md` §4.4, §13).

The dialect pages below were originally written as a specification reference. The Status line above and each page's Status line now say what `tarantula/src` actually does; the design prose that follows is kept for context.

The Silver **underneath** the dialect is real and is documented in the [core folder](<../core/README.md>) — a dialect is an additive layer over exactly that language, so these pages never re-document core Silver, they link to it. The two dialects an EML page meets are the [server folder](<../server/README.md>) (what a `server { }` block runs on) and the [client folder](<../client/README.md>) (what a `script { }` block and a component's `logic` file become).

Every API item below carries one of four labels. **EXISTING** — real today outside `tarantula/src`, with the file and exact member named. **IMPLEMENTED** — real today in `tarantula/src` (possibly a bounded slice). **PROPOSED** — introduced by the Tarantula specification, not implemented. **OPEN** — a spelling or shape the owner still has to approve (`tarantula/SPEC.md` §16). A label is never a guess: an EXISTING row names the source file and the member, and every EXISTING row was read out of this repository while these pages were written.

This folder is the **EML markup dialect** part of the Tarantula dialect reference, split the way `DOCS/` splits the language reference — **one page per feature** — and re-framed against the stack Tarantula replaces. Every page shows the same example in **HTML**, **JSX** and **PHP** first, and in **Silver** last, so a reader coming from that stack sees the migration path and not only the syntax. The comparison set is fixed by `tarantula/SPEC.md` §"The comparison set": *markup and templates* are compared against **PHP templates** and **React JSX**; the one page that has no programming-language counterpart — [10. serving and urls](<10. serving and urls.md>) — is compared against **nginx** and **Apache** instead, because that is where the replaced stack puts this concern.

For a markup feature the Silver side of a page is the **EML** block, under the `## Silver` heading with the `eml` fence; real Silver code — the API calls, the server-dialect handler — is in its own `silver` block beside it.

**The audit.** The folder was checked against the **official** documentation of the markup and the templating it replaces — MDN's HTML reference, the React documentation and the PHP manual. The result is the *Coverage against the replaced stack* table: every feature family, what this folder says about it, and where. Twenty-eight pages were added by that audit, and every family that is marked **PROPOSED** or **OPEN** says so on its own page — no page pretends a dialect feature exists.

## The files

| Page | Covers |
|---|---|
| [01. the eml language](<01. the eml language.md>) | The grammar as `EML.md` states it, a worked example, the node tree it produces, the comment forms, the synthetic `root` node, and the same document in every other markup dialect. |
| [02. attribute values](<02. attribute values.md>) | The value forms that exist today, how each is stored, how each is read back in Silver, and what a missing attribute reads as. |
| [03. the eml api](<03. the eml api.md>) | Every class and function in `silverc/std/eml.sr`, the round-trip guarantee, the error behaviour, and the two copies of the module in this repository. |
| [04. dialect elements](<04. dialect elements.md>) | The vocabulary Tarantula adds — `component`, `server`, `page`, `script`, `link`, `head`, `body`, `title` — and the fact that the base grammar is not changed by it. |
| [05. components](<05. components.md>) | The `component` element, the `logic` attribute, the two open points about it, and the React two-file shape against the one-file shape. |
| [06. pages](<06. pages.md>) | The owner's page example, part by part, including the three `src` forms and the `.ts` question. |
| [07. server-side blocks](<07. server-side blocks.md>) | The `server { }` block, what it may touch, and where its result goes. |
| [08. client-side blocks](<08. client-side blocks.md>) | The inline `script () { }` block and the open question of inlining versus bundling. |
| [09. emitted html](<09. emitted html.md>) | The output shape, a worked before-and-after, and the HTML against the JSX that produces the same DOM. |
| [10. serving and urls](<10. serving and urls.md>) | The file→URL mapping and the nginx `try_files` and Apache `mod_rewrite` counterparts. |
| [11. text content](<11. text content.md>) | The **open gap**: the base grammar carries no text, and the spelling of the text form is the owner's decision. |
| [12. escaping and entities](<12. escaping and entities.md>) | What escapes where — the source, the output, and a value that reaches the page. |
| [13. boolean attributes](<13. boolean attributes.md>) | An attribute with no value, and the fact that the base grammar drops it. |
| [14. classes and ids](<14. classes and ids.md>) | `class` and `id` as ordinary names, and what the writer owes them. |
| [15. data attributes](<15. data attributes.md>) | `data-*` — a legal name today, and the client-side `dataset` the dialect does not have. |
| [16. accessibility attributes](<16. accessibility attributes.md>) | `role` and `aria-*`, and why the names must not be changed. |
| [17. head metadata](<17. head metadata.md>) | `charset`, `viewport`, `description` and the `og:` tags — and the `meta` element the dialect does not name. |
| [18. resource links](<18. resource links.md>) | `link` with its `rel` keywords — stylesheet, icon, preload, prefetch. |
| [19. script inclusion](<19. script inclusion.md>) | `async`, `defer`, `type`, `integrity`, `crossorigin` — and the three `src` forms. |
| [20. semantic elements](<20. semantic elements.md>) | `header`, `nav`, `main`, `aside`, `footer`, `section`, `article`, and the `at most one main` rule. |
| [21. forms and form controls](<21. forms and form controls.md>) | `form`, `input` and its types, `select`, `textarea`, `label`, `fieldset`, `output`, `datalist`. |
| [22. tables](<22. tables.md>) | `table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td` and the cell spans. |
| [23. media elements](<23. media elements.md>) | `img`, `picture`, `source`, `video`, `audio`, `track` — and `srcset` as one string. |
| [24. svg in markup](<24. svg in markup.md>) | Inline SVG, the dash-separated attribute names, and the camel-case spelling the dialect refuses. |
| [25. embedded content](<25. embedded content.md>) | `iframe`, `object`, `embed` and `noscript`. |
| [26. templates and slots](<26. templates and slots.md>) | The format's `template` and `slot` elements — and the dialect's own slot question, which is a different one. |
| [27. custom elements and shadow dom](<27. custom elements and shadow dom.md>) | The format's runtime custom element against the dialect's compile-time component. |
| [28. conditionals](<28. conditionals.md>) | Branching in markup — and the expression grammar it needs first. |
| [29. loops and keys](<29. loops and keys.md>) | Repetition in markup, and why **keys** are not applicable to a compiled file. |
| [30. partials and includes](<30. partials and includes.md>) | The header as the dialect's include, and what a template's include does that it does not. |
| [31. layout inheritance and blocks](<31. layout inheritance and blocks.md>) | A skeleton a page fills, and the two shapes the dialect has for it. |
| [32. component properties](<32. component properties.md>) | The attribute list as the whole of a component's inputs — and the questions it leaves open. |
| [33. children and slots](<33. children and slots.md>) | Where a component's children go, and the slot mechanism that is still OPEN. |
| [34. helpers and filters](<34. helpers and filters.md>) | Silver functions called from markup — and the call site that does not exist. |
| [35. output buffering](<35. output buffering.md>) | What buffering is for, and why the dialect's equivalent is its **tree**. |
| [36. template compilation and caching](<36. template compilation and caching.md>) | The compiled page as the cached artifact, and the cache layout the specification fixes. |
| [37. fragments](<37. fragments.md>) | A block is already a list — the fragment is the default, not a feature. |
| [38. the file header](<38. the file header.md>) | The **open gap**: the base grammar has no header, and the import line parses as three stray elements. |

## Coming from the replaced stack

The same constructs under the names the replaced stack uses. The middle column is the EML spelling; the last column is what changes when you come from that stack.

| If you know this from | The EML spelling is | The difference is |
|---|---|---|
| HTML `<div class="card">` | `div (class="card") { … }` | the element name is the tag name, and the block is the tag's children |
| HTML `<p id="total">` | `p ( id = "total") { … }` | one attribute per name, comma-separated; a repeated name keeps the last value |
| HTML `<!DOCTYPE html>` and `<html>` | the `page` element | the compiler emits the doctype once, and a `page` root is the document |
| HTML `<link rel="stylesheet" href="style.css">` | `link ( rel = "stylesheet", href = "style.css")` | the `href` is copied verbatim — an asset keeps its extension in the URL |
| HTML `<script src="app.js">` | `script ( src = "abc.js")` | an external script is served as-is; a `.sr` reference names a module to compile, not a file to fetch |
| PHP `include "partials/head.php";` | `import * from my_custom_element;` in the page header | an include becomes a header line: a component's file is **named**, not included in place |
| PHP `<?= $message ?>` | `p { Hello }` | **OPEN** — the base grammar has no text at all, so the text form is still the owner's decision ([README](<README.md>), *Open questions*, item 1) |
| React `function Card({ message }) { … }` | `component export my_custom_element (logic = "my_custom_element.sr") { … }` | one markup file, and the behaviour is a Silver file rather than a second language |
| React `<Card />` inside a page | the component element, plus the page's header import | no import statement at the use site — the header names the file once |
| React `props.message` | the attribute list, and a `server { … }` block for per-request values | there is no props object: the attributes are the only values an element carries, and they are strings today |
| React `children` | the block inside the element | the children are a block in the tree, not a prop |
| a JSX fragment `<> … </>` | several sibling elements in one block | there is no fragment element — a block holds a list of elements |
| the compile step — a JSX loader in the bundler | `tarantula/src/eml.sr` compiles the markup to HTML, and the `logic` file is transpiled to JavaScript | one pass produces the HTML file; the browser receives plain HTML, and only the bundle carries behaviour |
| an nginx `try_files` rule or an Apache `mod_rewrite` rule for extensionless URLs | the file-to-URL mapping: `index.eml` → `/`, `about.eml` → `/about` | there is no rewrite rule at all — the file **is** the URL |
| PHP `<?= htmlspecialchars($value) ?>` | escaping is the **writer's** job | **PROPOSED** — the value is escaped once, by the compiler, and the author writes no call ([12](<12. escaping and entities.md>)) |
| PHP `if ($x): … endif;` | a conditional element — `when ( condition = "…") { … }` | **PROPOSED** — and it needs an expression grammar the base grammar does not have ([28](<28. conditionals.md>)) |
| PHP `foreach ($rows as $row): … endforeach;` | a loop element — `for ( each = "…", as = "…") { … }` | **PROPOSED** — the same missing expression grammar ([29](<29. loops and keys.md>)) |
| PHP `include "partials/nav.php";` | the page's header — `import * from nav;` | the header is **OPEN** — the base grammar has no header at all ([38](<38. the file header.md>)) |
| HTML `<meta name="description" content="…">` | `meta ( name = "description", content = "…")` | `meta` is **not** in the dialect's vocabulary; it parses as a free name ([17](<17. head metadata.md>)) |
| HTML `<input required>` | `input ( required = "")` | **PROPOSED** — the base grammar **drops** a name with no `=`, so a valueless attribute cannot be written today ([13](<13. boolean attributes.md>)) |
| React `<> … </>` | several sibling elements in one block | the fragment is the **default** — a block is already a list, and there is no fragment element ([37](<37. fragments.md>)) |

## Coverage against the replaced stack

The folder was audited against the **official** documentation of the markup and the templating it replaces: MDN's HTML reference, the React documentation, and the PHP manual. Every row below is a feature family, the official page that states the facts, what this folder says about it, and where it is written down.

**covered** — the folder has a page for it · **missing** — the replaced stack has it and the folder has no page for it · **not applicable** — the dialect deliberately does not have it, and the reason is recorded · **out of scope** — a third-party ecosystem concern, not a markup or templating feature.

### Markup

| Feature family | Official reference | Status | Page |
|---|---|---|---|
| Elements and self-closing syntax | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) | covered | [01](<01. the eml language.md>) |
| Attributes and their value forms | [MDN attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes) | covered | [02](<02. attribute values.md>) |
| Text content | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) | covered — **OPEN** | [11](<11. text content.md>) |
| Escaping and entity references | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements), [PHP `htmlspecialchars`](https://www.php.net/manual/en/function.htmlspecialchars.php) | covered — PROPOSED | [12](<12. escaping and entities.md>) |
| Boolean attributes | [MDN global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes) | covered — PROPOSED | [13](<13. boolean attributes.md>) |
| `class` and `id` | [MDN global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes) | covered | [14](<14. classes and ids.md>) |
| `data-*` | [MDN `data-*`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/data-*), [MDN use data attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/How_to/Use_data_attributes) | covered | [15](<15. data attributes.md>) |
| ARIA attributes and roles | [MDN global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes), [ARIA roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles) | covered | [16](<16. accessibility attributes.md>) |
| Comments | [MDN comments](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Comments) | covered — the EML forms are `//` and `/* */`; the format's `<!-- -->` is **not** one of them | [01](<01. the eml language.md>) |
| Doctype and document structure | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) | covered | [04](<04. dialect elements.md>), [06](<06. pages.md>), [09](<09. emitted html.md>) |
| Head metadata — `charset`, `viewport`, `title`, `description`, `og:` | [MDN `<meta>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta) | covered — PROPOSED | [17](<17. head metadata.md>) |
| Stylesheet links, `preload`, `prefetch` | [MDN `<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link) | covered — PROPOSED | [18](<18. resource links.md>) |
| Script inclusion — `async`, `defer`, `type`, `integrity`, `crossorigin` | [MDN `<script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script) | covered — PROPOSED | [19](<19. script inclusion.md>) |
| Semantic elements — `header`, `nav`, `main`, `aside`, `footer`, `section`, `article` | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) | covered — PROPOSED | [20](<20. semantic elements.md>) |
| Forms and form controls | [MDN `<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form), [`<input>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input), [`<textarea>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/textarea) | covered — PROPOSED | [21](<21. forms and form controls.md>) |
| Tables | [MDN `<table>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table) | covered — PROPOSED | [22](<22. tables.md>) |
| Media — `img`, `picture`, `source`, `video`, `audio`, `track` | [MDN `<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img), [`<picture>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/picture), [`<video>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/video), [`<audio>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/audio) | covered — PROPOSED | [23](<23. media elements.md>) |
| SVG in markup | [MDN SVG](https://developer.mozilla.org/en-US/docs/Web/SVG), [`<svg>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/svg) | covered — PROPOSED | [24](<24. svg in markup.md>) |
| Iframes and embeds | [MDN `<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe), [`<object>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/object), [`<embed>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/embed), [`<noscript>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/noscript) | covered — PROPOSED | [25](<25. embedded content.md>) |
| `<template>` and `<slot>` | [MDN `<template>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/template), [`<slot>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/slot) | covered — PROPOSED | [26](<26. templates and slots.md>) |
| Custom elements and shadow DOM | [MDN using custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements), [using shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) | covered — PROPOSED | [27](<27. custom elements and shadow dom.md>) |
| Conditional comments | [MDN comments](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Comments) | **not applicable** | — |
| Microdata and microformats | [MDN global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes) | **not applicable** | — |

### Templating

| Feature family | Official reference | Status | Page |
|---|---|---|---|
| Variables and interpolation | [PHP variables](https://www.php.net/manual/en/language.variables.basics.php), [React JSX](https://react.dev/learn/writing-markup-with-jsx) | covered — **OPEN** | [11](<11. text content.md>) |
| Escaping by default | [PHP `htmlspecialchars`](https://www.php.net/manual/en/function.htmlspecialchars.php) | covered — PROPOSED | [12](<12. escaping and entities.md>) |
| Conditionals | [React conditional rendering](https://react.dev/learn/conditional-rendering), [PHP alternative syntax](https://www.php.net/manual/en/control-structures.alternative-syntax.php) | covered — PROPOSED | [28](<28. conditionals.md>) |
| Loops | [PHP `foreach`](https://www.php.net/manual/en/control-structures.foreach.php), [React rendering lists](https://react.dev/learn/rendering-lists) | covered — PROPOSED | [29](<29. loops and keys.md>) |
| List keys | [React rendering lists](https://react.dev/learn/rendering-lists) | **not applicable** | [29](<29. loops and keys.md>) |
| Partials and includes | [PHP `include`](https://www.php.net/manual/en/function.include.php) | covered — PROPOSED | [30](<30. partials and includes.md>) |
| Layout inheritance and blocks | [PHP `include`](https://www.php.net/manual/en/function.include.php), [React common components](https://react.dev/reference/react-dom/components/common) | covered — PROPOSED | [31](<31. layout inheritance and blocks.md>) |
| Components with attributes (props) | [React common components](https://react.dev/reference/react-dom/components/common) | covered — PROPOSED | [32](<32. component properties.md>) |
| Slots and children | [React common components](https://react.dev/reference/react-dom/components/common) | covered — **OPEN** | [33](<33. children and slots.md>) |
| Helpers and filters | [PHP string functions](https://www.php.net/manual/en/ref.strings.php) | covered — PROPOSED | [34](<34. helpers and filters.md>) |
| Output buffering | [PHP `ob_start`](https://www.php.net/manual/en/function.ob-start.php) | covered — PROPOSED | [35](<35. output buffering.md>) |
| Template compilation and caching | [PHP OPcache](https://www.php.net/manual/en/book.opcache.php) | covered — PROPOSED | [36](<36. template compilation and caching.md>) |
| Fragments | [React JSX](https://react.dev/learn/writing-markup-with-jsx) | covered | [37](<37. fragments.md>) |
| `dangerouslySetInnerHTML` | [React common components](https://react.dev/reference/react-dom/components/common) | covered — PROPOSED | [12](<12. escaping and entities.md>) |
| Spread props | [React JSX](https://react.dev/learn/writing-markup-with-jsx) | **not applicable** | — |
| `echo` and `print` | [PHP variables](https://www.php.net/manual/en/language.variables.basics.php) | **not applicable** | — |

### The dialect's own surface

| Feature family | Official reference | Status | Page |
|---|---|---|---|
| Text content in the dialect | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) | covered — **OPEN** | [11](<11. text content.md>) |
| The file header (imports) | [MDN elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements) | covered — **OPEN** | [38](<38. the file header.md>) |
| Component definition and use | [React common components](https://react.dev/reference/react-dom/components/common) | covered — PROPOSED | [05](<05. components.md>) |
| Server-side blocks | [PHP `include`](https://www.php.net/manual/en/function.include.php) | covered — PROPOSED | [07](<07. server-side blocks.md>) |
| Client-side blocks | [React common components](https://react.dev/reference/react-dom/components/common) | covered — PROPOSED | [08](<08. client-side blocks.md>) |

### Language-level surface of the replaced stack

These are **language** constructs, not markup or templating ones, and the core folder documents Silver's equivalents — so they are recorded here as not applicable, not as gaps.

| Feature family | Official reference | Status | Page |
|---|---|---|---|
| `heredoc` / `nowdoc` | [PHP string types](https://www.php.net/manual/en/language.types.string.php) | **not applicable** | — |
| `isset` / `empty` | [PHP variables](https://www.php.net/manual/en/language.variables.basics.php) | **not applicable** | — |
| `??` (null coalescing) | [PHP operators](https://www.php.net/manual/en/language.operators.php) | **not applicable** | — |
| Type juggling in templates | [PHP type juggling](https://www.php.net/manual/en/language.types.type-juggling.php) | **not applicable** | — |
| `match` | [PHP `match`](https://www.php.net/manual/en/control-structures.match.php) | **not applicable** | — |
| `array_map` | [PHP `array_map`](https://www.php.net/manual/en/function.array-map.php) | **not applicable** | — |

### Out of scope

| Feature family | Where it lives | Status |
|---|---|---|
| Client-side DOM work — refs, effects, reconciliation | the [client folder](<../client/README.md>) | **out of scope** |
| Build tooling — bundling, minifying, code splitting | the [client folder](<../client/README.md>) | **out of scope** |
| Server routing, handlers and middleware | the [server folder](<../server/README.md>) | **out of scope** |
| The HTTP response surface — headers, compression, TLS | the [server folder](<../server/README.md>) | **out of scope** |

**Count — covered: 38 · missing: 0 · not applicable: 12 · out of scope: 4.** The **28** pages this audit added are the reason the covered count is what it is; every family marked **PROPOSED** or **OPEN** says so on its own page, and no page pretends a dialect feature exists.

## Not covered — and why

The replaced stack has these; the EML dialect does not — yet, or deliberately. Every row names the reason and the Silver decision, so the gap is visible rather than silent.

**Current-status note:** the first two rows (text content and the file header) were decided and implemented in `src/eml_markup.sr` — bare text and the owner's import spelling. The Status line at the top of this folder is the current inventory.

| The replaced stack has | Why the dialect does not | The Silver decision |
|---|---|---|
| **Text content** | The base grammar has no text: `block = "{" element* "}"` and `EmlNode.text` is always `""` | **OPEN** — on the critical path for the owner's own example markup (`tarantula/SPEC.md` §16.2b). The spelling is the owner's; [11](<11. text content.md>) lists the candidates. |
| **A file header** | The base grammar has no header — `import * from x;` parses as three stray elements, silently | **OPEN** (`tarantula/SPEC.md` §16.2b). The proposal is one mechanism for both gaps: a quoted string before the first element is a header directive, a quoted string inside an element is its text. [38](<38. the file header.md>) |
| **Valueless (boolean) attributes** | The base grammar requires `name = value`; a name with no `=` is **dropped**, not stored | **PROPOSED** — an empty value (`required = ""`), with the bare spelling left to the writer. [13](<13. boolean attributes.md>) |
| **Escaping by default** | The base module escapes for **EML** (`\` and `"`), not for HTML; the HTML writer does not exist | **PROPOSED** — the writer escapes, and the raw-markup opt-out is part of the same decision. [12](<12. escaping and entities.md>) |
| **An expression grammar** | The base grammar has no expressions at all — every attribute value is a string | **PROPOSED** — one expression grammar would serve conditionals, loops and helpers together. [28](<28. conditionals.md>), [29](<29. loops and keys.md>), [34](<34. helpers and filters.md>) |
| **Typed component properties** | Every attribute value is a string, and there is no props object | **PROPOSED** — the attribute list stays the whole of a component's inputs; whether the values are typed is open. [32](<32. component properties.md>) |
| **A slot mechanism** | Nothing places a component's children inside the component's markup | **OPEN** — needed only if the `server { }` block fills slots (Open question 5, option B). [33](<33. children and slots.md>) |
| **A conditional in markup** | The base grammar has no conditional, and no expression to condition on | **PROPOSED** — three shapes on the table; the request-time one is entangled with Open question 5. [28](<28. conditionals.md>) |
| **A loop in markup** | The base grammar has no repetition | **PROPOSED** — a loop element, or a server block that builds the rows. [29](<29. loops and keys.md>) |
| **List keys** | A key is a **reconciliation** device; the dialect writes a file and nothing re-renders | **not applicable** — unless the client dialect grows a way to re-render markup, and then the question returns to the client folder. [29](<29. loops and keys.md>) |
| **Layout inheritance** | A `page` is one file with `head` and `body` in it; nothing says a page may extend another | **PROPOSED** — a layout component with a named hole, or shared pieces as components. [31](<31. layout inheritance and blocks.md>) |
| **A `meta` element in the vocabulary** | The dialect names eight elements and `meta` is not one of them; the base grammar accepts the name as a free name | **PROPOSED** — the compiler needs a rule for where it goes and that it is written without a closing tag. [17](<17. head metadata.md>) |
| **Spread props** | A spread is a JavaScript object feature; an EML attribute list is names and values | **not applicable** — a component's inputs are named attributes. [32](<32. component properties.md>) |
| **`echo` / `print`** | The dialect compiles a page to a file and writes it once; there is no stream of output to write into | **not applicable** — the tree is the value and the file is the rendering of it. [35](<35. output buffering.md>) |
| **Conditional comments** | A legacy browser-specific construct for a browser that no longer exists; not a templating feature | **not applicable** |
| **Microdata and microformats** | The dialect is not a structured-data tool; the `itemprop`/`itemscope` attributes carry over as ordinary names | **not applicable** |



## Rules and edge cases

Every row below was verified against the real module — read out of `silverc/std/eml.sr` and run through the bootstrap compiler while these pages were written. The rows the audit added were re-verified the same way: a probe against the real module was compiled and **run** with `silverc-rs/target/release/silverc.exe`, and it reported the values quoted in the rows.

| Situation | Rule | Why it matters |
|---|---|---|
| `title { My Title }` under the base grammar | Parses as **two** child elements named `My` and `Title` — the base grammar has no text | The dialect needs a text form (Open question 1) |
| A leaf written without the trailing `;` | Accepted — `ProgressBar` parses exactly like `ProgressBar;` | The `;` is optional, so it cannot mark anything |
| A block closed with `};` | Accepted | The emitter writes `}` without the `;` |
| An attribute name with no `=` | The name is **dropped** — no attribute is set — and the list continues if a comma follows; if neither a comma nor `)` follows, the list ends there and the rest of the input is parsed as elements | A missing `=` is silently ignored, not an error |
| `Tag ( required)` | The name is read and then dropped — the attribute is **never set**, and `hasAttribute("required")` answers `false` | A **boolean attribute cannot be written** today — see [13](<13. boolean attributes.md>) |
| A quoted value | Runs to its closing quote, so a value may contain spaces, `=` and `:` freely | `meta ( name = "og:title")` parses; the colon is inside the **value**, not the name |
| `import * from x;` at the top of a file | **Three** sibling elements named `import`, `from` and `x` | The header gap is silent, not loud — see [38](<38. the file header.md>) |
| A trailing comma in an attribute list | Accepted | `Tag (a="1",)` parses |
| The same attribute name twice | The **last** value wins, at the first name's position | `Tag (a="1", a="2")` reads back `a == "2"` |
| An unterminated quoted value | The value runs to the end of the input | A malformed document is truncated, not rejected |
| An unknown escape in a quoted value | `\x` becomes `x` — the backslash is dropped | `\n`, `\t`, `\r`, `\"`, `\'` and `\\` are the ones with a meaning |
| A bare value | Scans to the next `,` or `)` and is trimmed | A bare value may contain spaces and `=` |
| A name that starts with a digit | The **implementation** accepts it — `1abc` parses as a name — although `EML.md` §1 says a name starts with a letter or `_` | The implementation and the documented grammar disagree |
| `eml.parse` on malformed input | Never throws; it returns a document with whatever it parsed | Check the tree, not the exception |
| `eml.parse("")` | An `EmlDocument` whose `root` has **no** children | Empty input is an empty document, never null |
| `eml.load` on a missing file | Returns an **empty document**, not an error — `fs.readString` answers `""` for a file it cannot open | A typo in a path looks like an empty page |
| `eml.stringify` | Emits the **top-level elements only** — the synthetic `root` is not in the output | |
| `eml.stringify` on a childless element | Emits `Tag;` — an element with an empty attribute list loses the `()` | The `()` is optional anyway |
| `eml.stringify` on a block | The closing `}` carries **no** `;` | The input form `};` is accepted but not produced |
| Comments and whitespace | Dropped by `stringify` | The round trip preserves structure, not cosmetics |
| `<!-- note -->` | **Not** a comment — `<` and `!` are skipped and `--` is a legal name, so it parses as three stray elements named `--`, `note` and `--` | The format's comment form is not EML's — see [01](<01. the eml language.md>) |
| `EmlNode.text` | Always `""` — the parser never sets it | There is no text in the base grammar at all |
| `EmlNode.child(i)` out of range | Returns `null` | The only nullable member of the API |
| `eml.save` | Writes **EML** text, not HTML | It is an EML writer, not the HTML writer the dialect needs |
| The `.eml` MIME type | `mime.fromExtension("eml")` answers `application/octet-stream` today | The dialect must map `.eml` to `text/html` |
| A `.sr` file named by `src` | Never served as a file — `.sr` files are not served by default | The reference names a module to compile, not a file to fetch |
| A `.eml` file that is also under the public folder | Both rules match it — the auto-served `.eml` and the public folder | The precedence question in [10. serving and urls](<10. serving and urls.md>) |

## Open questions

**Settled since this table was written:** items 1, 2 and 13 were decided on 2026-11-23 (`docs/DECISIONS.md`) as **bare text** (`title { My Title }`) and the owner's `import * from name;` header spelling, both implemented in `src/eml_markup.sr`; item 3 (component `logic` is client behaviour) and item 4 (`export`) are implemented too. Item 5's `server { }` block is recognized and omitted from the HTML but is not executed. The remaining items are still awaiting an owner decision. The first five are questions this dialect raises that the specification does not settle; the rest are the ones the gap between the existing module and the dialect creates — items 7, 8, 9 and 12 are shared with the other two dialect folders, and items 13 to 16 came out of the coverage audit.

| # | Question | The options | What the decision changes |
|---|---|---|---|
| 1 | **How does an EML page carry text?** The base grammar has no text at all: `title { My Title }` parses as two elements named `My` and `Title`. The owner's example uses text, so the dialect must add a text form. | A a dedicated `text` element — `title { text("My Title") }` *(proposal)* · B a positional string in the attribute list — `title ("My Title")` · C a quoted child element — `title { "My Title" }`, which changes the base grammar · D a leaf without a trailing `;` is text — the owner's spelling exactly, which makes the `;` meaningful in a way the base grammar is not | Every document with words in it. It also decides how a server value reaches the markup, because a slot that fills text needs a text form first |
| 2 | **Where does the file header live?** `import * from my_custom_element;` is Silver syntax at the top of an EML file, and the base grammar has no header — it parses as three stray elements. | A a header region before the first element *(proposal)* · B the imports are ordinary elements · C the imports live in the site config, not in the file | Whether a page can be read on its own, and how the component registry is populated |
| 3 | **Is a component's `logic` file its client behaviour or a server-side handler?** The specification assumes the client reading: the file is compiled into the client bundle. | A the client behaviour, compiled into the bundle *(the specification's reading)* · B a server-side handler, like a route handler · C both, with two attributes | Whether a component can answer a request, and whether the component registry is a bundle graph or a route table |
| 4 | **What is the spelling of "this component is importable"?** `component export my_custom_element` is the owner's form. | A `export` as written *(proposal — it matches Silver's own `mod export`)* · B `public`, the word Silver uses for visibility · C an attribute — `export = "true"` · D implied by the file's location, with no keyword at all | The header of every component file, and whether "reusable" is a property of the component or of the file it lives in |
| 5 | **Where does a `server { … }` block's result go?** | A the block owns the response and the page's markup is not sent · B the block fills slots in the page *(proposal)* · C the block only has side effects — state, cookies, headers | Whether an EML page is a document the server renders or a fallback for a handler that does |
| 6 | **What is the slot mechanism?** (Needed only if item 5 is B.) | A a named `slot` element in the markup · B an attribute on any element · C a placeholder in the text, which needs item 1 first | How much of the server dialect the markup can reach, and whether a server block can contribute content or only headers |
| 7 | **Is an inline `script () { … }` block inlined into the HTML or folded into the bundle?** (Shared with the client folder, *Open questions*, item 7.) | A inlined as its own `<script>` element · B folded into the bundle *(proposal)* | Whether the page and the bundle are one artifact or two, and whether the cache invalidates them together |
| 8 | **A `.ts` client file.** (Shared with the client folder, *Open questions*, item 5; flagged by `tarantula/SPEC.md` §17.) | A refuse `.ts` — the client dialect is Silver *(proposal)* · B accept it and convert it with `transpiler/src/reverse/typescript.sr` | Whether the client dialect is Silver-only, and whether a TypeScript round trip is allowed in a build |
| 9 | **What is the bundle's URL in the emitted HTML?** (Shared with the client folder, *Open questions*, item 6.) | A a stable name, `app.js` · B a content-hashed name, `app.8f3a2c1b.js` | The emitted HTML, the cache headers, and the cycle between the page and the bundle |
| 10 | **What are the HTML emission rules?** The void-element spelling (`<br />` or `<br>`), the escaping of `&`, `<`, `>` and `"` in attribute values and in text, whether `<!DOCTYPE html>` and `<meta charset>` are emitted by default, and whether `lang` is. | A one fixed set of rules for the whole compiler · B the rules follow what `silverc/std/html.sr` → `formatHtml` already emits — ` />` for a childless element, a bare attribute for an empty value | The exact bytes of every page, and therefore the cache key. The existing `html.sr` is an HTML **reader** with a beautifier, not an EML→HTML writer, so the writer is new either way |
| 11 | **Is a `page` root mandatory?** The base grammar allows any top-level elements, and the dialect's `page` is the document root. | A a `.eml` file must have a `page` root · B a `.eml` file without one is a fragment, inserted into another page · C a `.eml` file without one is compiled as a body | Whether EML files compose, and whether a site can share a head across many pages |
| 12 | **The precedence between an explicit route, an auto-served `.eml` and the public folder.** (Shared with the server folder, *Open questions*, item 5.) | Explicit route first *(proposal)* · the auto-served `.eml` first · the public folder first | Which handler runs when two of them match the same path |
| 13 | **Are the text form and the file header one mechanism or two?** `tarantula/SPEC.md` §16.2b now proposes **one** mechanism — a quoted child element is the text (`title { "My Title" }`), and a quoted string before the first element is the header directive. This folder's item 1 lists a dedicated `text` element first, which was the folder's own proposal before the specification was reconciled with it. The specification's proposal is option **A** below; the dedicated `text` element stays on the table because it does not change the base grammar's element model. | A the quoted-string form, for both — the specification's proposal · B a dedicated `text` element for the text and a quoted string for the header · C two separate mechanisms | One rule or two, and therefore how much the base grammar changes |
| 14 | **What is the expression grammar in markup?** The base grammar has **no expressions**: every attribute value is a string, a number's text or a bare word. Conditionals, loops and helper calls all need one. | A an expression attribute whose value is an expression string — `when ( condition = "count > 0")` *(proposal)* · B a call element — `call format_money ( value = "1250.00")` · C no expressions in markup at all, and every value arrives through the server block | Whether a page can branch or repeat at all, and whether one grammar serves all three features |
| 15 | **Are a component's property names declared, and are their values typed?** The attribute list is the whole of a component's inputs, and every value is a string today. | A the names are not declared — every attribute is a property · B the component declares its property names, and the compiler checks the call site · C the names are declared and the values are typed | What a component may read, and whether the compiler can catch a misspelled property |
| 16 | **Does `meta` join the dialect's vocabulary?** The dialect names eight elements; `meta` is not one of them, although the base grammar accepts the name as a free name. | A `meta` joins the vocabulary, with `name` and `content` *(proposal)* · B it stays a free name and the compiler treats every unknown element as ordinary markup | Where the compiler places the element, and whether it is written with a closing tag |
