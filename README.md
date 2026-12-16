# TP 14 - Reservas con autenticación y sesiones

Aplicación web y API REST para administrar reservas de salas. Continúa el TP 13 e incorpora registro de usuarios, autenticación, inicio/cierre de sesión, persistencia de sesiones en MongoDB y protección de las operaciones de escritura.

## 1. Tecnologías

- Node.js `>= 20.19.0`
- Express 5 (servidor web y API)
- EJS + `express-ejs-layouts` (vistas)
- MongoDB Atlas + Mongoose (persistencia)
- `bcryptjs` (hash/verificación de contraseñas)
- `express-session` + `connect-mongo` (sesiones persistidas en MongoDB)
- Morgan (logs HTTP)
- ESLint + Prettier (calidad/formato)

## 2. Funcionalidades

### Reservas

- Listar/consultar detalle de reservas.
- Crear, editar, eliminar y cambiar estado (parcial).
- Búsqueda por fragmento de estudiante (`q`), filtro por sala, orden y paginación.
- Validación de datos antes de guardar.

Campos: `estudiante`, `email`, `sala`, `fecha`, `turno`, `personas`, `estado`.

- Salas: `Sala Norte`, `Sala Sur`, `Sala Multimedia`.
- Turnos: `Mañana`, `Tarde`, `Noche`.
- Estados: `Pendiente`, `Confirmada`, `Rechazada`.
- Personas: entero entre 1 y 6.
- El alta asigna estado inicial `Pendiente` (middleware).

### Usuarios y autenticación

- Registro con email único (normalizado: trim + minúsculas).
- Contraseña: mínimo 12 caracteres y máximo 72 bytes (se rechaza si bcrypt la truncaría).
- Se guarda **solo** el hash (`bcryptjs`, costo 12); nunca la contraseña en texto plano.
- Login con `bcrypt.compare`.
- Registro **no** inicia sesión automáticamente.
- La respuesta pública del usuario contiene solo `id` y `email`.

### Sesiones y protección

- Cookie de sesión: `reservas.sid`.
- Sesiones en colección `sesiones` de MongoDB (store `connect-mongo` usando el cliente de la conexión Mongoose).
- Cookie `HttpOnly`, `SameSite=Lax`, `Path=/`, `maxAge` 1 hora. `Secure` solo en `NODE_ENV=production`.
- Al iniciar sesión se regenera la sesión (`req.session.regenerate`) y se guarda antes de responder.
- Al salir se destruye la sesión y se limpia la cookie.
- **Consultas públicas** (lectura de reservas). **Escrituras protegidas** (requieren sesión).

## 3. Requisitos previos

- Node.js `20.19.0` o superior y npm.
- Cuenta/cluster de MongoDB Atlas activo.
- IP autorizada en Atlas (Network Access) y usuario con permisos sobre la base.

## 4. Instalación

```bash
npm ci
```

## 5. Configuración del entorno

Crear `.env` en la raíz tomando como referencia `.env.example`:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u14?retryWrites=true&w=majority
SESSION_SECRET=
```

- `PORT`: puerto local (por defecto 3000).
- `NODE_ENV`: `development` para pruebas locales por HTTP.
- `MONGODB_URI`: URI de Atlas. Base de esta unidad: `reservas_salas_u14` (no reutilizar la base de la U13).
- `SESSION_SECRET`: secreto aleatorio de al menos 32 caracteres, estable entre reinicios.

Generar un secreto:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

**Importante:** no subir `.env`, credenciales, secretos, cookies ni hashes. El repo debe incluir solo `.env.example`.

La app conecta Mongoose antes de escuchar y prepara el índice de `Usuario` con `Usuario.init()`.

## 6. Ejecución

```bash
npm start
```

Carga `.env` (`node --env-file-if-exists=.env src/index.js`) y queda disponible en `http://localhost:3000` (o el puerto configurado).

Comprobar conexión:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

Detener: `Ctrl + C`.

## 7. Estructura relevante

