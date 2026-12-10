# 🧪 Actividad 2.2: Empaquetar Escaparate

!!! abstract "Las tres piezas de esta actividad"
    - **Este enunciado**: qué tienes que conseguir y qué se entrega.
    - 🧭 [**Guía 2.2**](guia_2_2.md): cómo hacer cada paso, con los comandos, y qué hacer si algo falla.
    - 📝 [**Plantilla de memoria**](plantillas/actividad-2.2.md): cópiala al empezar y rellénala a medida que avanzas.

## Contexto

La base de datos ya viaja como imagen. Ahora llega el encargo principal: **empaquetar Escaparate** para que cualquier equipo con Docker pueda ejecutarlo sin tener Java ni Maven instalados.

Construirás dos versiones: una deliberadamente sencilla y otra preparada para reducir trabajo repetido, tamaño y privilegios. No basta con que arranque: el objetivo es saber **qué problema resuelve cada mejora del Dockerfile**, y demostrarlo con tus propias mediciones.

## Qué vas a practicar

- Escribir el Dockerfile de una aplicación Java que hay que compilar, y elegir su contexto.
- Aprovechar la caché ordenando las instrucciones.
- Separar compilación y ejecución con una construcción multietapa.
- Ejecutar con un usuario sin privilegios.
- Medir tiempo y tamaño, y publicar con una etiqueta estable y otra móvil.
- Comprobar con GitHub Actions que el Dockerfile se construye en un entorno limpio.

## Requisitos previos

- Actividad 2.1 fusionada y `ghcr.io/<usuario>/escaparate-db:1.0.0` pública.
- Docker funcionando y el PAT con `write:packages`.
- El apunte [Imágenes de contenedores](imagenes-contenedores.md).

!!! info "Antes de empezar: rama y carpetas"
    Sigue la [rutina de cada práctica](../flujo-trabajo.md) con la rama **`sesion-04`** y la carpeta de entrega **`entregas/tema2/actividad-2.2/`**. Los Dockerfile de hoy van en **`practicas/docker/app/`**.

!!! info "Reparto de tiempo orientativo"
    Pasos 1 a 3: unos 30 minutos. Pasos 4 y 5: unos 35 minutos. Pasos 6 a 8: unos 25 minutos.

---

## Paso 1 — Reconoce la aplicación

Antes de escribir nada, averigua en `escaparate/` (`pom.xml`, README y configuración de Spring) cómo se compila, qué artefacto genera y dónde, qué versión de Java necesita, en qué puerto escucha y qué variables usa para conectarse a PostgreSQL.

**Comprueba**: el apartado 1 de la memoria tiene las seis respuestas.

---

## Paso 2 — Versión ingenua

Escribe `practicas/docker/app/Dockerfile.ingenuo`: parte de `maven:3.9.16-eclipse-temurin-21-alpine`, copia todo el proyecto, compila con Maven y arranca el WAR. Constrúyelo como `escaparate:ingenua` con contexto `escaparate/`, **midiendo el tiempo**, y anota el tamaño de la imagen.

Después pon en marcha el conjunto en una red de Docker propia: primero tu PostgreSQL de la 2.1 y, cuando esté lista, Escaparate con las variables de conexión del paso 1.

**Comprueba**: `http://localhost:8080/` muestra el catálogo y `http://localhost:8080/api/salud/listo` responde.

**Evidencia 1**: Escaparate funcionando y el listado de imágenes con el tamaño de `escaparate:ingenua`.

---

## Paso 3 — El problema de la caché

Añade un comentario en cualquier clase Java y reconstruye **la misma imagen ingenua** con el mismo comando. Anota la duración y qué pasos se reutilizan y cuáles se repiten.

**Comprueba**: tienes el dato en la tabla de la memoria. Responderás por qué ocurre en el paso 6.

---

## Paso 4 — Versión optimizada

Escribe `practicas/docker/app/Dockerfile` con cuatro mejoras:

1. **Contexto reducido**: un `escaparate/.dockerignore` que excluya, como mínimo, `target/`, la configuración de los IDE, los `.env` y `uploads/`.
2. **Caché aprovechada**: copia `pom.xml` y prepara las dependencias **antes** de copiar `src/` y compilar.
3. **Dos etapas**: construcción con `maven:3.9.16-eclipse-temurin-21-alpine` y ejecución con `eclipse-temurin:21.0.12_8-jre-alpine-3.24`, que solo recibe el WAR.
4. **Menos privilegios**: en la etapa final, un usuario sin privilegios, una carpeta escribible para las imágenes subidas indicada en `APP_STORAGE_PATH`, y la aplicación ejecutándose con ese usuario.

Constrúyela como `escaparate:optimizada`, midiendo el tiempo con el mismo procedimiento, y arráncala con la misma base de datos.

