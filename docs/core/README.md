# Silver core syntax — the folder

**Status:** EXISTING — core Silver. Every page in this folder describes the language that exists today in `silverc-rs/` (the bootstrap compiler), `silverc/` (the self-hosted compiler) and `silveri/` (the interpreter). Nothing here is a proposal: a dialect can only be an additive layer over exactly what is written in these pages.

This folder is the **core Silver** part of the Tarantula dialect reference, split the way `DOCS/` splits the language reference — **one page per feature** — and re-framed against the stack Tarantula replaces. Every page shows the same example in **TypeScript**, **JavaScript**, **PHP** and **C#** first, and in **Silver** last, so a reader coming from that stack sees the migration path and not only the syntax. The comparison set is fixed by `tarantula/SPEC.md` §"The comparison set": *language syntax, types, control flow* are compared against TypeScript, JavaScript, PHP and C#.

Where the language documentation and the implementations disagree — or where a documented construct exists in only one implementation — the page carries a short **Note:** line and a row in the edge-case table, instead of being presented as fact. The verified corrections are kept exactly as they were: that `>> expr;` miscompiles on the bootstrap compiler, that `import {x as y}` is not implemented, that `object` literals with content are rejected, that `int8`/`int16`/`uint8` do not exist, that match arms need `;`, that `union` types are not portable, and that `os.name` is a field only on the self-host.

This folder was **audited against the official documentation** of the four languages Tarantula replaces — the TypeScript handbook, the MDN JavaScript reference, the PHP manual and the C# guide. The audit produced the **"Coverage against the replaced stack"** matrix below and the twelve pages 19 to 30, and it is recorded in the **"Not covered — and why"** table: what Silver deliberately does not have, and where that decision is written down. Every Silver claim on the new pages was checked by compiling and running the example on all three engines — the bootstrap compiler, the self-hosted compiler and the interpreter — and the pages say plainly where the three disagree.

The dialect pages that follow — server dialect, client dialect, EML markup — build on this folder; they never change it.

