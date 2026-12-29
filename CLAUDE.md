# CLAUDE.md

Guía de trabajo para Claude Code en este repo. Leer también:

- [ARCHITECTURE.md](ARCHITECTURE.md) — cómo está armado el sistema y dónde vive cada cosa.
- [WORKLOG.md](WORKLOG.md) — qué se hizo y cuándo. **Agregar una entrada al terminar cada sesión de trabajo.**

## Qué es

**Devolución / Autodevolución** (`sala-de-juegos-backend`): PWA para jugadores de un casino online más un panel de administración. El jugador entra con su usuario y reclama reembolsos (devoluciones) sobre sus pérdidas; el saldo real vive en la plataforma externa **JUGAYGANA**, a la que este backend le acredita plata por API.

Es un monolito Node.js: Express + Socket.IO + MongoDB (Mongoose), con frontend estático en vanilla JS servido desde `public/`. No hay build step.

## Comandos

```bash
npm install          # Node >= 20 (.nvmrc = 20)
npm run dev          # nodemon server.js, NODE_ENV=development
npm start            # NODE_ENV=production node server.js
npm test             # jest (hay un solo test: src/services/__tests__/otpService.messages.test.js)
npm run lint         # eslint src/ — OJO: no hay config de ESLint en el repo, hoy no corre
node scripts/test-mongo-uri.js   # diagnóstico de conexión a Mongo
```

Para arrancar hace falta como mínimo `JWT_SECRET` y `MONGODB_URI` (el proceso aborta sin `JWT_SECRET`). La lista completa de variables está en ARCHITECTURE.md § Configuración.

Chequeo rápido de sintaxis después de tocar el server: `node --check server.js`.

## Mapa rápido

| Ruta | Qué hay |
|---|---|
| `server.js` | **Todo el backend** (~37.000 líneas, ~457 endpoints, Socket.IO, crons). Entry point real. |
| `config/database.js` | Conexión a Mongo, `ensureMongoReady`, helpers de `Config` y `Command`. Re-exporta los modelos. |
| `src/models/` | Esquemas Mongoose (uno por archivo, ~65). |
| `src/services/` | Lógica extraída: notificaciones FCM, OTP/SMS, referidos, estrategias, JUGAYGANA reports. |
| `src/routes/` + `src/controllers/` | Solo notificaciones (`/api/notifications`) y referidos (`/api/referrals`). |
| `jugaygana.js`, `jugaygana-movements.js` | Cliente de la API admin de JUGAYGANA (sesión, saldo, depósitos, retiros, rangos de fechas ART). |
| `models/refunds.js` | Ventanas y elegibilidad de reembolsos (qué día se puede reclamar). |
| `public/index.html` + `public/js/` | App del jugador (namespace global `window.VIP`). |
| `public/adminprivado2026/` | Panel admin (`admin.js` ~29.600 líneas). |
| `public/cierresgeneral/` | Login para el rol `closings_viewer`. |
| `scripts/` | Utilidades one-off; `_archive/` son históricas. |

## Reglas de trabajo

**Navegar `server.js`.** Nunca leerlo entero. Está dividido en secciones con banners `// ====`; buscar con grep por ruta (`app.post('/api/refunds`) o por banner, y leer solo el rango. El índice de secciones con números de línea aproximados está en ARCHITECTURE.md.

**Dónde va el código nuevo.** El encabezado de `server.js` pide no agregar funcionalidad ahí y usar `src/`, pero menciona un `server-new.js` que no existe: la migración quedó a medias y en la práctica casi todo sigue entrando en `server.js`. Criterio: arreglos y cambios chicos sobre un endpoint existente van donde está el endpoint; lógica nueva y sustancial va a `src/services/` (y modelo nuevo a `src/models/`), con el endpoint en `server.js` llamándola.

**Modelos.** Un modelo nuevo se crea en `src/models/`, se exporta en `src/models/index.js` **y** se re-exporta en `config/database.js` si `server.js` lo toma de ahí (ya hubo un bug por olvidarse: commit `fix(database): re-export TeamCampaign`). Varios modelos se requieren directo desde `server.js` con `require('./src/models/X')`; también vale.

