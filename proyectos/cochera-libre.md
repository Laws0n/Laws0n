# Cochera Libre

**Los vecinos de un edificio alquilan entre ellos las cocheras que no usan: buscar, reservar y pagar en un minuto, con la garantía de que quien ofrece la cochera es realmente el dueño.**

Código privado · Completa y en uso

---

## Qué es

Es una aplicación para el celular, pensada para un edificio residencial, donde los propietarios ponen en alquiler su cochera (estacionamiento) cuando no la usan y los demás vecinos la reservan por horas, por noche o por días. Muestra el estacionamiento en 3D con lo que está libre, permite reservar y pagar en el momento, y tiene un sistema de verificación para que solo el verdadero dueño pueda ofrecer una cochera. La administración y el conserje también tienen su propio acceso.

## Por qué la creé

En un edificio siempre pasa lo mismo: unos propietarios no usan su cochera (viajan, no tienen auto o la dejan libre de día) y otros vecinos necesitan una por unas horas, una noche o unos días. Todo se resolvía con un "¿alguien tiene cochera hoy?" en el chat del edificio.

Eso traía problemas reales:
- Nadie sabía qué cochera estaba libre ni cuándo.
- No había forma de comprobar que quien ofrecía una cochera era su dueño.
- La administración no tenía registro de quién usaba qué.
- Los propietarios perdían un ingreso que podían tener.

## Qué cambió

| Antes (chat del edificio) | Ahora (Cochera Libre) |
|---|---|
| Preguntar y esperar respuesta | Ver en un plano 3D qué está libre y reservar al instante |
| Negociar precio cada vez | Precio fijado por el dueño. El sistema aplica la tarifa más barata (hora, noche o día) |
| Confiar en la palabra de quien ofrece | Propietario verificado con documento y comparado con el padrón |
| Sin registro para la administración | Historial completo y reporte de inquilinos y períodos |
| El conserje no sabe quién entra | Lista de autos autorizados en su celular |

## Cómo funciona, parte por parte

**Para quien necesita una cochera.** Pone fecha y hora de entrada y salida, ve el estacionamiento en 3D (verde lo libre, un auto en lo ocupado), ordena por precio, piso o ancho, reserva y paga por Yape o Plin. Recibe su pase en el momento. Si no hay nada libre, publica un pedido que llega a los propietarios.

**Para el propietario.** Elige cómo alquila: solo las fechas que abra (por ejemplo, cuando viaja) o siempre, menos lo que cierre. Define precios por hora, noche y día. Recibe el pago directo en su celular. La app no toca el dinero.

**Para el conserje.** Ve la lista de autos autorizados para entrar.

**Para la administración.** Acepta cuentas, verifica propietarios, lleva el padrón del edificio y nombra administradores y conserjes.

## La parte más cuidada: confianza

1. Nadie entra sin que la administración confirme nombre, departamento y celular.
2. Para ofrecer una cochera hay que enviar un documento que pruebe la propiedad, o la autorización escrita del dueño.
3. La app compara con el padrón y avisa si no coincide.
4. Señala si la cuenta de cobro está a nombre de otra persona.
5. Nada se publica antes de la aprobación, y la administración puede retirar una cochera o suspender una cuenta.

Los documentos se borran después de la decisión y queda registrado quién aprobó qué. Las reglas siguen el reglamento interno del edificio.

## Lo que hay debajo

- App web instalable en Android y iPhone, sin tienda, con notificaciones.
- Plano 3D interactivo del estacionamiento.
- Inicio de sesión con Google.
- Reserva bloqueada 20 minutos mientras se paga.
- Limpieza diaria automática y copia de seguridad descargable.
- Pruebas automatizadas de reglas, cuentas, alquileres, notificaciones y las 70 rutas de la API.

**Tecnologías:** JavaScript · Node.js · PostgreSQL (Supabase) · Vercel · Three.js · PWA
