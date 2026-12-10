# 📝 Plantilla de memoria — Actividad 1.1

Copia el bloque de abajo con el botón :material-content-copy: de su esquina, pégalo en un fichero nuevo y guárdalo como `actividad-1.1/actividad-1.1.md`.

- Escribe tus respuestas debajo de cada pregunta, en lugar de los guiones.
- No hace falta saber Markdown todavía: escribe como en un fichero de texto normal.
- Para las capturas, indica el nombre del fichero que guardaste en `img/`.
- No borres las preguntas: así se corrige más rápido y no te dejas ninguna.

Enunciado: [Actividad 1.1](../actividad_1_1.md) · Ayuda: [Guía 1.1](../guia_1_1.md)

````markdown
# Actividad 1.1 — Qué se puede saber de un despliegue desde fuera

Nombre y apellidos:

## 1. Predicciones (antes de usar ninguna herramienta)

### Web de apuntes

- ¿Principalmente estática o dinámica?
- ¿Carga sencilla o con muchas peticiones y recursos?
- ¿Crees que podrás averiguar fácilmente cómo está desplegada?

### Amazon

- ¿Principalmente estática o dinámica?
- ¿Carga sencilla o con muchas peticiones y recursos?
- ¿Crees que podrás averiguar fácilmente cómo está desplegada?

## 2. Cabeceras

### Web de apuntes

- Código de estado:
- Content-Type:
- Server (si aparece):
- Dos o tres cabeceras que te den alguna pista:
- Qué puedo afirmar a partir de ellas:

### Amazon

- Código de estado:
- Content-Type:
- Server (si aparece):
- Dos o tres cabeceras que te den alguna pista:
- Qué puedo afirmar a partir de ellas:

Evidencia 1 (fichero):

## 3. Señales de caché (web de apuntes, dos peticiones seguidas)

- ¿Hay alguna evidencia de caché, CDN o capa intermedia? ¿Cuál?
- ¿Qué cambia entre las dos respuestas?
- ¿Qué no puedes asegurar aunque veas esas cabeceras?

Evidencia 2 (fichero):

## 4. Lo que descarga el navegador (DevTools → Network)

### Web de apuntes

- Peticiones totales aproximadas:
- Datos transferidos aproximados:
- ¿Se descargan recursos de otros dominios? ¿Cuáles?
- ¿Aparecen peticiones fetch/xhr?

### Amazon

- Peticiones totales aproximadas:
- Datos transferidos aproximados:
- ¿Se descargan recursos de otros dominios? ¿Cuáles?
- ¿Aparecen peticiones fetch/xhr?

### Comparación

- ¿Qué diferencia te parece más significativa entre los dos sitios y qué evidencia la apoya?

Evidencia 3 (ficheros, uno por sitio):

## 5. Amazon: evidencia, inferencia y límites

Para cada pieza escribe: observado / inferido / no observable, y la evidencia o el razonamiento.

- Recursos estáticos:
- Aplicación / runtime:
- Datos:
- Configuración:
- Secretos:

### Conclusión (4 a 6 líneas)

Incluye: algo que hayas demostrado, algo que solo puedas inferir, algo que no puedas saber desde fuera y si tus predicciones se han cumplido.

-

## Si te sobra tiempo (no evaluable)

- Cookies de cada sitio (cuántas y para qué parecen servir):
- Código que devuelve cada sitio para una ruta inexistente:
````
