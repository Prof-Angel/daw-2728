# 📝 Plantilla de memoria — Actividad 2.2

Copia el bloque de abajo con el botón :material-content-copy: de su esquina y guárdalo como `entregas/tema2/actividad-2.2/actividad-2.2.md`.

- Escribe tus respuestas debajo de cada pregunta. No borres las preguntas.
- No copies los Dockerfile en la memoria: ya están en `practicas/docker/app/`. Enlázalos si quieres referirte a ellos.
- Tus tiempos no tienen que coincidir con los de nadie: se evalúa cómo los interpretas.

Enunciado: [Actividad 2.2](../actividad_2_2.md) · Ayuda: [Guía 2.2](../guia_2_2.md)

````markdown
# Actividad 2.2 — Empaquetar Escaparate

Ficheros técnicos: [Dockerfile.ingenuo](../../../practicas/docker/app/Dockerfile.ingenuo) · [Dockerfile](../../../practicas/docker/app/Dockerfile) · [.dockerignore](../../../escaparate/.dockerignore)

## 1. La aplicación que empaqueto

| Pregunta | Respuesta | Dónde lo he encontrado |
|---|---|---|
| Herramienta de compilación |  |  |
| Fichero de dependencias |  |  |
| Artefacto generado y carpeta |  |  |
| Versión de Java |  |  |
| Puerto |  |  |
| Variables de conexión a PostgreSQL |  |  |

## 2. Versión ingenua

Evidencia 1 — Escaparate funcionando y tamaño de `escaparate:ingenua`:

![Imagen ingenua](img/evidencia-1-ingenua.png)

**Al reconstruir tras cambiar una clase (paso 3), ¿qué pasos se reutilizaron y cuál fue el primero que tuvo que repetirse?**

-

## 3. Versión optimizada

Evidencia 2 — tamaño de las dos imágenes y usuario de la optimizada:

![Comparación y usuario](img/evidencia-2-optimizada.png)

Evidencia 3 — pasos reutilizados al reconstruir la optimizada:

![Caché de la optimizada](img/evidencia-3-cache.png)

## 4. Comparación con datos

| | Construcción inicial | Tras modificar código | `SIZE` final |
|---|---:|---:|---:|
| **Ingenua** |  |  |  |
| **Optimizada** |  |  |  |

**¿Qué trabajo reutilizó la imagen optimizada que la ingenua tuvo que repetir?**

-

**¿Qué contiene la imagen ingenua que la final no necesita? Indica al menos tres elementos.**

-

**¿Qué mejora explica principalmente la reducción del tiempo de reconstrucción?**

-

**¿Qué mejora explica principalmente la reducción de tamaño?**

-

**¿Qué decisiones mejoran la seguridad aunque no reduzcan el tiempo de construcción?**

-

## 5. Publicación

Evidencia 4 — Pull Request con las dos comprobaciones en verde y paquete con `sesion-04` y `latest`:

![Pull Request](img/evidencia-4a-pull-request.png)
![Paquete GHCR](img/evidencia-4b-ghcr.png)

**Reflexión. Si hoy descargas `latest` y mañana esa etiqueta apunta a otra imagen, ¿qué podría pasar al repetir el despliegue? ¿Qué referencia usarías para describir esta práctica de forma reproducible?**

-

## 6. Incidencias

**¿Qué falló durante la actividad y cómo lo resolviste? Si no falló nada, escríbelo.**

-
````
