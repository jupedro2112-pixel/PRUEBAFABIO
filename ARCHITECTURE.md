# Arquitectura

Estado del sistema al 2026-12-29. Los números de línea de `server.js` son aproximados y se corren con cada cambio: sirven para orientarse, después confirmar con grep.

## 1. Visión general

```
                    ┌──────────────────────────┐
   Jugador (PWA) ──▶│                          │──▶ MongoDB Atlas (Mongoose)
   public/index.html│   server.js              │
                    │   Express + Socket.IO    │──▶ JUGAYGANA (API admin del casino:
   Admin ──────────▶│   (un solo proceso Node) │      usuarios, saldo, depósitos, retiros)
   /adminprivado2026│                          │
                    │                          │──▶ Firebase Cloud Messaging (push)
   Cierres ────────▶│                          │──▶ AWS SNS (SMS / OTP)
   /cierresgeneral  │                          │──▶ AWS S3 (imágenes, opcional)
                    └──────────┬───────────────┘
                               └──▶ Redis (opcional: adapter de Socket.IO + locks)
```

- **Un proceso, un archivo.** `server.js` contiene middleware, ~457 endpoints REST, el chat por Socket.IO y los crons (`setInterval`). `src/` tiene modelos y servicios extraídos, pero solo dos routers (`notifications`, `referrals`).
- **La plata no vive acá.** El saldo real del jugador está en JUGAYGANA. Este sistema calcula cuánto corresponde (reembolso, premio, bono), lo registra en Mongo y lo acredita llamando a la API de JUGAYGANA con una cuenta de agente.
- **Frontend sin build.** HTML + CSS + JS vanilla servidos por `express.static`.

## 2. Estructura del repo

```
server.js                  Backend completo (entry point)
config/database.js         Conexión Mongo + helpers Config/Command + re-export de modelos
models/refunds.js          Reglas de ventana/elegibilidad de reembolsos
jugaygana.js               Cliente JUGAYGANA: sesión, usuarios, crédito, depósito, retiro, rangos ART
jugaygana-movements.js     Cliente JUGAYGANA: movimientos crudos (fallback) y operaciones de caja
src/
  config/loadSecrets.js    Carga de secretos desde AWS SSM Parameter Store (si hay SSM_PATH)
  models/                  ~65 esquemas Mongoose + index.js
  services/                notificationService, otpService, smsService, referral*, jugayganaService,
                           weeklyStrategyService, automationStrategyService, adhocStrategyService,
                           notificationRulesService, refundReminderService, jugayganaUserLinkService
  routes/                  notificationRoutes.js, referralRoutes.js
  controllers/             referralController.js
  middlewares/             auth.js (lo usan los routers de src/), security.js, errorHandler.js
  utils/                   logger, AppError, asyncHandler, periodKey, redisClient, referralCode, referralRate
public/
  index.html               App del jugador (~7.400 líneas, mucho JS inline)
  js/                      Módulos window.VIP: config, auth, socket, chat, refunds, fire, raffles,
                           roulette, reviews, notifcheck, notifications, fingerprint, ui, app
  css/                     base, login, header, chat, modals, responsive
  firebase-messaging-sw.js Service worker único (push FCM + caché PWA)
  user-sw.js               Stub de migración del SW anterior
  admin-sw.js              Service worker del panel admin
  adminprivado2026/        Panel admin: index.html, admin.js (~29.600 líneas), admin.css
  cierresgeneral/          Login del rol closings_viewer
  lib/firebase/9.1.2/      SDK de Firebase (compat) servido localmente
scripts/                   ajustar-elegibilidad.js, test-mongo-uri.js, _archive/ (históricos)
render.yaml                Blueprint de Render (deploy actual)
vercel.json                Config de Vercel (legacy, JSON inválido)
```

## 3. Arranque

Al final de `server.js`:

1. `dotenv` carga `.env` (dev / Render).
2. `loadSecretsFromSSM()` — si existe `SSM_PATH`, baja los parámetros de AWS Parameter Store a `process.env`. Si falla, el proceso aborta.
3. Valida `JWT_SECRET` (aborta si falta).
4. `initializeData()` — conecta a Mongo, corre una migración one-shot (limpia `mustChangePassword` en admins), prueba la sesión con JUGAYGANA y crea el admin inicial si están `ADMIN_USERNAME` + `ADMIN_PASSWORD`.
5. `setupRedisAdapter()` — si hay `REDIS_URL` o `REDIS_HOST`, conecta Redis y lo usa como adapter de Socket.IO; si no, modo single-instance.
6. `server.listen(PORT)`.

