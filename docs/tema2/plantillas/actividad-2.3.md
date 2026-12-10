# 📝 Plantilla de memoria — Actividad 2.3

Copia el bloque de abajo con el botón :material-content-copy: de su esquina y guárdalo como `entregas/tema2/actividad-2.3/actividad-2.3.md`.

- Escribe tus respuestas debajo de cada pregunta. No borres las preguntas.
- Las **predicciones** del paso 2 se escriben **antes** de cada operación. Las reflexiones, después.
- No copies el `compose.yaml` completo: enlázalo. En la evidencia 3 basta con un fragmento.
- Ninguna captura debe mostrar el contenido del secreto.

Enunciado: [Actividad 2.3](../actividad_2_3.md) · Ayuda: [Guía 2.3](../guia_2_3.md)

````markdown
# Actividad 2.3 — El conjunto entero con un comando

Ficheros técnicos: [compose.yaml](../../../practicas/compose/compose.yaml) · [.env.example](../../../practicas/compose/.env.example)

## 1. Diagnóstico del fallo inicial

**¿Qué pista encontraste en los logs de `app`? ¿Qué estaba mal y cómo lo corregiste?**

-

Evidencia 1 — logs con la pista del fallo:

![Logs del fallo](img/evidencia-1-logs.png)

Evidencia 2 — estado de los servicios y Escaparate funcionando:

![Servicios y catálogo](img/evidencia-2-funcionando.png)

**Reflexión. `app` puede usar `bd` como nombre de host. ¿Quién proporciona ese nombre y por qué no necesitas conocer la IP del contenedor?**

-

## 2. Qué persiste

### Predicciones (antes de cada operación)

- `stop` + `start`:
- `down` + `up`:
- `down -v` + `up`:

### Resultados

| Operación | ¿Contenedores conservados? | ¿Volumen conservado? | ¿Producto conservado? | ¿Imagen del producto conservada? |
|---|---|---|---|---|
| `stop` + `start` |  |  |  |  |
| `down` + `up` |  |  |  |  |
| `down -v` + `up` |  |  |  |  |

**Si `down` elimina los contenedores pero el producto reaparece, ¿dónde estaban realmente sus datos?**

-

**¿Qué ha pasado con la imagen del producto? ¿Dónde estaba guardado ese fichero y por qué no ha corrido la misma suerte que los datos?**

-

**¿Qué cambia con `down -v`? Si perdieras el volumen de una base de datos real, ¿qué necesitarías para recuperar la información?**

-

## 3. Puertos

**¿Qué diferencia hay entre que un servicio sea accesible dentro de la red de Compose y que tenga un puerto publicado en el anfitrión? ¿Por qué no publicamos el de PostgreSQL?**

-

## 4. Configuración y secretos

Evidencia 3 — fragmentos de `compose.yaml` y `.env.example`, `git check-ignore -v` y «Secreto accesible y no vacío»:

![Configuración y secreto](img/evidencia-3-secretos.png)

**Reflexión. ¿Qué diferencia hay entre interpolar un valor de `.env` y montar un secreto? ¿Qué programa lee el fichero del secreto en cada servicio?**

-

## 5. Arrancado no significa preparado

**Con el retraso de 20 segundos y sin `healthcheck`, ¿qué le pasó a `app` mientras PostgreSQL se inicializaba? Describe lo que viste en `docker compose ps` y en los logs.**

-

Evidencia 4 — `bd` en `healthy` y `/api/salud/listo` respondiendo:

![Healthcheck](img/evidencia-4-healthcheck.png)

**¿Qué comprueba `pg_isready`?**

-

**¿Por qué «contenedor arrancado» y «servicio preparado» no son lo mismo?**

-

**¿Qué diferencia hay entre *liveness* y *readiness*? ¿Qué endpoint de Escaparate corresponde a cada uno?**

-

## 6. Incidencias

**¿Qué falló durante la actividad y cómo lo resolviste? Si no falló nada, escríbelo.**

-
````
