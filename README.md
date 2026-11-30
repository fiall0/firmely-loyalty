# Firmely Loyalty — backend (etapa 1)

Autor: Edward Fiallo. Node + Express + SQLite. Multi-negocio (cada negocio tiene su `slug`).

## Arrancar
    npm install
    DB_FILE=./data/loyalty.db CODE_SECRET=<cadena-larga-aleatoria> npm run seed   # crea "undercut" y muestra las llaves
    CODE_SECRET=<la-misma> npm start
    npm test

`CODE_SECRET` firma los QR: si cambia, todos los QR emitidos dejan de valer. Obligatorio con NODE_ENV=production.

## Roles (header `x-api-key`, opcional `x-actor` con el nombre de quien opera)
- Sin llave: info del negocio y registro del cliente.
- Caja (staff): escanear y canjear.
- Admin: todo lo anterior + panel (clientes, edición, reinicio, estadísticas, avisos).

## Endpoints  (`/api/:slug/...`)
| Método | Ruta | Rol | Qué hace |
|---|---|---|---|
| GET | /info | — | Nombre, recompensa, visitas requeridas |
| POST | /register | — | `{name, phone, consent:true}` → cliente + `code` (el del QR). Mismo teléfono = mismo pase |
| POST | /scan | caja | `{code}` → `visit` / `too_soon` / `free_available` |
| POST | /redeem | caja | `{code}` → canjea el corte gratis y reinicia a 0 |
| GET | /stats | admin | Clientes, visitas de la semana, cortes canjeados |
| GET | /customers?q= | admin | Buscar por nombre o teléfono |
| GET | /customers/:id | admin | Detalle + historial (bitácora) |
| PATCH | /customers/:id | admin | `{name?, phone?, visits?}` (0 a 10) |
| POST | /customers/:id/reset | admin | Visitas a 0 |
| GET | /stamp/:n.png | — | Imagen de sellos con n visitas (`?kind=strip&scale=1|2|3` para Apple, `?kind=hero` para Google). Usa los colores del negocio |
| POST | /notices | admin | `{audience: all|inactive|near_reward, weeks?, message, dryRun?}` |

## Reglas
- Visita: máx. 1 cada `min_hours_between_visits` (4 por defecto). Al llegar a 10 el cliente queda con premio; el siguiente escaneo devuelve `free_available` hasta canjear.
- Avisos: mensaje de hasta 80 caracteres, máx. `max_notices_per_month` (2) por cliente en 30 días. `dryRun` devuelve cuántos recibirían el aviso sin enviarlo.
- Toda acción (registro, visita, canje, edición, reinicio, aviso) queda en `events` con fecha y actor.

## Etapas siguientes
`hooks.customerChanged` y `hooks.notice` (src/server.js) son los puntos donde se enchufan Apple Wallet (APNs) y Google Wallet.

## Etapa 2: sellos
`src/stamps.js` dibuja 0..N sellos con tijeras en PNG usando los colores de marca del negocio (`brand: {bg, fg}`, hex de 6 dígitos). `appleStripFiles(visits)` devuelve `strip.png`, `strip@2x.png` y `strip@3x.png` listos para el .pkpass; la ruta `/stamp/:n` sirve las mismas imágenes por URL para Google Wallet.

## Etapa 3: Apple Wallet

Se activa si existen las variables `APPLE_*`; sin ellas el servidor corre igual, solo sin Apple.

| Variable | Qué es |
|---|---|
| `APPLE_PASS_TYPE_ID` | `pass.com.firmely.loyalty` |
| `APPLE_TEAM_ID` | Team ID (10 caracteres) |
| `APPLE_CERT_PATH` | certificado del pase en PEM (`pass-cert.pem`) |
| `APPLE_KEY_PATH` | llave privada en PEM (`pass-key.pem`) |
| `APPLE_WWDR_PATH` | certificado intermedio WWDR G4 en PEM (`wwdr.pem`) |
| `PUBLIC_URL` | URL pública HTTPS del servidor (la que usa el iPhone para actualizar el pase) |

Requiere `openssl` instalado (firma el pase).

- `GET /api/:slug/pass.pkpass?code=<código del QR>`: descarga el pase (botón "Agregar a Apple Wallet").
- `/apple/v1/...`: servicio web que usa el iPhone (registro de dispositivo, lista de pases cambiados, descarga del pase actualizado, log).
- Al sumar visita, editar, reiniciar o enviar un aviso, se manda un push a APNs y el iPhone baja el pase nuevo; la notificación sale porque los campos "Estado" y "Último aviso" tienen `changeMessage`.
- No pongas nunca la llave privada (`pass-key.pem`) en el repositorio.

