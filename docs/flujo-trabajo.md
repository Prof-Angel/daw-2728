# 🔁 Cómo trabajar con GitHub en cada práctica

Desde la Actividad 1.2, todas las prácticas se entregan en tu repositorio `daw-despliegue` y siguen la misma rutina: **preparar antes, trabajar en una rama y cerrar con una Pull Request**. Esta página la explica una vez para todo el curso. Los enunciados solo te recordarán la rama y la carpeta de cada práctica.

---

## 🗂️ Dos carpetas, dos funciones

Cada práctica deja rastro en **dos sitios distintos** del repositorio:

```text
daw-despliegue/
├── practicas/                 ← LO QUE FUNCIONA
│   ├── docker/                  Dockerfiles
│   ├── compose/                 compose.yaml, .env.example, secrets/*.example.txt
│   ├── nginx/                   configuración y contenido de los sitios
│   └── …                        una carpeta por tecnología
└── entregas/                  ← LO QUE CUENTAS
    ├── tema1/
    │   ├── actividad-1.1/
    │   │   ├── actividad-1.1.md   memoria (copiada de la plantilla)
    │   │   └── img/               capturas de esta práctica
    │   └── actividad-1.2/
    └── tema2/
        └── actividad-2.1/
```

| | `practicas/` | `entregas/temaN/actividad-N.M/` |
|---|---|---|
| **Qué contiene** | Los ficheros técnicos reales: Dockerfile, `compose.yaml`, configuración de Nginx, scripts | La memoria de la práctica y sus capturas |
| **Organizada por** | Tecnología | Tema y actividad |
| **Cambia con el tiempo** | Sí: el mismo `compose.yaml` crece de una práctica a otra | No: una vez fusionada, la carpeta de una práctica no se vuelve a tocar |
| **Quién la usa** | Docker, Nginx, GitHub Actions… y el profesor al verificar | El profesor al corregir y tú al repasar |

!!! warning "No copies ficheros técnicos dentro de `entregas/`"
    La memoria **explica** lo que has hecho y **enlaza** los ficheros reales con rutas relativas, por ejemplo `[compose.yaml](../../../practicas/compose/compose.yaml)`. Si copias el `compose.yaml` dentro de la entrega, tendrás dos versiones distintas en poco tiempo y no sabrás cuál es la buena.

¿Y si en la 3.2 cambias el `compose.yaml` que entregaste en la 2.3? No pasa nada: el estado exacto de cada práctica queda guardado en el **commit de fusión de su Pull Request**. Git conserva todas las versiones; la carpeta `practicas/` solo muestra la actual.

---

## 🧭 Rama y carpetas de cada práctica

| Actividad | Sesión | Rama | Carpeta de entrega | Carpetas técnicas que toca |
|---|---|---|---|---|
| 1.1 | S1 | — (se entrega en ZIP) | se incorpora en la 1.2 a `entregas/tema1/actividad-1.1/` | — |
| 1.2 | S2 | `sesion-02` | `entregas/tema1/actividad-1.2/` | raíz: `README.md`, `.gitignore`, `.github/workflows/` |
| 2.1 | S3 | `sesion-03` | `entregas/tema2/actividad-2.1/` | `practicas/docker/db/` |
| 2.2 | S4 | `sesion-04` | `entregas/tema2/actividad-2.2/` | `practicas/docker/app/` |
| 2.3 | S5 | `sesion-05` | `entregas/tema2/actividad-2.3/` | `practicas/compose/` |
| 3.1 | S6 | `sesion-06` | `entregas/tema3/actividad-3.1/` | `practicas/compose/`, `practicas/nginx/` |
| 3.2 | S7 | `sesion-07` | `entregas/tema3/actividad-3.2/` | `practicas/compose/`, `practicas/nginx/` |
| 3.3 | S8 | `sesion-08` | `entregas/tema3/actividad-3.3/` | `practicas/compose/`, `practicas/nginx/` |
| 3.4 | S9 | `sesion-09` | `entregas/tema3/actividad-3.4/` | `practicas/observabilidad/`, `practicas/nginx/` |
| 3.5 | S10 y S11 | `sesion-10` (las dos sesiones) | `entregas/tema3/actividad-3.5/` | `practicas/compose/`, `practicas/docker/app/`, `practicas/aplicaciones/` |

---

## ▶️ Antes de empezar la práctica

Unos cinco minutos al principio de la sesión. Sustituye `NN`, `N` y `M` por los de la tabla.

**1. Parte de un `main` actualizado.** Así tu rama incluye todo lo que ya fusionaste.

```bash
git switch main
git pull --ff-only
```

**2. Crea la rama de la sesión y publícala.**

```bash
git switch -c sesion-NN
git push -u origin sesion-NN
```

**3. Crea la carpeta de la entrega con su memoria.** Abre la plantilla de la actividad en este sitio, copia su bloque y pégalo en el fichero `actividad-N.M.md`.

