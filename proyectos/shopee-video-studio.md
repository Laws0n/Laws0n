# Shopee Video Studio

**Del producto que vale la pena promocionar al video publicado: un estudio que busca productos, valida la competencia, genera el video con IA y lo publica desde el celular.**

Código privado · En uso · Proyecto heredado y ampliado

---

## Qué es

Es un programa para Windows para quien trabaja como afiliado de Shopee: personas que ganan una comisión recomendando productos en videos cortos. El sistema busca productos con buena comisión, revisa si ya hay demasiados videos de otros afiliados sobre ese producto, genera el video con inteligencia artificial y lo publica desde un celular Android conectado a la computadora, con el producto vinculado.

## Origen

La primera versión la recibí de un amigo y la seguimos desarrollando juntos. A partir de esa base, la amplié con el garimpo de productos y precios, la validación de la competencia, la revisión automática y la publicación verificada.

## El problema

Trabajar como afiliado con videos cortos tiene tres cuellos de botella:
1. **Elegir qué promocionar.** Hay miles de productos. La mayoría no vende o ya está saturada.
2. **Producir el video.** Grabar, editar y narrar cada producto lleva tiempo.
3. **Publicar bien.** Leyenda, producto vinculado y etiqueta de contenido con IA, uno por uno, desde el celular.

## Qué cambió

| Antes | Con el estudio |
|---|---|
| Buscar productos a ojo | Garimpo por nicho en el portal de afiliados, con precios y comisión |
| Adivinar si un producto está saturado | El celular cuenta los videos de la competencia. Solo el producto validado pasa |
| Grabar y editar cada video | Video generado con IA a partir del producto, con guion y voz |
| Revisar todo a mano | Un revisor automático da su opinión antes de publicar |
| Publicar uno por uno | Publicación desde el celular con leyenda, producto vinculado y etiqueta de IA, y verificación de que quedó en el perfil |

## Cómo funciona, parte por parte

**1. Garimpo.** Se eligen los nichos y el sistema recorre el portal de afiliados buscando productos, precios y comisiones.

**2. Validación.** Un celular Android conectado cuenta cuántos videos de la competencia existen para cada producto. Solo lo que tiene espacio sigue.

**3. Creación.** Se elige el estilo, la IA escribe el texto, genera la voz y produce el video vertical.

**4. Fila de producción.** Los videos se generan en fila, con control del consumo de créditos del servicio de video.

**5. Revisión.** Un revisor automático evalúa cada video. La decisión final es humana.

**6. Publicación.** El sistema maneja el celular para publicar con todos los datos, y después confirma en el perfil que el video está publicado. Avisos opcionales por Telegram.

## Lo que hay debajo

- Servidor local en Node.js con interfaz web.
- Automatización de navegador para el portal de afiliados y el generador de video.
- Control del celular por ADB, con espejo de pantalla (scrcpy).
- IA generativa para texto, voz y video.
- Instalador de un clic para Windows.

**Tecnologías:** JavaScript · Node.js · automatización de navegador · ADB / scrcpy · FFmpeg · IA generativa
