# 🧭 Guía 1.2: Tu repositorio como herramienta de despliegue

Esta guía acompaña al [enunciado de la Actividad 1.2](actividad_1_2.md). El enunciado dice **qué** conseguir; aquí tienes **cómo** hacerlo y qué hacer si algo falla. Las respuestas van en la [plantilla de memoria](plantillas/actividad-1.2.md).

!!! tip "Hasta el paso 6"
    Hasta que exista la carpeta de la actividad en la rama `sesion-02`, guarda las capturas fuera del repositorio, por ejemplo en el escritorio. En el paso 7 las moverás a su sitio.

---

## Paso 1 — Estructura

```bash
mkdir daw-despliegue
cd daw-despliegue
git init -b main
mkdir -p docs entregas/tema1 practicas
touch README.md docs/README.md practicas/README.md
unzip /ruta/a/escaparate-integrado.zip      # crea la carpeta escaparate/
ls escaparate/pom.xml                       # debe existir
```

El ZIP ya contiene la carpeta `escaparate/`, así que se descomprime **en la raíz** del repositorio. Si lo descomprimes dentro de otra carpeta `escaparate/`, acabarás con `escaparate/escaparate/pom.xml` y la comprobación automática fallará.

Contenido inicial del `README.md` de la raíz:

```markdown
# DAW - Despliegue de Aplicaciones Web

Repositorio de trabajo del módulo.
```

En `docs/README.md` escribe una línea indicando que la carpeta contendrá documentación general. En `practicas/README.md`, que contendrá los ficheros técnicos de configuración y despliegue del módulo.

```bash
git status
```

---

## Paso 2 — `.gitignore`

Abre `escaparate/.gitignore` y anota en la memoria qué excluye cada regla.

Crea el `.gitignore` de la raíz con las reglas que veas en el apunte, apartado **«`.gitignore`: excluir lo que no debe versionarse»**. Después comprueba:

```bash
mkdir -p escaparate/target escaparate/uploads
touch escaparate/target/prueba.class escaparate/.env escaparate/uploads/prueba.png
git check-ignore -v escaparate/target/prueba.class
git check-ignore -v escaparate/.env
git check-ignore -v escaparate/uploads/prueba.png
git status
```

`git check-ignore -v` muestra **qué regla y de qué fichero** ignora cada ruta. Si una ruta no está ignorada, no muestra nada.

!!! warning "No ignores demasiado"
    Un fichero de configuración no es automáticamente un secreto y un `.jar` no siempre sobra. `escaparate/mvnw` y la carpeta `escaparate/.mvn/` son necesarios: comprueba que siguen apareciendo en `git status`.

---

## Paso 3 — Primer commit, token y publicación

### Primer commit

```bash
git add .
git status          # revisa la lista antes de confirmar
git commit -m "chore: crea la estructura inicial del repositorio"
```

### Crear el token (PAT)

En GitHub: **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**.

| Campo | Valor |
|---|---|
| Note (nombre) | `DAW - Curso` |
| Expiration | Hasta el final del curso |
| Scopes | `repo`, `workflow`, `write:packages` |

| Permiso | Para qué |
|---|---|
| `repo` | Trabajar con tu repositorio privado mediante Git |
| `workflow` | Añadir y modificar los workflows de `.github/workflows/` |
| `write:packages` | Publicar imágenes en `ghcr.io` a partir del Tema 2 |

Cuando GitHub te muestre el token, **guárdalo en un gestor de contraseñas**. No volverá a mostrártelo.

??? info "Alternativa más segura: un token por finalidad"
    En una empresa se separarían las credenciales: un *fine-grained token* limitado a `daw-despliegue` para Git y otro *classic* solo con `write:packages` para el registro. En el aula usamos uno solo para simplificar, a cambio de permisos más amplios.

### Crear el repositorio remoto y publicar

En GitHub: **New repository** → nombre `daw-despliegue` → **Private** → sin README, sin `.gitignore` y sin licencia (tiene que estar vacío).

```bash
git remote add origin https://github.com/<usuario>/daw-despliegue.git
git push -u origin main
```

Si Git pide credenciales:

```text
Username: <tu-usuario-de-GitHub>
Password: <tu-token>          ← el token, no tu contraseña de GitHub
```

Añade al profesor en **Settings → Collaborators → Add people**.

### Añadir la comprobación automática

Crea `.github/workflows/validar.yml` con este contenido. No necesitas entender todavía su sintaxis: comprueba en un entorno limpio que la estructura básica existe y que no has registrado `.env`, `target/` ni `.class`.

```yaml
name: Validar repositorio

on:
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  estructura:
    name: Comprobar repositorio
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repositorio
        uses: actions/checkout@v7

      - name: Comprobar estructura básica
        run: |
          test -f escaparate/pom.xml
          test -f escaparate/mvnw
          test -f practicas/README.md

      - name: Comprobar ficheros que no deben versionarse
        shell: bash
        run: |
          prohibidos="$(
            git ls-files \
              | grep -E '(^|/)\.env($|\.)|(^|/)target/|\.class$' \
              | grep -vE '(^|/)\.env\.example$' \
              || true
          )"

          if [ -n "$prohibidos" ]; then
            echo "Se han encontrado ficheros que no deberían estar versionados:"
            echo "$prohibidos"
            exit 1
          fi
```

```bash
git add .github/workflows/validar.yml
git commit -m "chore: añade la validación básica del repositorio"
git push
```

La comprobación no se ejecuta todavía: aparecerá cuando abras una Pull Request hacia `main`.

---

## Paso 4 — Rama de la sesión

