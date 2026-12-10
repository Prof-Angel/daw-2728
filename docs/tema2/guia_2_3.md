# 🧭 Guía 2.3: El conjunto entero con un comando

Esta guía acompaña al [enunciado de la Actividad 2.3](actividad_2_3.md). El enunciado dice **qué** conseguir; aquí tienes los ficheros, los comandos y qué hacer si algo falla. Las respuestas van en la [plantilla de memoria](plantillas/actividad-2.3.md).

Todos los comandos `docker compose` se ejecutan **desde `practicas/compose/`**, que es donde está el `compose.yaml`.

---

## Antes de empezar

```bash
git switch main
git pull --ff-only
git switch -c sesion-05
git push -u origin sesion-05
mkdir -p entregas/tema2/actividad-2.3/img practicas/compose
```

Copia la [plantilla](plantillas/actividad-2.3.md) y haz el primer commit, como en la [rutina de cada práctica](../flujo-trabajo.md#antes-de-empezar-la-practica).

---

## Paso 1 — Punto de partida y diagnóstico

`practicas/compose/compose.yaml`. **Cambia `<usuario>` por tu usuario de GHCR en minúsculas** en las dos líneas `image:`:

```yaml
services:
  bd:
    image: ghcr.io/<usuario>/escaparate-db:1.0.0
    environment:
      POSTGRES_USER: escaparate
      POSTGRES_PASSWORD: escaparate
      POSTGRES_DB: escaparate
    ports:
      - "5433:5432"
    volumes:
      - datos-bd:/var/lib/postgresql

  app:
    image: ghcr.io/<usuario>/escaparate:sesion-04
    ports:
      - "8080:8080"
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: escaparate
      DB_USER: escaparate
      DB_PASSWORD: escaparate
    depends_on:
      - bd

volumes:
  datos-bd:
```

!!! info "PostgreSQL 18 guarda los datos en `/var/lib/postgresql`"
    En ejemplos antiguos verás `/var/lib/postgresql/data`. Con la versión 18 hay que montar `/var/lib/postgresql`.

```bash
cd practicas/compose
docker compose up -d
docker compose ps
docker compose logs app        # busca a qué host intenta conectarse
docker compose logs bd
```

En los logs de `app` busca una línea con `UnknownHostException` y el nombre del host. Compáralo con los nombres de los servicios del YAML: `bd` y `app`. Corrige `DB_HOST` y aplica:

```bash
docker compose up -d           # recrea solo lo que ha cambiado
curl -fsS http://localhost:8080/api/salud/listo
```

¿Quién resuelve ese nombre? Compose crea una red para el proyecto con un **DNS interno**: cada servicio se encuentra por su nombre, sin conocer su IP.

---

## Paso 2 — Persistencia

Crea el producto **con imagen** desde `http://localhost:8080/`, con el botón **+ Producto**. Anota tu predicción en la memoria **antes** de cada bloque:

```bash
# 1. detener y arrancar
docker compose stop
docker compose start

# 2. eliminar y recrear contenedores (el volumen se conserva)
docker compose down
docker compose up -d

# 3. eliminar también el volumen
docker compose down -v
docker compose up -d
```

Entre bloques, espera a que la aplicación esté lista antes de mirar el catálogo:

```bash
until curl -fsS http://localhost:8080/api/salud/listo >/dev/null; do sleep 2; done
docker volume ls               # ¿sigue existiendo el volumen datos-bd?
```

**Si tras `down` + `up` el producto sigue pero su imagen no:** los datos del producto están en PostgreSQL, que guarda en el volumen `datos-bd`. El **fichero** de la imagen lo guarda la aplicación en su carpeta `APP_STORAGE_PATH`, dentro del contenedor `app`, que no tiene volumen. Al eliminar el contenedor se pierde su capa de escritura, y con ella la foto.

---

## Paso 3 — Solo `app` publica puerto

Borra el bloque `ports:` de `bd` y aplica:

```bash
docker compose up -d
docker compose ps              # bd debe mostrar 5432/tcp sin flecha; app, 0.0.0.0:8080->8080/tcp
curl -fsS http://localhost:8080/api/salud/listo
```

---

## Paso 4 — `.env` y Compose Secrets

### Ficheros de ejemplo, que sí se versionan

`practicas/compose/.env.example`, con tu usuario de GHCR:

```dotenv
IMAGEN_BD=ghcr.io/<usuario>/escaparate-db:1.0.0
IMAGEN_APP=ghcr.io/<usuario>/escaparate:sesion-04
BD_USUARIO=escaparate
BD_NOMBRE=escaparate
```

`practicas/compose/secrets/bd_clave.example.txt`, con una sola línea, sin comillas ni `BD_CLAVE=`:

```text
clave-ficticia-solo-laboratorio-23
```

### Ficheros locales, que no se versionan

```bash
cp .env.example .env
cp secrets/bd_clave.example.txt secrets/bd_clave.txt
chmod 755 secrets
chmod 644 secrets/bd_clave.txt     # la aplicación no se ejecuta como root: necesita poder leerlo
```

Añade al `.gitignore` **de la raíz** del repositorio:

```gitignore
/practicas/compose/.env
/practicas/compose/secrets/bd_clave.txt
```

```bash
git check-ignore -v .env secrets/bd_clave.txt     # debe mostrar las dos reglas
git ls-files -- .env secrets/bd_clave.txt         # no debe mostrar nada
```

Si el segundo comando muestra algún fichero, ya estaba registrado: `git rm --cached -- <fichero>`.

### `compose.yaml` con la configuración separada

Sustituye el contenido completo. Mantiene el volumen y la publicación solo de `app`. La dependencia todavía es básica: la mejorarás en el paso 5.

```yaml
services:
  bd:
    image: ${IMAGEN_BD:?define IMAGEN_BD en .env}
    environment:
      POSTGRES_USER: ${BD_USUARIO:?define BD_USUARIO en .env}
      POSTGRES_DB: ${BD_NOMBRE:?define BD_NOMBRE en .env}
      POSTGRES_PASSWORD_FILE: /run/secrets/bd_clave
    secrets:
      - bd_clave
    volumes:
      - datos-bd:/var/lib/postgresql

  app:
    image: ${IMAGEN_APP:?define IMAGEN_APP en .env}
    ports:
      - "8080:8080"
    environment:
      DB_HOST: bd
      DB_PORT: "5432"
      DB_NAME: ${BD_NOMBRE:?define BD_NOMBRE en .env}
      DB_USER: ${BD_USUARIO:?define BD_USUARIO en .env}
      SPRING_CONFIG_IMPORT: "configtree:/run/secrets/"
    secrets:
      - source: bd_clave
        target: spring.datasource.password
    depends_on:
      - bd

volumes:
  datos-bd:

secrets:
  bd_clave:
    file: ./secrets/bd_clave.txt
```

### Cómo viaja el secreto

```text
secrets/bd_clave.txt (en tu equipo)
    ├── bd  → /run/secrets/bd_clave                       lo lee PostgreSQL (POSTGRES_PASSWORD_FILE)
    └── app → /run/secrets/spring.datasource.password     lo lee Spring Boot (configtree)
```

| Pieza del YAML | Qué hace |
|---|---|
| `secrets:` al final | Declara de qué fichero sale el secreto |
| `secrets:` dentro de cada servicio | Autoriza a ese servicio a recibirlo |
| `target: spring.datasource.password` | Cambia el nombre del fichero que recibe `app`. Spring lo importa como esa propiedad |
| `${BD_USUARIO:?…}` | Compose lo sustituye con el valor de `.env`. Si falta, se detiene con ese mensaje |

No añadas `POSTGRES_PASSWORD`, `DB_PASSWORD` ni `SPRING_DATASOURCE_PASSWORD` al `environment`. Tampoco inventes `DB_PASSWORD_FILE`: el sufijo `_FILE` solo funciona si la imagen lo implementa, y Escaparate no lo hace.

### Reiniciar el laboratorio con la contraseña nueva

PostgreSQL guarda la contraseña al **crear** el volumen. Cambiar el fichero no la cambia. En el laboratorio se resuelve borrando el volumen. En una base real eso sería inaceptable: habría que cambiar la contraseña dentro de PostgreSQL.

```bash
docker compose config --quiet          # sin salida = YAML válido
docker compose down -v                 # ATENCIÓN: borra los datos del laboratorio
docker compose up -d
until curl -fsS http://localhost:8080/api/salud/listo >/dev/null; do sleep 2; done
```

Si `app` se detiene mientras PostgreSQL se inicializa, espera a que `bd` acepte conexiones y ejecuta `docker compose up -d app`. Lo resolverás en el paso 5.

Comprobación del secreto, con el usuario normal de la aplicación y sin mostrar su contenido:

```bash
docker compose exec -T app sh -c 'test -r /run/secrets/spring.datasource.password && test -s /run/secrets/spring.datasource.password && echo "Secreto accesible y no vacío"'
```

---

## Paso 5 — `healthcheck` y `service_healthy`

### Ver el problema

Crea `practicas/compose/00-delay.sql`:

```sql
SELECT pg_sleep(20);
```

Móntalo **solo ese fichero** en `bd`, en modo de solo lectura, añadiendo esta línea a sus `volumes:`:

```yaml
      - ./00-delay.sql:/docker-entrypoint-initdb.d/00-delay.sql:ro
```

!!! warning "No montes la carpeta entera"
    La imagen ya trae `01-schema.sql` y `02-data.sql` en `/docker-entrypoint-initdb.d/`. Si montas una carpeta encima, los tapas y la base se crea sin tablas.

```bash
docker compose down -v
docker compose up -d
docker compose ps                     # repítelo varias veces durante los primeros 30 segundos
docker compose logs app
```

Anota en la memoria qué estado tiene `app` mientras `bd` todavía ejecuta el retraso.

### La solución

Dentro de `bd`, al mismo nivel que `environment`:

```yaml
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -h 127.0.0.1 -U "$${POSTGRES_USER}" -d "$${POSTGRES_DB}"
      interval: 2s
      timeout: 2s
      retries: 30
      start_period: 10s
```

Y en `app`, sustituye el `depends_on`:

```yaml
    depends_on:
      bd:
        condition: service_healthy
```

| Detalle | Por qué |
|---|---|
| `pg_isready` | Comprueba que PostgreSQL acepta conexiones, no solo que el proceso existe |
| `-h 127.0.0.1` | Fuerza una conexión TCP real dentro del contenedor |
| `$$` | Compose sustituiría `${POSTGRES_USER}` al leer el YAML. Con `$$` lo deja tal cual y lo resuelve el contenedor |
| `service_healthy` | `app` no arranca hasta que el `healthcheck` de `bd` da `healthy` |

```bash
docker compose down -v
docker compose up -d
docker compose ps                     # bd: (health: starting) y luego (healthy)
until curl -fsS http://localhost:8080/api/salud/listo >/dev/null; do sleep 2; done
```

### Retirar el retraso

Borra la línea del montaje de `00-delay.sql` del `compose.yaml` y el propio fichero. Conserva el `healthcheck` y `service_healthy`.

```bash
rm 00-delay.sql
docker compose down -v
docker compose up -d
```

---

## Paso 6 — README: Puesta en marcha

La sección debe incluir:

- [ ] Requisito: Docker con Compose.
- [ ] Dónde está `compose.yaml` (`practicas/compose/`).
- [ ] Cómo crear `.env` desde `.env.example` y qué valores hay que completar (el usuario de GHCR en las imágenes).
- [ ] Cómo crear `secrets/bd_clave.txt` desde el ejemplo.
- [ ] Qué ficheros locales quedan fuera de Git.
- [ ] Cómo arrancar.
- [ ] URL del catálogo y del endpoint de *readiness* (`/api/salud/listo`).
- [ ] Cómo detener conservando los datos (`stop` o `down`).
- [ ] Qué hace `down -v` y cuándo usarlo.

Escribe los comandos en bloques de código, no en texto corrido.

---

## Paso 7 — Trabajo **Validar Docker Compose**

Añádelo al final de `.github/workflows/validar.yml`, al nivel de los otros dos:

```yaml
  validar-compose:
    name: Validar Docker Compose
    needs: estructura
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repositorio
        uses: actions/checkout@v7

      - name: Preparar valores de ejemplo
        working-directory: practicas/compose
        run: |
          cp .env.example .env
          cp secrets/bd_clave.example.txt secrets/bd_clave.txt
          test -s secrets/bd_clave.txt

      - name: Validar la configuración
        working-directory: practicas/compose
        run: docker compose config --quiet
```

Este trabajo **no levanta** los servicios. Demuestra que, desde un clon limpio y con los ficheros de ejemplo, el Compose se puede interpretar: la configuración necesaria está versionada.

---

## Paso 8 — Cierre

Repasa la memoria y cierra con la [rutina de cada práctica](../flujo-trabajo.md#al-terminar-la-practica). Comprueba antes:

```bash
git status                         # .env y secrets/bd_clave.txt no deben aparecer
grep -n "00-delay" compose.yaml    # no debe mostrar nada
```

---

## Si algo falla

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `invalid reference format` al arrancar | La imagen todavía dice `<usuario>`, o tiene mayúsculas | Sustituye `<usuario>` por tu usuario en minúsculas |
| `UnknownHostException: postgres` | Es el error deliberado: no hay ningún servicio llamado `postgres` | `DB_HOST: bd` |
| `required variable IMAGEN_BD is missing` | Falta `.env` o no estás en `practicas/compose/` | `cp .env.example .env` y ejecuta desde esa carpeta |
| `app` no puede leer el secreto (*Permission denied*) | Permisos del fichero en tu equipo | `chmod 755 secrets` y `chmod 644 secrets/bd_clave.txt`. No cambies la aplicación a `root` |
| *password authentication failed* | El volumen se creó con otra contraseña, o queda una variable de contraseña en `environment` | `docker compose down -v` y revisa que no quede `POSTGRES_PASSWORD` ni `DB_PASSWORD` |
| *relation "productos" does not exist* | Montaste una carpeta entera sobre `/docker-entrypoint-initdb.d/` | Monta solo `00-delay.sql`, como en la guía |
| `bd` se queda en `unhealthy` | Falta el `$$` o el usuario no coincide | Revisa la línea de `pg_isready` |
| La comprobación **Validar Docker Compose** falla en GitHub | Falta `.env.example` o el `.example.txt` del secreto en el repositorio | `git status`: súbelos (son los ficheros de ejemplo, no los reales) |
| La foto del producto desaparece tras `down` + `up` | No es un error de configuración: el fichero estaba en el contenedor `app` | Explícalo en la memoria; se resuelve en la Actividad 3.2 |
