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
| **Versión librería**  | `0.2.0` ([Registro de Cambios](https://github.com/wui-js/wuijs-lab-lib/blob/main/docs/CHANGELOG-es.md)) |
| **Paquete NPM**       | `@wui-js/lab` ([npm](https://www.npmjs.com/package/@wui-js/lab)) |
| **Versión documento** | `0.2.0.20260723.0` |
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
| `WUICodebox`       | `codebox/`      | `0.2`   |
| `WUIHttp`          | `http/`         | `0.1`   |
| `WUIMarkdown`      | `markdown/`     | `0.2`   |
| `WUITree`          | `tree/`         | `0.2`   |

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

## WUITree (`tree/`, v0.2)

Renderiza un árbol de nodos colapsable/expandible a partir de un array de objetos plano — sin dependencia
externa, anima expand/collapse vía transiciones de `height`.

**Propiedades del constructor**

| Propiedad  | Tipo       | Default        | Descripción |
| ---------- | ---------- | -------------- | ----------- |
| `selector` | `string`   | `".wui-tree"`  | Selector CSS del contenedor donde se renderiza el árbol. |
| `nodes`    | `array`    | `[]`           | Árbol de nodos. Cada nodo: `{ id, text, nodes?, iconClass?, iconImage?, iconType?, opened?, enabled?, onClick? }`. `iconType` acepta los íconos incorporados `"folder"` / `"file"` (mutuamente excluyente con `iconClass`/`iconImage`, gana la primera coincidencia). |
| `target`   | `string`   | `null`         | `id` de nodo a expandir automáticamente al llamar `print()`. |
| `onClick`  | `function` | `null`         | Handler global de click `(id, isLeaf, isOpen) => void`, se invoca salvo que el nodo defina su propio `onClick`. |

**Métodos**

| Método                | Descripción |
| ---------------------- | ----------- |
| `init()`                | Llama a `print()` si `nodes` no está vacío. |
| `print()`               | Renderiza el árbol dentro de `selector`, conecta los handlers de click/expand, y expande el camino hacia `target` si está definido. |
| `expandAll()`           | Expande todas las ramas de inmediato (sin transición). |
| `collapseAll()`         | Colapsa todas las ramas de inmediato (sin transición). |

Los nodos deshabilitados (`enabled: false`) se renderizan con clase `.disabled` e ignoran clicks. Un nodo
con `nodes` renderiza `<ul>` anidados; hoja vs. rama se infiere de `Array.isArray(node.nodes) &&
node.nodes.length`.

## WUICodebox (`codebox/`, v0.2)

Resaltador de sintaxis del lado del cliente y wrapper de copiar-al-portapapeles para bloques `<pre>` —
basado en tokenizador por regex, sin dependencia externa. Soporta `txt`, `json`, `html`, `xml`, `css`,
`js`, `ts`, `python`, `ruby`, `php`, `perl`, `bash`, `markdown`, `java`, `kotlin`, `swift` (más alias
comunes, ej. `py`, `rb`, `sh`, `md`, `kt`, `jsx`).

**Propiedades del constructor**

| Propiedad             | Tipo      | Default        | Descripción |
| ---------------------- | --------- | -------------- | ----------- |
| `selector`              | `string`  | `".wui-codebox"` | Selector CSS que se aplica contra cada `<pre>` a resaltar. |
| `type`                  | `string`  | `"txt"`        | Lenguaje por defecto cuando no se detecta desde la lista de clases del elemento (ver `#detectType`). |
| `style`                 | `string`  | `"default"`    | Se escribe en `data-style` de cada elemento resaltado — selecciona el tema CSS. |
| `lineNumbering`         | `boolean` | `true`         | Antepone una columna de numeración de línea (`<span class="ln">`) a cada línea. |
| `copyButton`            | `boolean` | `true`         | Inserta un `<button>` de copiar-al-portapapeles junto al elemento. |
| `copyButtonPosition`    | `string`  | `"top-right"`  | `"top-right"` o `"bottom-right"` — punto de inserción del botón como hermano del elemento. |

**Métodos**

| Método                               | Descripción |
| -------------------------------------- | ----------- |
| `init()`                               | Registra los SVG de íconos copy/copied incorporados como variables CSS (`--wui-codebox-{name}icon-src`) si el tema no los definió, y llama a `highlightAll()`. |
| `highlightContent(content, options)`   | Retorna el HTML resaltado para texto plano, sin tocar el DOM. `options.type`/`options.lineNumbering` sobrescriben los defaults de la instancia. |
| `highlightElement(element, options)`   | Resalta un elemento puntual in place; el lenguaje se autodetecta desde la lista de clases del elemento (una clase que coincida con un tipo/alias conocido). Gestiona el ciclo de vida del botón de copiar. |
| `highlightAll(options)`                | Vuelve a consultar `selector` y llama `highlightElement` en cada coincidencia. |
| `getElements()`                        | Retorna el último conjunto de elementos coincidentes. |
| `getButtonElements()`                  | Retorna los elementos `<button>` de copiar actualmente asociados a bloques de código coincidentes. |
| `destroy()`                            | Limpia la referencia interna de elementos (no elimina nodos del DOM). |

La detección de lenguaje en `highlightElement` lee el propio `classList` del elemento (cualquier clase
distinta de `wui-codebox` que resuelva vía la tabla interna de alias) — así `<pre class="wui-codebox
js">` es suficiente, `type` en la instancia es solo el fallback.

## WUIMarkdown (`markdown/`, v0.2)

Parser de Markdown a HTML pensado para sitios de documentación — encabezados con numeración automática e
índice navegable (compatible con la forma de `nodes` de `WUITree`), tablas, listas (incl. anidadas + bloques
de código dentro de ítems de lista), callouts de blockquote (`> [!NOTE]`, `TIP`, `IMPORTANT`, `WARNING`,
`CAUTION`), bloques de código con fences, y reglas de reescritura de enlaces. Sin dependencia externa.

**Propiedades del constructor**

| Propiedad                  | Tipo      | Default                 | Descripción |
| ---------------------------- | --------- | ------------------------ | ----------- |
| `content`                     | `string`  | `""`                     | Fuente Markdown (también sobreescribible por llamada vía `parse({ content })`). |
| `lang`                        | `string`  | `"es"`                   | Código de idioma de 2 letras, agregado como clase en los blockquotes de callout. |
| `strict`                      | `boolean` | `true`                   | Con `false`, una fila de tabla con todas las celdas vacías se trata como cuerpo sin encabezado en vez de fila de header. |
| `ignoreTitles`                | `array`   | `[]`                     | Líneas de encabezado exactas (ej. `"## Interno"`) cuyo subárbol se parsea a HTML pero se excluye del `index` retornado y de la numeración. |
| `includeOrderInTitles`        | `boolean` | `true`                   | Antepone al texto del encabezado renderizado su orden calculado (`"2.1. Título"`). |
| `includeOrderInMainTitle`     | `boolean` | `false`                  | Con `true`, los números de orden de nivel superior (`h1`) también se incluyen; si no, se recorta el segmento inicial. |
| `targetPrefix`                | `string`  | `"wui-markdown-title"`   | Prefijo para los `id` de anchor de encabezado generados (`{prefix}-{orden}`, puntos reemplazados por guiones). |
| `preClass`                    | `string`  | `"wui-codebox"`          | Clase aplicada a los bloques `<pre>` renderizados — este es el punto de integración con `WUICodebox`. |
| `forceAbsolutePaths`          | `boolean` | `false`                  | Resuelve URLs relativas de enlace/imagen contra `parse({ source })` (la URL propia del documento). |
| `githubUserContent`           | `boolean` | `false`                  | Reescribe URLs `github.com/.../blob/...` a sus equivalentes `raw.githubusercontent.com`. |
| `linkRules`                   | `array`   | `[]`                     | `[{ regexp, href?, target?, onclick? }]` — la primera regla que coincida sobrescribe el `href`/`target`/`onclick` final de un enlace; la URL original se conserva en `data-href`. |

**Métodos**

| Método                  | Descripción |
| ------------------------ | ----------- |
| `init()`                  | Registra los SVG de íconos de callout incorporados como variables CSS (`--wui-markdown-{name}icon-src`) si el tema no los definió. |
| `parse(options = {})`     | Parsea `options.content` (o el `content` de la instancia) y retorna `{ index, htmlContent }`. `index` es un array de nodos compatible con `WUITree` (`{ id, text, nodes }`) construido desde la estructura de encabezados; cada opción tiene su override por llamada (`options.lang`, `options.source`, etc). |

Los fences de código renderizados (dentro de párrafos, listas o blockquotes) obtienen `class="{preClass}
{lang}"` — la integración prevista es enlazar la salida de `WUIMarkdown` directamente con `new
WUICodebox({ selector: ".wui-codebox" }).highlightAll()`; `preClass` existe específicamente para poder
redirigir ese enlace si hace falta.
