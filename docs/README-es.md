> [!IMPORTANT]
> La cuenta de GitHub `@wuiproject` fue migrada a `@wui-js` para coincidir con el nombre de la cuenta de NPM.

[English](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/README-en.md) |
[Español](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/README-es.md)
---

# wuijs-lab-lib

<p align="center">
	<img src="https://github.com/wui-js/wuijs-lab-lib/blob/main/imgs/logo/wuijs-logotype-color.svg" width="220" height="220">
</p>

|                       | |
| --------------------- | --- |
| **Nombre librería**   | `wuijs-lab-lib` |
| **Versión librería**  | `0.1.0` ([Registro de Cambios](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-es.md)) |
| **Paquete NPM**       | `@wui-js/lab` ([npm](https://www.npmjs.com/package/@wui-js/lab)) |
| **Versión documento** | `0.1.0.20260723.0` |
| **Licencia**          | `Apache License 2.0` |
| **Autor**             | `Sergio E. Belmar V. <wuijs.project@gmail.com>` |
| **Repositorio**       | [https://github.com/wui-js/wuijs-lab-lib](https://github.com/wui-js/wuijs-lab-lib) |
| **Documentación**     | [https://docs.wuijs.dev](https://docs.wuijs.dev) |
| **Sitio web**         | [https://wuijs.dev](https://wuijs.dev) |

## Acerca de

`wuijs-lab-lib` contiene componentes experimentales de WUI/JS que aún no alcanzan el nivel de estabilidad
de `wuijs-main-lib`. Los componentes siguen las mismas convenciones (clases ES6, campos privados, `static
version`, CSS custom properties `--wui-*`, sin build process) pero su API puede cambiar entre versiones
menores sin ciclo de deprecación.

Un componente se gradúa desde `lab` hacia `wuijs-main-lib` una vez que su API se considera estable en al
menos un proyecto consumidor.

## Clases

| Clase              | Directorio      | Versión |
| ------------------ | --------------- | ------- |
| `WUIAvatarpicker`  | `avatarpicker/` | `0.1`   |
| `WUIHttp`          | `http/`         | `0.1`   |

## Instalación

```
npm install @wui-js/lab
```

## Implementación

Sin build process — los archivos se sirven directamente.

```html
<script src="node_modules/@wui-js/lab/avatarpicker/wui-avatarpicker-0.1.js"></script>
<link rel="stylesheet" href="node_modules/@wui-js/lab/avatarpicker/wui-avatarpicker-0.1.css">
```