Con `process.env.VERCEL` definido exporta `app` en vez de escuchar (camino legacy).

## 4. Pipeline HTTP

Orden de middleware (≈ líneas 650–960):

1. `compression`
2. `securityHeaders` (headers propios; ver `src/middlewares/security.js`)
3. `sameOriginAllowMiddleware` + `cors` — allowlist por `ALLOWED_ORIGINS`; en producción sin allowlist solo pasa same-origin.
4. `generalLimiter` sobre `/api/` (300 req/min). `authLimiter` (40/min, clave usuario+IP) en logins.
5. `express.json` (límite 25 MB), `mongoSanitize`, `xss-clean`.
6. `Cache-Control: no-store` para `/api/auth`, `/api/admin`, `/api/users/me`.
7. Bloqueo de HTML legacy (`/admin-panel.html`, `/test-pwa.html`, etc. → 404).
8. Rutas del panel admin (`/adminprivado2026`, `/cierresgeneral`, `/recontactacion`) con `adminHostCheck`, registradas **antes** de `express.static`.
9. `express.static('public')` — assets 1 día de caché; HTML/JS/CSS/SW/manifest `no-store`.
10. Routers y endpoints.
11. Fallback SPA: cualquier GET no-API que no sea un asset devuelve `index.html`.
12. `errorHandler` centralizado.

`app.set('trust proxy', 1)`: se asume un proxy delante (Render / Cloudflare / ALB).

## 5. Autenticación y roles

**Tokens.** JWT firmado con `JWT_SECRET`. Se acepta por header `Authorization: Bearer` o, para el panel, por cookie httpOnly `admin_api_session` (Path `/api`, 8 h, SameSite=Strict). `tokenVersion` en el usuario permite invalidar sesiones.

**Roles** (`User.role`): `user`, `admin`, `depositor`, `withdrawer`, `closings_viewer`.

| Middleware | Deja pasar |
|---|---|
| `authMiddleware` | Token válido, usuario activo, no bloqueado, no VIP |
| `adminMiddleware` | `admin`, `depositor`, `withdrawer` |
| `superAdminMiddleware` | Solo `admin` (marketing, sorteos, pushes masivos) |
| `depositorMiddleware` / `withdrawerMiddleware` | `admin` + el rol correspondiente |
| `closingsAccessMiddleware` | `admin`, `closings_viewer` |
| `requireFullScope` | Rechaza tokens con scope restringido (`refunds-only`) |

**Login del jugador.** El flujo vigente es `POST /api/auth/login-username-only`: el jugador pone **solo su usuario** y recibe un token con scope `refunds-only`. Resolución del usuario, en orden:

1. Existe en Mongo (`User`, match case-insensitive).
2. No existe → se busca en JUGAYGANA (timeout 8 s) y se crea local.
3. No existe → se busca en `UserLineLookup` ("Números vigentes", la whitelist que carga el admin por xlsx) y se crea on-the-fly.

También existen el login clásico con contraseña (`/api/auth/login`), OTP por SMS y reseteo de contraseña.

**Bloqueos.**
- Usernames que empiezan con `vip` reciben 403 `VIP_USER` con redirect a vipcargas.com (el staff está exento).
- `isBlocked` → 403 `USER_BLOCKED`.
- El bloqueo automático por fraude (`fraudBlocked`, huella de dispositivo) está **desactivado**: el flag se sigue registrando solo como auditoría.
- `mustChangePassword` está deshabilitado: `authMiddleware` lo limpia solo si lo encuentra.

Además, `authMiddleware` registra actividad del jugador (throttle 1/min): `PlayerStats.lastSeenApp` y un upsert en `DailyAppOpen` por día ART.

**Panel admin.** Se sirve en `/adminprivado2026` (404 en cualquier subruta directa). Si `ADMIN_HOST` está seteado, solo responde en ese host. Algunas secciones tienen además un PIN propio validado en backend (`/api/admin/section-pins`).

## 6. Dominios funcionales

Estado: ✅ activo · 💤 apagado en la limpieza de 2026-05 (código presente).

