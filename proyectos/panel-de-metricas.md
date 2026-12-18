# Panel de métricas

**Doce cuentas en cuatro redes sociales y tres idiomas, en una sola pantalla.**

Código privado · En desarrollo

---

## Qué es

Es un sistema web para seguir, en un solo lugar, el rendimiento de varios canales de video en distintas redes sociales. Fue creado para una operación de contenido que publica en **YouTube, TikTok, Instagram y Facebook**, en **tres idiomas** (portugués, español e inglés): son 12 cuentas en total, con videos largos y videos cortos.

El panel junta las métricas que cada red muestra por separado (visualizaciones, "me gusta", comentarios, seguidores ganados y perdidos, y los ingresos por monetización) y las presenta de forma comparable. Es solo de lectura: no publica nada, solo muestra cómo va la operación.

## Por qué lo creé

Cada red social tiene su propio panel, con métricas distintas y nombres distintos. Para saber cómo iba el trabajo había que entrar a doce paneles, anotar los números y compararlos a mano. Preguntas simples, como "¿qué idioma está creciendo más?" o "¿ese tema funcionó mejor en TikTok o en YouTube?", no tenían respuesta rápida.

## Qué responde en segundos

1. ¿La operación está creciendo o cayendo (vistas, interacción, seguidores, ingresos)?
2. ¿Qué idioma rinde mejor?
3. ¿Qué red social está trayendo los resultados, en general y dentro de cada idioma?
4. ¿Funcionan mejor los videos largos o los cortos?
5. ¿Cuáles son los videos que más rinden y qué está comentando el público?
6. ¿Cómo le fue al **mismo contenido** cuando se adaptó a otro idioma y a otra red?

## Qué cambió

| Antes | Con el panel |
|---|---|
| Doce paneles distintos | Una sola pantalla |
| Métricas que no se pueden comparar | Un modelo común para las cuatro redes |
| Anotar números a mano | Actualización automática, con historial diario |
| No saber qué tema rinde en cada idioma | Comparación del mismo contenido entre idiomas y redes |

## Cómo funciona

**Filtros globales** que valen para todas las pantallas: período (hoy, 7 días, 30 días o fechas a elección), idioma, red social y formato (largo o corto).

**Pantallas principales:**
- **Visión general:** totales de vistas, "me gusta", comentarios y seguidores, con la variación frente al período anterior y la curva diaria.
- **Por idioma y por red:** qué parte de la operación está empujando los resultados.
- **Videos:** ranking de los que más rinden, recientes y antiguos, con sus comentarios.
- **Mismo contenido:** un tema y todas sus versiones, lado a lado.
- **Cuentas:** estado de conexión y última actualización de cada una.

**Datos honestos:** mientras una cuenta no está conectada, el panel muestra "esperando conexión", nunca números de ejemplo.

## Lo que hay debajo

- Modelo de datos unificado: cuenta, métrica diaria, video, comentario y grupo de "mismo contenido".
- Una foto diaria de cada cuenta, para calcular crecimiento en cualquier período.
- Conexión con las APIs oficiales de cada red.
- Tema oscuro por defecto y tema claro.

**Tecnologías:** TypeScript · React · APIs de YouTube, TikTok, Instagram y Facebook
