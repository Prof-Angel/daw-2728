# 🧪 Actividad 2.1: Ejecutar, inspeccionar y publicar

!!! abstract "Las tres piezas de esta actividad"
    - **Este enunciado**: qué tienes que conseguir y qué se entrega.
    - 🧭 [**Guía 2.1**](guia_2_1.md): cómo hacer cada paso, con los comandos, y qué hacer si algo falla.
    - 📝 [**Plantilla de memoria**](plantillas/actividad-2.1.md): cópiala al empezar y rellénala a medida que avanzas.

## Contexto

A partir de ahora lo que despliegues viajará empaquetado en **imágenes de contenedor**. Antes de empaquetar Escaparate necesitas dominar el ciclo básico: ejecutar, observar, modificar, eliminar y volver a crear un contenedor.

Después aplicarás ese ciclo a una pieza real del proyecto: una imagen de PostgreSQL que crea sola la base de datos de Escaparate, publicada en un registro para que cualquier máquina pueda descargarla.

## Qué vas a practicar

- Ejecutar contenedores con nombre y puerto publicado, y diagnosticarlos con logs y una shell.
- Distinguir imagen y contenedor a través de su ciclo de vida.
- Construir una imagen con `FROM` y `COPY` eligiendo bien el contexto.
- Pasar la configuración con variables de entorno.
- Publicar una imagen en GHCR y volver a descargarla.

## Requisitos previos

- Docker funcionando: `docker version` muestra cliente y servidor.
- Tu repositorio `daw-despliegue` con los scripts `escaparate/db/01-schema.sql` y `02-data.sql`.
- El token personal (PAT) de la Actividad 1.2, con el permiso `write:packages`.
- El apunte [Fundamentos de contenedores](fundamentos-contenedores.md).

!!! info "Antes de empezar: rama y carpetas"
    Sigue la [rutina de cada práctica](../flujo-trabajo.md) con la rama **`sesion-03`** y la carpeta de entrega **`entregas/tema2/actividad-2.1/`**. Los ficheros técnicos de hoy van en **`practicas/docker/db/`**.

!!! info "Reparto de tiempo orientativo"
    Pasos 1 a 4 (Nginx): unos 40 minutos. Pasos 5 y 6 (imagen de base de datos): unos 30 minutos. Pasos 7 y 8: unos 20 minutos.

---

## Paso 1 — Ejecuta tu primer contenedor

Arranca en segundo plano un contenedor llamado `web-1` a partir de la imagen `nginx:1.30.4-alpine`, publicando el puerto 80 del contenedor en el 8080 del anfitrión.

**Comprueba**: `docker ps` lo muestra en ejecución y `http://localhost:8080` enseña la página de bienvenida de Nginx.

---

## Paso 2 — Obsérvalo desde fuera y desde dentro

Haz varias peticiones correctas y una a una ruta que no exista, y consulta los logs del contenedor. Después abre una shell dentro de `web-1`, averigua qué sistema operativo usa y desde qué directorio sirve Nginx sus ficheros, y modifica la página de bienvenida con un texto reconocible.

**Comprueba**: en los logs distingues peticiones correctas y fallidas, y el navegador muestra tu modificación.

**Evidencia 1**: `web-1` en ejecución y sus logs con al menos una petición correcta y otra fallida.

---

## Paso 3 — Qué pertenece a la imagen y qué al contenedor

Es el experimento central de la primera parte. Haz las tres pruebas en orden y apunta el resultado de cada una en la memoria:

1. **Detén y vuelve a arrancar** `web-1`. ¿Sigue tu modificación?
2. **Crea `web-2`** desde la misma imagen, en el puerto 8081. Compara las dos páginas y después modifica `web-2` con otro texto.
3. **Elimina `web-1` y créalo de nuevo** con el mismo nombre, puerto e imagen. ¿Sigue tu modificación?

**Comprueba**: el cambio sobrevive a `stop` + `start`, `web-1` y `web-2` muestran contenidos distintos y, tras eliminar y recrear `web-1`, vuelve a aparecer la página original.

**Evidencia 2**: `web-1` y `web-2`, creados desde la misma imagen, mostrando contenido distinto.

---

## Paso 4 — Limpia el experimento