**Plata: no romper la idempotencia.** Los reclamos (reembolsos, bono de bienvenida, sorteos, ruleta, códigos) siguen este patrón y hay que respetarlo:

1. Lock por usuario (`acquireRefundLock`, Redis con fallback en memoria).
2. Pre-insertar el registro del reclamo con `periodKey` — lo protege un índice único.
3. Recién ahí acreditar en JUGAYGANA (`jugaygana.creditUserBalance`).
4. Si el crédito falla, **no borrar** el registro: marcarlo `pending_credit_failed`. Borrarlo permite un doble pago si JUGAYGANA aplicó el depósito y la respuesta se perdió.

**Fechas.** El servidor corre en UTC; todo el negocio es hora Argentina (ART, UTC−3). Usar los helpers existentes (`_argDateString`, `_argWeekStart`, `get*RangeArgentinaEpoch`, `src/utils/periodKey.js`) en vez de `new Date()` pelado.

**Features apagadas.** En la "limpieza 2026-05" se desactivaron muchas cosas (reembolso diario, crons de winback/campañas/estrategias, ruleta, sorteos, bono de $5.000, opiniones, bloqueo por fraude). El código sigue ahí, comentado o detrás de flags con la marca `DESACTIVADO` / `DESHABILITADO`. No reactivar ni borrar nada de eso sin que lo pidan explícitamente.

**Frontend.** Sin framework ni bundler. Los módulos cuelgan de `window.VIP` y el orden de los `<script defer>` en `index.html` importa. Los `.html`, `.js`, `.css` y service workers se sirven con `no-store`, así que un deploy se ve al instante; si se cambia la lógica de caché del SW hay que subir la versión en `public/firebase-messaging-sw.js`.

**Seguridad.**
- Nunca commitear secretos (`.env`, service accounts de Firebase, claves). El `.gitignore` ya los cubre; no agregar excepciones.
- El panel admin vive en una ruta "oculta" (`/adminprivado2026`) y opcionalmente restringida por `ADMIN_HOST`. No linkearlo desde la app pública.
- Endpoints admin llevan `authMiddleware` + `adminMiddleware` (o `superAdminMiddleware` para marketing/sorteos/pushes masivos). Los tokens del login solo-usuario tienen scope `refunds-only`: lo sensible va con `requireFullScope`.
- Input del usuario a Mongo: usar `escapeRegex` al armar regex; `mongoSanitize` y `xss-clean` ya están como middleware global.

**Idioma.** Código, comentarios, mensajes de commit y textos de UI están en español rioplatense ("vos", "cargá", "reclamá"). Mantenerlo.

## Git y deploy

- Rama de trabajo y de deploy: `main`. Render hace **auto-deploy en cada push a `main`** (`render.yaml`), así que un push es un deploy a producción: pushear solo cuando lo pidan.
- Estilo de commit: `Área: descripción corta en español` (ej. `Reembolsos: mostrar 'Cobrado' apenas se reclama`). También aparece el estilo `feat(area): ...`; cualquiera de los dos sirve, el primero es el más reciente.
- Los commits `test auth` del historial son commits vacíos de prueba; ignorarlos.
- Verificar un deploy: `GET /api/health` devuelve `status`, estado de Mongo y un `deployMarker` que se puede cambiar a mano para confirmar qué versión está viva.
- Hay más de 300 ramas remotas `copilot/*` viejas; no son relevantes.

## Cosas rotas o engañosas (conocidas)

- `vercel.json` tiene una coma colgante (JSON inválido). Vercel no es el destino real de deploy.
- `render.yaml` declara `JG_API_URL`, pero el cliente lee `JUGAYGANA_API_URL` (`JG_API_URL` solo se informa en `/api/health`).
- `FLUJO-AUTOMATICO.md` y `GUIA-FIREBASE-PASO-A-PASO.md` están desactualizados: nombran `/admin-panel.html` y otros HTML que hoy el server bloquea con 404.
- `npm run lint` no tiene configuración.
- `package.json` describe una "arquitectura refactorizada" que solo existe parcialmente en `src/`.
