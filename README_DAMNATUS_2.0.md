# DAMNATUS 2.0

Esta version parte de la app estable anterior, pero usa una copia independiente para no modificar lo que ya funciona.

## Ideas guardadas

- Mantener la version web local que ya funciona.
- Crear una mesa/servidor con nombre elegido por el DM.
- Generar un ID aleatorio de mesa para compartir con jugadores.
- Permitir que un jugador escriba un ID, nombre de servidor o IP especifica para conectarse.
- Guardar el rol de sesion: DM o jugador.
- Darle al DM control sobre la subida de nivel.
- Evitar que un personaje suba muchos niveles sin aprobacion cuando otros quedan atras.

## Estado actual

- La app 2.0 guarda nombre de servidor, ID de mesa, destino de conexion y rol.
- El DM puede bloquear o permitir subida de nivel.
- El DM puede definir un nivel maximo permitido para la mesa.
- El DM puede aprobar subida del personaje activo.
- Los datos siguen siendo locales y exportables/importables como JSON.

## Pendiente para conexion real

Para que varios navegadores se conecten por internet hace falta una capa externa:

- Opcion servidor: backend con salas por ID/nombre, base de datos y permisos del DM.
- Opcion P2P: WebRTC con un canal de senalizacion inicial.
- Opcion simple temporal: exportar/importar JSON mientras se desarrolla la sincronizacion.

La app ya deja guardado el contrato visual y de datos para esa futura conexion.
