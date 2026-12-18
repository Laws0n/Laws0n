# ClipOps Local

**De un video largo a 30 cortes listos para publicar en unos 2 minutos, con pocos clics y sin pagar servicios en la nube.**

Código privado · En uso

---

## Qué es

Es un programa de escritorio para quien publica videos cortos en redes sociales (TikTok, YouTube Shorts, Instagram Reels, Kwai). Se le entrega un video largo, como una entrevista, un podcast, una clase o una transmisión, y el sistema encuentra solo los mejores momentos, los convierte en videos verticales listos para redes, con subtítulos y edición, y los programa para publicarse en las cuentas correctas.

Todo corre en la propia computadora: no hay que subir el material a ningún servicio ni pagar por minuto procesado.

## Por qué lo creé

Manejar varios canales de videos cortos significa ver horas de material, encontrar los mejores momentos, recortarlos, pasarlos a vertical, subtitularlos, escribir títulos y programar cada publicación en cada cuenta. Todo a mano. Es un trabajo repetitivo que consume el día entero y limita cuántos videos se pueden sacar.

Las herramientas que hacen esto en la nube cobran por minuto procesado, suben tu material a servidores ajenos y no se integran con tus propias cuentas.

## Qué cambió

| Antes (a mano) | Ahora (ClipOps) |
|---|---|
| Ver todo el video para encontrar los momentos buenos | La IA lee la transcripción y propone los mejores cortes |
| Recortar y reencuadrar cada clip en el editor | Reencuadre 9:16 automático siguiendo los rostros |
| Escribir los subtítulos | Subtítulos animados generados palabra por palabra |
| Pensar títulos, descripciones y hashtags | Generados por IA para cada corte |
| Publicar cuenta por cuenta | Fila con calendario que publica sola en cada cuenta |
| Pocos cortes por día | **~30 cortes de un video en ~2 minutos** |

Todo corre en la computadora del usuario: el material no sale de la máquina y el costo de software es prácticamente cero.

## Cómo funciona, parte por parte

```
Video → Transcripción → IA elige cortes → Edición vertical → Revisión → Fila → Publicación → Métricas
```

**1. Ingestión.** Se arrastra un video o una carpeta entera. El sistema detecta duplicados, lee la información técnica y genera miniaturas.

**2. Transcripción en la GPU.** Whisper transcribe con la marca de tiempo de cada palabra. Si no hay tarjeta de video, sigue en el procesador.

**3. Elección de los cortes.** Una heurística propia mide gancho, energía, pausas y contexto. Un modelo de lenguaje (local con Ollama, o en la nube si se prefiere) evalúa el sentido. El sistema combina las dos notas, ajusta el inicio y el final a palabras completas y evita repetir el mismo tema.

**4. Edición vertical automática.**
- Reencuadre que sigue el rostro y no "arrastra" la imagen cuando cambia la cámara.
- Pantalla dividida cuando hablan dos personas.
- Zoom sutil en las frases importantes.
- Subtítulos en estilo karaoke, resaltado o mínimo, según el nicho.
- Gancho inicial, logo, música y volumen normalizado.
- Render acelerado por la GPU.

**5. Revisión con una tecla.** A aprueba y manda a la fila. R rechaza.

**6. Publicación orquestada.** Cada corte va al nicho y a las cuentas que corresponden, en el horario definido, por API o por un celular Android conectado.

**7. Métricas y aprendizaje.** Lee los resultados de cada publicación para mejorar la elección de los próximos cortes.

## Lo que hay debajo

- Backend en Python (FastAPI) con fila de trabajos persistente: si la computadora se apaga, retoma donde quedó.
- Interfaz en React, en el navegador o como app de escritorio (Tauri), actualizada en tiempo real.
- Base de datos SQLite. Ningún servicio externo obligatorio.
- Reglas de automatización tipo "si pasa X, hacer Y" y programador de tareas.
- Servidor MCP para que un asistente de IA consulte y opere el sistema de forma controlada.

## Límites que definí

Automatiza la producción y publicación propias. No genera interacción falsa, no crea cuentas en masa ni evade bloqueos de las plataformas.

**Tecnologías:** Python · FastAPI · React · Tauri · SQLite · FFmpeg · faster-whisper · Ollama · ADB
