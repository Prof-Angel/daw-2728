# 🧪 Actividad 2.3: El conjunto entero con un comando

!!! abstract "Las tres piezas de esta actividad"
    - **Este enunciado**: qué tienes que conseguir y qué se entrega.
    - 🧭 [**Guía 2.3**](guia_2_3.md): los ficheros completos, los comandos y qué hacer si algo falla.
    - 📝 [**Plantilla de memoria**](plantillas/actividad-2.3.md): cópiala al empezar y rellénala a medida que avanzas.

## Contexto

Poner en marcha Escaparate todavía exige recordar varias órdenes: crear una red, arrancar PostgreSQL, pasar la configuración, esperar a que esté lista y lanzar la aplicación. Tu objetivo es convertir ese procedimiento en **infraestructura declarada en un fichero versionado**.

El despliegue tendrá dos servicios, `app` (Escaparate, con frontend, API y Tomcat embebido) y `bd` (PostgreSQL), y al terminar **solo `app` publicará un puerto**. No basta con que `docker compose up -d` funcione: tienes que entender qué declara cada parte del YAML y qué problema resuelve.

## Qué vas a practicar

- Describir varios servicios con Docker Compose y diagnosticarlos con `ps`, `logs` y `config`.
- Comunicar servicios por su nombre y distinguir red interna de puerto publicado.
- Comprobar qué sobrevive a cada operación y por qué.
- Separar la configuración en `.env` y la contraseña en Compose Secrets.
- Esperar a una condición real con `healthcheck`.
- Documentar un despliegue que otra persona pueda reproducir.

## Requisitos previos

- Actividad 2.2 fusionada.
- Imágenes públicas `ghcr.io/<usuario>/escaparate-db:1.0.0` y `ghcr.io/<usuario>/escaparate:sesion-04`.
- El apunte [Docker Compose](docker-compose.md).

!!! info "Antes de empezar: rama y carpetas"
    Sigue la [rutina de cada práctica](../flujo-trabajo.md) con la rama **`sesion-05`** y la carpeta de entrega **`entregas/tema2/actividad-2.3/`**. Los ficheros técnicos van en **`practicas/compose/`**.

!!! info "Reparto de tiempo orientativo"
    Pasos 1 a 3: unos 35 minutos. Paso 4: unos 25 minutos. Paso 5: unos 20 minutos. Pasos 6 a 8: unos 15 minutos.

---

## Paso 1 — Declara el conjunto y diagnostica el fallo

Crea `practicas/compose/compose.yaml` con el **punto de partida** que tienes en la guía. Antes de arrancar, **sustituye `<usuario>` por tu usuario de GHCR en minúsculas** en las dos imágenes.

Ese fichero tiene dos decisiones que corregirás durante la práctica: un **error deliberado** en la conexión de `app` y un puerto de PostgreSQL publicado temporalmente.

Levanta el conjunto y, antes de cambiar nada, mira el estado de los servicios y los logs de los dos. Busca a qué host intenta conectarse `app` y compáralo con los nombres de servicio del YAML. Corrige el error y vuelve a aplicar.

**Comprueba**: `http://localhost:8080/` muestra el catálogo y `/api/salud/listo` responde.

**Evidencia 1**: el fragmento de los logs de `app` donde se ve la pista del fallo.

**Evidencia 2**: el estado de los servicios y Escaparate funcionando después de la corrección.

---

## Paso 2 — Comprueba qué persiste

Crea desde el catálogo un producto **con imagen**, con tu apellido en el nombre. Después haz estas tres operaciones, en orden. **Antes de cada una**, anota en la memoria qué esperas que ocurra:

1. Detener y volver a arrancar el conjunto.
2. Eliminar y recrear los contenedores, conservando el volumen.
3. Eliminar contenedores **y** volumen, y volver a levantar.

Tras cada una, comprueba si se conservan los contenedores, el volumen, el producto y **su imagen**.

**Comprueba**: la tabla de la memoria tiene las tres filas completas. Si el producto sobrevive pero su imagen no, no te has equivocado: explica en la memoria por qué ocurre. Lo resolverás en el Tema 3.

---

## Paso 3 — Publica solo la aplicación

Quita la publicación del puerto de PostgreSQL y vuelve a aplicar.

**Comprueba**: en el estado de los servicios, solo `app` muestra un puerto del anfitrión (`0.0.0.0:8080->8080`) y Escaparate sigue funcionando.

---

## Paso 4 — Separa configuración y secretos

Lleva la configuración no sensible a un fichero `.env` (imágenes, usuario y nombre de la base de datos) y la contraseña a **Compose Secrets**, entregada como fichero **a los dos servicios**: PostgreSQL la lee con `POSTGRES_PASSWORD_FILE` y Spring Boot con `configtree`. La configuración completa está en la guía.