## Etapa 4: Google Wallet (Android)

Se activa con `GOOGLE_ISSUER_ID` (ID de emisor de Google Pay & Wallet Console) y `GOOGLE_SA_JSON` (contenido del JSON de la cuenta de servicio; también acepta `GOOGLE_SA_JSON_B64`). Requiere `PUBLIC_URL` o el dominio público de Railway.

- `GET /api/:slug/google-wallet?code=<código del QR>`: redirige al enlace "Agregar a Google Wallet".
- Cada negocio es una clase de lealtad (`<issuer>.<slug>`) y cada cliente un objeto (`<issuer>.<slug>-<id>`).
- Al sumar visita, canjear o editar se actualiza el objeto; al sumar visita, canjear o enviar un aviso se manda un mensaje con notificación (`TEXT_AND_NOTIFY`).
- Mientras el emisor esté en modo de prueba, solo pueden agregar el pase las cuentas de Google registradas como "Test users".

## Métricas, avisos y opciones por negocio

Cada negocio tiene en su panel (`/admin/<slug>`) estas pestañas nuevas:

- **Resumen**: clientes, visitas por semana y por día, clientes que vuelven, mejores clientes y qué hacer hoy.
- **Opciones**:
  - *Aviso al pasar cerca del local*: hasta 10 locales (enlace de Google Maps o coordenadas). Va en `locations` del pase de Apple y de Google; la ubicación del cliente nunca llega al servidor.
  - *Avisos automáticos* (activos por defecto): recordatorio a quien dejó de venir y aviso de premio esperando. Se revisan cada hora y solo envían de 9:00 a 20:00 (hora del negocio, por defecto America/Santo_Domingo), respetan el tope mensual y no repiten.
  - *Opcionales, apagadas por defecto*: regalo de cumpleaños, recompensa por referir (se paga en la primera visita en caja del amigo) y días de visita doble.

API (rol admin): `GET /api/:slug/metrics`, `GET|PATCH /api/:slug/settings`, `POST /api/:slug/geocode`.
Los ajustes se guardan en `businesses.settings_json`; cumpleaños y referidos agregan columnas a `customers` (migración automática).

## Panel general de Firmely

El panel vive aparte, en el servicio **firmely-admin** (`https://admin.firmely.io`, repo `fiall0/firmely-admin`).
Este servicio solo expone la API que ese panel usa para la tarjeta de fidelidad: crear negocio, editar diseño/reglas/logo,
regenerar llaves (se muestran una sola vez), eliminar (pide escribir el slug), diagnóstico de Google, pase de ejemplo y paquete .zip.

- API: `/firmely/api/*` con cabecera `x-firmely-key`.
- Variables de entorno:
  - `FIRMELY_ADMIN_KEY` — llave de esa API (en firmely-admin va como `LOYALTY_KEY`). Sin ella la API responde 503.
  - `LOGOS_DIR` — dónde se guardan los logos subidos (por defecto `logos/` junto a la base de datos, dentro del volumen de Railway).
  - `LOYALTY_URL` — opcional. URL pública de este servicio para armar los enlaces (ficha del paquete .zip).

## Tarjeta de puntos (además de sellos)
Cada negocio elige su tipo de tarjeta desde el panel de Firmely ("Tipo de tarjeta"):
- **Sellos**: el cliente junta visitas (como antes).
- **Puntos**: la caja escribe el monto de la compra; el cliente gana 1 punto por cada `pesosPerPoint` pesos (se multiplica en días dobles) y canjea cualquiera de los premios del catálogo (hasta 8, cada uno con su costo en puntos).

API de caja en modo puntos: `POST /api/:slug/scan {code, amount}` (amount 0 = solo consultar saldo) y `POST /api/:slug/redeem {code, rewardId}`. Los pases de Apple/Google muestran el saldo y la barra hacia el siguiente premio. Cambiar de tipo reinicia los saldos a 0; los bonos de cumpleaños y referidos solo aplican a sellos.

## Seguridad: registro de teléfonos existentes
`POST /api/:slug/register` con un teléfono ya registrado responde `{existing:true, message}` **sin datos del miembro ni código de tarjeta** (hallazgo FIR-2026-00002 de VDP.DO), y limita esas consultas a 5 por hora por IP y negocio. Para devolverle la tarjeta a un cliente, el personal usa el panel del negocio (botones "Copiar enlace Apple/Google", `GET /api/:slug/customers/:id/card`, solo admin).
