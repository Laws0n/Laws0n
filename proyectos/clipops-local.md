# ClipOps Local

Sistema de escritorio para producir cortes verticales de video a escala, sin depender de servicios en la nube. Todo corre en la computadora del usuario, con costo de software cercano a cero.

**Estado:** en uso · **Código:** privado

## Qué problema resuelve

Quien maneja canales de videos cortos (TikTok, Shorts, Reels, Kwai) pasa horas buscando los mejores momentos de videos largos, recortándolos, subtitulándolos y programando publicaciones. ClipOps hace ese trabajo de punta a punta.

## Cómo funciona

```
Videos → ingestión → transcripción (GPU) → IA elige los cortes → render 9:16
       → revisión → fila y calendario → publicación → métricas → aprendizaje
```

1. **Ingestión.** Importa archivos o carpetas, detecta duplicados y genera miniaturas.
2. **Transcripción local.** Whisper en la GPU, con marca de tiempo por palabra. Cae a CPU si no hay GPU.
3. **Detección de cortes.** Combina una heurística propia (gancho, energía, pausas, contexto) con un modelo de lenguaje, que puede ser local (Ollama) o en la nube. Elige los mejores momentos sin repetir tema.
4. **Edición vertical automática.** Reencuadre siguiendo rostros, pantalla dividida cuando hablan dos personas, zoom sutil, subtítulos estilo karaoke, gancho inicial, logo, música y normalización de audio. Render acelerado por GPU.
5. **Revisión rápida.** Se aprueba o rechaza cada corte con una tecla.
6. **Publicación y métricas.** Fila con calendario, publicación por API o por dispositivo Android, y lectura de resultados para ajustar los próximos cortes.

## Arquitectura

- **Backend:** Python (FastAPI) con fila de trabajos persistente, dependencias entre tareas, reintentos y recuperación después de una caída.
- **Interfaz:** React, en el navegador o como app de escritorio (Tauri), actualizada en tiempo real por WebSocket.
- **Datos:** SQLite. Ningún servicio externo es obligatorio.
- **Automatización:** reglas "si pasa X, hacer Y", programador de tareas y motor de scripts para dispositivos.
- **Integración con IA:** servidor MCP para que un asistente de IA consulte la documentación y opere el sistema de forma segura.

## Límites que definí

Automatiza la producción y publicación propias. No genera interacción falsa, no crea cuentas en masa ni evade bloqueos de las plataformas.

**Tecnologías:** Python, FastAPI, React, Tauri, SQLite, FFmpeg, faster-whisper, Ollama, ADB.