Prepara también los ficheros de ejemplo que sí se versionan (`.env.example` y `secrets/bd_clave.example.txt`, con el valor ficticio de la guía) e ignora en Git los reales (`.env` y `secrets/bd_clave.txt`).

Como la base de datos se creó con otra contraseña, **reinicia el laboratorio borrando el volumen**. Los productos del paso 2 se perderán: tenlos ya documentados.

**Comprueba**: la aplicación responde con la contraseña nueva, el contenedor `app` puede leer el secreto sin ser `root`, y `git check-ignore -v` muestra que `.env` y `secrets/bd_clave.txt` están ignorados.

**Evidencia 3**: fragmentos de `compose.yaml` y `.env.example`, el resultado de `git check-ignore -v` para los dos ficheros locales y el mensaje «Secreto accesible y no vacío». Sin mostrar el contenido del secreto.

---

## Paso 5 — Arrancado no significa preparado

Haz visible el problema: con el volumen vacío, monta temporalmente en `bd` un script que retrase 20 segundos la inicialización (está en la guía) y levanta el conjunto. Observa qué le pasa a `app` mientras PostgreSQL todavía se está preparando, y anótalo.

Después añade a `bd` un `healthcheck` con `pg_isready` y haz que `app` espere a `service_healthy`. Repite desde cero y observa la diferencia. Por último, **retira el retraso** y comprueba un arranque limpio.

**Comprueba**: `bd` aparece como `healthy`, `app` arranca después y `/api/salud/listo` responde. En el `compose.yaml` final no queda el script de retraso.

**Evidencia 4**: el estado de los servicios con `bd` en `healthy` y la respuesta correcta de `/api/salud/listo`.

---

## Paso 6 — Completa la puesta en marcha del README

Completa la sección **Puesta en marcha** del README de la raíz para que alguien que acaba de clonar el repositorio pueda levantar el sistema sin preguntarte nada. La guía tiene la lista de lo que debe incluir.

**Comprueba**: un compañero puede seguirlo de principio a fin sin pedirte ningún dato.

---

## Paso 7 — Validación automática de Compose

Añade a `.github/workflows/validar.yml` un tercer trabajo, **Validar Docker Compose**, que prepare los ficheros locales a partir de los de ejemplo y compruebe que el Compose es válido. Lo tienes en la guía.

**Comprueba**: la Pull Request muestra tres comprobaciones en verde: **Comprobar repositorio**, **Construir imagen** y **Validar Docker Compose**.

---

## Paso 8 — Cierra la práctica

Completa la memoria y cierra con la [rutina de cada práctica](../flujo-trabajo.md#al-terminar-la-practica): Pull Request `sesion-05 → main`, tres comprobaciones en verde y fusión con merge commit.

---

## Verificación

Desde un clon limpio, el profesor ejecutará en `practicas/compose/`:

```bash
cp .env.example .env                                     # y completará las referencias de imagen
cp secrets/bd_clave.example.txt secrets/bd_clave.txt
docker compose up -d
until curl -fsS http://localhost:8080/api/salud/listo >/dev/null; do sleep 2; done
docker compose ps
curl -fsS http://localhost:8080/api/salud/vivo
grep -nE "POSTGRES_PASSWORD:|DB_PASSWORD|SPRING_DATASOURCE_PASSWORD" compose.yaml   # no debe mostrar nada
```

Y debe observarse:

- `bd` en estado `healthy` y `app` preparada;
- solo `app` publica puerto;
- la contraseña llega como fichero a los dos servicios y no aparece en el YAML;
- `.env` y `secrets/bd_clave.txt` no están en Git;
- no queda ningún script de retraso.

---

## Qué se entrega

- [ ] `practicas/compose/compose.yaml` final, con `app` y `bd`, volumen, secreto en los dos servicios, `healthcheck` y `service_healthy`.
- [ ] `practicas/compose/.env.example` y `practicas/compose/secrets/bd_clave.example.txt` versionados; `.env` y `secrets/bd_clave.txt` ignorados.
- [ ] README con la sección **Puesta en marcha** completa.
- [ ] Workflow con el trabajo **Validar Docker Compose**.
- [ ] `entregas/tema2/actividad-2.3/actividad-2.3.md` con el diagnóstico, la tabla de persistencia, las reflexiones y las cuatro evidencias.
- [ ] Pull Request `sesion-05 → main` fusionada con merge commit.

---

## ✅ Cierre

Escaparate ya se levanta como un **conjunto declarado y versionado**: servicios, red, persistencia, configuración y orden de arranque están descritos en el repositorio. Por el camino has separado tres ideas:

```text
contenedor arrancado  ≠  servicio preparado
red interna           ≠  puerto publicado
contenedor            ≠  dato persistente
```

En el Tema 3 pondrás Nginx delante de `app`: la aplicación será la misma, pero tendrá una nueva puerta de entrada.
