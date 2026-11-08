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
| **Versión librería**  | `0.3.0` ([Registro de Cambios](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-es.md)) |
| **Paquete NPM**       | `@wui-js/lab` ([npm](https://www.npmjs.com/package/@wui-js/lab)) |
| **Versión documento** | `0.3.0.20261107.0` |
| **Licencia**          | `Licencia Apache 2.0` |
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

### Acerca del Proyecto WUI/JS

WUI/JS Lab Lib es parte del proyecto WUI/JS, que consta actualmente de 8 repositorios:

-	[https://github.com/wui-js/wuijs-main-lib](https://github.com/wui-js/wuijs-main-lib)<br>
	Librería Principal UI.<br><br>
-	[https://github.com/wui-js/wuijs-data-lib](https://github.com/wui-js/wuijs-data-lib)<br>
	Librería de Datos de referencia.<br><br>
-	[https://github.com/wui-js/wuijs-plugins-lib](https://github.com/wui-js/wuijs-plugins-lib)<br>
	Librería de Complementos UI.<br><br>
-	[https://github.com/wui-js/wuijs-views-lib](https://github.com/wui-js/wuijs-views-lib)<br>
	Librería de Vistas UI.<br><br>
-	[https://github.com/wui-js/wuijs-environment-lib](https://github.com/wui-js/wuijs-environment-lib)<br>
	Librería Puente UI entre entornos web y motores de renderizado web nativos.<br><br>
-	[https://github.com/wui-js/wuijs-lab-lib](https://github.com/wui-js/wuijs-lab-lib)<br>
	Librería de componentes UI experimentales.<br><br>
-	[https://github.com/wui-js/wuijs-specs-lib](https://github.com/wui-js/wuijs-specs-lib)<br>
	Librería de Especificaciones universales de código y contenido.<br><br>
-	[https://github.com/wui-js/wuijs-demos](https://github.com/wui-js/wuijs-demos)<br>
	Repositorio con demos y ejemplos de uso de las librerías del proyecto.<br><br>

## Clases

Actualmente no hay clases en `wuijs-lab-lib`: `WUITree`, `WUICodebox` y `WUIMarkdown` se graduaron hacia `wuijs-main-lib` (v0.17.0).

## Instalación

```
npm install @wui-js/lab
```

## Implementación

Sin build process — los archivos se sirven directamente desde `node_modules/@wui-js/lab/<clase>/`.

