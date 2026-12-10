# 🧭 Guía 1.1: Qué se puede saber de un despliegue desde fuera

Esta guía acompaña al [enunciado de la Actividad 1.1](actividad_1_1.md). El enunciado dice **qué** conseguir; aquí tienes **cómo** hacerlo y qué hacer si algo no sale. Las respuestas van en la [plantilla de memoria](plantillas/actividad-1.1.md).

---

## Paso 1 — Prepara la carpeta y predice

En cualquier carpeta de tu equipo (no hace falta Git todavía):

```bash
mkdir -p actividad-1.1/img
```

Abre la [plantilla](plantillas/actividad-1.1.md), copia su bloque con el botón de copiar y guárdalo como `actividad-1.1/actividad-1.1.md`. Puedes editarlo con cualquier editor de texto.

Escribe las predicciones **antes** de ejecutar nada. Pistas para pensarlas:

- Una web de apuntes generada con MkDocs, ¿necesita ejecutar código en el servidor para responder?
- Una tienda con usuarios, carrito y recomendaciones, ¿puede servir la misma página a todo el mundo?

---

## Paso 2 — Cabeceras con curl

`curl -I` hace una petición `HEAD`: pide solo las cabeceras, no el contenido.

```bash
curl -I https://alejandroroig.github.io/despliegue-daw/tema1/actividad_1_1/
curl -I https://www.amazon.es/
```

Si un sitio rechaza `HEAD` (por ejemplo, con un `405`), haz un `GET` normal y descarta el cuerpo:

```bash
curl -sS -D - -o /dev/null https://www.amazon.es/
```

| Opción | Qué hace |
|---|---|
| `-sS` | Sin barra de progreso, pero mostrando los errores |
| `-D -` | Escribe las cabeceras recibidas en la pantalla |
| `-o /dev/null` | Tira el cuerpo de la respuesta |

**Qué cabeceras mirar:**

| Cabecera | Qué te puede indicar |
|---|---|
| `Server` | El software que dice estar respondiendo (puede ser un proxy o una CDN, no el servidor final) |
| `Content-Type` | Qué tipo de contenido se entrega |
| `Cache-Control`, `Age`, `Expires` | Si la respuesta se puede guardar en caché y desde hace cuánto está guardada |
| `Via`, `X-Cache`, `X-Served-By`, `X-Amz-Cf-*` | Que hay una capa intermedia: proxy o CDN |
| `Location` | Que hay una redirección (códigos 3xx) |
| `Strict-Transport-Security` | Que el sitio obliga a usar HTTPS |

!!! warning "Sobre Amazon"
    Amazon puede responder a `curl` de forma distinta que a un navegador: un `405`, un `202`, una página de desafío o cabeceras de CloudFront. **No intentes sortearlo** cambiando el agente de usuario ni de ninguna otra forma. Anótalo: también es una observación sobre cómo está protegido el sitio.

**Cómo guardar la evidencia:** haz una captura de la terminal y guárdala como `img/cabeceras-apuntes.png` y `img/cabeceras-amazon.png`. También vale redirigir la salida a un fichero de texto: `curl -I https://… > img/cabeceras-apuntes.txt`.

---

## Paso 3 — Comparar dos peticiones

```bash
curl -I https://alejandroroig.github.io/despliegue-daw/tema1/actividad_1_1/
curl -I https://alejandroroig.github.io/despliegue-daw/tema1/actividad_1_1/
```

Ponlas una encima de otra y busca diferencias. Las que más suelen cambiar son `Age`, `X-Cache` (`MISS` en la primera y `HIT` en la segunda) y `X-Served-By`.

Al interpretar, ten en cuenta:

- `X-Cache: HIT` indica que la respuesta salió de una caché intermedia, no del servidor de origen.
- Ver una CDN no te dice dónde está el servidor de origen ni con qué está hecho.
- Que una cabecera **no aparezca** no demuestra que esa capa no exista: puede estar configurada para no anunciarse.

---

## Paso 4 — DevTools, pestaña Network

1. Abre el sitio en el navegador.
2. Pulsa `F12` (o clic derecho → **Inspeccionar**) y ve a **Network / Red**.
3. Pulsa el icono 🚫 para limpiar el registro.
4. Recarga la página con `F5`.
5. Espera unos 10 segundos: algunas peticiones llegan después de la carga inicial.
6. Lee los totales en la barra inferior: *N requests*, *X transferred*.

| Dato | Dónde verlo |
|---|---|
| Peticiones y datos transferidos | Barra inferior de la pestaña Network |
| Dominios externos | Columna **Domain** (actívala con clic derecho en la cabecera de la tabla) |
| Peticiones `fetch/xhr` | Filtro **Fetch/XHR** de la barra superior |

Las peticiones `fetch/xhr` las hace el JavaScript de la página después de cargarla. Suelen indicar que la página pide datos a una API, es decir, contenido dinámico.

---

## Paso 5 — Clasificar las piezas de Amazon

Repasa en el apunte el apartado **«De qué está hecho realmente un despliegue»**: estáticos, aplicación y runtime, datos, configuración y secretos.

Para cada pieza, pregúntate en este orden:

1. ¿He **visto** algo que lo demuestre? Si es así, es **observado** y dices qué viste (una cabecera, una petición en Network…).
2. ¿Tengo **indicios** pero no una prueba? Si es así, es **inferido** y explicas tu razonamiento.
3. ¿No tengo ninguna información desde fuera? Entonces es **no observable**. Puedes añadir una suposición razonable, pero marcándola como tal.

Un ejemplo con otra pieza: *«Usa HTTPS → observado: la URL es https:// y aparece la cabecera `Strict-Transport-Security`»*.

---

## Si te sobra tiempo

**Cookies:** DevTools → **Application** (en Firefox, **Almacenamiento**) → **Cookies** → el dominio del sitio.

**Ruta inexistente:**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://www.amazon.es/ruta-inventada-12345
```

Un sitio puede devolver `404`, `403`, una redirección o incluso `200` con una página de error. Un `200` no demuestra que la ruta exista.

---

## Si algo falla

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `curl: command not found` | `curl` no está instalado | Linux: `sudo apt install curl`. En Windows 10 y 11 viene instalado: usa `curl.exe` en PowerShell |
| En PowerShell `curl -I` da un error de parámetros | `curl` es un alias de `Invoke-WebRequest` | Escribe `curl.exe -I …` |
| Amazon devuelve `405` o `202` | Rechaza `HEAD` o detecta una petición automatizada | Usa el `GET` con `-D -` y anota lo que pasa; no lo fuerces |
| Network aparece vacío | Abriste DevTools después de cargar la página | Deja DevTools abierto y recarga |
| Los totales cambian cada vez | Caché del navegador y peticiones en segundo plano | Es normal: anota un valor aproximado |
