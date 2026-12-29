# Worklog

Bitácora del proyecto. Las entradas nuevas van **arriba**, una por sesión de trabajo.

## Cómo agregar una entrada

```markdown
## AAAA-MM-DD — Título corto

**Qué se hizo**
- Cambio concreto, con archivo o endpoint afectado.

**Por qué**
- Pedido o problema que lo motivó.

**Pendiente / a tener en cuenta**
- Lo que quedó sin hacer, sin verificar o para revisar en producción.

**Commits:** `abc1234`
```

Anotar decisiones de negocio (porcentajes, ventanas, qué se apaga) con la fecha: no se pueden deducir del código.

---

## 2026-12-29 — Documentación base del repo

**Qué se hizo**
- Se crearon `CLAUDE.md`, `ARCHITECTURE.md` y este `WORKLOG.md` a partir de la lectura del código y del historial de git.

**Por qué**
- El repo no tenía documentación de arquitectura ni guía de trabajo; los `.md` existentes cubren solo deploy en AWS y la configuración inicial de Firebase.

**Pendiente / a tener en cuenta**
- No se instalaron dependencias ni se corrieron tests en esta sesión.
- Detectado y sin corregir: `vercel.json` con JSON inválido, `render.yaml` declara `JG_API_URL` pero el código lee `JUGAYGANA_API_URL`, `npm run lint` sin configuración, y `FLUJO-AUTOMATICO.md` / `GUIA-FIREBASE-PASO-A-PASO.md` desactualizados.

---

# Historial previo (reconstruido desde `git log`)

Resumen de ~1.850 commits entre marzo y diciembre de 2026. Es una reconstrucción a partir de los mensajes de commit, no un registro hecho en el momento.

## 2026-09 a 2026-12 — Mantenimiento mínimo

- **2026-09-23** — Login: se quitó el bloqueo por dispositivo y por huella (`DEVICE_MISMATCH`, `fraudBlocked`); ahora solo se audita. El rate limit de login pasó a contar por usuario + IP para que quienes comparten red (Cloudflare/NAT) no se bloqueen entre sí. El bono de bienvenida sigue siendo one-time por usuario. El bloqueo VIP no cambió. (`56c88411`)
- Varios commits vacíos `test auth` (el último, 2026-12-29).

## 2026-06 — Ajustes de reembolsos

- **06-11** — Reembolsos: mostrar "Cobrado" apenas se reclama, en vez del monto. (`93e49123`)
- **06-05** — Se puede reclamar sin instalar la PWA ni activar notificaciones; mensaje de error preciso al reclamar (red vs. servidor). (`e1123420`, `6ab9612d`)
- **06-03** — Se reactivó la sección Bloqueos en el menú del panel; se agregó `deployMarker` a `/api/health` para verificar deploys en Render. (`afb52be8`, `eecfaa58`)

## 2026-05 (segunda mitad) — "Limpieza 2026-05" y rebrand

El cambio de rumbo más grande del proyecto: la app pasó de tener muchas mecánicas de engagement a ser casi exclusivamente una app de devoluciones.

**Reglas de reembolso (05-26)**
- Quedan solo semanal y mensual; el diario se desactivó (responde `410 Gone`).
- Porcentajes: 10 % semanal, 5 % mensual.
- Mínimo de $50.000 de cargas reales en el período; se descuentan los bonos propios del cálculo.
- La semana de cobro corre de martes a lunes (lunes incluido); se reclama los martes.
- La ventana mensual pasó a ser del día 5 al 10 (antes 7 al 15).

**Login y líneas (05-19 a 05-26)**
- Login solo con usuario.
- Se aceptan usernames cargados en "Números vigentes" (`UserLineLookup`) aunque no existan en JUGAYGANA.
- Diagnóstico explícito de por qué falla "Usuario no disponible" (`_diag`).
- Import de líneas por xlsx: sobrescribe por defecto; "sin xlsx = sin línea"; tope de slots subido de 30 a 100; fix de `E11000` al importar.
- Se quitó el PIN de Número + Comunidad; la comunidad usa el walink de la línea.