| Dominio | Estado | Dónde (server.js ≈) | Modelos |
|---|---|---|---|
| Auth, OTP, usuarios | ✅ | 1280–4470 | `User`, `OtpCode`, `DeviceAccount` |
| Reembolsos semanal/mensual | ✅ | 5210–6090, `models/refunds.js` | `RefundClaim`, `Transaction` |
| Reembolso diario | 💤 (410 Gone) | 5470–5650 | `RefundClaim` |
| Líneas / "Números vigentes" | ✅ | 2160–2930, 7800–9210 | `UserLineLookup`, `Config` |
| Comunidades (links de WhatsApp) | ✅ | 11850–12620 | `UserCommunityLookup`, `CommunityLinkClick` |
| Chat jugador ↔ admin | ✅ backend; soporte oculto en la app | 4570–5210, 6600–7080 | `Message`, `ChatStatus`, `Command` |
| Caja (depósito / retiro / bono) | ✅ | 6095–6600, 7330–7430 | `Transaction` |
| Push (FCM) | ✅ | `src/routes/notificationRoutes.js`, `src/services/notificationService.js`, 20750–21350 | `NotificationHistory`, `ScheduledNotification`, `UserNotification`, `PushTapLog`, `AppNotifSnapshot` |
| Reglas automáticas de notificación | ✅ (evaluador cada 5 min) | 21346–21400 | `NotificationRule`, `NotificationRuleSuggestion` |
| Referidos | ✅ | `src/controllers/referralController.js`, `src/services/referral*` | `ReferralEvent`, `ReferralCommission`, `ReferralPayout` |
| Cierres diarios, cotizaciones, empleados | ✅ | 35050–37250 | `ClosingEntry`, `CotizacionEntry`, `CotizacionExternaEntry`, `EmployeeEntry`, `EmployeeClosing`, `EmployeeSectorConfig` |
| Códigos canjeables | ✅ | 36240–36830 | `RedeemCode` |
| Reportes, datos, estadísticas | ✅ | 17540–18670, 30000–30730, 33670–34060 | `PlayerStats`, `DailyPlayerStats`, `DailyAppOpen`, `ActivePlayersSnapshot`, `AppUsersDailySnapshot` |
| Recontactación, segmentos, Callbell | ✅ | 9215–10570, 27446–28880 | `RecontactAnalysis`, `RecontactHistory`, `Segment`, `MasterAnalysisSnapshot`, `CallbellTag` |
| Caída de línea (broadcast) | ✅ | 33340–33670 | `Config` |
| Sorteos (pagos, gratis, relámpago) | 💤 | 22610–27440 | `Raffle`, `RaffleParticipation`, `RaffleSpend` |
| Ruleta diaria | 💤 | 20227–20750 | `DailyRouletteSpin` |
| Fueguito (racha diaria) | 💤 | 7427–7730 | `FireStreak` |
| Bono de bienvenida $5.000 | 💤 | 12619–12750, 17230–17540 | `Transaction`, `DeviceAccount` |
| Regalos de plata / promo alert | 💤 | 18673–19625 | `MoneyGiveaway`, `MoneyGiveawayClaim` |
| Winback, campañas por equipo | 💤 (cron apagado) | 14190–15650, 16602–17080 | `TeamCampaign`, `WinbackStrategyConfig`, `RecoveryPush` |
| Estrategia semanal, calendario, automatización | 💤 (crons apagados) | 21404–22230, 30733–32580 | `WeeklyStrategyConfig`, `WeeklyStrategyReport`, `WeeklyCalendarPlan`, `WeeklyNotifBudget`, `AutomationLaunch` |
| Recordatorios de reembolso | 💤 (cron apagado) | 22231–22610 | `RefundReminderConfig` |
| Opiniones, quejas, quiniela, encuesta de notifs | 💤 ocultos en la app | 12752–14190, 15653–16600 | `Review`, `Complaint`, `QuinielaResult` |

## 7. Reembolsos (el flujo central)

Reglas vigentes (decisiones del owner, mayo 2026):

| Tipo | % sobre pérdida neta | Cuándo se reclama | Período que cubre |
|---|---|---|---|
| Semanal | 10 % | Solo los **martes** (ART) | Martes a lunes anteriores (7 días, lunes incluido) |
| Mensual | 5 % | Del día **5 al 10** de cada mes (ART) | Mes calendario anterior |
| Diario | — | Desactivado (`410 Gone`) | — |

Si el jugador no reclama dentro de la ventana, pierde ese período.

**Cálculo** (`GET /api/refunds/status`, `POST /api/refunds/claim/{weekly,monthly}`):

```
depósitos brutos, retiros   ← JUGAYGANA (getRealMovementsTotals)
bonos propios del período   ← Transaction local: bonus, refund, referral_commission, fire_reward
cargas reales  = max(0, depósitos brutos − bonos propios)
pérdida neta   = max(0, cargas reales − retiros)
reembolso      = round(pérdida neta × porcentaje)
```

**Gate:** cargas reales del período ≥ $50.000 (`REFUND_MIN_DEPOSITS`); por debajo no se puede reclamar.

