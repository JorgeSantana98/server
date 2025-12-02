Notas visuales y timestamps (para el editor)

General
- Duración objetivo: preparar versiones de 45s, 2min y 5min.
- Mostrar siempre: nombre del presentador y el título del proyecto.
- No mostrar: claves/API keys/credenciales.

Timestamps y clips
- 0:00–0:10 Intro (logo + título)
- 0:10–0:40 Elevator (versión corta)
- 0:40–1:20 Problema y solución
- 1:20–3:40 Demo paso a paso (modularizar en subclips)
  - 1:20–1:50 Registro de usuario (POST /users)
  - 1:50–2:20 Login y token (POST /login)
  - 2:20–3:00 Conexión WebSocket y chat (enviar/recibir)
  - 3:00–3:40 Door: registrar acceso y ver historial
- 3:40–4:00 Conclusión y CTA (versión corta)
- 3:40–6:00 Explicación extendida (versión larga)

Clips de código a mostrar (recomendado tiempo en pantalla)
- `src/app.module.ts` — 6s (mostrar módulos y config DB)
- `src/users/users.controller.ts` — 6s (create)
- `src/login/login.controller.ts` — 6s (create)
- `src/chat/chat.gateway.ts` — 12s (handleMessage y handleConnection)
- `src/door/door.controller.ts` — 8s (saveDoorHistory, getDoorHistory)

Reglas de edición
- Si un fragmento contiene información sensible, desenfocar o reemplazar por `process.env.*`.
- Añadir subtítulos en español en las partes donde se muestran comandos o respuestas JSON.
- Resaltar con un rectángulo amarillo la línea que estás explicando.

Comandos útiles (PowerShell)

Instalar dependencias:
```powershell
npm install
```

Modo desarrollo:
```powershell
npm run start:dev
```

Construir y correr producción:
```powershell
npm run build
npm run start:prod
```

Exportar variables en PowerShell (ejemplo):
```powershell
$env:DB_HOST="tu_host";
$env:DB_PORT="3306";
$env:DB_USER="tu_usuario";
$env:DB_PASS="tu_contraseña";
$env:DB_NAME="tu_bd";
npm run start:dev
```

Archivos creados en `docs/guion-video/`:
- `guion_elevator.txt`
- `guion_corto.txt`
- `guion_largo.txt`
- `visual_notes_and_timestamps.md`

¿Quieres que además cree una versión en PDF de estos guiones o que los añada al README principal?