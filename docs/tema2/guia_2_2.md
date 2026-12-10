# 🧭 Guía 2.2: Empaquetar Escaparate

Esta guía acompaña al [enunciado de la Actividad 2.2](actividad_2_2.md). El enunciado dice **qué** conseguir; aquí tienes **cómo** hacerlo y qué hacer si algo falla. Las respuestas van en la [plantilla de memoria](plantillas/actividad-2.2.md).

---

## Antes de empezar

```bash
git switch main
git pull --ff-only
git switch -c sesion-04
git push -u origin sesion-04
mkdir -p entregas/tema2/actividad-2.2/img practicas/docker/app
```

Copia la [plantilla](plantillas/actividad-2.2.md) y haz el primer commit, como en la [rutina de cada práctica](../flujo-trabajo.md#antes-de-empezar-la-practica).

---

## Paso 1 — Dónde buscar cada dato

| Pregunta | Dónde mirar |
|---|---|
| Herramienta de compilación y dependencias | `escaparate/pom.xml` y la existencia de `mvnw` |
| Artefacto y carpeta | `<packaging>` en `pom.xml`. Maven deja el resultado en `target/` |
| Versión de Java | `<java.version>` en `pom.xml` |
| Puerto | `server.port` en `escaparate/src/main/resources/application.yml` |
| Variables de PostgreSQL | El bloque `spring.datasource` del mismo fichero: cada `${VARIABLE:valor}` es una variable de entorno con su valor por defecto |

```bash
grep -nE "<packaging>|<java.version>" escaparate/pom.xml
sed -n '/datasource/,/password/p' escaparate/src/main/resources/application.yml
```

---

## Paso 2 — Dockerfile ingenuo y prueba

`practicas/docker/app/Dockerfile.ingenuo`:

```dockerfile
FROM maven:3.9.16-eclipse-temurin-21-alpine
WORKDIR /app
COPY . .
RUN mvn -B package -DskipTests
ENTRYPOINT ["sh", "-c", "java -jar target/*.war"]
```

`ENTRYPOINT` usa `sh -c` porque el nombre del WAR lleva la versión. La shell expande `target/*.war` al nombre real.

Construir y medir **desde la raíz del repositorio**, con contexto `escaparate/`:

```bash
time docker build -f practicas/docker/app/Dockerfile.ingenuo -t escaparate:ingenua escaparate/
docker image ls escaparate:ingenua         # anota la columna SIZE
```

La primera construcción tarda varios minutos: descarga la imagen de Maven y todas las dependencias.

!!! tip "Compara siempre con la misma métrica"
    Usa la columna `SIZE` de `docker image ls` para las dos imágenes, no `docker system df`.

**Poner en marcha el conjunto:**

```bash
docker network create escaparate-red

docker run -d --name bd --network escaparate-red \
  -e POSTGRES_USER=escaparate -e POSTGRES_PASSWORD=prueba -e POSTGRES_DB=escaparate \
  ghcr.io/<usuario>/escaparate-db:1.0.0
docker logs -f bd            # espera al segundo "ready to accept connections"; sal con Ctrl+C

docker run -d --name app --network escaparate-red -p 8080:8080 \
  -e DB_HOST=bd -e DB_PORT=5432 -e DB_NAME=escaparate \
  -e DB_USER=escaparate -e DB_PASSWORD=prueba \
  escaparate:ingenua
docker logs -f app           # espera a "Started EscaparateApplication"
```

Dentro de la red `escaparate-red`, `app` encuentra la base de datos por el **nombre del contenedor**, `bd`. Por eso `DB_HOST=bd` y no `localhost`.

```bash
curl -fsS http://localhost:8080/api/salud/listo
```

---

## Paso 3 — Medir la reconstrucción

```bash
# añade un comentario en cualquier clase, por ejemplo:
echo "// prueba de caché" >> escaparate/src/main/java/es/escaparate/EscaparateApplication.java
time docker build -f practicas/docker/app/Dockerfile.ingenuo -t escaparate:ingenua escaparate/
```

En la salida, los pasos reutilizados aparecen como **`CACHED`**. Fíjate en cuál es el primero que **no** lo está y en todo lo que viene detrás.

---

## Paso 4 — Dockerfile optimizado

### `escaparate/.dockerignore`

Va en la raíz **del contexto** (`escaparate/`), no junto al Dockerfile:

```text
target/
.idea/
.vscode/
*.iml
.env
.env.*
uploads/
```

### Esqueleto del Dockerfile

El apunte tiene cada pieza explicada: «Caché: evitar trabajo repetido», «Construcción multietapa» y «Usuario sin privilegios». Completa cada comentario con su instrucción:

```dockerfile
# ---------- Etapa 1: construcción ----------
FROM maven:3.9.16-eclipse-temurin-21-alpine AS build
WORKDIR /app
# 1. copia solo pom.xml
# 2. descarga las dependencias (mvn -B dependency:go-offline)
# 3. copia src/
# 4. compila y deja el WAR con un nombre fijo: cp target/*.war /tmp/app.war

# ---------- Etapa 2: ejecución ----------
FROM eclipse-temurin:21.0.12_8-jre-alpine-3.24
WORKDIR /app
# 5. crea el grupo y el usuario "app" (addgroup -S / adduser -S)
# 6. crea /data/uploads y da su propiedad a app
# 7. ENV APP_STORAGE_PATH=/data/uploads
# 8. copia el WAR desde la etapa build (COPY --from=build …)
# 9. USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.war"]
```

Normalizar el nombre del WAR (`app.war`) permite usar la forma JSON del `ENTRYPOINT`, sin pasar por una shell.

```bash
time docker build -f practicas/docker/app/Dockerfile -t escaparate:optimizada escaparate/
docker image ls escaparate             # compara las dos SIZE

docker rm -f app
docker run -d --name app --network escaparate-red -p 8080:8080 \
  -e DB_HOST=bd -e DB_PORT=5432 -e DB_NAME=escaparate \
  -e DB_USER=escaparate -e DB_PASSWORD=prueba \
  escaparate:optimizada

docker exec app id                     # no debe decir uid=0(root)
docker exec app sh -c 'printf "%s\n" "$APP_STORAGE_PATH"; test -w "$APP_STORAGE_PATH" && echo "writable"'
```

---

## Paso 5 — Reconstrucción optimizada

```bash
echo "// segunda prueba de caché" >> escaparate/src/main/java/es/escaparate/EscaparateApplication.java
time docker build -f practicas/docker/app/Dockerfile -t escaparate:optimizada escaparate/
```

Ahora la descarga de dependencias debe aparecer como `CACHED`.

Deshaz los dos comentarios:

```bash
git restore escaparate/src/
git status                              # no debe aparecer nada en escaparate/src/
```

---

## Paso 6 — Interpretar

| Si observas… | Lo explica… |
|---|---|
| La reconstrucción optimizada se salta la descarga de dependencias | El orden de las capas: `pom.xml` y dependencias antes de `src/` |
| La imagen optimizada pesa mucho menos | La construcción multietapa: la etapa final no lleva Maven, JDK ni código fuente |
| La construcción envía menos datos al principio | `.dockerignore`: el contexto ya no incluye `target/` ni ficheros locales |
| `id` muestra un usuario distinto de `root` | `USER app`: mejora la seguridad, no el tiempo ni el tamaño |

---

## Paso 7 — Publicar con dos etiquetas

```bash
docker login ghcr.io -u <tu-usuario>          # contraseña: el PAT
docker tag escaparate:optimizada ghcr.io/<tu-usuario>/escaparate:sesion-04
docker tag escaparate:optimizada ghcr.io/<tu-usuario>/escaparate:latest
docker push ghcr.io/<tu-usuario>/escaparate:sesion-04
docker push ghcr.io/<tu-usuario>/escaparate:latest
```

La segunda subida es casi instantánea: las capas son las mismas y GHCR ya las tiene. Haz el paquete público en **Packages → escaparate → Package settings → Change visibility**.

---

## Paso 8 — Workflow ampliado

Añade al final de `.github/workflows/validar.yml`, al mismo nivel que `estructura:` (con dos espacios de sangría):

```yaml
  construir-imagen:
    name: Construir imagen
    needs: estructura
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repositorio
        uses: actions/checkout@v7

      - name: Construir la imagen de Escaparate
        run: |
          docker build \
            -f practicas/docker/app/Dockerfile \
            -t escaparate:validacion \
            escaparate/
```

`needs: estructura` hace que la construcción solo empiece si la comprobación del repositorio ha pasado.

Limpia el laboratorio y cierra con la [rutina de cada práctica](../flujo-trabajo.md#al-terminar-la-practica):

```bash
docker rm -f app bd
docker network rm escaparate-red
```

---

## Si algo falla

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `COPY failed` o *pom.xml not found* | Contexto equivocado: construiste con `.` o desde otra carpeta | Desde la raíz: `-f practicas/docker/app/… escaparate/` |
| La app se cierra con *Connection refused* a `localhost:15432` | No le pasaste las variables `DB_*`, y usa los valores por defecto | Arranca con `-e DB_HOST=bd -e DB_PORT=5432 …` |
| *UnknownHostException: bd* | Los dos contenedores no están en la misma red | Añade `--network escaparate-red` a los dos |
| *password authentication failed* | `DB_USER`/`DB_PASSWORD` no coinciden con los `POSTGRES_*` de `bd` | Usa los mismos valores en los dos contenedores |
| La app arranca antes que PostgreSQL y se cae | Lanzaste `app` sin esperar a la base de datos | Espera al segundo *ready to accept connections* y vuelve a crear `app` |
| La optimizada da *AccessDeniedException* en `/data/uploads` | La carpeta se creó, pero no es propiedad de `app`, o `USER app` va antes del `chown` | Crea la carpeta y haz `chown` **antes** de `USER app` |
| La reconstrucción optimizada vuelve a descargar todo | Copiaste `src/` antes de preparar las dependencias, o cambiaste el `pom.xml` | Revisa el orden de las instrucciones |
| La comprobación **Construir imagen** falla en GitHub y en local funciona | Falta un fichero que no está versionado | Mira el error en el detalle; `git status` para ver qué no se ha subido |
| *refusing to allow a Personal Access Token to create or update workflow* | Al PAT le falta el permiso `workflow` | Regenera el token con `workflow` |
