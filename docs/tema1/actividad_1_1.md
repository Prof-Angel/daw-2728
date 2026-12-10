# 🧪 Actividad 1.1: Qué se puede saber de un despliegue desde fuera

!!! abstract "Las tres piezas de esta actividad"
    - **Este enunciado**: qué tienes que conseguir y qué se entrega.
    - 🧭 [**Guía 1.1**](guia_1_1.md): cómo hacer cada paso, con los comandos, y qué hacer si algo falla.
    - 📝 [**Plantilla de memoria**](plantillas/actividad-1.1.md): cópiala al empezar y rellénala a medida que avanzas.

## Contexto

Es tu primer día en una empresa que despliega y mantiene aplicaciones web. Antes de dejarte tocar ningún servidor, tu responsable te propone un ejercicio: **mirar dos sitios que ya funcionan y averiguar qué puedes demostrar sobre ellos sin acceso a ninguna máquina**.

No se trata de adivinar la arquitectura. Cuando una aplicación vaya lenta o falle, muchas veces empezarás exactamente así: observando desde fuera. Lo importante es separar **lo que has observado**, **lo que puedes deducir** y **lo que no puedes saber desde fuera**.

## Qué vas a practicar

- Obtener e interpretar cabeceras HTTP con `curl`.
- Reconocer indicios de caché, CDN o proxy.
- Medir con DevTools qué descarga realmente una página.
- Distinguir contenido estático y dinámico.
- Separar evidencia, inferencia y aspectos no observables.

## Requisitos previos

- Un navegador con herramientas de desarrollador (DevTools).
- `curl` instalado. Compruébalo con `curl --version`.
- Haber leído el apunte [Arquitecturas y proceso de despliegue](arquitecturas-despliegue.md), sobre todo los apartados 4, 7 y 8.

Trabajarás con estos dos sitios. **No hace falta iniciar sesión** en ninguno:

| Sitio | Qué representa |
|---|---|
| `https://alejandroroig.github.io/despliegue-daw/tema1/actividad_1_1/` | Documentación publicada como sitio estático |
| `https://www.amazon.es/` | Una aplicación web comercial compleja |

!!! info "Reparto de tiempo orientativo"
    Pasos 1 y 2: unos 30 minutos. Pasos 3 y 4: unos 30 minutos. Paso 5 y revisión: unos 30 minutos.

---

## Paso 1 — Predice antes de mirar

Crea la carpeta de trabajo `actividad-1.1/` con una subcarpeta `img/` para las capturas, y copia dentro el texto de la [plantilla de memoria](plantillas/actividad-1.1.md) en un fichero llamado `actividad-1.1.md`.

Antes de usar ninguna herramienta, escribe en la plantilla tu predicción sobre cada sitio: si será estático o dinámico, si su carga será sencilla o con muchas peticiones, y si crees que podrás averiguar cómo está desplegado.

**Comprueba**: el apartado 1 de la plantilla está relleno para los dos sitios. No se evalúa acertar.

---

## Paso 2 — Pregunta por las cabeceras

Obtén las cabeceras HTTP de los dos sitios **sin descargar el cuerpo de la página**. Para cada uno, anota el código de estado, el `Content-Type`, el `Server` si aparece y dos o tres cabeceras que te den pistas sobre servidor, caché, CDN o proxy. Después escribe qué puedes afirmar a partir de ellas.

**Comprueba**: tienes los datos de los dos sitios en el apartado 2. Si Amazon responde de forma distinta a un navegador, lo anotas como observación, sin intentar sortearlo.

**Evidencia 1**: la salida de las cabeceras de los dos sitios.

---

## Paso 3 — Busca señales de caché

Pide dos veces seguidas las cabeceras de la web de apuntes y compara las respuestas. Busca cabeceras que indiquen caché o una capa intermedia, y fíjate en cuáles cambian entre una petición y otra.

**Comprueba**: en el apartado 3 dices si hay evidencia de caché o CDN, qué cambia entre las dos respuestas y qué no puedes asegurar aunque veas esas cabeceras.

**Evidencia 2**: una captura donde se puedan comparar las dos respuestas.

---

## Paso 4 — Cuenta lo que descarga el navegador

Abre cada sitio con la pestaña **Network / Red** de DevTools, con el registro limpio, y recarga. Espera unos 10 segundos y anota: número aproximado de peticiones, datos transferidos, dominios externos y si aparecen peticiones `fetch/xhr`.

**Comprueba**: el apartado 4 tiene los datos de los dos sitios y la diferencia que te parece más significativa, con la evidencia que la apoya.

**Evidencia 3**: una captura de la pestaña Network de cada sitio con los totales visibles.

---

## Paso 5 — Separa evidencia, inferencia y límites

Analiza Amazon con las cinco piezas de un despliegue que viste en teoría: recursos estáticos, aplicación, datos, configuración y secretos. Clasifica cada una como **observada**, **inferida** o **no observable**, y justifícalo.

Cierra con una conclusión de 4 a 6 líneas que incluya algo que hayas demostrado, algo que solo puedas inferir, algo que no puedas saber desde fuera y si tus predicciones del paso 1 se han cumplido.

**Comprueba**: el apartado 5 tiene las cinco piezas clasificadas, cada una con su evidencia o su razonamiento, y la conclusión.

---

## Si te sobra tiempo

No evaluable. Mira las cookies que guarda cada sitio (**Application → Cookies**) y pide a cada uno una ruta que no exista. Anota el código que devuelve cada sitio en el apartado final de la plantilla.

---

## Verificación

El profesor abrirá tu `actividad-1.1.md` y comprobará que:

- las predicciones están escritas **antes** de los resultados y no se han corregido después;
- los datos de cabeceras y de Network coinciden con las capturas;
- cada afirmación del paso 5 indica si es observación, inferencia o algo no observable, y no presenta como demostrado algo que solo se ha deducido.

---

## Qué se entrega

Un ZIP llamado `actividad-1.1.zip` con la carpeta completa, subido a la tarea de Aules:

```text
actividad-1.1/
├── actividad-1.1.md
└── img/
    └── (capturas)
```

- [ ] Predicciones iniciales de los dos sitios.
- [ ] Cabeceras y análisis de los dos sitios (evidencia 1).
- [ ] Comparación de caché (evidencia 2).
- [ ] Datos de Network de los dos sitios (evidencia 3).
- [ ] Las cinco piezas de Amazon clasificadas y justificadas.
- [ ] Conclusión final.

!!! info "Todavía no hace falta Markdown"
    Puedes escribir en `actividad-1.1.md` como en un fichero de texto normal e indicar las capturas por su nombre, por ejemplo `Evidencia: img/cabeceras.png`. En la Actividad 1.2 le darás formato y la incorporarás a tu repositorio, así que **conserva la carpeta**.

---

## ✅ Cierre

Ya tienes un método para analizar un sistema web desde fuera: **observar, recoger evidencias e interpretar sin confundir hechos con suposiciones**. En la próxima sesión empezarás tu propio despliegue, y lo primero será el lugar donde va a vivir todo: tu repositorio.
