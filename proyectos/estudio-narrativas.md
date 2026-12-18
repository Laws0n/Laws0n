# Estudio de narrativas con IA

**Un canal de videos que se produce y se publica solo: del tema elegido al video narrado, editado y publicado en cuatro redes, sin edición manual.**

Código privado · En producción

---

## Qué es

Es un sistema que produce y publica videos narrados sobre hechos reales, como episodios de la historia y noticias, casi sin intervención humana. El creador elige el tema. A partir de ahí, inteligencias artificiales investigan, escriben el guion, generan la narración, editan el video, crean la miniatura y lo publican en YouTube, TikTok, Instagram y Facebook a la hora programada.

Es la base de un canal de divulgación real, y está pensado para sostener publicaciones varias veces por semana sin un equipo de edición.

## Por qué lo creé

Hacer un video narrado sobre un hecho real exige investigar, escribir el guion, grabar la narración, buscar imágenes, editar, hacer miniatura, subtitular y publicar en cada red. Para un solo video, eso es un día de trabajo. Para sostener un canal con publicaciones varias veces por semana y en más de un idioma, es imposible para una sola persona.

## Qué cambió

| Antes | Ahora |
|---|---|
| Un día de trabajo por video | El creador elige el tema. El resto lo hace el sistema |
| Un idioma | Llegó a producir en portugués, inglés y español |
| Publicar a mano en cada red | Publicación automática en YouTube, TikTok, Instagram y Facebook a la hora programada |
| Un formato | Por tema: video largo (16:9), video corto (9:16) y carrusel de imágenes |
| Dependencia de una persona para todo | Un equipo de IAs con papeles definidos |

Hoy alimenta los canales *Isso Foi Real*, *This Was Real* y *Esto Fue Real*.

## Cómo funciona, parte por parte

El sistema funciona como un pequeño estudio donde cada puesto lo ocupa una IA o un robot:

**1. Tema.** El creador elige el tema (o aprueba uno propuesto con videos de referencia).

**2. Guionista (IA).** Investiga, escribe el guion con fuentes y reúne las imágenes. Regla fija: hechos reales con fuente, nada inventado, y toda reconstrucción señalada.

**3. Productor (IA).** Revisa el guion, genera la narración con voz sintética, monta el video, mezcla música y efectos, crea subtítulos y miniaturas, y lo pone en la fila.

**4. Robots de publicación.** Publican a la hora programada y unas horas después el carrusel. Si algo falla, reintentan y registran el error.

**5. Medición.** Los resultados de cada video ajustan las reglas de los próximos.

Cada etapa revisa su propio trabajo antes de pasarlo. El estado de cada tema vive en una planilla, que es la única fuente de verdad para personas e IAs.

## Lo que hay debajo

- Narración con voz sintética y control del gasto mensual del servicio.
- Montaje y render con FFmpeg y plantillas de video programáticas.
- Subtítulos con Whisper.
- Publicación por API y por navegador automatizado, con registros y reparación de fallas.
- Documentación pensada para que distintas IAs (Claude, Codex, ChatGPT) trabajen en el mismo proyecto sin contradecirse.

**Tecnologías:** Python · Node.js · FFmpeg · Whisper · IA generativa de texto, voz e imagen · APIs de redes sociales
