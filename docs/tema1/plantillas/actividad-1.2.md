# 📝 Plantilla de memoria — Actividad 1.2

Copia el bloque de abajo con el botón :material-content-copy: de su esquina y guárdalo como `entregas/tema1/actividad-1.2/actividad-1.2.md` (paso 6 del enunciado).

- Escribe tus respuestas debajo de cada pregunta. No borres las preguntas.
- Las reflexiones van **después** de hacer el paso correspondiente, no antes.
- Inserta las capturas con rutas relativas: `![descripción](img/fichero.png)`.

Enunciado: [Actividad 1.2](../actividad_1_2.md) · Ayuda: [Guía 1.2](../guia_1_2.md)

````markdown
# Actividad 1.2 — Tu repositorio como herramienta de despliegue

## 1. Estructura del repositorio

**`entregas/tema1/` estaba vacía al hacer `git status` en el paso 1. ¿Aparecía? ¿Qué te dice eso sobre cómo trata Git las carpetas vacías?**

-

## 2. Qué he decidido excluir

**¿Qué excluye cada regla del `.gitignore` de Escaparate?**

-

**¿Qué reglas has añadido en el `.gitignore` de la raíz y por qué?**

| Regla | Qué excluye | Por qué no debe versionarse |
|---|---|---|
|  |  |  |

Evidencia 1 — comprobación con `git check-ignore -v`:

![Comprobación de .gitignore](img/evidencia-1-check-ignore.png)

**Reflexión. Si un fichero ya hubiera entrado en un commit y después lo añadieras al `.gitignore`, ¿desaparecería del historial? ¿Y si fuera una contraseña real ya publicada? ¿Bastaría con borrarla en un commit posterior?**

-

## 3. Tres errores, tres decisiones

### Situación 1 — Cambio sin preparar

- Zona de Git afectada:
- Operación utilizada:
- Por qué era la adecuada:

### Situación 2 — Cambio preparado que quería conservar

- Zona de Git afectada:
- Operación utilizada:
- Por qué era la adecuada:

### Situación 3 — Error ya publicado

- Zona de Git afectada:
- Operación utilizada:
- Por qué era la adecuada:

Evidencia 2 — historial con el commit erróneo y su corrección:

![Historial con revert](img/evidencia-2-historial.png)

**Reflexión. ¿Por qué interesa conservar el commit original cuando el error ya se ha publicado? ¿Qué problema podría provocar reescribir una rama que otra persona ya hubiera descargado?**

-

## 4. Pull Request

Evidencia 3 — Pull Request con la comprobación en verde, antes de fusionarla:

![Pull Request](img/evidencia-3-pull-request.png)

**Reflexión. La comprobación de hoy solo revisa aspectos básicos. ¿Qué otras comprobaciones tendría sentido hacer antes de desplegar una aplicación?**

-

## 5. Etiqueta v0.1.0

Evidencia 4 — `v0.1.0` en GitHub:

![Etiqueta v0.1.0](img/evidencia-4-etiqueta.png)

**Reflexión. ¿Por qué un despliegue reproducible debería poder señalar una versión concreta, en lugar de «despliega lo que haya ahora en `main`»?**

-

## 6. Incidencias

**¿Qué falló durante la actividad y cómo lo resolviste? Si no falló nada, escríbelo.**

-
````