```bash
mkdir -p entregas/temaN/actividad-N.M/img
# pega aquí el contenido de la plantilla:
nano entregas/temaN/actividad-N.M/actividad-N.M.md
```

!!! info "Si la actividad todavía no tiene plantilla"
    Crea `actividad-N.M.md` con un apartado por cada punto de la lista **Qué se entrega** del enunciado y otro de **Incidencias**.

**4. Haz el primer commit.** Así la rama empieza limpia y la memoria ya está en su sitio.

```bash
git add entregas/temaN/actividad-N.M
git commit -m "docs: prepara la entrega de la actividad N.M"
git push
```

**Comprueba:** `git branch --show-current` dice `sesion-NN` y `git status` dice *nothing to commit, working tree clean*.

!!! tip "Si la práctica ocupa dos sesiones"
    En la segunda sesión no crees otra rama: vuelve a la que ya tienes y trae lo que subiste.

    ```bash
    git switch sesion-10
    git pull
    ```

---

## 🔨 Mientras trabajas

| Haz | Por qué |
|---|---|
| Un commit por cada paso que funciona, con prefijo: `feat:`, `fix:`, `docs:`, `chore:` | Si algo se rompe, vuelves al último estado bueno y el historial cuenta lo que hiciste |
| `git push` al final de cada commit importante | Si se apaga el equipo o cambias de ordenador, no pierdes nada |
| Guarda cada captura directamente en `img/` con nombre descriptivo: `evidencia-1-check-ignore.png` | En la memoria la enlazas con `![…](img/evidencia-1-check-ignore.png)` y se ve en GitHub |
| Rellena la memoria **al terminar cada paso**, no al final | Las reflexiones se responden justo después de ver el resultado |
| Antes de cada `git add .`, mira `git status` | Es el momento de detectar un `.env`, una clave o un `target/` que no debe entrar |

!!! danger "Lo que nunca va al repositorio"
    Contraseñas, tokens, `.env`, `secrets/*.txt` (salvo los `.example.txt`), `.htpasswd`, claves privadas y certificados. Si se cuela uno, no basta con borrarlo en otro commit: queda en el historial. Cámbialo y avisa al profesor.

---

## ✅ Al terminar la práctica

**1. Revisa lo que vas a entregar.**

```bash
git status                     # no debe quedar nada sin registrar ni nada que sobre
git log --oneline main..HEAD   # los commits de esta sesión
```

Abre la memoria en GitHub, en la rama de la sesión, y comprueba que:

- todas las preguntas tienen respuesta;
- las capturas se ven, sin rutas de tu equipo como `C:\Users\…`;
- los enlaces a `practicas/` funcionan;
- la lista **Qué se entrega** del enunciado está completa.

**2. Publica y abre la Pull Request** `sesion-NN → main`. Usa esta descripción:

```markdown
## Qué cambia
Actividad N.M: …

## Por qué
…

## Cómo se ha comprobado
Comandos de la sección «Verificación» del enunciado y su resultado.
```

**3. Espera a que las comprobaciones automáticas estén en verde.** Si alguna falla, abre su detalle, corrige en la misma rama, haz commit y push. La Pull Request se actualiza sola.

**4. Fusiona** con **Create a merge commit**. No uses *Squash* ni *Rebase*: el profesor necesita ver tus commits y el punto de fusión.

**5. Deja tu equipo al día.**

```bash
git switch main
git pull --ff-only
git branch -d sesion-NN        # opcional: borra la rama local, ya está fusionada
```

**Comprueba:** en GitHub, `main` contiene la carpeta `entregas/temaN/actividad-N.M/` y los cambios de `practicas/`. La Pull Request aparece como *Merged*.

---

## 🔧 Si algo falla

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Has trabajado en `main` sin crear la rama | Olvidaste el paso 2 | Si aún no hiciste commit: `git switch -c sesion-NN` y los cambios viajan contigo. Si ya hiciste commit en `main` sin publicarlo, pide ayuda antes de seguir |
| `git pull --ff-only` falla con *Not possible to fast-forward* | Tu `main` local tiene commits que no están en GitHub | No hagas commits en `main`. Pide ayuda: hay que moverlos a una rama |
| La Pull Request dice *This branch has conflicts* | Creaste la rama sin actualizar `main`, o tocaste los mismos ficheros en dos ramas | En tu rama: `git pull origin main`, resuelve el conflicto en los ficheros marcados, commit y push |
| La rama de la sesión anterior sigue abierta | No fusionaste su Pull Request | Fusiónala primero. Después `git switch main` y `git pull --ff-only` antes de crear la nueva |
| Las capturas no se ven en GitHub | Ruta absoluta, o mayúsculas distintas en el nombre | Usa `img/nombre.png` exactamente como se llama el fichero |
