> [!IMPORTANT]
> The GitHub account `@wuiproject` was migrated to `@wui-js` to match the name with the NPM account.

[English](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/README-en.md) |
[Español](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/README-es.md)
---

# wuijs-lab-lib

<p align="center">
	<img src="https://github.com/wui-js/wuijs-lab-lib/blob/main/imgs/logo/wuijs-logotype-color.svg" width="220" height="220">
</p>

|                      | |
| -------------------- | --- |
| **Library name**     | `wuijs-lab-lib` |
| **Library version**  | `0.2.0` ([Change Log](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-en.md)) |
| **NPM package**      | `@wui-js/lab` ([npm](https://www.npmjs.com/package/@wui-js/lab)) |
| **Document version** | `0.2.0.20260723.0` |
| **License**          | `Apache License 2.0` |
| **Author**           | `Sergio E. Belmar V. <wuijs.project@gmail.com>` |
| **Repository**       | [https://github.com/wui-js/wuijs-lab-lib](https://github.com/wui-js/wuijs-lab-lib) |
| **Documentation**    | [https://docs.wuijs.dev](https://docs.wuijs.dev) |
| **Website**          | [https://wuijs.dev](https://wuijs.dev) |

## About

`wuijs-lab-lib` holds experimental WUI/JS components that have not yet reached the stability bar of
`wuijs-main-lib`. Components here follow the same conventions (ES6 classes, private fields, `static
version`, `--wui-*` CSS custom properties, no build process) but their API may change between minor
versions without a deprecation cycle.

A component graduates out of `lab` into `wuijs-main-lib` once its API is considered stable across at
least one consuming project.

## Classes

| Class              | Directory       | Version |
| ------------------ | --------------- | ------- |
| `WUIAvatarpicker`  | `avatarpicker/` | `0.1`   |
| `WUICodebox`       | `codebox/`      | `0.2`   |
| `WUIHttp`          | `http/`         | `0.1`   |
| `WUIMarkdown`      | `markdown/`     | `0.2`   |
| `WUITree`          | `tree/`         | `0.2`   |

## Install

```
npm install @wui-js/lab
```

## Implementation

No build process — files are served directly.

```html
<script src="node_modules/@wui-js/lab/avatarpicker/wui-avatarpicker-0.1.js"></script>
<link rel="stylesheet" href="node_modules/@wui-js/lab/avatarpicker/wui-avatarpicker-0.1.css">
```

## WUITree (`tree/`, v0.2)

Renders a collapsible/expandable node tree from a plain object array — no external dependency, animates
expand/collapse via `height` transitions.

**Constructor properties**

| Property   | Type       | Default        | Description |
| ---------- | ---------- | -------------- | ----------- |
| `selector` | `string`   | `".wui-tree"`  | CSS selector of the container the tree is rendered into. |
| `nodes`    | `array`    | `[]`           | Node tree. Each node: `{ id, text, nodes?, iconClass?, iconImage?, iconType?, opened?, enabled?, onClick? }`. `iconType` accepts the built-in icons `"folder"` / `"file"` (mutually exclusive with `iconClass`/`iconImage`, first match wins). |
| `target`   | `string`   | `null`         | Node `id` to auto-expand the path to on `print()`. |
| `onClick`  | `function` | `null`         | Global click handler `(id, isLeaf, isOpen) => void`, called unless the node defines its own `onClick`. |

**Methods**

| Method               | Description |
| -------------------- | ----------- |
| `init()`              | Calls `print()` if `nodes` is non-empty. |
| `print()`             | Renders the tree into `selector`, wires click/expand handlers, and expands the path to `target` if set. |
| `expandAll()`         | Expands every branch immediately (no transition). |
| `collapseAll()`       | Collapses every branch immediately (no transition). |

Disabled nodes (`enabled: false`) render with a `.disabled` class and ignore clicks. A node with `nodes`
renders nested `<ul>`s; leaf vs. branch is inferred from `Array.isArray(node.nodes) && node.nodes.length`.

## WUICodebox (`codebox/`, v0.2)

Client-side syntax highlighter and copy-to-clipboard wrapper for `<pre>` blocks — regex-tokenizer based,
no external dependency. Supports `txt`, `json`, `html`, `xml`, `css`, `js`, `ts`, `python`, `ruby`, `php`,
`perl`, `bash`, `markdown`, `java`, `kotlin`, `swift` (plus common aliases, e.g. `py`, `rb`, `sh`, `md`,
`kt`, `jsx`).

**Constructor properties**

| Property             | Type      | Default        | Description |
| --------------------- | --------- | -------------- | ----------- |
| `selector`             | `string`  | `".wui-codebox"` | CSS selector matched against every `<pre>` to highlight. |
| `type`                 | `string`  | `"txt"`        | Default language when not detected from the element's class list (see `#detectType`). |
| `style`                | `string`  | `"default"`    | Written to `data-style` on each highlighted element — selects the CSS theme. |
| `lineNumbering`        | `boolean` | `true`         | Prepends a line-number gutter (`<span class="ln">`) to each line. |
| `copyButton`           | `boolean` | `true`         | Inserts a copy-to-clipboard `<button>` adjacent to the element. |
| `copyButtonPosition`   | `string`  | `"top-right"`  | `"top-right"` or `"bottom-right"` — sibling insertion point of the copy button. |

**Methods**

| Method                              | Description |
| ------------------------------------ | ----------- |
| `init()`                             | Registers the built-in copy/copied icon SVGs as CSS vars (`--wui-codebox-{name}icon-src`) if not already set by the theme, then calls `highlightAll()`. |
| `highlightContent(content, options)` | Returns the highlighted HTML string for raw text, without touching the DOM. `options.type`/`options.lineNumbering` override the instance defaults. |
| `highlightElement(element, options)` | Highlights a single element in place; language is auto-detected from the element's class list (a class matching a known type/alias). Manages the copy button lifecycle. |
| `highlightAll(options)`              | Re-queries `selector` and calls `highlightElement` on every match. |
| `getElements()`                      | Returns the last set of matched elements. |
| `getButtonElements()`                | Returns the copy `<button>` elements currently paired with matched code blocks. |
| `destroy()`                          | Clears the internal element reference (does not remove DOM nodes). |

Language detection on `highlightElement` reads the element's own `classList` (any class other than
`wui-codebox` that resolves via the internal alias table) — so `<pre class="wui-codebox js">` is enough,
`type` on the instance is only the fallback.

## WUIMarkdown (`markdown/`, v0.2)

Markdown-to-HTML parser tuned for documentation sites — headings with auto-numbering and a navigable
index (compatible with `WUITree`'s `nodes` shape), tables, lists (incl. nested + code blocks inside list
items), blockquote callouts (`> [!NOTE]`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`), fenced code blocks,
and link rewriting rules. No external dependency.

**Constructor properties**

| Property                   | Type      | Default                 | Description |
| --------------------------- | --------- | ------------------------ | ----------- |
| `content`                    | `string`  | `""`                     | Markdown source (also overridable per-call via `parse({ content })`). |
| `lang`                       | `string`  | `"es"`                   | 2-letter lang code, added as a class on callout blockquotes. |
| `strict`                     | `boolean` | `true`                   | When `false`, a table row of all-empty cells is treated as a headerless table body instead of a header row. |
| `ignoreTitles`               | `array`   | `[]`                     | Exact heading lines (e.g. `"## Internal"`) whose subtree is parsed to HTML but excluded from the returned `index` and numbering. |
| `includeOrderInTitles`       | `boolean` | `true`                   | Prefixes rendered heading text with its computed order (`"2.1. Title"`). |
| `includeOrderInMainTitle`    | `boolean` | `false`                  | When `true`, top-level (`h1`) order numbers are included too; otherwise the leading segment is stripped. |
| `targetPrefix`               | `string`  | `"wui-markdown-title"`   | Prefix for the generated heading anchor `id`s (`{prefix}-{order}`, dots replaced by dashes). |
| `preClass`                   | `string`  | `"wui-codebox"`          | Class applied to rendered `<pre>` blocks — this is the integration point with `WUICodebox`. |
| `forceAbsolutePaths`         | `boolean` | `false`                  | Resolves relative link/image URLs against `parse({ source })` (the document's own URL). |
| `githubUserContent`          | `boolean` | `false`                  | Rewrites `github.com/.../blob/...` URLs to `raw.githubusercontent.com` equivalents. |
| `linkRules`                  | `array`   | `[]`                     | `[{ regexp, href?, target?, onclick? }]` — first matching rule overrides a link's final `href`/`target`/`onclick`; original URL is preserved in `data-href`. |

**Methods**

| Method                | Description |
| ---------------------- | ----------- |
| `init()`               | Registers the built-in callout icon SVGs as CSS vars (`--wui-markdown-{name}icon-src`) if not already set by the theme. |
| `parse(options = {})`  | Parses `options.content` (or the instance's `content`) and returns `{ index, htmlContent }`. `index` is a `WUITree`-compatible node array (`{ id, text, nodes }`) built from the heading structure; every option has a matching per-call override (`options.lang`, `options.source`, etc). |

Rendered code fences (inside paragraphs, lists, or blockquotes) get `class="{preClass} {lang}"` —
pairing `WUIMarkdown` output directly with `new WUICodebox({ selector: ".wui-codebox" }).highlightAll()`
is the intended usage; `preClass` exists specifically so that pairing can be repointed if needed.