> **The core Silver reference also lives in `E:\silver\DOCS\`.** That folder is the language reference proper: one page per language feature, written as the language behaves. This folder does not replace it — it re-frames the same language against the replaced stack. When the two disagree, `DOCS/` is the language reference and this folder is the migration view of it.

## The files

| Page | Covers |
|---|---|
| [01. variables](<01. variables.md>) | Declarations, `mut`, the primitive type spellings, `var` inference, `const`, the type alias. |
| [02. functions](<02. functions.md>) | Parameters, defaults, variadics, `return`, the `>>` shortcut, the one-line `<<` body, `unset`, `alias`. |
| [03. classes](<03. classes.md>) | `class`, `construct`, `prop`, `read only prop`, `visible prop`, visibility sections, `static`, associated functions, inheritance, `super`, operator overloading, anonymous classes. |
| [04. visibility](<04. visibility.md>) | `public`, `private`, `internal`, the section markers, `mod export`. |
| [05. modules and imports](<05. modules and imports.md>) | `mod export name;`, `mod name { }`, the four `import` forms, aliasing. |
| [06. enums](<06. enums.md>) | `enum`, dot access, matching on an enum. |
| [07. structs](<07. structs.md>) | `struct` and its literal, `collect` tuple structs, `def` unit structs. |
| [08. tuples](<08. tuples.md>) | `tuple<T,…>`, `.0` access, destructuring. |
| [09. arrays](<09. arrays.md>) | `T[]`, literals, `.length`, the array methods, slicing `a[1..4]`. |
| [10. dictionaries](<10. dictionaries.md>) | `dict<K,V>`, `kvp<K,V>`, `object` literals. |
| [11. control flow](<11. control flow.md>) | `if`/`else if`/`else`, `while`, the C-style `for`, the range `for`, `foreach`, `switch`, the ternary. |
| [12. match](<12. match.md>) | `match` as expression and statement, guards, tuple patterns, the `null` pattern, typed and union arms. |
| [13. operators](<13. operators.md>) | Arithmetic, comparison, logical, bitwise, `in`/`not in`, `as`, `is null`, `<<` move versus one-line body. |
| [14. nullability](<14. nullability.md>) | `T?`, `??`, `?.`, `?[]`, `??=`. |
| [15. errors](<15. errors.md>) | `try`/`catch`/`finally`, `throw`, the catchable exception catalog. |
| [16. strings](<16. strings.md>) | Literals, escapes, the string methods, `charAt` versus `s[i]`. |
| [17. string interpolation](<17. string interpolation.md>) | `$"…"`, the value-reference versus parenthesized-expression rule, `{{`/`}}`. |
| [18. built-ins](<18. built-ins.md>) | `print`, `printline`, `debug`/`debugline`, `input`/`readLine`, `exit`, `sleep`, `cargs`, `env.get`, `os.*`, `assert`. |
| [19. type narrowing and guards](<19. type narrowing and guards.md>) | `as`, `is null` / `is not null`, the `match` guards, `found` foundations — and what Silver does **not** have. |
| [20. type conversion](<20. type conversion.md>) | `(T)x` and `T(x)`, the twelve primitive conversions, the radix form. |
| [21. math](<21. math.md>) | The `math` module: roots, powers, rounding, extrema, the constants. |
| [22. dates and time](<22. dates and time.md>) | The `datetime` module: `DateTime`, `duration`, the format string, the epoch. |
| [23. regular expressions](<23. regular expressions.md>) | The `regex` module: compile, test, match, find, replace, split. |
| [24. json](<24. json.md>) | The `json` module: parse, stringify, the typed accessors, the builders. |
| [25. encoding and hashing](<25. encoding and hashing.md>) | The `encoding`, `hash` and `crypto` modules: bytes, digests, encryption. |
| [26. callbacks and function values](<26. callbacks and function values.md>) | The `void ()` function type, the lambda forms, the one-line function. |
| [27. events](<27. events.md>) | The `events` module: the `emitter`, subscriptions, wildcards, the error handler. |
| [28. async and tasks](<28. async and tasks.md>) | The `async` module: the `task` value, `async.all`, the waits — and its per-engine state. |
| [29. threads and shared state](<29. threads and shared state.md>) | The `threads` module: threads, mutexes, thread groups, and the `shared` slot. |
| [30. os regions and the preprocessor](<30. os regions and the preprocessor.md>) | `#on` / `#else` / `#off`, the OS axis, the build-mode axis. |

## Coming from the replaced stack

The same constructs under the names the replaced stack uses. The middle column is the Silver spelling; the last column is what changes when you come from that stack.

| If you know this from | The Silver spelling is | The difference is |
|---|---|---|
| PHP `class`, C# `class`, JavaScript `class` | `public class Rect { construct(uint w, uint h) { … } public prop uint width; }` | the constructor keyword is `construct`; a property is one line |
| PHP `interface`, C# `interface`, TypeScript `interface` | `found Animal { string make_sound(); }` | the foundation is a block; a class implements it with `:` |
| C# `switch` expression, TypeScript `switch` | `match (x) { 1 => "one"; _ => "other"; }` | `match` is an expression **and** a statement; arms end with `;` |
| TypeScript `T \| null`, C# `T?` | `int? x = null;` with `??`, `?.`, `?[]` | the `?` sits on the type; `?.` short-circuits the whole tail |
| C# `$"..."`, TypeScript and JavaScript backticks, PHP `"$name"` | `$"{name} is {age} years old"` | a hole is a value reference or a parenthesized expression |
| C# `List<T>`, TypeScript `T[]`, PHP arrays | `int[] arr = [1, 2, 3];` and `dict<string, int> scores = {};` | one array type; `.length` is a field and `add`/`push` append |
| JavaScript and TypeScript arrow functions, PHP closures, C# lambdas | `arr.map(x => x * 2)` or `arr.map(x << x * 2)` | the parameter comes first; `=>` and `<<` are the two arrow spellings |
| `try` / `catch` in all four | `try { … } catch (Exception e) { … }` | the caught class must be imported first |
| `import` / `export`, `namespace` + `using`, `require` | `mod export mathx;` and `import * from mathx;` | a module is a file; `mod export` names it |
| C# `(int)x`, TypeScript `as`, PHP `(int)$x` | `(T)x` for values, `as` for class types | `as` asserts a class type and is a no-op at runtime |
| `i++` and `i += 1` in all four | `int mut i = 0;` then `i++;` | the type comes first and `mut` goes after it |
| TypeScript `===`, PHP `strcmp`, C# `string.Compare` | `s == t` and `s < t` | one `==` compares content byte-wise; `<` is ordinal |
| — | `int f(int x) << x + 1;` and `string s2 << s1;` | No counterpart: Silver-only capability — position decides body vs move |
| PHP `$_SESSION`, React `useState` | `state int x = 1;` in a route handler | per session, on the server — see [06. state](<../server/06. state.md>) |
| PHP templates, React JSX | an `.eml` page with `component` elements | markup is Silver's EML and the behaviour is a Silver `logic` file — see [05. components](<../eml/05. components.md>) |

