# Corrector automático de dictados

**Corregir los dictados de un curso completo en minutos, con criterios iguales para todos y el tipo de error de cada alumno.**

Código privado · En uso

---

## Qué es

Es una herramienta para profesores de idiomas. El profesor toma el dictado con Google Forms, descarga las respuestas y carga el archivo en el sistema junto con el texto original. El programa corrige a todos los alumnos de una vez, explica qué tipo de error cometió cada uno y calcula la nota con el mismo criterio para todos.

## Por qué lo creé

Un profesor de idiomas que toma dictados por Google Forms tiene que leer respuesta por respuesta, comparar con el texto original, contar errores y decidir cuánto descuenta cada uno. Con varios grupos, eso son horas por semana, y es fácil ser inconsistente entre un alumno y otro.

## Qué cambió

| Antes | Ahora |
|---|---|
| Leer cada respuesta a mano | Carga el archivo de Google Forms y corrige todo de una vez |
| Criterio que cambia con el cansancio | El mismo criterio para todos |
| Solo una nota | La nota y el tipo de error de cada alumno |
| Seguimiento en papel | Registro de participación por alumno |

## Cómo funciona

1. Se carga el texto correcto (PDF o texto) y las respuestas exportadas de Google Forms.
2. Compara palabra por palabra.
3. Clasifica cada error en cinco tipos, con peso distinto: palabra cambiada, ortografía o interferencia de otro idioma, gramática, palabra de más y palabra omitida.
4. Calcula la nota y muestra en qué falla cada alumno, para orientar la clase siguiente.

**Tecnologías:** Python · interfaz web
