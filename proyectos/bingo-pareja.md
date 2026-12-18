# Bingo Pareja

**El bingo familiar de siempre, jugado desde el celular y con un locutor de voz que anima la partida como en un bingo peruano de verdad.**

Código privado · En producción

---

## Qué es

Es un bingo para jugar en familia o con amigos desde el celular. Una persona organiza la partida y los demás entran a la sala con su cartilla en el teléfono, estén donde estén. Un locutor con voz generada por IA canta los números con rimas y bromas, como en un bingo tradicional peruano, y el sistema verifica solo quién ganó.

## Por qué lo creé

El bingo en familia necesita cartillas impresas, alguien que cante los números y todos en el mismo lugar. Cantar 75 números con gracia cansa, se pierden números, hay discusiones sobre quién ganó y, si la familia está lejos, no se puede jugar.

## Qué cambió

| Antes | Ahora |
|---|---|
| Cartillas de papel | Cartillas en el celular de cada jugador |
| Alguien cantando todos los números | Locutor de voz que canta y hace bromas |
| Revisar a mano quién ganó | Validación automática del ganador |
| Todos en la misma sala | Salas online en tiempo real, desde cualquier lugar |

## Cómo funciona

- **Salas en tiempo real.** El organizador crea la sala y los jugadores entran desde el celular.
- **Locutor con voz sintética.** Anuncia cada número con rimas y frases típicas, y hace bromas personalizadas con el nombre de los jugadores.
- **Motor del locutor.** Decide qué decir según el momento de la partida y no repite frases.
- **Validación automática** de cartillas ganadoras.

## Cómo se construyó

Desarrollado por varios agentes de IA en paralelo (Claude y Codex), coordinados por una documentación maestra que funciona como memoria compartida: especificación, arquitectura, contratos del dominio y estado actual.

**Tecnologías:** TypeScript · Supabase (base de datos y tiempo real) · Vercel · Voz con IA
