# Despliegue de Aplicaciones Web (0614) — curso 2027/28

Apuntes, actividades, guías y plantillas del módulo **Despliegue de Aplicaciones Web** (0614, 2.º de DAW), publicados como sitio con [MkDocs Material](https://squidfunk.github.io/mkdocs-material/). Todo gira en torno a **Escaparate**, un catálogo de productos con Spring Boot que el alumnado no programa: lo despliega de formas cada vez más profesionales.

## Puesta en marcha

```bash
pip install -r requirements.txt
mkdocs serve
```

Abre la URL que indique la terminal (por defecto `http://127.0.0.1:8000`).

## Temario

| Tema | Sesiones | RA |
|---|---|---|
| 1 · Punto de partida: la aplicación y su repositorio | S1, S2 | RA1, RA6 |
| 2 · Virtualización y contenedores | S3 a S5 | RA1 |
| 3 · Publicación y ejecución de aplicaciones web | S6 a S11 | RA2, RA3 |
| 4 · Integración y despliegue continuos | S12, S13 | RA6 |
| 5 · Orquestación de contenedores | S14 a S16 | RA1, RA2, RA3 |

RA4 (transferencia de archivos) y RA5 (servicios de red) se acreditan durante la Formación en Empresa.

## Cómo está organizada cada actividad

Cada actividad tiene tres piezas:

| Pieza | Fichero | Para qué sirve |
|---|---|---|
| Enunciado | `docs/temaN/actividad_N_M.md` | Qué hay que conseguir, qué se entrega y cómo se verifica. Todo lo que dice es exigible. |
| Guía | `docs/temaN/guia_N_M.md` | Cómo hacerlo paso a paso, con los comandos y una tabla de «si algo falla». |
| Plantilla de memoria | `docs/temaN/plantillas/actividad-N.M.md` | Documento que el alumnado copia y rellena, con las preguntas y reflexiones ya puestas. |

## Material del profesorado

La carpeta `profesorado/` **no se publica** en el sitio: soluciones, criterios de corrección y scripts de preparación de las sesiones.

## Licencia

Contenido bajo [CC BY-NC-SA 4.0](LICENSE.md). © 2026–2027 Alejandro Roig y Ángel Vidal.
