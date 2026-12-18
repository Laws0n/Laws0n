# Cochera Libre

Aplicación web para que los vecinos de un edificio residencial en Lima alquilen entre ellos las cocheras que no usan, de forma ordenada y segura. Reemplaza el clásico "¿alguien tiene cochera hoy?" en el chat del edificio.

**Estado:** completa y en uso · **Código:** privado

## El problema

En un edificio hay propietarios que no usan su cochera (viajan, no tienen auto o la dejan libre de día) y vecinos que necesitan una por horas, por noche o por días. Sin una herramienta, todo depende de mensajes sueltos, no hay control de quién es dueño de qué y no queda registro.

## Qué hace

- **Para quien busca cochera:** elige fecha y hora de entrada y salida, ve en un plano 3D del estacionamiento qué está libre y qué está ocupado, ordena por precio, piso o ancho, reserva y paga por Yape o Plin. Recibe su pase al instante.
- **Para el propietario:** decide cuándo alquila (solo las fechas que abra o siempre menos lo que cierre), fija precio por hora, por noche y por día, y recibe el pago directo en su celular.
- **Para el conserje:** ve la lista de autos autorizados.
- **Para la administración:** acepta cuentas, verifica a los propietarios, lleva el padrón de cocheras y nombra administradores y conserjes.

Si no hay nada libre, el vecino publica un pedido que llega a los propietarios dentro de la app.

## Seguridad y confianza

El punto más cuidado del diseño es evitar que alguien ofrezca una cochera que no es suya:

1. Nadie entra sin que la administración confirme nombre, departamento y celular.
2. Para ofrecer una cochera hay que enviar un documento que pruebe la propiedad (o la autorización del dueño).
3. La app compara con el padrón del edificio y avisa si no coincide.
4. Señala cuando la cuenta de cobro está a nombre de otra persona.
5. Nada se publica antes de la aprobación, y todo se puede deshacer.

Los documentos se borran después de la decisión y queda un historial de quién aprobó qué. La app no guarda ni mueve dinero: el pago va de persona a persona.

## Detalles técnicos

- App web instalable en Android y iPhone (sin tienda), con notificaciones push.
- Plano 3D interactivo del estacionamiento.
- Inicio de sesión con Google.
- Reglas de precio que eligen automáticamente la tarifa más barata entre hora, noche y día.
- Reserva bloqueada 20 minutos mientras se paga.
- Limpieza diaria automática de datos vencidos y copia de seguridad descargable.
- Pruebas automatizadas de reglas, cuentas, alquileres, notificaciones y las 70 rutas de la API.

**Tecnologías:** JavaScript, Node.js, PostgreSQL (Supabase), Vercel, Three.js, PWA.
