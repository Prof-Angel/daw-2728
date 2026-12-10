# 🧪 Actividad 1.2: Tu repositorio como herramienta de despliegue

!!! abstract "Las tres piezas de esta actividad"
    - **Este enunciado**: qué tienes que conseguir y qué se entrega.
    - 🧭 [**Guía 1.2**](guia_1_2.md): cómo hacer cada paso, con los comandos, y qué hacer si algo falla.
    - 📝 [**Plantilla de memoria**](plantillas/actividad-1.2.md): cópiala en el paso 6 y rellénala a medida que avanzas.

!!! warning "Descarga el material"
    Necesitas la aplicación [`escaparate-integrado.zip`](descargas/escaparate-integrado.zip){target="_blank" rel="noopener"}.

## Contexto

En la sesión anterior observaste despliegues ajenos desde fuera. Hoy empieza el tuyo, pero no por el servidor: por el lugar donde van a vivir **el código, la documentación y el procedimiento de trabajo**.

Vas a preparar el repositorio `daw-despliegue`, que te acompañará todo el curso. Debe cumplir tres condiciones: cualquiera con acceso puede clonarlo y entender qué contiene, no incluye secretos ni ficheros locales, y permite identificar sin ambigüedad estados concretos del proyecto.

## Qué vas a practicar

- Crear y organizar un repositorio y decidir qué no debe versionarse.
- Distinguir directorio de trabajo, *staging* e historial, y elegir cómo deshacer en cada caso.
- Trabajar con ramas, Pull Requests y una comprobación automática.
- Documentar en Markdown e identificar un estado con una etiqueta.

## Requisitos previos

- Git instalado y configurado con tu nombre y correo, y una cuenta de GitHub.
- `escaparate-integrado.zip` y la carpeta `actividad-1.1/` de la sesión anterior (o el ZIP que entregaste).
- Haber leído el apunte [Control de versiones y documentación](control-versiones-documentacion.md). Tienes los comandos resumidos en la [hoja de referencia de Git](resumen-git.md).

!!! danger "Trabaja fuera de carpetas sincronizadas"
    No guardes el repositorio en OneDrive, iCloud, Google Drive ni carpetas similares: sincronizan `.git` a medias y lo corrompen.

!!! info "Reparto de tiempo orientativo"
    Pasos 1 a 4: unos 35 minutos. Pasos 5 y 6: unos 30 minutos. Pasos 7 a 9: unos 25 minutos.

---

## Paso 1 — Crea la estructura del repositorio

Crea un repositorio local `daw-despliegue` con la rama principal `main` y esta estructura. El ZIP de Escaparate ya trae su carpeta `escaparate/`: descomprímelo en la raíz del repositorio.

```text
daw-despliegue/
├── README.md
├── docs/README.md
├── entregas/tema1/
├── escaparate/          ← contenido de escaparate-integrado.zip
└── practicas/README.md
```

**Comprueba**: `git status` muestra los ficheros como no seguidos. Fíjate en si aparece `entregas/tema1/`, que está vacía: lo explicarás en la memoria.

---

## Paso 2 — Decide qué no debe entrar

Escaparate ya trae su propio `.gitignore`: léelo sin borrarlo. Crea además un `.gitignore` en la raíz que deje fuera, como mínimo, los directorios de compilación de Maven, los ficheros `.class`, los `.env`, la configuración local de los IDE y las imágenes subidas durante las pruebas.

**Comprueba**: estas tres rutas de prueba quedan ignoradas y los ficheros necesarios de Escaparate siguen apareciendo para versionar:

```text
escaparate/target/prueba.class
escaparate/.env
escaparate/uploads/prueba.png
```

**Evidencia 1**: al menos una comprobación con `git check-ignore -v` y su resultado.

---

## Paso 3 — Publica la base en GitHub

Haz el primer commit, crea en GitHub un repositorio **privado** y vacío llamado `daw-despliegue` y publica `main`. Para autenticarte crearás un **token personal (PAT)** que también usarás más adelante con el registro de imágenes. Añade al profesor como colaborador.

Después, todavía en `main`, añade el workflow de comprobación `.github/workflows/validar.yml` que tienes en la guía y publícalo. Es la única excepción: a partir del paso 4 todo el trabajo se hace en ramas.

**Comprueba**: en GitHub el repositorio es privado, la rama es `main`, el profesor tiene acceso, `escaparate/` contiene el proyecto y no hay secretos ni artefactos publicados.

!!! danger "El token es un secreto"
    No puede aparecer en el README, en la memoria ni en ninguna captura. Si se filtra, revócalo y crea otro.

---

## Paso 4 — Trabaja en la rama de la sesión

Crea la rama `sesion-02` y publícala en GitHub antes de seguir. Más adelante publicarás un error a propósito, y tiene que quedar en esta rama, no en `main`.

**Comprueba**: la rama actual es `sesion-02` y existe también en GitHub.

---

## Paso 5 — Incorpora la Actividad 1.1 con formato

Coloca tu carpeta `actividad-1.1/` dentro de `entregas/tema1/` y dale formato Markdown **sin cambiar tus conclusiones**: títulos, listas, código en línea para comandos y cabeceras, e imágenes con rutas relativas. Regístralo en un commit propio.

**Comprueba**: al abrir `actividad-1.1.md` en GitHub, los títulos y las imágenes se ven correctamente.

---

