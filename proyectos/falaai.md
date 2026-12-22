# FalaAI

**Plataforma para que hispanohablantes aprendan portugués, creada desde cero y en producción: [falaai.net](https://falaai.net).**

Código privado · En uso

---

## Qué es

Es una plataforma educativa completa. El profesor crea evaluaciones, corrige dictados y sigue el avance de sus grupos. El alumno practica, rinde sus pruebas y recibe el resultado con el tipo de error que cometió.

## Por qué la creé

Empezó como un programa pequeño para corregir dictados. El problema de fondo era más grande: preparar una evaluación, corregirla y saber en qué falla cada alumno consumía horas y quedaba repartido entre formularios, planillas y papel.

## Dónde está hoy

- Más de 80 alumnos registrados.
- Más de 600 evaluaciones entregadas.
- Más de 4.300 preguntas publicadas.
- Más de 600 pruebas automatizadas escritas.

## Cómo entra la IA

1. El profesor pide una evaluación con el nivel y los temas.
2. El agente la prepara siguiendo reglas escritas: una sola respuesta correcta, dificultad según el nivel y respuestas bien repartidas.
3. El profesor revisa y aprueba. Sin su aprobación no se crea nada.
4. Recién entonces la prueba entra en el sistema y el enlace llega a los alumnos.

La corrección del dictado no depende de un modelo de IA. Usa un motor propio que clasifica cada error por tipo.

## Un error que enseñó algo

Una alumna respondió bien y obtuvo cero. La pantalla guardaba la respuesta solo al apretar "confirmar", y ella terminó sin confirmar. Se corrigió su nota, se cambió el sistema y se escribió una prueba automática para que no vuelva a pasar. Cada error queda anotado con su causa y su solución.

**Tecnologías:** Next.js · TypeScript · PostgreSQL/Supabase · Vercel · Vitest · Playwright