## Coverage against the replaced stack

Every feature family the official documentation of the replaced stack lists, checked against this folder. **Covered** means a page of this folder describes it; **not applicable** means Silver deliberately does not have it (the reason is in the table below); **out of scope** means it is not a language feature.

| Feature family | Official documentation | Status | Page |
|---|---|---|---|
| Everyday types, the primitive set, the type alias | [TS §The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html), [PHP Types](https://www.php.net/manual/en/language.types.php), [C# Built-in types](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/built-in-types) | covered | [01. variables](<01. variables.md>) |
| Variable declarations, inference, compile-time constants | [TS §Variable Declaration](https://www.typescriptlang.org/docs/handbook/variable-declarations.html), [PHP Variables](https://www.php.net/manual/en/language.variables.php), [PHP Constants](https://www.php.net/manual/en/language.constants.php) | covered | [01. variables](<01. variables.md>) |
| Functions, defaults, variadics, one-line bodies | [TS §More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html), [PHP Functions](https://www.php.net/manual/en/language.functions.php), [C# Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods) | covered | [02. functions](<02. functions.md>) |
| Classes, fields, constructors, inheritance, operator overloading | [TS §Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html), [PHP Classes and Objects](https://www.php.net/manual/en/language.oop5.php), [C# Object-oriented programming](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/) | covered | [03. classes](<03. classes.md>) |
| Visibility, section markers, module export | [C# Access modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers), [TS §Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html) | covered | [04. visibility](<04. visibility.md>) |
| Modules, imports, namespaces | [TS §Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html), [TS §Namespaces](https://www.typescriptlang.org/docs/handbook/namespaces.html), [PHP Namespaces](https://www.php.net/manual/en/language.namespaces.php) | covered | [05. modules and imports](<05. modules and imports.md>) |
| Enums | [TS §Enums](https://www.typescriptlang.org/docs/handbook/enums.html), [PHP Enumerations](https://www.php.net/manual/en/language.enumerations.php), [C# Enumerations](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/enums) | covered | [06. enums](<06. enums.md>) |
| Structs, unit structs, named tuples | [C# Structs](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/structs), [C# Tuples](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/tuples) | covered | [07. structs](<07. structs.md>) |
| Tuples and destructuring | [C# Tuples and deconstruction](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/tuples), [C# Deconstruct](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/deconstruct) | covered | [08. tuples](<08. tuples.md>) |
| Arrays, the length field, slices, the array methods | [MDN Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array), [C# Collections](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/statements/collections) | covered | [09. arrays](<09. arrays.md>) |
| Dictionaries and free-form records | [MDN Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map), [MDN Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | covered | [10. dictionaries](<10. dictionaries.md>) |
| Control flow: `if`, `while`, the two `for` forms, `foreach`, `switch`, the ternary | [TS §Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html), [PHP Control Structures](https://www.php.net/manual/en/language.control-structures.php), [C# Statements](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/statements/) | covered | [11. control flow](<11. control flow.md>) |
| `match` as an expression and as a statement | [C# Pattern matching](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching), [PHP `match`](https://www.php.net/manual/en/language.match.php) | covered | [12. match](<12. match.md>) |
| The operator set, membership, the class assertion | [MDN Operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators), [PHP Operators](https://www.php.net/manual/en/language.operators.php), [C# Operators](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/expressions/operators) | covered | [13. operators](<13. operators.md>) |
| Nullability and the null-safe operators | [MDN Optional chaining](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining), [MDN Nullish coalescing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing), [C# Null operators](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/null-safety/null-operators) | covered | [14. nullability](<14. nullability.md>) |
| Exceptions and the catchable catalog | [MDN Error objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error), [PHP Error Handling](https://www.php.net/manual/en/language.error-handling.php), [C# Exceptions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/exceptions/) | covered | [15. errors](<15. errors.md>) |
| Strings and the string methods | [MDN String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), [PHP Text Processing](https://www.php.net/manual/en/refs.basic.text.php) | covered | [16. strings](<16. strings.md>) |
| String interpolation | [C# String interpolation](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/strings/interpolation), [TS Template literal types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html) | covered | [17. string interpolation](<17. string interpolation.md>) |
| Built-ins: output, input, exit, sleep, argv, the environment, the OS | [MDN globalThis](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis), [PHP Predefined Variables](https://www.php.net/manual/en/reserved.variables.php) | covered | [18. built-ins](<18. built-ins.md>) |
| Type narrowing and guards | [TS §Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html), [C# Type patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/type-patterns) | covered | [19. type narrowing and guards](<19. type narrowing and guards.md>) |
| Type conversion | [MDN Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number), [C# Type conversions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/conversions) | covered | [20. type conversion](<20. type conversion.md>) |
| Math | [MDN Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math), [PHP Mathematical Extensions](https://www.php.net/manual/en/refs.math.php) | covered | [21. math](<21. math.md>) |
| Dates and time | [MDN Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date), [PHP Date and Time](https://www.php.net/manual/en/refs.calendar.php) | covered | [22. dates and time](<22. dates and time.md>) |
| Regular expressions | [MDN RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp), [PHP PCRE](https://www.php.net/manual/en/refs.pcre.php) | covered | [23. regular expressions](<23. regular expressions.md>) |
| JSON | [MDN JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON), [PHP JSON](https://www.php.net/manual/en/refs.json.php) | covered | [24. json](<24. json.md>) |
| Encoding, hashing and cryptography | [MDN Encoding API](https://developer.mozilla.org/en-US/docs/Web/API/Encoding_API), [PHP Cryptography Extensions](https://www.php.net/manual/en/refs.crypto.php) | covered | [25. encoding and hashing](<25. encoding and hashing.md>) |
| Callbacks and function values | [TS §More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html), [C# Delegates and lambdas](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/delegates-lambdas), [PHP callables](https://www.php.net/manual/en/language.types.callable.php) | covered | [26. callbacks and function values](<26. callbacks and function values.md>) |
| Events | [MDN EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget), [C# Events](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/) | covered | [27. events](<27. events.md>) |
| Async and tasks | [MDN Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), [PHP Fibers](https://www.php.net/manual/en/language.fibers.php), [C# Asynchronous programming](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/) | covered | [28. async and tasks](<28. async and tasks.md>) |
| Threads and shared state | [MDN SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer), [C# Lambdas and local functions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/building-software/lambdas) | covered | [29. threads and shared state](<29. threads and shared state.md>) |
| Compile-time platform selection | [C# Preprocessor directives](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/preprocessor-directives) | covered | [30. os regions and the preprocessor](<30. os regions and the preprocessor.md>) |
| Generics | [TS Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html), [C# Generics](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics) | not applicable | — |
| Type-level programming: mapped, conditional and utility types | [TS Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html), [TS Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html) | not applicable | — |
| Decorators | [TS Decorators](https://www.typescriptlang.org/docs/handbook/decorators.html) | not applicable | — |
| Structural typing, variance, type compatibility | [TS Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html), [C# Variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/) | not applicable | — |
| Generators and iterator values | [TS Iterators and Generators](https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html), [PHP Generators](https://www.php.net/manual/en/language.generators.php), [C# Iterators](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/building-software/iterators) | not applicable | — |
| Records | [C# Records](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records) | not applicable | — |
| LINQ | [C# LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/linq/) | not applicable | — |
| Traits and mixins | [PHP Traits](https://www.php.net/manual/en/language.oop5.traits.php), [TS Mixins](https://www.typescriptlang.org/docs/handbook/mixins.html), [C# Default interface methods](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) | not applicable | — |
| Shadowing | [TS Handbook](https://www.typescriptlang.org/docs/handbook/) — a deliberate difference | not applicable | — |
| Loop labels and `goto` | [MDN Labeled statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/label) | not applicable | — |
| `do...while` | [MDN do...while](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/do...while) | not applicable | — |
| Runtime type tests (`typeof`, `instanceof`) | [MDN typeof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof), [MDN instanceof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof) | not applicable | — |
| Named arguments | [C# Named and Optional Arguments](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments) | not applicable | — |
| Computed property accessors (`get` / `set`) | [MDN get](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get), [C# Properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties) | not applicable | — |
| Spread into a call | [MDN Spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) | not applicable | — |
| `unsafe` code and raw pointers | [C# Unsafe code](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/unsafe-code) | not applicable | — |
| Indexers on a class | [C# Indexers](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/) | not applicable | — |
| Extension methods | [C# Extension members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) | not applicable | — |
| Partial classes | [C# Partial Classes and Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods) | not applicable | — |
| Attributes and reflection metadata | [PHP Attributes](https://www.php.net/manual/en/language.attributes.php), [C# Reflection and attributes](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/) | not applicable | — |
| Expression trees | [C# Expression trees](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/) | not applicable | — |
| `BigInt` | [MDN BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) | not applicable | — |
| A `Set` type | [MDN Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) | not applicable | — |
| `Symbol`, `Proxy`, `Reflect`, weak references | [MDN Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol), [MDN Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy), [MDN Reflect](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect), [MDN WeakRef](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakRef) | not applicable | — |
| Interop with another language's runtime | [C# Native interoperability](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interop/) | not applicable | — |
| JSX and markup | [TS JSX](https://www.typescriptlang.org/docs/handbook/jsx.html) | out of scope | — (the EML dialect) |
| Sessions, cookies, superglobals, output buffering, file uploads | [PHP Features](https://www.php.net/manual/en/features.php), [PHP Sessions](https://www.php.net/manual/en/features.sessions.php) | out of scope | — (the server dialect) |
| Internationalization | [MDN Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) | out of scope | — |
| Image, mail, database and FTP extensions | [PHP Function Reference](https://www.php.net/manual/en/funcref.php) | out of scope | — |
| The browser platform: DOM, fetch, workers, storage | [MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API) | out of scope | — |
| Build configuration, bundling and minification | [TS tsconfig](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) | out of scope | — |

**31 feature families are covered, 0 are missing, 25 are deliberately absent, and 6 are out of scope** — 62 families in all. The twelve pages this audit added are [19](<19. type narrowing and guards.md>) through [30](<30. os regions and the preprocessor.md>).

## Not covered — and why

The features the replaced stack has and Silver deliberately does not. Each row is a **decision**, not an oversight: the second column says why, the third says where the surface Silver has instead is written down.

| Feature | Why Silver does not have it | Where the decision lives |
|---|---|---|
| Generics | Silver's type system is closed: the primitive set, `T[]`, `tuple<...>`, `dict<K,V>`, `struct`, `class`, `found`, `enum`. A user-defined type parameter would need a variance and constraint story Silver does not have. | [02. functions](<02. functions.md>) — no generic type parameters |
| Type-level programming (mapped, conditional, template-literal types; the utility types) | The whole family needs generics; with generics gone it goes with them. | [19. type narrowing and guards](<19. type narrowing and guards.md>) — No static narrowing |
| Decorators | A decorator is metadata attached to a declaration. Silver has no attribute or metadata surface, and the dialect layers build on the class block instead. | [03. classes](<03. classes.md>) — the whole class surface |
| Type compatibility, structural typing, variance | Silver's types are **nominal**: two classes are related only through `extends` or a `found` foundation. | [03. classes](<03. classes.md>) — a class may list several parents |
| Generators and iterator values | Silver iterates with `foreach` over a collection. There is no `yield`, so there is no lazy sequence value to pass around. | [11. control flow](<11. control flow.md>) |
| Records | A Silver `struct` is a named-field record without value equality; there is no positional constructor and no compiler-generated equality. | [07. structs](<07. structs.md>) |
| LINQ | Silver has no query syntax and no deferred expression trees. The array methods `map`, `filter` and `reduce` are the working equivalent. | [09. arrays](<09. arrays.md>) |
| Traits and mixins | Silver has `found` blocks — a contract — and multiple inheritance, but no way to splice a block of members into a class. | [03. classes](<03. classes.md>) — the `found` block |
| Shadowing | Re-declaring a name in the same or an enclosing scope is an error. Silver wants one name, one binding. | [01. variables](<01. variables.md>) — No shadowing |
| Loop labels and `goto` | A label would let a loop body name a target outside itself; Silver's `break` and `continue` reach the nearest enclosing loop only. | [11. control flow](<11. control flow.md>) — there are no loop labels |
| `do...while` | Silver has `while` and the range `for`; there is no post-test loop. | [11. control flow](<11. control flow.md>) |
| Runtime type tests (`typeof`, `instanceof`) | Silver's `is` reads only `null` and `not null`; `is <Type>` is a compile error. A typed `match` pattern parses but does not discriminate. | [19. type narrowing and guards](<19. type narrowing and guards.md>) — A typed pattern does not narrow |
| Named arguments | A call passes its arguments in order. The parameter names are not part of the call site. | [02. functions](<02. functions.md>) |
| Computed property accessors (`get` / `set`) | Silver has `read only prop` (a value set once) and `visible prop` (public read, private write) — data, not a computed accessor pair. | [03. classes](<03. classes.md>) |
| Spread into a call | `f(...arr)` does not parse. The array **literal** spread `[...a, ...b]` works, and the variadic parameter `int ... nums` receives the array. | [02. functions](<02. functions.md>), [09. arrays](<09. arrays.md>) |
| `unsafe` code and raw pointers | Silver is a memory-safe language: there is no escape hatch to raw memory. The `fixed` / `live` / `once` / `local` keywords are the whole of the memory-safety surface. | [02. functions](<02. functions.md>) — the memory-safety declaration keywords |
| Indexers on a class | A class member is a field, a prop, a method or an associated function; there is no computed `this[i]`. A `dict` is the indexed thing. | [03. classes](<03. classes.md>), [10. dictionaries](<10. dictionaries.md>) |
| Extension methods | A method belongs to the class that declares it. Silver's method form is `value.method(...)` on the value's own type. | [26. callbacks and function values](<26. callbacks and function values.md>) |
| Partial classes | A class is declared in one block. The modular unit in Silver is the **module** (`mod export name;`), not a split class. | [05. modules and imports](<05. modules and imports.md>) |
| Attributes and reflection metadata | Silver has no attribute surface and no runtime reflection; a class member is only what the class block declares. | [03. classes](<03. classes.md>) |
| Expression trees | Silver has no runtime expression objects; `math.eval` is a Silver expression parser, not a tree the program can inspect. | [21. math](<21. math.md>) |
| `BigInt` | Silver's integers are 64 bits wide at runtime and `uint64` covers the unsigned range; there is no arbitrary-precision integer. | [01. variables](<01. variables.md>) |
| A `Set` type | Silver has no set: a `dict<K,V>` with a constant key is the working equivalent. | [10. dictionaries](<10. dictionaries.md>) |
| `Symbol`, `Proxy`, `Reflect`, weak references | These are runtime-introspection and garbage-collection surfaces. Silver has neither. | no core page — a runtime-design decision |
| Interop with another language's runtime | Silver reaches the platform's own exports directly and never bridges to another language's runtime. | [30. os regions and the preprocessor](<30. os regions and the preprocessor.md>) — the platform layer |

## Rules and edge cases

The table other agents rely on. Every row was verified against the three implementations in this repository while these pages were written.

| Construct | Rule | Why it matters |
|---|---|---|
| `state` | **Not a Silver keyword.** It is a Tarantula dialect keyword introduced by that project | Core Silver has no `state`; a dialect adds it |
| `s[i]` vs `s.charAt(i)` | `s.charAt(i)` returns a space out of range; `s[i]` throws "index out of range" | One reads, one is checked — choose deliberately |
| `int("abc")` | A runtime string yields `0` on every engine; the same string as a **literal** is a compile error on the bootstrap compiler only — the self-hosted compiler and the interpreter accept it and yield `0` | Literals are checked at compile time, runtime strings are not |
| `int("99999999999999999999")` | Wraps modulo 2^64; it never saturates | Overflow is modular everywhere in the language |
| String equality | `==` is the only spelling; it compares content, byte-wise, case-sensitive | One `==` across the whole language |
| String ordering | `<` compares ordinally: `"Z" < "a"`, and a prefix is the smaller string | Never hand-roll a prefix comparison |
| Float-to-string | `100.0` renders `"100"` on the compilers, `"100.0"` in the interpreter | Do not assert on float renderings across engines |
| `>> expr;` | Returns only as the **last** statement of a function. The bootstrap compiler evaluates it and then **continues** the body | Keep it in final position or use `return` |
| `<<` | One-line function body after a parameter list; ownership move in front of a value | Position decides |
| Match arm separator | `;` after every expression-bodied arm; a `,` is rejected by both compilers | Use `;` |
| `for (int i as 0 to 5)` | The upper bound is exclusive — `0`..`4` | Same half-open rule as `a[1..4]` |
| `arr.length` vs `arr.length()` | `.length` is a field. The call form returns `0` on the self-host and errors on the interpreter | Use the field for arrays |
| `read only prop` | Set exactly once by its initializer; any later store is a compile error | It is data, not a getter method |
| `visible prop` | Public read; a write from outside the declaring class throws `VisibleWriteException` — a subclass counts as outside | Declare it for a publicly readable, privately writable value |
| `shared` | Module level only, one machine word (`int` / `int64` / `uint` / `uint64`), mutable, atomic updates | The one program-wide slot a thread may write |
| `shared` | `counter = counter + 1` is refused — the read and the write are not atomic; write `counter++` or `counter += 1` | Only the atomic spellings are allowed |
| `alias` | May not name a `mut` binding; the aliased variable must be in the same scope, and a module-level `alias` is not visible inside `main()` | A value may be aliased or mutated, never both — declare the alias next to its source |
| `new` into a string literal | `"abc"[0] = 65;` is refused at compile time | A literal is program constant data |
| Union types `<A \| B>` | **Not portable.** The bootstrap accepts them only as a class field type; the self-host accepts them as a return type and a local type but not as a parameter or a field type; the interpreter accepts them everywhere | Use nullable types plus `try` / `catch` |
| `import {x as y} from mod;` | **Not supported.** Both compilers refuse it; the interpreter parses it but never binds the alias | Import the module and qualify the call |
| `object` literal | Only the empty literal `{}` parses; `{ key = value }` is rejected everywhere | Assign the fields after `= {}` |
| `kvp<K, V>` | Declares, but a local `kvp` binding faults at runtime on both compilers | Use `dict<K, V>` |
| `ref m = marker;` | The unit-struct binding form does not parse | `def marker;` alone is fine |
| `sleep(1s)` | The duration literal does not parse | `sleep(1000)` takes milliseconds |
| `end(1)` | Only `sys.end(1)` exists — there is no global `end` builtin | Use `exit(1)` |
| `not in` | Parentheses are required | `("a" not in ["b"])` |
| Import resolution | An import resolves by **file** name; `mod export compiler;` inside `other.sr` names the module `compiler`, reached as `compiler.member()` | The file locates the module, the declaration names it |
| `os.name` / `os.version` / `os.build` | Work on the self-hosted compiler; the bootstrap answers `os.type()` only, and the interpreter answers null | Do not depend on the OS identity in portable code |
| `int ref x = 5;` | The `ref` binding modifier is accepted by the bootstrap only; the self-host and the interpreter reject it | Do not write it in portable code |
| Module-level `mut` | `int mut g = 1;` at module level is rejected by the interpreter; it works at function scope everywhere | Use `shared` for mutable module state |
| `catch (Exception e)` | The caught type must be imported — `import {Exception} from exception;` — or the instance is unresolved and `e.message` reads garbage | Import the class you catch |
| `assert` | Throws on the bootstrap compiler and the interpreter; the self-hosted compiler does not throw at all | Do not use it to stop a program |
| `.pad` / `.padLeft` / `.padRight` | The self-hosted compiler's output fails to start (0xC0000135); the other two are correct | Avoid them in code that must build everywhere |
| `.toChars()` | Faults on the self-hosted compiler (0xC0000005) | Prefer `s[i]` |
| `.repeat(n)` | The self-hosted compiler returns a wrong value (an address) | Verify before relying on it |
| `.charCodeAt(i)` | Returns `0` on the self-hosted compiler; the interpreter has no such method | Use `int(s[i])` |
| `uint64` to string | Renders unsigned decimal through `18446744073709551615` | A negative-looking value means the value wrapped |
| `<Type> name` match pattern | Parses on the bootstrap compiler and the interpreter but matches **every** value; the self-hosted compiler refuses the syntax | Write the guard by hand — see [19. type narrowing and guards](<19. type narrowing and guards.md>) |
| `is <Type>` | A compile error: only `is null` and `is not null` are supported | There is no `instanceof` in Silver |
| `fixed` | A **reserved word** — a variable may not be named `fixed` | The parse error reads "you forgot to put a semicolon" |
| Named arguments | `greet(name: "Alice")` does not parse | A call passes its arguments in order |
| `f(...arr)` | Spread into a call does not parse; the array **literal** spread `[...a, ...b]` does | Use the variadic parameter |
| The `async` module | The **self-hosted compiler refuses it**: `GuardError: OverloadArity` at `async.sr:157` | Only the bootstrap compiler runs it — see [28. async and tasks](<28. async and tasks.md>) |
| The `threads` module | The **interpreter has no threads**: "undefined function 'CreateThread'" | Threads are a compiler-only capability |
| `regex.split` | Returns a pointer instead of the array on the self-hosted compiler; the other two engines are correct | Split with `string.split` when the delimiter is literal |
| `json.stringify` of a parsed value | Renders the number as a quoted string on the bootstrap compiler, as a pointer on the self-hosted compiler, and as a number in the interpreter | Build the value with `json.objectValue` and `json.set` |
| `json.beautify` | Returns a pointer instead of the text on the bootstrap compiler | Use it on the self-hosted compiler and the interpreter only |
| `crypto.randomBytes` | Fails in the interpreter: the platform random export is not resolvable there | Use it in code that builds and runs on a compiler |