```bash
git switch -c sesion-02
git push -u origin sesion-02
git branch --show-current     # debe decir: sesion-02
```

---

## Paso 5 — La Actividad 1.1 en Markdown

```bash
cp -r /ruta/a/actividad-1.1 entregas/tema1/
```

Lo mínimo de Markdown que necesitas:

| Necesidad | Cómo se escribe |
|---|---|
| Título y subtítulo | `# Título` y `## Subtítulo` |
| Lista | `- elemento` |
| Código en línea | `` `curl -I` `` |
| Imagen | `![Cabeceras de Amazon](img/cabeceras-amazon.png)` |

Usa siempre **rutas relativas** a la carpeta del documento (`img/…`), nunca rutas de tu equipo como `C:\Users\…`: dejarían de funcionar al clonar el repositorio.

```bash
git add entregas/tema1/actividad-1.1
git commit -m "docs: incorpora la actividad 1.1 con formato Markdown"
```

---

## Paso 6 — Las tres situaciones

Prepara la carpeta y la memoria:

```bash
mkdir -p entregas/tema1/actividad-1.2/img
```

Abre la [plantilla](plantillas/actividad-1.2.md), copia el bloque y guárdalo como `entregas/tema1/actividad-1.2/actividad-1.2.md`. Haz un commit para empezar con el repositorio limpio.

Para resolver las situaciones no hay comandos en esta guía: elegirlos es lo que se evalúa. Tienes tres ayudas:

1. **`git status` te da pistas.** Lee con atención lo que dice debajo de *Changes not staged* y *Changes to be committed*: indica qué comando deshace cada estado.
2. El apunte tiene una tabla en **«Deshacer: primero identifica dónde está el cambio»** que relaciona cada situación con su operación.
3. Antes de actuar, contesta en la memoria: ¿en qué zona está el cambio (trabajo, *staging* o historial)? ¿Se ha publicado ya?

Para ver el resultado de la situación 3:

```bash
git log --oneline -5
```

---

## Paso 7 — README de la raíz

Esqueleto recomendado:

```markdown
# DAW - Despliegue de Aplicaciones Web

Breve descripción del repositorio.

## Estructura

Qué contienen las carpetas principales.

## Requisitos

Herramientas básicas necesarias.

## Flujo de trabajo

Uso de ramas `sesion-NN` y Pull Requests hacia `main`.

## Puesta en marcha

Se completará en sesiones posteriores.

## Entregas

- [Actividad 1.1](entregas/tema1/actividad-1.1/actividad-1.1.md)
- [Actividad 1.2](entregas/tema1/actividad-1.2/actividad-1.2.md)
```

Mueve las capturas a `entregas/tema1/actividad-1.2/img/` y publica:

```bash
git add .
git commit -m "docs: documenta la sesión 2 y amplía el README"
git push
```

---

## Paso 8 — Pull Request

Esta es la primera vez que cierras una práctica así. Desde la 2.1 harás siempre lo mismo: tienes la rutina completa en [Cómo trabajar con GitHub en cada práctica](../flujo-trabajo.md).


En GitHub: **Pull requests → New pull request**, con *base* `main` y *compare* `sesion-02`. En la descripción:

```markdown
## Qué cambia

## Por qué

## Cómo se ha comprobado
```

Si la comprobación **Comprobar repositorio** falla:

```text
abrir el detalle del fallo → identificar el problema → corregir en sesion-02 → commit → push
```

La misma Pull Request se actualiza sola con el nuevo commit. Cuando esté en verde: **Merge pull request → Create a merge commit**.

```bash
git switch main
git pull --ff-only
git log --graph --oneline --all --decorate
```

---

## Paso 9 — Etiqueta anotada

```bash
git tag -a v0.1.0 -m "Primer estado identificable del repositorio"
git push origin v0.1.0
git tag -n
git show v0.1.0 --no-patch
```

`-a` crea una etiqueta **anotada**, que guarda autor, fecha y mensaje. Sin `-a` sería una etiqueta ligera, y no es lo que se pide.

---

## Si algo falla

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `git push` pide contraseña y la rechaza | Has escrito tu contraseña de GitHub, no el token | En *Password* pega el token |
| `remote: Permission denied` o `403` | Al token le falta el permiso `repo`, o ha caducado | Crea otro token con los permisos de la tabla |
| `refusing to allow a Personal Access Token to create or update workflow` | Al token le falta el permiso `workflow` | Regenera el token marcando `workflow` |
| `escaparate` aparece como una carpeta que no se puede abrir en GitHub | Ejecutaste `git init` también dentro de `escaparate/` y quedó como repositorio anidado | `git rm --cached escaparate`, borra `escaparate/.git` y vuelve a hacer `git add escaparate` |
| La comprobación falla en `test -f escaparate/pom.xml` | Descomprimiste el ZIP dentro de `escaparate/` y quedó `escaparate/escaparate/` | Mueve el contenido un nivel arriba con `git mv`, haz commit y push |
| `git push` falla con *rejected (fetch first)* | Creaste el repositorio de GitHub con README | Vuelve a crearlo vacío, o ejecuta `git pull --rebase origin main` y repite el `push` |
| La comprobación falla por `.env` o `target/` | Se registraron antes de tener el `.gitignore` | `git rm --cached <fichero>`, commit y push. Si era un secreto real, cámbialo |
| Las imágenes no se ven en GitHub | Ruta absoluta o nombre con mayúsculas distintas | Usa `img/nombre.png` y respeta mayúsculas y minúsculas |
| Ya estabas en `main` al hacer los cambios del paso 5 | No cambiaste de rama | `git switch sesion-02`: los cambios sin commit viajan contigo |
