# 📝 Plantilla de memoria — Actividad 2.1

Copia el bloque de abajo con el botón :material-content-copy: de su esquina y guárdalo como `entregas/tema2/actividad-2.1/actividad-2.1.md`.

- Escribe tus respuestas debajo de cada pregunta. No borres las preguntas.
- Responde cada reflexión **después** de hacer el paso, con lo que has visto.
- Guarda las capturas en `img/` y enlázalas con rutas relativas.
- Documenta decisiones y resultados, no cada comando: el Dockerfile y el historial ya están en el repositorio.

Enunciado: [Actividad 2.1](../actividad_2_1.md) · Ayuda: [Guía 2.1](../guia_2_1.md)

````markdown
# Actividad 2.1 — Ejecutar, inspeccionar y publicar

## 1. Primer contenedor y diagnóstico

- Sistema operativo del contenedor `web-1`:
- Directorio desde el que sirve Nginx sus ficheros:

Evidencia 1 — `web-1` en ejecución y logs con una petición correcta y otra fallida:

![web-1 y sus logs](img/evidencia-1-logs.png)

## 2. Imagen frente a contenedor

| Prueba | ¿Se conserva la modificación? |
|---|---|
| `stop` + `start` de `web-1` |  |
| `web-2` recién creado desde la misma imagen |  |
| Eliminar y recrear `web-1` |  |

Evidencia 2 — `web-1` y `web-2` con contenido distinto:

![web-1 y web-2](img/evidencia-2-dos-contenedores.png)

**¿Por qué `stop` y `start` conservaron el cambio?**

-

**¿Por qué `web-1` y `web-2` podían tener ficheros diferentes si salen de la misma imagen?**

-

**¿Por qué eliminar y recrear `web-1` hizo desaparecer la modificación?**

-

**¿Qué problema tendría este comportamiento si el fichero modificado tuviera datos importantes? ¿Qué mecanismo lo evitaría?**

-

## 3. Imagen de base de datos

**El Dockerfile está en `practicas/docker/db/` y los scripts en `escaparate/db/`. ¿Qué contexto usaste al construir y por qué?**

-

Evidencia 3 — consulta sobre `bd-2` con resultado 8 (sin contraseñas):

![Consulta en bd-2](img/evidencia-3-consulta.png)

**Reflexión. La imagen ha funcionado con dos configuraciones distintas. ¿Dónde estaban esos valores, si no estaban dentro de la imagen? ¿Qué problema tendría escribir una contraseña real en el Dockerfile?**

-

## 4. Publicación en GHCR

- Referencia publicada: `ghcr.io/<usuario>/escaparate-db:1.0.0`

Evidencia 4 — paquete público y descarga posterior sin copia local:

![Paquete y descarga](img/evidencia-4-ghcr.png)

## 5. Incidencias

**¿Qué falló durante la actividad y cómo lo resolviste? Si no falló nada, escríbelo.**

-
````
