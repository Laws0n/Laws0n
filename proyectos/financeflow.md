# FinanceFlow

**Las finanzas de la familia organizadas a nuestra manera, y no a la manera que impone una app del mercado.**

Código privado · En uso

---

## Qué es

Es una aplicación web de finanzas personales y familiares, hecha a la medida de cómo se manejan los gastos en casa. La usamos en pareja: registra ingresos y gastos, tarjetas propias y tarjetas prestadas de terceros, gastos que se repiten cada mes y montos pendientes, y muestra cómo va a cerrar el mes. Cada persona entra con su cuenta y ve lo que comparte con la otra.

## Por qué lo creé

Las apps de finanzas del mercado obligan a usar su lógica: sus categorías, su forma de registrar tarjetas, un usuario por cuenta. La vida real de una familia no encaja ahí:
- Gastos de dos personas que se mezclan y se reparten.
- Tarjetas prestadas: compras hechas con la tarjeta de un tercero que hay que devolver.
- Cuotas y gastos fijos que se repiten cada mes.
- Montos pendientes que todavía no salieron, pero que van a salir.

Con una app genérica, todo eso terminaba en planillas paralelas.

## Qué cambió

| Antes | Con FinanceFlow |
|---|---|
| Una app por persona, o planillas sueltas | Cuentas compartidas entre la pareja, por invitación |
| La tarjeta prestada se perdía en el resumen | Tipo de tarjeta "de tercero", con lo que se debe a cada persona |
| Gastos fijos cargados a mano cada mes | Recurrencias automáticas |
| No saber cómo cierra el mes | Vista de futuro con lo pendiente y lo que viene |
| Categorías ajenas | Categorías propias, pensadas para nuestros gastos |

## Cómo funciona

- **Panel principal:** saldo, gastos del mes y alertas.
- **Cuentas y tarjetas:** propias, compartidas y de terceros, cada una con su detalle.
- **Presupuesto** por categoría.
- **Familia:** invitar a otra persona a compartir cuentas, con permisos por usuario.
- **Futuro:** recurrencias, cuotas y valores pendientes proyectados.
- **Reportes** y exportación de datos.

Cada usuario solo ve lo que le corresponde, gracias a reglas de seguridad aplicadas en la propia base de datos.

**Tecnologías:** React · TypeScript · Vite · Supabase (PostgreSQL con seguridad por fila)
