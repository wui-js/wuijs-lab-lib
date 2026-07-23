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
| **Library version**  | `0.1.0` ([Change Log](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-en.md)) |
| **NPM package**      | `@wui-js/lab` ([npm](https://www.npmjs.com/package/@wui-js/lab)) |
| **Document version** | `0.1.0.20260723.0` |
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
| `WUIHttp`          | `http/`         | `0.1`   |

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