## Paso 6 — Tres errores, tres decisiones

Crea `entregas/tema1/actividad-1.2/` con la [plantilla de memoria](plantillas/actividad-1.2.md) como `actividad-1.2.md` y una carpeta `img/`, y haz un commit. Este es el núcleo de la actividad: provocarás tres situaciones y elegirás tú la operación de Git que resuelve cada una. **La guía no te dice qué comando usar.**

1. **Cambio sin preparar.** Escribe varios párrafos provisionales en el `README.md` de la raíz y recupera exactamente el contenido del último commit, sin editar el fichero a mano.
2. **Cambio preparado que quieres conservar.** Escribe en el `README.md` un contenido válido, prepáralo para el commit y después sácalo del área de preparación **sin perder lo escrito**. Luego regístralo y publícalo.
3. **Error ya publicado.** Añade al `README.md` una línea claramente equivocada, haz un commit y publícalo en `sesion-02`. Corrígelo de forma que el contenido erróneo desaparezca, el commit original siga existiendo y aparezca un commit nuevo que deshaga sus cambios. Publica también la corrección.

**Comprueba**: en la situación 2 el fichero sigue modificado pero no preparado. En la situación 3 el historial muestra el commit erróneo y el que lo corrige.

**Evidencia 2**: el historial con el commit erróneo y el commit que lo corrige.

---

## Paso 7 — Completa la memoria y el README

Termina la memoria `actividad-1.2.md` y mueve a su `img/` las evidencias. Amplía el `README.md` de la raíz con el esqueleto de la guía: estructura, requisitos, flujo de trabajo y enlaces a las entregas. El README no es un diario de clase: debe permitir a otra persona entender el repositorio.

**Comprueba**: la memoria tiene todos los apartados respondidos y las imágenes se ven en GitHub.

---

## Paso 8 — Revisa mediante una Pull Request

Publica los cambios y abre una Pull Request `sesion-02 → main`. Su descripción responde a tres preguntas: qué has cambiado, por qué y cómo has comprobado que queda bien. Espera a que la comprobación automática termine **en verde**. Si falla, corrígelo en `sesion-02` y vuelve a publicar. Después fusiona con **Create a merge commit** y actualiza tu `main` local.

**Comprueba**: el historial muestra el trabajo de `sesion-02` y su integración en `main`.

!!! tip "Esta es la rutina de todo el curso"
    Rama de la sesión, memoria en `entregas/`, Pull Request y fusión. A partir de la 2.1 la repetirás en cada práctica, y en la 2.1 los ficheros técnicos empezarán a ir en `practicas/`. Está resumida en [Cómo trabajar con GitHub en cada práctica](../flujo-trabajo.md): léela antes de la próxima sesión.

**Evidencia 3**: la Pull Request antes de fusionarla, con la comprobación en verde.

---

## Paso 9 — Marca este estado con una etiqueta

Crea en `main` una **etiqueta anotada** `v0.1.0` y publícala.

**Comprueba**: `main` y `v0.1.0` apuntan al mismo commit, y la etiqueta aparece en GitHub.

**Evidencia 4**: GitHub mostrando `v0.1.0` asociada al estado actual.

!!! note "No es la versión de Escaparate"
    `v0.1.0` identifica un estado del repositorio `daw-despliegue`, no la versión interna de la aplicación.

---

## Verificación

El profesor clonará tu repositorio y ejecutará:

```bash
git clone https://github.com/<usuario>/daw-despliegue.git && cd daw-despliegue
git ls-files | grep -E '(^|/)\.env$|(^|/)target/|\.class$'   # no debe mostrar nada
find escaparate -name .git                                    # no debe mostrar nada
git cat-file -t v0.1.0                                        # debe decir: tag
git log --oneline --graph --all | head -30
```

Y debe observarse:

- la rama principal es `main` y no hay `.env`, `target/` ni `.class` registrados;
- Escaparate no contiene un repositorio Git anidado;
- el commit erróneo y su corrección siguen visibles en el historial;
- `sesion-02` llegó a `main` mediante una Pull Request con la comprobación en verde;
- `v0.1.0` es una etiqueta anotada;
- las actividades 1.1 y 1.2 se ven bien en GitHub.

---

## Qué se entrega

Todo queda en el repositorio. No hace falta subir nada a Aules ni generar un PDF.

- [ ] Repositorio privado `daw-despliegue` con el profesor como colaborador.
- [ ] Escaparate incorporado y `.gitignore` de la raíz configurado.
- [ ] Actividad 1.1 con formato Markdown e imágenes relativas.
- [ ] `actividad-1.2.md` con las tres situaciones, las reflexiones y las cuatro evidencias.
- [ ] Workflow `validar.yml` y comprobación en verde en la Pull Request.
- [ ] Pull Request `sesion-02 → main` fusionada con merge commit.
- [ ] README de la raíz actualizado.
- [ ] Etiqueta anotada `v0.1.0` publicada.

---

## ✅ Cierre

Tu repositorio ya es más que un sitio donde guardar código: contiene **historial, documentación, decisiones de configuración y estados identificables**. Y has practicado una regla que usarás todo el curso: **para corregir un problema, primero mira dónde está el cambio y si el historial ya se ha compartido**.

En la próxima sesión ese repositorio empezará a construir y ejecutar Escaparate de forma reproducible. Antes, repasa [la rutina de antes y después de cada práctica](../flujo-trabajo.md).