```text
src/
  app.js                    # composición de la app, middlewares, rutas, 404/errores
  index.js                  # arranque: config, conexión DB, Usuario.init(), listen
  config/
    base-datos.js           # conectar/desconectar Mongoose
    entorno.js              # lectura/validación PORT y MONGODB_URI
    sesion.js               # express-session + connect-mongo + compartirUsuario
  controladores/
    auth.js                 # registro/login/logout/sesión (web y API)
    reservas.js             # coordinación reservas (web y API)
  middleware/
    autenticacion.js        # exigirSesion (303 web / 401 API)
    cambios-reservas.js     # validación PUT/PATCH
    errores.js              # manejador central de errores
    reservas.js             # validación alta/edición web
    solicitudes.js          # id de solicitud y duración
  modelos/
    usuario.js              # esquema Usuario (email único, claveHash select:false)
    reserva.js              # esquema Reserva
  rutas/
    auth.js                 # /auth y /api/auth
    reservas.js             # /reservas (web)
    reservas-api.js         # /api/reservas (API)
  servicios/
    usuarios.js             # registrar/autenticar (bcrypt)
    reservas-mongo.js       # CRUD + buscar/consultar
    criterios-reservas.js   # validación de criterios de consulta
views/                      # EJS (layouts, partials, auth, reservas)
public/                     # css/js/img estáticos
scripts/                    # utilidades de comprobación
```

> Nota: quedan archivos heredados de unidades anteriores (`src/archivos.js`, `src/configuracion.js`, `src/servicios/reservas.js`, `datos/reservas.json`) que no intervienen en la ejecución actual.

## 8. Rutas web

| Método | Ruta                     | Acceso  | Función                       |
| ------ | ------------------------ | ------- | ----------------------------- |
| GET    | `/`                      | Público | Inicio                        |
| GET    | `/estado`                | Público | Estado del servicio           |
| GET    | `/auth/registro`         | Público | Formulario de registro        |
| POST   | `/auth/registro`         | Público | Crear cuenta                  |
| GET    | `/auth/login`            | Público | Formulario de login           |
| POST   | `/auth/login`            | Público | Iniciar sesión                |
| POST   | `/auth/salir`            | Sesión  | Cerrar sesión                 |
| GET    | `/reservas`              | Público | Listar/buscar/filtrar/paginar |
| GET    | `/reservas/:id`          | Público | Detalle                       |
| GET    | `/reservas/nueva`        | Sesión  | Formulario de alta            |
| POST   | `/reservas`              | Sesión  | Crear                         |
| GET    | `/reservas/:id/editar`   | Sesión  | Formulario edición            |
| POST   | `/reservas/:id/editar`   | Sesión  | Guardar edición               |
| GET    | `/reservas/:id/estado`   | Sesión  | Formulario cambio de estado   |
| POST   | `/reservas/:id/estado`   | Sesión  | Guardar estado                |
| GET    | `/reservas/:id/eliminar` | Sesión  | Confirmación de eliminación   |
| POST   | `/reservas/:id/eliminar` | Sesión  | Eliminar (confirmación)       |

Sin sesión en una escritura/formulario protegido: redirección **303** a `/auth/login` (no reenvía automáticamente la operación).

## 9. API REST (`/api`)

### Autenticación

| Método | Ruta                 | Acceso  | Respuesta                              |
| ------ | -------------------- | ------- | -------------------------------------- |
| POST   | `/api/auth/registro` | Público | `201` + usuario público                |
| POST   | `/api/auth/login`    | Público | `200` + usuario público (setea cookie) |
| GET    | `/api/auth/sesion`   | Sesión  | `200` con usuario / `401` sin sesión   |
| POST   | `/api/auth/salir`    | Sesión  | `204` y elimina cookie                 |

Body (registro/login):

```json
{ "email": "estudiante@example.com", "clave": "Aula-14-clave-demo" }
```

### Reservas

| Método | Ruta                      | Acceso  | Función                                                  |
| ------ | ------------------------- | ------- | -------------------------------------------------------- |
| GET    | `/api/reservas`           | Público | Listado (admite `sala`, `orden`)                         |
| GET    | `/api/reservas/consultar` | Público | Búsqueda paginada (`q`,`sala`,`orden`,`pagina`,`limite`) |
| GET    | `/api/reservas/:id`       | Público | Detalle                                                  |
| POST   | `/api/reservas`           | Sesión  | Crear (`201`)                                            |
| PUT    | `/api/reservas/:id`       | Sesión  | Reemplazo completo                                       |
| PATCH  | `/api/reservas/:id`       | Sesión  | Cambio parcial (`personas`/`estado`)                     |
| DELETE | `/api/reservas/:id`       | Sesión  | Eliminar (`204`)                                         |

Notas:

- `/api/reservas` devuelve un arreglo (filtro/orden simple). `/api/reservas/consultar` devuelve el objeto paginado `{ datos, pagina, limite, total, paginas }`.
- Sin cookie válida en escrituras API: **401** JSON (no modifica datos).
- `orden`: `estudiante`, `personas-asc`, `personas-desc`.

Ejemplo consulta:

```text
GET /api/reservas/consultar?q=ana&sala=Sala%20Norte&orden=personas-asc&pagina=1&limite=2
```

## 10. Pruebas rápidas (Postman)

Colección sugerida: **TP 14 - Reservas con sesiones** (base `http://localhost:3000`). Usar cookie de sesión (sin Bearer).

1. `POST /api/auth/registro` -> `201` (repetir mismo email -> `409`).
2. `POST /api/auth/login` -> `200` y cookie `reservas.sid`.
3. `GET /api/auth/sesion` -> `200` con `id,email` (sin `clave`/`claveHash`).
4. `POST /api/reservas` -> `201` (guardar id).
5. `GET/PUT/PATCH/DELETE /api/reservas/:id` con sesión -> OK.
6. `POST /api/auth/salir` -> `204`; luego `/api/auth/sesion` -> `401` y escrituras -> `401` sin modificar datos.
7. Repetir login y probar `400` (datos inválidos) / `404` (id válido inexistente).

> Postman y el navegador manejan cookies por separado.

### Resultado observado con Postman / Newman

Colección ejecutada con el runtime de Postman (Newman 6.2.3) contra `http://localhost:3000`, con el servidor iniciado mediante `npm start` y MongoDB conectado:

- **16 solicitudes, 21 aserciones, 0 fallos.**
- Registro `201`; repetir el mismo email `409`.
- Login `200`; `GET /api/auth/sesion` con cookie `200` y sin `clave`/`claveHash`.
- Crear reserva `201`; `GET`, `PATCH` y consulta paginada `200`.
- Logout `204`; la sesión queda invalidada (`401`) y las escrituras sin sesión devuelven `401`.
- Tras nuevo login: datos inválidos `400`, id inexistente `404`.
- Eliminación `204` y la consulta posterior del mismo id `404`.

## 11. Pruebas desde navegador

1. Registrar en `/auth/registro` (confirma cuenta, **no** inicia sesión).
2. Login en `/auth/login` (encabezado muestra email y botón salir).
3. Crear/editar/cambiar estado/ver/eliminar una reserva.
4. Sin sesión, acceder a formularios/escrituras -> redirige 303 a login y no modifica datos.
5. Cerrar sesión y verificar que desaparecen acciones protegidas.
6. Reiniciar Node con el mismo `SESSION_SECRET` y misma base: sesión no vencida sigue vigente; tras logout queda invalidada.

### Resultado observado en el navegador

Flujo ejecutado en el navegador integrado contra el mismo servidor local:

- `/auth/registro`: alta confirmada con “Cuenta creada”; **no** inició sesión (el encabezado seguía mostrando “Iniciar sesión”).
- `/auth/login`: ingreso correcto; redirect a `/reservas` y el encabezado mostró `Sesión: <email>` y “Cerrar sesión”.
- `/reservas/nueva`: se creó una reserva con todos los campos (incluido `estado=Pendiente`) y se volvió al listado.
- Detalle: se verificaron estudiante, email, sala, fecha, turno, personas y estado.
- Edición: se modificaron los datos y el detalle reflejó los cambios.
- Cambio de estado: se pasó a `Rechazada` y el detalle reflejó el nuevo valor.
- Eliminación: la confirmación quitó la reserva del listado; al abrir su detalle se mostró “Reserva no encontrada”.
- Cierre de sesión: redirect a `/auth/login`; desaparecieron el email y “Cerrar sesión”.
- Sin sesión, `/reservas/nueva` redirigió con **303** a `/auth/login` (confirmado en la pestaña de red).

## 12. Seguridad y entrega

- No subir `.env`, secretos, URI con credenciales, contraseñas reales, cookies ni hashes.
- Mantener `.env.example` con marcadores.
- Datos ficticios en evidencias.
- No incluir `node_modules`. Conservar `package.json` y `package-lock.json`.
- Entregar URL del repositorio con fuentes, vistas, configuración de ejemplo y este README.

## 13. Alcance

Implementa registro, autenticación, sesiones persistidas y protección de escrituras (web + API). Las consultas de reservas siguen públicas. Fuera de alcance: roles/permisos por propietario, JWT, recuperación de contraseña, cierre de todas las sesiones, CSRF y rate limiting.