**Fuente de movimientos** — dos caminos para evitar falsos $0:
1. `ShowUserTransfersByAgent` (`jugaygana.getUserNet*`): totales pre-agregados.
2. Si devuelve 0/0 o falla → `ShowUserMovements` (`jugayganaMovements.getUserMovements`): lista cruda que se suma a mano.

**Secuencia del reclamo:**

```
lock por usuario+tipo (Redis o memoria)
  → canClaim*Refund(userId)            ventana + "ya reclamó"
  → resolver jugayganaUserId
  → traer movimientos y bonos, aplicar gate y cálculo
  → pre-check + RefundClaim.create({ periodKey })   ← índice único (userId+ y username+)
  → jugaygana.creditUserBalance(username, monto)
       ├─ ok    → guardar transactionId + Transaction{type:'refund'}
       └─ falla → claim.status = 'pending_credit_failed' (NO se borra; reconcilia un admin)
liberar lock
```

El registro se inserta **antes** de acreditar a propósito: si el crédito hace timeout pero JUGAYGANA lo aplicó, el índice único sigue impidiendo un segundo pago.

## 8. Integración JUGAYGANA

- API tipo formulario (`application/x-www-form-urlencoded`) contra `JUGAYGANA_API_URL` (default `https://admin.agentesadmin.bet/api/admin/`), con acciones como `ShowUserTransfersByAgent` y `ShowUserMovements`.
- Sesión de agente con `PLATFORM_USER` / `PLATFORM_PASS`; token y cookie cacheados en memoria del proceso, renovados cada `TOKEN_TTL_MINUTES` (default 20). `ensureSession()` antes de cada llamada.
- `PROXY_URL` opcional (`https-proxy-agent`) para salir por una IP fija.
- Detecta respuestas HTML (bloqueo) y errores de sesión para reloguear.
- `src/services/jugayganaService.js` y `referralRevenueService.js` consultan además reportes de revenue con otras credenciales (`JUGAYGANA_REPORTS_*`).
- `jugayganaUserLinkService` vincula el usuario local con su `jugayganaUserId` (backfill al vuelo).

## 9. Tiempo real (Socket.IO)

- Transportes `websocket` + `polling`, ping 25 s / timeout 60 s, buffer 5 MB.
- Eventos del cliente: `authenticate`, `join_user_room`, `join_admin_room`, `join_chat_room`, `leave_chat_room`, `send_message`, `typing`, `stop_typing`.
- Eventos del server: `authenticated`, `new_message`, `message_sent`, `balance_updated`, `admin_notification`, `admin_typing`, `admin_stop_typing`, `stats`, `error`.
- Con más de una instancia hace falta Redis (adapter) y sticky sessions en el balanceador; ver `DEPLOYMENT_AWS.md`.

## 10. Tareas en segundo plano

Todas son `setInterval` dentro del proceso web (no hay worker aparte). Con varias instancias corren en cada una.

| Tarea | Frecuencia | Estado |
|---|---|---|
| Limpieza de mapas en memoria (rate limits, locks) | 1 min | ✅ |
| Poda de tokens FCM muertos | 24 h | ✅ |
| Recordatorio "solo reembolsos" | 24 h | ✅ (`SOLO_REEMB_DRY_RUN` para simular) |
| Notificaciones programadas | 1 min | ✅ |
| Snapshot de salud del canal push | cada hora (corre 00:05 ART) | ✅ |
| Evaluador de reglas de notificación | 5 min | ✅ |
| Auto-clasificador de estrategia | 3 h | ✅ |
| Rotación semanal de sorteos | cada hora (actúa martes 06:00 ART) | ✅ (programa de sorteos cerrado) |
| Snapshots de clientes activos | diario 03:00 ART | ✅ |
| Reset de tier winback para los que volvieron | 6 h | ✅ |
| Campañas por equipo, winback, estrategia semanal, ROI, recordatorios de reembolso | — | 💤 comentados |

## 11. Frontend

**App del jugador** (`public/index.html`). Módulos en `public/js/` sobre el namespace `window.VIP`, cargados con `defer` en este orden: `config → fingerprint → auth → socket → chat → refunds → reviews → raffles → roulette → notifcheck → fire → notifications → ui → app`. Firebase se inicializa con scripts inline y reintentos por si el SDK no carga. Tras la limpieza de 2026-05 el home muestra lo esencial: saldo, "Abrir casino", botón de carga, reembolsos y canal de WhatsApp.

