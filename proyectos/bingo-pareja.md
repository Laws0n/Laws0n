# Bingo Pareja

Bingo familiar online con un locutor de voz que anima la partida como en un bingo peruano de verdad.

**Estado:** en producción · **Código:** privado

## Qué hace

- Salas en tiempo real: el organizador canta los números y los jugadores marcan sus cartillas desde el celular.
- Locutor con voz sintética que anuncia cada número con frases, rimas y bromas personalizadas con el nombre de los jugadores.
- Motor que decide qué decir según el momento de la partida, sin repetir frases.
- Validación automática de ganadores.

## Cómo se construyó

Proyecto desarrollado por varios agentes de IA en paralelo (Claude y Codex), con una documentación maestra que funciona como memoria compartida: especificación funcional, arquitectura, contratos del dominio y estado actual del desarrollo.

**Tecnologías:** TypeScript, Supabase (base de datos y tiempo real), Vercel, síntesis de voz con IA.
