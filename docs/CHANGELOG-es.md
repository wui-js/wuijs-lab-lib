> [!IMPORTANT]
> La cuenta de GitHub `@wuiproject` fue migrada a `@wui-js` para coincidir con el nombre de la cuenta de NPM.

[English](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-en.md) |
[Español](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-es.md)
---

# Registro de Cambios

## [v0.3.0] - 2026-11-07

Novedades:

1. Se gradúa `WUIAvatarpicker` `0.1` hacia `wuijs-main-lib` (v0.16.1); se elimina de `@wui-js/lab`.
2. Se gradúa `WUIHttp` `0.1` hacia `wuijs-main-lib` (v0.16.1); se elimina de `@wui-js/lab`.
3. Se actualizó versión clase `WUICodebox` a `0.3`.
	- Se agregaron la variable CSS `--wui-codebox-textsize` y los valores por defecto de `--wui-codebox-token-*` en `wui-codebox-0.3.root.css`, y el estilo `data-style="theme"`, que hereda los colores de resaltado de la página (WUIPluginBodyTheme).
4. Se actualizó versión clase `WUIMarkdown` a `0.3`.
	- Se agregaron las variables CSS `--wui-markdown-code-textsize` y `--wui-markdown-codebox-textsize`, y `--wui-markdown-iframe-bgcolor` se aplica como fondo de los `<iframe>`.
5. Se actualizó versión clase `WUITree` a `0.3`.
	- Se agregó la variable CSS `--wui-tree-node-textsize`.
	- Se renombraron las variables CSS `--wui-tree-node-horizpadding` y `--wui-tree-node-vertpadding` a `--wui-tree-node-horizontalpadding` y `--wui-tree-node-verticalpadding`.
6. Se gradúa `WUITree` `0.3` hacia `wuijs-main-lib` (v0.17.0); se elimina de `@wui-js/lab`.
7. Se gradúa `WUICodebox` `0.3` hacia `wuijs-main-lib` (v0.17.0); se elimina de `@wui-js/lab`.
8. Se gradúa `WUIMarkdown` `0.3` hacia `wuijs-main-lib` (v0.17.0); se elimina de `@wui-js/lab`.

## [v0.2.0] - 2026-07-23

Novedades:

1. Se mueven `tree`, `codebox` y `markdown` desde `wuijs-webdocs`
   (`src/docs/html/libraries/wui-js/lab/`) hacia `@wui-js/lab`, con documentación completa agregada en
   `docs/README-en.md` / `docs/README-es.md`.

## [v0.1.0] - 2026-07-23

Novedades:

1. Se extraen `avatarpicker` y `http` desde `io.docunity.www` (`src/www/ui/libraries/wui-js/lab/`) hacia
   una librería propia, formalizándolos bajo `@wui-js/lab`.
