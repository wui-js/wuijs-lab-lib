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
| **Library version**  | `0.3.0` ([Change Log](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-en.md)) |
| **NPM package**      | `@wui-js/lab` ([npm](https://www.npmjs.com/package/@wui-js/lab)) |
| **Document version** | `0.3.0.20261107.0` |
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

### About the WUI/JS Project

WUI/JS Lab Lib is part of the WUI/JS project, which currently consists of 8 repositories:

-	[https://github.com/wui-js/wuijs-main-lib](https://github.com/wui-js/wuijs-main-lib)<br>
	UI Main library.<br><br>
-	[https://github.com/wui-js/wuijs-data-lib](https://github.com/wui-js/wuijs-data-lib)<br>
	Reference Data library.<br><br>
-	[https://github.com/wui-js/wuijs-plugins-lib](https://github.com/wui-js/wuijs-plugins-lib)<br>
	UI Plugins library.<br><br>
-	[https://github.com/wui-js/wuijs-views-lib](https://github.com/wui-js/wuijs-views-lib)<br>
	UI Views library.<br><br>
-	[https://github.com/wui-js/wuijs-environment-lib](https://github.com/wui-js/wuijs-environment-lib)<br>
	UI Bridge library between web environments and native web rendering engines.<br><br>
-	[https://github.com/wui-js/wuijs-lab-lib](https://github.com/wui-js/wuijs-lab-lib)<br>
	Experimental UI components library.<br><br>
-	[https://github.com/wui-js/wuijs-specs-lib](https://github.com/wui-js/wuijs-specs-lib)<br>
	Universal code and content Specifications library.<br><br>
-	[https://github.com/wui-js/wuijs-demos](https://github.com/wui-js/wuijs-demos)<br>
	Repository with demos and usage examples for the project libraries.<br><br>

## Classes

There are currently no classes in `wuijs-lab-lib`: `WUITree`, `WUICodebox` and `WUIMarkdown` graduated to `wuijs-main-lib` (v0.17.0).

## Install

```
npm install @wui-js/lab
```

## Implementation

No build process — files are served directly from `node_modules/@wui-js/lab/<class>/`.

