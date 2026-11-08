> [!IMPORTANT]
> The GitHub account `@wuiproject` was migrated to `@wui-js` to match the name with the NPM account.

[English](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-en.md) |
[Español](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-es.md)
---

# Change Log

## [v0.3.0] - 2026-11-07

Features:

1. `WUIAvatarpicker` `0.1` graduated to `wuijs-main-lib` (v0.16.1); removed from `@wui-js/lab`.
2. `WUIHttp` `0.1` graduated to `wuijs-main-lib` (v0.16.1); removed from `@wui-js/lab`.
3. Updated `WUICodebox` class version to `0.3`.
	- Added the `--wui-codebox-textsize` CSS variable and the `--wui-codebox-token-*` default values in `wui-codebox-0.3.root.css`, and the `data-style="theme"` style, which inherits the highlighting colors from the page (WUIPluginBodyTheme).
4. Updated `WUIMarkdown` class version to `0.3`.
	- Added the `--wui-markdown-code-textsize` and `--wui-markdown-codebox-textsize` CSS variables, and `--wui-markdown-iframe-bgcolor` is applied as the `<iframe>` background.
5. Updated `WUITree` class version to `0.3`.
	- Added the `--wui-tree-node-textsize` CSS variable.
	- Renamed the `--wui-tree-node-horizpadding` and `--wui-tree-node-vertpadding` CSS variables to `--wui-tree-node-horizontalpadding` and `--wui-tree-node-verticalpadding`.
6. `WUITree` `0.3` graduated to `wuijs-main-lib` (v0.17.0); removed from `@wui-js/lab`.
7. `WUICodebox` `0.3` graduated to `wuijs-main-lib` (v0.17.0); removed from `@wui-js/lab`.
8. `WUIMarkdown` `0.3` graduated to `wuijs-main-lib` (v0.17.0); removed from `@wui-js/lab`.

## [v0.2.0] - 2026-07-23

Features:

1. Moved `tree`, `codebox` and `markdown` from `wuijs-webdocs`
   (`src/docs/html/libraries/wui-js/lab/`) into `@wui-js/lab`, with full documentation added to
   `docs/README-en.md` / `docs/README-es.md`.

## [v0.1.0] - 2026-07-23

Features:

1. Extracted `avatarpicker` and `http` from `io.docunity.www` (`src/www/ui/libraries/wui-js/lab/`) into
   their own library, formalizing them under `@wui-js/lab`.
