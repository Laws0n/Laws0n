# Estudio de narrativas con IA

Estudio automatizado que convierte hechos reales (historia o noticias) en videos narrados y los publica solo, todos los días, en varias redes. Es la base de los canales *Isso Foi Real*, *This Was Real* y *Esto Fue Real*.

**Estado:** en producción · **Código:** privado

## Qué hace

Por cada tema produce un video largo (16:9) y un video corto (9:16), con narración, subtítulos, música y miniatura, y en su momento llegó a hacerlo en tres idiomas (portugués, inglés y español). Después lo publica en YouTube, TikTok, Instagram y Facebook en el horario programado, y unas horas más tarde publica un carrusel de imágenes.

## Cómo está organizado

El sistema funciona como un equipo donde cada papel lo cumple una IA o un robot:

| Papel | Qué hace |
|---|---|
| Guionista (IA) | Investiga el tema y entrega el guion con fuentes e imágenes |
| Productor (IA) | Revisa el guion, genera la narración, monta, mezcla y hace las miniaturas |
| Robots de publicación | Publican a la hora programada y reintentan si algo falla |
| Creador | Elige temas y ajusta reglas |

El estado de cada tema vive en una planilla de producción, y cada etapa se revisa a sí misma antes de pasar a la siguiente. Las reglas editoriales están en un solo lugar: hechos reales con fuente, nada inventado y reconstrucciones siempre señaladas.

## Detalles técnicos

- Narración con voz sintética, con control del consumo mensual del servicio.
- Montaje y render con FFmpeg y plantillas de video programáticas.
- Transcripción para subtítulos con Whisper.
- Publicación automática por API y por navegador, con registros y reparación de fallas.
- Documentación pensada para que distintas IAs (Claude, Codex, ChatGPT) trabajen en el mismo proyecto sin pisarse.

**Tecnologías:** Python, Node.js, FFmpeg, Whisper, IA generativa (texto, voz e imagen), APIs de redes sociales.
