# 🧭 Guía 2.1: Ejecutar, inspeccionar y publicar

Esta guía acompaña al [enunciado de la Actividad 2.1](actividad_2_1.md). El enunciado dice **qué** conseguir; aquí tienes **cómo** hacerlo y qué hacer si algo falla. Las respuestas van en la [plantilla de memoria](plantillas/actividad-2.1.md).

---

## Antes de empezar

```bash
docker version                  # debe mostrar "Client" y "Server"
git switch main
git pull --ff-only
git switch -c sesion-03
git push -u origin sesion-03
mkdir -p entregas/tema2/actividad-2.1/img practicas/docker/db
```

Copia la [plantilla](plantillas/actividad-2.1.md) en `entregas/tema2/actividad-2.1/actividad-2.1.md` y haz el primer commit, como en la [rutina de cada práctica](../flujo-trabajo.md#antes-de-empezar-la-practica).

---

## Paso 1 — `docker run`

Patrón general:

```text
docker run -d --name <nombre> -p <puerto-anfitrión>:<puerto-contenedor> <imagen>
```

| Parte | En esta práctica |
|---|---|
| `-d` | Segundo plano: la terminal queda libre |
| `--name web-1` | Nombre para referirte al contenedor |
| `-p 8080:80` | El 8080 de tu equipo llega al 80 del contenedor |
| `nginx:1.30.4-alpine` | Imagen con una etiqueta concreta, no la flotante `latest` |

```bash
docker run -d --name web-1 -p 8080:80 nginx:1.30.4-alpine
docker ps
```

---

## Paso 2 — Logs y shell

```bash
curl -s -o /dev/null http://localhost:8080/
curl -s -o /dev/null http://localhost:8080/no-existe
docker logs web-1                 # verás un 200 y un 404
```

Entra en el contenedor. Las imágenes Alpine no traen `bash`, así que se usa `sh`:

```bash
docker exec -it web-1 sh
```

Dentro:

```sh
cat /etc/os-release                          # sistema operativo
nginx -T 2>/dev/null | grep -E 'root|index'  # directorio que sirve Nginx
echo '<h1>Modificado por TU-NOMBRE en web-1</h1>' > /usr/share/nginx/html/index.html
exit
```

Recarga `http://localhost:8080` en el navegador. Si no ves el cambio, fuerza la recarga con `Ctrl + F5`.

---

## Paso 3 — Imagen frente a contenedor

```bash
# 3.1 Detener no es eliminar
docker stop web-1
docker start web-1                # recarga http://localhost:8080

# 3.2 Dos contenedores, una imagen
docker run -d --name web-2 -p 8081:80 nginx:1.30.4-alpine
docker exec web-2 sh -c "echo '<h1>Soy web-2</h1>' > /usr/share/nginx/html/index.html"

# 3.3 Eliminar sí cambia el resultado
docker rm -f web-1
docker run -d --name web-1 -p 8080:80 nginx:1.30.4-alpine
```

Para la evidencia 2, haz la captura **antes** del punto 3.3, con las dos pestañas del navegador (8080 y 8081) visibles.

Para responder en la memoria, repasa en el apunte **«Imagen, contenedor y persistencia»**: dónde se escribe un cambio hecho dentro de un contenedor y qué le pasa a esa capa con `stop`, con `rm` y al crear otro contenedor.

---

## Paso 4 — Limpieza

```bash
docker rm -f web-1 web-2
docker ps -a
```

Si te sobra tiempo, compara `docker system df` antes y después.

---

## Paso 5 — Dockerfile y contexto

`practicas/docker/db/Dockerfile`:

```dockerfile
FROM postgres:18-alpine
COPY escaparate/db/01-schema.sql escaparate/db/02-data.sql /docker-entrypoint-initdb.d/
```

Las rutas de `COPY` se buscan **dentro del contexto**, no junto al Dockerfile. Por eso se construye desde la raíz del repositorio, con `.` como contexto, y se indica dónde está el Dockerfile con `-f`:

```bash
# desde la raíz de daw-despliegue
docker build -f practicas/docker/db/Dockerfile -t escaparate-db:1.0.0 .
docker image ls escaparate-db:1.0.0
```

| Parte | Significado |
|---|---|
| `-f practicas/docker/db/Dockerfile` | Qué Dockerfile usar |
| `-t escaparate-db:1.0.0` | Nombre y etiqueta de la imagen |
| `.` | Contexto: la carpeta actual, la raíz del repositorio |

!!! info "Inicializar no es migrar"
    Los scripts de `/docker-entrypoint-initdb.d/` solo se ejecutan la primera vez, con el directorio de datos vacío. Para hacer evolucionar el esquema de una base real se usan herramientas de migración, como Flyway o Liquibase.

---

## Paso 6 — Variables de entorno

```bash
docker run -d --name bd-1 -p 5433:5432 \
  -e POSTGRES_USER=alumno \
  -e POSTGRES_PASSWORD=prueba-1 \
  -e POSTGRES_DB=escaparate \
  escaparate-db:1.0.0

docker logs -f bd-1          # espera a "database system is ready to accept connections"; sal con Ctrl+C

docker exec bd-1 psql -U alumno -d escaparate -c "SELECT count(*) FROM productos;"
```

Durante la inicialización, PostgreSQL arranca y se reinicia una vez, así que verás el mensaje *ready to accept connections* dos veces. Espera al segundo.

```bash
docker rm -f bd-1
docker run -d --name bd-2 -p 5433:5432 \
  -e POSTGRES_USER=otro -e POSTGRES_PASSWORD=prueba-2 -e POSTGRES_DB=escaparate \
  escaparate-db:1.0.0
docker exec bd-2 psql -U otro -d escaparate -c "SELECT count(*) FROM productos;"
```

---

## Paso 7 — GHCR

### Iniciar sesión

```bash
docker login ghcr.io -u <tu-usuario>
```

En *Password* pega el PAT. No lo escribas en la línea de comandos: quedaría en el historial de la terminal.

### Etiquetar y publicar

Una imagen puede tener varias referencias. `docker tag` añade una nueva sin copiar nada:

```bash
docker tag escaparate-db:1.0.0 ghcr.io/<tu-usuario>/escaparate-db:1.0.0
docker push ghcr.io/<tu-usuario>/escaparate-db:1.0.0
```

`<tu-usuario>` va **en minúsculas**: GHCR no acepta mayúsculas en el nombre.

### Hacer público el paquete

En GitHub: tu perfil → **Packages** → `escaparate-db` → **Package settings** → **Change visibility** → **Public**.

### Comprobar sin copia local

```bash
docker logout ghcr.io
docker rm -f bd-2
docker image rm ghcr.io/<tu-usuario>/escaparate-db:1.0.0 escaparate-db:1.0.0
docker image ls escaparate-db                # no debe aparecer
docker pull ghcr.io/<tu-usuario>/escaparate-db:1.0.0
docker run -d --name bd-3 -p 5433:5432 \
  -e POSTGRES_USER=tercero -e POSTGRES_PASSWORD=prueba-3 -e POSTGRES_DB=escaparate \
  ghcr.io/<tu-usuario>/escaparate-db:1.0.0
docker exec bd-3 psql -U tercero -d escaparate -c "SELECT count(*) FROM productos;"
```

---

## Paso 8 — Cierre

Repasa la memoria y cierra con la [rutina de cada práctica](../flujo-trabajo.md#al-terminar-la-practica). Al terminar, elimina `bd-3` con `docker rm -f bd-3`.

---

## Si algo falla

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `Cannot connect to the Docker daemon` | El motor de Docker no está en marcha | Abre Docker Desktop o ejecuta `sudo systemctl start docker` |
| `permission denied … docker.sock` (Linux) | Tu usuario no está en el grupo `docker` | Usa `sudo docker …` o pide al profesor que te añada al grupo |
| `port is already allocated` | Otro contenedor o programa usa ese puerto | `docker ps` para verlo; elimínalo o usa otro puerto del anfitrión |
| `Conflict. The container name "/web-1" is already in use` | Ya existe un contenedor con ese nombre, aunque esté parado | `docker rm -f web-1` |
| `bash: not found` dentro del contenedor | Las imágenes Alpine no traen `bash` | Usa `sh` |
| `COPY failed: … not found` | Construiste desde `practicas/docker/db/` en lugar de desde la raíz | Vuelve a la raíz y usa `-f practicas/docker/db/Dockerfile .` |
| La consulta da `relation "productos" does not exist` | Los scripts no se copiaron, o lanzaste la consulta antes de que terminara la inicialización | Revisa el Dockerfile y los logs; espera al segundo *ready to accept connections* |
| `psql: FATAL: role "alumno" does not exist` | Usas un usuario distinto del de `POSTGRES_USER` de ese contenedor | Usa el usuario con el que creaste ese contenedor |
| `denied` o `unauthorized` al hacer `docker push` | Al token le falta `write:packages`, o el usuario lleva mayúsculas | Revisa el token y escribe el usuario en minúsculas |
| `docker pull` pide autenticación | El paquete sigue siendo privado | Cámbialo a **Public** en la configuración del paquete |