**PWA.** `manifest.json` (nombre "Autodevolución"), service worker único `firebase-messaging-sw.js` (push + caché). Desde junio 2026 se puede reclamar sin instalar la PWA ni activar notificaciones.

**Panel admin** (`public/adminprivado2026/`). SPA de un solo `admin.js`, navegación por `data-section`. El parámetro `?only=closings` / `?only=recontact` muestra una única sección (lo usan `/cierresgeneral` y `/recontactacion`).

## 12. Datos

- MongoDB vía Mongoose 8. `connectDB()` en `config/database.js` crea índices y TTLs; `ensureMongoReady(timeoutMs)` fuerza reconexión antes de queries críticas (blips de Atlas).
- Identidad del usuario: campo propio `id` (UUID), no `_id`; `authMiddleware` cae a `_id` solo para usuarios migrados.
- `User.password` se hashea con bcrypt (costo 12) en un hook `pre('save')`.
- `Config` es un key-value genérico (CBU, líneas, PINs de sección, promo activa, etc.) accedido con `getConfig` / `setConfig`.
- `Transaction` registra lo que pasa **por este sistema** (bonos, reembolsos, caja del panel), no las cargas que el jugador hace directo en JUGAYGANA.

## 13. Configuración

| Variable | Uso |
|---|---|
| `JWT_SECRET` | **Obligatoria.** Firma de tokens |
| `MONGODB_URI` | **Obligatoria.** Conexión a Mongo |
| `DB_PASSWORD` | Clave de la sección "Base de datos" del panel |
| `NODE_ENV`, `PORT`, `LOG_LEVEL` | Runtime |
| `ALLOWED_ORIGINS` | Allowlist CORS (coma-separada) |
| `ADMIN_HOST` | Restringe el panel admin a un host |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Admin inicial |
| `ENABLE_FALLBACK_ADMIN_LOGIN`, `DEBUG_LOGIN` | Diagnóstico de login |
| `PLATFORM_USER`, `PLATFORM_PASS`, `JUGAYGANA_API_URL`, `TOKEN_TTL_MINUTES`, `PROXY_URL` | Cliente JUGAYGANA |
| `JUGAYGANA_APP_API_URL`, `JUGAYGANA_API_KEY`, `JUGAYGANA_REPORTS_*`, `JUGAYGANA_REVENUE_*`, `JUGAYGANA_ADMIN_REPORTS_URL` | Reportes / revenue de referidos |
| `REDIS_URL` o `REDIS_HOST` + `REDIS_PORT` (+ `REDIS_USERNAME`, `REDIS_PASSWORD`) | Redis opcional |
| `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` (o `FIREBASE_SERVICE_ACCOUNT_JSON[_BASE64]`) | Push FCM |
| `AWS_REGION`, `AWS_SNS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | SMS por SNS |
| `S3_BUCKET` | Subida de imágenes (presigned URLs) |
| `SSM_PATH` | Si está, carga todo lo anterior desde Parameter Store |
| `SMS_MASIVO_PASSWORD` | Clave del panel de SMS masivo |
| `META_PIXEL_ID`, `LANDING_IP_SALT` | Landings y tracking |
| `WELCOME_BONUS_MIN_DEPOSITS`, `WELCOME_BONUS_DEPOSIT_WINDOW_DAYS`, `SOLO_REEMB_DRY_RUN` | Parámetros de features |

## 14. Deploy

- **Actual: Render.** `render.yaml` define un web service Node 20, plan starter, `npm install` / `npm start`, health check en `/api/health`, auto-deploy desde `main`. Los secretos se cargan a mano en el dashboard.
- **Alternativa documentada: AWS Elastic Beanstalk** con ALB, ElastiCache Redis y SSM Parameter Store (`DEPLOYMENT_AWS.md`).
- **Vercel:** camino legacy; `vercel.json` no es JSON válido.

## 15. Deuda técnica

- `server.js` monolítico de ~37.000 líneas; la migración a `src/` quedó a medias y el `server-new.js` que nombra el encabezado no existe.
- Mucho código de features apagadas convive con el activo.
- Crons dentro del proceso web: se duplican al escalar horizontalmente.
- Rate limiting y varios caches en memoria, por instancia.
- Cobertura de tests casi nula (un archivo); ESLint sin configurar.
- `admin.js` (~29.600 líneas) e `index.html` (~7.400) con el mismo problema de tamaño.
- Dos capas de modelos (`src/models/index.js` y el re-export de `config/database.js`) que hay que mantener sincronizadas.
- Documentación previa desactualizada (`FLUJO-AUTOMATICO.md`, `GUIA-FIREBASE-PASO-A-PASO.md`).