**Limpieza de la app del jugador (05-19 a 05-21)**
- Ocultos: soporte, info, ruleta, opiniones, quejas, código de canje, línea, reembolso diario, bono de $5.000, regalo activo, carteles al entrar, encuesta de notificaciones, modal post-instalación.
- Apagados los auto-fetches de esas features.
- Crons apagados: winback, campañas por equipo, estrategias semanales y ROI, recordatorios de reembolso.
- Panel admin: se ocultaron secciones del menú.

**Rebrand (05-19)**
- De "Reembolsos" a **Devolución / Autodevolución**, paleta casino sobria, logo de bolsa de plata dorada, favicon nuevo.
- "Canal de Telegram" → "canal de WhatsApp". "Abrir plataforma" → "Abrir casino".
- Home del jugador rediseñado varias veces el mismo día hasta el layout compacto sin scroll.

## 2026-05 (primera mitad) — Pico de features

- **Sorteos:** pagos con saldo JUGAYGANA (varios niveles de premio), gratis y relámpago; estructura por cargas + netwin; corrección urgente de ganadores con número de lotería equivocado; marca "pagado por fuera" anti-doble-pago; botón para desactivar todos.
- **Ruleta diaria** con auto-crédito y transparencia de probabilidades.
- **Cierres diarios** (control financiero por sector), **cotizaciones** semanales con historial diario/semanal/mensual, **empleados** por estructura con reapertura de cierres, y la página `/cierresgeneral` para el rol `closings_viewer`.
- **Códigos canjeables** por bono.
- **Libro de quejas**, opiniones, tracking de clicks en links de comunidad.
- **Bono de bienvenida:** reporte, reintento de créditos fallidos (`pending_credit_failed`).
- Contacto de soporte editable (WhatsApp + Telegram); reordenamiento del menú del panel.

## 2026-04 — Estabilización, seguridad y referidos

- **Seguridad (fases 1 y 2):** hardening de JWT y sesiones (`tokenVersion`), headers y CORS, protección contra abuso y XSS, blindaje de la superficie admin, remoción de secretos hardcodeados (JWT, password de DB).
- **Auth:** login por teléfono, chequeo de teléfono duplicado, login por OTP, reseteo de contraseña por SMS, fixes de doble hasheo de contraseñas y de sincronización de contraseña con JUGAYGANA (con reintento y alerta).
- **Referidos:** sistema mensual de comisiones, cálculo sobre revenue de JUGAYGANA, liquidación incremental, pagos, rediseño del módulo en el panel.
- **Push / PWA:** múltiples tokens por usuario, detección de cambio de contexto Chrome → PWA y re-registro de token, toasts en foreground, mejoras de instalabilidad en Android.
- **Panel:** rediseño de la sección DATOS, export de usuarios a CSV, bloqueo/desbloqueo de usuarios, SMS masivo con clave propia.
- **Infra:** adapter de Redis para Socket.IO, migración de configuración a AWS Parameter Store, guía de deploy en Elastic Beanstalk, optimización del pool de Mongo.
- **Fin de mes:** rediseño visual de reembolsos (mobile-first), fix del cleanup/TTL en el `connectDB` que realmente usa `server.js`.

## 2026-03 — Origen

- **03-12** — Primer commit.
- **03-12 a 03-19** — El repo se subió por la interfaz web de GitHub: ciclos repetidos de "Delete all files" + "Add files via upload". De ahí vienen las decenas de ramas `copilot/delete-all-files-*`.
- **Fines de marzo** — Primeras correcciones sobre la base: chat de admin (historial, no leídos, mensajes de cierre), service worker (excluir navegación y URLs de Cloudflare de la caché), notificaciones solo en modo standalone.
- Buena parte del trabajo de marzo y abril lo hizo el agente de GitHub Copilot (≈630 commits y más de 300 ramas `copilot/*`).
