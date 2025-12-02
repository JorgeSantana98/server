# Guion detallado — Módulo Chat

## 1) Introducción (0:00–0:20)
**Texto:**
> Hola, soy [TU NOMBRE]. En este segmento explico el módulo de chat: su papel, componentes y cómo aporta valor a la plataforma de atención estudiantil.

**Visuales:** título, icono chat y diagrama Cliente ↔ Gateway ↔ Cliente + DB + OneSignal.

---

## 2) Visión general (0:20–0:50)
- Componentes:
  - `ChatGateway` (WebSocket / Socket.IO)
  - `ChatService` (lógica y persistencia)
  - `ChatController` (endpoints REST)
  - Entidades: `Message`, `Chat`

Mostrar árbol de archivos: `src/chat/`

---

## 3) `chat.gateway.ts` — conexión y envío de mensajes
Mostrar fragmento clave:

```ts
@WebSocketGateway()
export class ChatGateway implements OnGatewayInit, OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer() server: Server;

  async handleConnection(client: Socket, ...args: any[]) {
    const login = await this.loginService.findOneByIdUser(parseInt(client.handshake.query.id_usuario.toString()));
    login.id_client = client.id;
    await this.loginService.update(login);
  }

  @SubscribeMessage('sendMessage')
  async handleMessage(client: Socket, payload: { id_usuario_e: number, id_usuario_r: number, mensaje: string }): Promise<void> {
    await this.chatService.saveMessage(payload.id_usuario_e, payload.id_usuario_r, payload.mensaje);
    const login = await this.loginService.findOneByIdUser(payload.id_usuario_r);
    this.server.to(login.id_client).emit('receiveMessage', payload);
    this.sendNotification(payload.id_usuario_r.toString(), 'T', payload.mensaje);
  }
}
```

**Puntos para explicar en cámara:**
- Por qué se asocia `client.id` al login.
- Riesgo de confiar en `handshake.query` y la recomendación de usar JWT.
- Por qué enviar notificación push además del emit.

---

## 4) `chat.service.ts` — guardar y consultar mensajes

Fragmentos:

```ts
async saveMessage(id_usuario_e: number, id_usuario_r: number, mensaje: string) {
  const now = moment().utc().toDate();
  await this.messageRepository.save({ id_usuario_e, id_usuario_r, mensaje, fechaHora: now });
}
```

```ts
async getMessagesByUsers(usuario1: number, usuario2: number) {
  return this.messageRepository.find({
    where: [ /* combinaciones */ ],
    order: { fechaHora: 'ASC' }
  });
}
```

```ts
async getLatestMessageByUser(id_usuario: number) {
  const messages = await this.messageRepository
    .createQueryBuilder('m')
    .leftJoin('m.usuarioEmisor', 'ue')
    .leftJoin('m.usuarioReceptor', 'ur')
    .where('m.id_usuario_e = :id_usuario OR m.id_usuario_r = :id_usuario', { id_usuario })
    .orderBy('m.fechaHora', 'DESC')
    .getRawMany();
  return this.filterLatestMessages(messages, id_usuario);
}
```

**En cámara:** explicar por qué guardar en UTC, la necesidad de paginación, manejo de errores y la lógica de `filterLatestMessages`.

---

## 5) Entidad `Message`

```ts
@Entity('tbl_mensajes')
export class Message {
  @PrimaryGeneratedColumn() id_mensaje: number;
  @Column() id_usuario_e: number;
  @Column() id_usuario_r: number;
  @Column('text') mensaje: string;
  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' }) fechaHora: Date;

  @ManyToOne(() => User, { eager: true })
  @JoinColumn({ name: 'id_usuario_e', referencedColumnName: 'id_usuario' })
  usuarioEmisor: User;

  @ManyToOne(() => User, { eager: true })
  @JoinColumn({ name: 'id_usuario_r', referencedColumnName: 'id_usuario' })
  usuarioReceptor: User;
}
```

**Nota:** `eager: true` puede impactar rendimiento en consultas masivas.

---

## 6) Endpoints REST relevantes (payloads y ejemplos)

- `POST /chat/message` — crea mensaje
- `POST /chat/save` — guarda mensaje con validaciones
- `POST /chat/getByUsers` — mensajes entre dos usuarios
- `POST /chat/getChats` — lista de últimas conversaciones

Ver archivo `demo_payloads.md` para `curl` y ejemplos Postman.

---

## 7) Demo paso a paso
1. `npm run start:dev`
2. Crear usuarios si no existen
3. Usar `POST /chat/message` para enviar mensaje
4. Conectar clientes WebSocket y observar `receiveMessage`
5. Mostrar logs y notificaciones (ocultar claves)

---

## 8) Recomendaciones técnicas y de negocio
- Autenticar handshake con JWT
- Redis adapter para escala
- Sanitizar mensajes y aplicar rate limiting
- Considerar cifrado y retención según normativas

---

## 9) Métricas para medir impacto
- Mensajes por hora
- Usuarios concurrentes máximos
- % mensajes entregados en tiempo real

---

## 10) Cierre
"Si quieres, continúo con los módulos `users`, `auth` o `door`. ¿Cuál prefieres?"


Archivo generado automáticamente: `docs/guion-video/chat/guion_chat_detallado.md`