**Comprueba**: el catálogo funciona, el proceso no se ejecuta como `root` y la carpeta de `APP_STORAGE_PATH` es escribible.

**Evidencia 2**: la comparación de tamaño de las dos imágenes y la comprobación de que la optimizada no se ejecuta como `root`.

---

## Paso 5 — La caché, de nuevo

Añade otro comentario en una clase Java y reconstruye `escaparate:optimizada` con el mismo comando. Anota la duración y qué pasos se reutilizan.

Al terminar, **deshaz los comentarios de los pasos 3 y 5**.

**Comprueba**: `git status` no muestra cambios en `escaparate/src/`.

**Evidencia 3**: la salida de la construcción con los pasos reutilizados tras cambiar solo el código.

---

## Paso 6 — Compara con tus datos

Completa la tabla de mediciones de la memoria y responde sus cinco preguntas: qué trabajo reutilizó la optimizada, qué sobra en la ingenua, qué mejora explica el tiempo, cuál explica el tamaño y cuáles mejoran la seguridad.

**Comprueba**: cada respuesta se apoya en un número de tu tabla. No se evalúa que tus tiempos coincidan con los de nadie, sino que los interpretes bien.

---

## Paso 7 — Publica la imagen

Publica la imagen optimizada en GHCR con **dos referencias**: `ghcr.io/<usuario>/escaparate:sesion-04` y `ghcr.io/<usuario>/escaparate:latest`, y haz el paquete público. `sesion-04` identifica por convención el resultado de esta práctica; `latest` es una referencia que puede moverse más adelante.

**Comprueba**: el paquete es público y muestra las dos etiquetas.

---

## Paso 8 — Construcción automática y cierre

Amplía `.github/workflows/validar.yml` con un segundo trabajo, **Construir imagen**, que construya `practicas/docker/app/Dockerfile` en un entorno limpio. Lo tienes en la guía. El workflow no publica nada: solo comprueba que el Dockerfile versionado se construye.

Cierra con la [rutina de cada práctica](../flujo-trabajo.md#al-terminar-la-practica): Pull Request `sesion-04 → main` con las dos comprobaciones en verde.

**Evidencia 4**: la Pull Request con **Comprobar repositorio** y **Construir imagen** en verde, y el paquete de GHCR con `sesion-04` y `latest`. Usa dos capturas si una no es legible.

---

## Verificación

El profesor arrancará tus imágenes publicadas con credenciales distintas de las tuyas:

```bash
docker network create escaparate-red 2>/dev/null || true
docker run -d --name bd --network escaparate-red \
  -e POSTGRES_USER=profesor -e POSTGRES_PASSWORD=prueba-verificacion -e POSTGRES_DB=escaparate \
  ghcr.io/<usuario>/escaparate-db:1.0.0
until docker exec bd pg_isready -U profesor -d escaparate >/dev/null 2>&1; do sleep 1; done
docker run -d --name verifica --network escaparate-red -p 8080:8080 \
  -e DB_HOST=bd -e DB_PORT=5432 -e DB_NAME=escaparate \
  -e DB_USER=profesor -e DB_PASSWORD=prueba-verificacion \
  ghcr.io/<usuario>/escaparate:sesion-04
until curl -fsS http://localhost:8080/api/salud/listo >/dev/null; do sleep 2; done
docker exec verifica id
docker exec verifica sh -c 'test -w "$APP_STORAGE_PATH" && echo "storage writable"'
docker rm -f verifica bd
```

Y debe observarse:

- `/api/salud/listo` responde con la imagen `sesion-04`;
- `id` no muestra `uid=0(root)`;
- la carpeta de `APP_STORAGE_PATH` es escribible;
- la Pull Request tiene las dos comprobaciones en verde.

---

## Qué se entrega

- [ ] `practicas/docker/app/Dockerfile.ingenuo` y `practicas/docker/app/Dockerfile`.
- [ ] `escaparate/.dockerignore`.
- [ ] Imagen pública `ghcr.io/<usuario>/escaparate` con las etiquetas `sesion-04` y `latest`.
- [ ] Workflow con el trabajo **Construir imagen**.
- [ ] `entregas/tema2/actividad-2.2/actividad-2.2.md` con mediciones, respuestas, reflexión y cuatro evidencias.
- [ ] Pull Request `sesion-04 → main` fusionada con merge commit.

---

## ✅ Cierre

Escaparate ya viaja como una imagen con lo necesario para ejecutarse, sin las herramientas con las que se compiló. Y has comprobado que **optimizar no es una sola cosa**: contexto, caché, multietapa y privilegios resuelven problemas distintos.

En la próxima sesión dejarás de arrancar cada contenedor a mano y describirás el sistema completo con Docker Compose.