Detén y elimina todos los contenedores de Nginx.

**Comprueba**: `docker ps -a` no muestra ningún contenedor de esta primera parte.

---

## Paso 5 — Construye la imagen de base de datos

Crea `practicas/docker/db/Dockerfile` que parta de `postgres:18-alpine` y copie `01-schema.sql` y `02-data.sql` a `/docker-entrypoint-initdb.d/`. PostgreSQL ejecuta los scripts de esa carpeta cuando arranca con el directorio de datos vacío.

Construye la imagen **desde la raíz del repositorio** con el nombre `escaparate-db:1.0.0`. Fíjate en que el Dockerfile y los scripts están en carpetas distintas: el contexto de construcción tiene que incluir las dos.

**Comprueba**: `docker image ls escaparate-db:1.0.0` muestra la imagen.

---

## Paso 6 — La misma imagen con configuraciones distintas

Arranca un contenedor `bd-1` de tu imagen, publicando el puerto 5432 en el 5433, con usuario `alumno`, una contraseña de prueba y base de datos `escaparate`. Cuando PostgreSQL esté preparado, cuenta los productos de la tabla `productos`.

Después elimina `bd-1` y crea `bd-2` desde **la misma imagen** con otro usuario y otra contraseña. Repite la consulta.

**Comprueba**: las dos veces aparecen **8** productos.

**Evidencia 3**: la consulta sobre `bd-2` con resultado `8`, sin mostrar ninguna contraseña.

---

## Paso 7 — Publica la imagen en GHCR

Publica tu imagen como `ghcr.io/<usuario>/escaparate-db:1.0.0` y haz el paquete **público** en GitHub.

Después demuestra que tu copia local ya no hace falta: cierra la sesión del registro, borra los contenedores de PostgreSQL y las dos referencias locales de la imagen, y vuelve a descargarla **sin iniciar sesión**. Arráncala con otras credenciales de prueba.

**Comprueba**: la imagen descargada vuelve a dar `8` productos.

**Evidencia 4**: el paquete público en GitHub y la descarga desde GHCR después de haber borrado las copias locales.

!!! danger "El token no se documenta"
    El PAT no puede aparecer en capturas, en la memoria ni en el historial.

---

## Paso 8 — Cierra la práctica

Completa la memoria y cierra con la [rutina de cada práctica](../flujo-trabajo.md#al-terminar-la-practica): Pull Request `sesion-03 → main`, comprobaciones en verde y fusión con merge commit.

---

## Verificación

El profesor borrará cualquier copia local de tu imagen y ejecutará:

```bash
docker logout ghcr.io 2>/dev/null || true
docker pull ghcr.io/<usuario>/escaparate-db:1.0.0
docker run -d --name verifica -p 5434:5432 \
  -e POSTGRES_USER=profesor -e POSTGRES_PASSWORD=prueba-verificacion \
  -e POSTGRES_DB=escaparate \
  ghcr.io/<usuario>/escaparate-db:1.0.0
until docker exec verifica pg_isready -U profesor -d escaparate >/dev/null 2>&1; do sleep 1; done
docker exec verifica psql -U profesor -d escaparate -c "SELECT count(*) FROM productos;"
docker rm -f verifica
```

Y debe observarse:

- la imagen se descarga sin iniciar sesión;
- la consulta devuelve **8**, con credenciales que no son las tuyas;
- `practicas/docker/db/Dockerfile` no contiene ninguna contraseña.

---

## Qué se entrega

- [ ] `practicas/docker/db/Dockerfile`.
- [ ] Imagen pública `ghcr.io/<usuario>/escaparate-db:1.0.0`.
- [ ] `entregas/tema2/actividad-2.1/actividad-2.1.md` con las respuestas, las reflexiones y las cuatro evidencias.
- [ ] Pull Request `sesion-03 → main` fusionada con merge commit.

---

## ✅ Cierre

Has comprobado que **imagen y contenedor no son lo mismo**: varios contenedores parten del mismo contenido y mantienen estados independientes, y al eliminar un contenedor se pierde su capa de escritura. También has construido y publicado una imagen propia que recibe su configuración desde fuera.

En la próxima sesión harás lo mismo con la aplicación completa de Escaparate.
