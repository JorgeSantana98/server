Demo — payloads, `curl` y ejemplos Postman

Requisitos: tener el servidor levantado (`npm run start:dev`). Si usas variables de entorno, expórtalas antes.

1) Crear mensaje (REST)

curl:

```bash
curl -X POST http://localhost:3000/chat/message \
  -H "Content-Type: application/json" \
  -d '{
    "id_usuario_e": 123,
    "id_usuario_r": 456,
    "mensaje": "Hola, ¿estás disponible?"
  }'
```

Postman: crear una nueva request `POST` a `http://localhost:3000/chat/message` con body raw JSON (ejemplo arriba).

2) Guardar mensaje (endpoint `save` con validaciones)

```bash
curl -X POST http://localhost:3000/chat/save \
  -H "Content-Type: application/json" \
  -d '{"id_usuario_e":123,"id_usuario_r":456,"mensaje":"Mensaje desde demo"}'
```

3) Obtener mensajes entre dos usuarios (`getByUsers`)

```bash
curl -X POST http://localhost:3000/chat/getByUsers \
  -H "Content-Type: application/json" \
  -d '{"usuario1":123,"usuario2":456}'
```

4) Obtener "bandeja" de últimas conversaciones (`getChats`)

```bash
curl -X POST http://localhost:3000/chat/getChats \
  -H "Content-Type: application/json" \
  -d '{"id_usuario":123}'
```

5) Ejemplo de conexión WebSocket con token (Node.js + socket.io-client)

```js
// guardar como ws-client-demo.js
const { io } = require('socket.io-client');

// Si tu servidor espera id_usuario en handshake query (no recomendado para producción):
const socket = io('http://localhost:3000', {
  query: { id_usuario: '123' }
});

socket.on('connect', () => {
  console.log('Conectado, id socket:', socket.id);
  // Enviar mensaje de prueba
  socket.emit('sendMessage', { id_usuario_e: 123, id_usuario_r: 456, mensaje: 'Hola desde ws client' });
});

socket.on('receiveMessage', (payload) => {
  console.log('Mensaje recibido:', payload);
});

socket.on('disconnect', () => console.log('Desconectado'));
```

Ejecución (en PowerShell):

```powershell
node ws-client-demo.js
```

6) Notas para Postman (colección):
- Crear colección `Chat Demo` con requests: `POST /chat/message`, `POST /chat/save`, `POST /chat/getByUsers`, `POST /chat/getChats`.
- Añadir environment variables: `{{baseUrl}}` = `http://localhost:3000`.

7) Comprobaciones en logs del servidor
- Buscar `console.log` en `chat.gateway.ts` para ver las trazas de conexión y envío de notificación.


Seguridad: nunca poner keys (OneSignal) o credenciales en las requests públicas o en las pantallas del video. Sustituir por `process.env.*` o variables de Postman localmente.