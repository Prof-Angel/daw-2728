# 📦 Tema 2: Virtualización y contenedores

> **RA1**: Implanta arquitecturas web analizando y aplicando criterios de funcionalidad.

---

## 🎯 Criterios de evaluación

Los criterios de análisis de arquitecturas y de estructura de la aplicación se acreditaron en el Tema 1. Aquí se completa el resultado de aprendizaje con la parte práctica:

✅ Se ha realizado la instalación y configuración básica de tecnologías de virtualización de servidores en la nube y en contenedores.

✅ Se han realizado pruebas de funcionamiento de las tecnologías de virtualización.

✅ Se han descrito los requerimientos del proceso de implantación de una aplicación web.

✅ Se han documentado los procesos de instalación y configuración realizados.

---

## 📘 Índice de contenidos

1. [Fundamentos de contenedores](fundamentos-contenedores.md)
2. [Imágenes de contenedores](imagenes-contenedores.md)
3. [Docker Compose](docker-compose.md)

**Actividades:**

| Sesión | Actividad | Guía | Plantilla de memoria |
|---|---|---|---|
| S3 | [2.1 — Ejecutar, inspeccionar y publicar](actividad_2_1.md) | [Guía 2.1](guia_2_1.md) | [actividad-2.1.md](plantillas/actividad-2.1.md) |
| S4 | [2.2 — Empaquetar Escaparate](actividad_2_2.md) | [Guía 2.2](guia_2_2.md) | [actividad-2.2.md](plantillas/actividad-2.2.md) |
| S5 | [2.3 — El conjunto entero con un comando](actividad_2_3.md) | [Guía 2.3](guia_2_3.md) | [actividad-2.3.md](plantillas/actividad-2.3.md) |

!!! tip "Antes y después de cada práctica"
    Cada actividad se hace en su rama y se cierra con una Pull Request, con la memoria en `entregas/tema2/` y los ficheros técnicos en `practicas/`. Repasa la [rutina de cada práctica](../flujo-trabajo.md).

---

!!! note "Cómo encaja este tema"
    Tres sesiones para convertir Escaparate en una unidad de despliegue reproducible. Al terminar tienes la aplicación empaquetada en una imagen propia, publicada en un registro y con el stack de esta etapa —Spring Boot con frontend, API y Tomcat embebido, más PostgreSQL— levantándose con un solo comando y documentado en tu repositorio.

    Este tema prepara directamente el bloque conjunto de **servidores web y servidores de aplicaciones**: primero empaquetas la pieza que ejecuta la aplicación; después colocarás Nginx delante como servidor web, proxy y puerta de entrada. No sustituirás el Tomcat embebido: ambas responsabilidades cooperarán dentro del mismo despliegue.