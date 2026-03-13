# 🌱 Mi Huerta — Guía de Clase: Fase 1
## Core & API Base — ES Modules (import / export)

> **Para el docente** · Clase en vivo · Duración: **2.5 – 3 horas**
> Todo el código usa **ES Modules nativos de Node.js** (`import` / `export`). Sin `require`. Sin `module.exports`.

---

## Agenda

| # | Tema | Tiempo |
|---|------|--------|
| 1 | ¿Qué construimos? (mostrar el dashboard) | 10 min |
| 2 | CommonJS vs ES Modules | 10 min |
| 3 | Setup del proyecto | 15 min |
| 4 | Conexión a MongoDB Atlas | 20 min |
| 5 | Modelos Mongoose: User + Huerta | 30 min |
| Pausa | — | 10 min |
| 6 | Utils: AppError + catchAsync | 15 min |
| 7 | Middlewares: Auth JWT + Error Handler | 15 min |
| 8 | Service + Controller + Rutas de Auth | 30 min |
| 9 | Pruebas en vivo con Thunder Client | 20 min |
| 10 | Cierre y tarea | 5 min |

---

## BLOQUE 1 — ¿Qué construimos? (10 min)

### Lo que dices en voz alta:

> *"Hoy construimos el backend de una plataforma real de gestión de huertas comunitarias. No es un tutorial. Es código que una empresa usaría. Y lo haremos con el estándar moderno de JavaScript — ES Modules."*

Muestra el dashboard y explica:
- **Dashboard** → métricas de huertas activas, cosechas, voluntarios
- **Cultivos** → Tomate Cherry en Fruición, Zanahoria en Crecimiento
- **Tareas** → Riego Diario asignado a Ana R., prioridad pendiente
- **Voluntarios** → quién trabaja en qué huerta
- **Donaciones** → Empresa X: Semillas de Maíz

---

## BLOQUE 2 — CommonJS vs ES Modules (10 min)

### Lo que dices en voz alta:

> *"Hay dos formas de importar código en Node.js. La vieja y la nueva. Hoy usamos la nueva."*

```js
// CommonJS (la vieja — todavía funciona, pero no es el estándar web)
const express = require('express')
module.exports = router

// ES Modules (el estándar moderno — mismo sistema que usa Angular)
import express from 'express'
export default router
```

> *"Angular usa ES Modules. El navegador usa ES Modules. Node.js los soporta de forma nativa. Usar la misma sintaxis en frontend y backend reduce la curva de aprendizaje."*

### Regla de oro con ESM en Node.js:

```js
// CORRECTO — siempre incluye la extension .js
import connectDB from './db/connection.js'

// ERROR — sin extension da error en ESM
import connectDB from './db/connection'
```

### Pregunta a los estudiantes:

> *"¿Qué diferencia hay entre `export default` y `export const`?"*

- `export default` → exporta una sola cosa principal por archivo
- `export const` → exporta cosas con nombre, pueden ser varias por archivo

---

## BLOQUE 3 — Setup del Proyecto (15 min)

```bash
mkdir mi-huerta && cd mi-huerta
mkdir backend && cd backend
npm init -y

mkdir -p src/{controllers,db,middleware,models,routes,services,utils,validations}
mkdir logs
```

### Activar ES Modules — la clave de todo:

```json
{
  "name": "mi-huerta-backend",
  "version": "1.0.0",
  "type": "module",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

> *"`type: module` le dice a Node.js que todos los .js de este proyecto usan ES Modules. Sin esta línea, Node asume CommonJS."*

### Instalar dependencias:

```bash
npm install express mongoose dotenv cors helmet morgan \
  compression express-mongo-sanitize express-rate-limit \
  express-validator bcryptjs jsonwebtoken winston

npm install --save-dev nodemon
```

### Qué hace cada dependencia — explícalo en voz alta mientras instala:

> *"Voy a explicar cada paquete. No instalen cosas que no entienden — cada línea tiene una razón de ser."*

---

#### PRODUCCIÓN — van al servidor

| Paquete | Para qué sirve | Analogía en clase |
|---------|---------------|-------------------|
| `express` | El framework que construye la API. Maneja rutas, peticiones y respuestas HTTP | Es el **esqueleto** de nuestro servidor |
| `mongoose` | Conecta Node.js con MongoDB y nos deja definir modelos con reglas y validaciones | Es el **traductor** entre tu código JS y MongoDB |
| `dotenv` | Lee el archivo `.env` y pone las variables en `process.env`. Nunca hardcodeas contraseñas | Es la **caja fuerte** de tus secretos |
| `cors` | Permite que Angular (en otro puerto) pueda hablar con nuestra API. Sin esto, el navegador bloquea la petición | Es el **portero** que decide quién puede entrar |
| `helmet` | Agrega automáticamente cabeceras HTTP de seguridad (bloquea clickjacking, XSS, etc.) | Es el **casco** de nuestra API |
| `morgan` | Registra en consola cada petición HTTP: método, ruta, código de respuesta, tiempo | Es el **vigilante** que anota cada visita |
| `compression` | Comprime las respuestas JSON con gzip antes de enviarlas. Hace la API más rápida | Es la **prensa** que achica los datos |
| `express-mongo-sanitize` | Elimina caracteres como `$` y `.` de los datos del usuario para prevenir inyección NoSQL | Es el **filtro** anti-ataques de MongoDB |
| `express-rate-limit` | Limita cuántas peticiones puede hacer una IP por minuto. Previene ataques de fuerza bruta | Es el **semáforo** que evita el spam |
| `express-validator` | Valida y sanitiza los datos que llegan del cliente (email válido, campo requerido, etc.) | Es el **revisor** de formularios |
| `bcryptjs` | Convierte un password en texto plano en un hash irreversible. Nunca guardamos passwords reales | Es la **trituradora** de contraseñas |
| `jsonwebtoken` | Crea y verifica tokens JWT para autenticación sin sesiones | Es el **carnet de identidad** digital de cada usuario |
| `winston` | Logger profesional: guarda logs en archivos, con niveles (info, warn, error) y formato bonito | Es la **bitácora** del capitán |

---

#### DESARROLLO — solo en tu máquina, no en producción

| Paquete | Para qué sirve |
|---------|---------------|
| `nodemon` | Vigila cambios en los archivos [.js](file:///home/luneska/Developer/mi-huerta/backend/src/app.js) y reinicia el servidor automáticamente al guardar. Sin esto, tendrías que matar y relanzar el servidor cada vez que cambias código |

> *"La diferencia entre `npm install` y `npm install --save-dev` es que las devDependencies NO se instalan en el servidor de producción. Nodemon no tiene sentido en producción — ahí el código no cambia."*

---

---

## BLOQUE 4 — MongoDB Atlas (20 min)

```bash
touch .env
```

```env
NODE_ENV=development
PORT=3000
MONGO_URI=mongodb+srv://USUARIO:PASSWORD@cluster0.xxxxx.mongodb.net/mi-huerta?retryWrites=true&w=majority
JWT_SECRET=miClaveSecretaMuyLarga2024!
JWT_EXPIRES_IN=7d
CORS_ORIGIN=http://localhost:4200
```

> **IMPORTANTE con ESM:** dotenv se importa así en [server.js](file:///home/luneska/Developer/mi-huerta/backend/src/server.js):
> `import 'dotenv/config'`  — NO uses `.config()` extra.

### Muestra en pantalla como obtener la URI en Atlas:
1. cloud.mongodb.com → Connect → Drivers
2. Copia la URI y reemplaza la contrasena

### [src/db/connection.js](file:///home/luneska/Developer/mi-huerta/backend/src/db/connection.js)

```js
import mongoose from 'mongoose'

const connectDB = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI)

    console.log(`✅ MongoDB conectado: ${conn.connection.host}`)

    mongoose.connection.on('disconnected', () => {
      console.warn('⚠️  MongoDB desconectado')
    })

  } catch (error) {
    console.error(`❌ Error: ${error.message}`)
    throw error
  }
}

export default connectDB
```

### Pregunta a los estudiantes:

> *"¿Por qué usamos async/await en lugar de .then().catch()?"*

**Respuesta:** El código se lee de arriba abajo, como si fuera síncrono. Mismo resultado, mejor legibilidad.

---

## BLOQUE 5 — Modelos Mongoose (30 min)

> *"El modelo es el contrato entre nuestra app y MongoDB."*

### 5A — [src/models/User.js](file:///home/luneska/Developer/mi-huerta/backend/src/models/User.js)

```js
import mongoose from 'mongoose'
import bcrypt from 'bcryptjs'

const userSchema = new mongoose.Schema(
  {
    nombre:   { type: String, required: [true, 'El nombre es obligatorio'], trim: true },
    apellido: { type: String, required: [true, 'El apellido es obligatorio'], trim: true },
    email: {
      type: String,
      required: [true, 'El email es obligatorio'],
      unique: true,
      lowercase: true,
      match: [/^\S+@\S+\.\S+$/, 'Ingresa un email valido'],
    },
    password: {
      type: String,
      required: [true, 'La contraseña es obligatoria'],
      minlength: 8,
      select: false,    // nunca regresa en queries
    },
    rol: {
      type: String,
      enum: ['admin', 'docente', 'voluntario', 'coordinador'],
      default: 'voluntario',
    },
    activo: { type: Boolean, default: true },
  },
  { timestamps: true, versionKey: false }
)

// Hook: se ejecuta ANTES de guardar → hashea el password
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next()
  const salt = await bcrypt.genSalt(12)
  this.password = await bcrypt.hash(this.password, salt)
  next()
})

// Metodo: compara password del login con el hash
userSchema.methods.compararPassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password)
}

const User = mongoose.model('User', userSchema)
export default User
```

---

### PAUSA DIDÁCTICA — El Hook `pre('save')` a fondo

> *"Antes de seguir, vamos a entender bien este bloque porque es uno de los más importantes del proyecto. Necesito que quede claro."*

#### ¿Qué es un Hook (Gancho) en Mongoose?

Un **hook** (también llamado **middleware de Mongoose**) es una función que se ejecuta **automáticamente** en momentos específicos del ciclo de vida de un documento. No tienes que llamarla tú — Mongoose la dispara solo.

Es exactamente igual a los eventos del ciclo de vida de Angular (`ngOnInit`, `ngOnDestroy`), pero para documentos de MongoDB.

```
Momento del hook:              Lo que Mongoose hace:

userSchema.pre('save', fn)  → justo ANTES de guardar en DB
userSchema.post('save', fn) → justo DESPUÉS de guardar en DB
userSchema.pre('find', fn)  → justo ANTES de hacer una consulta
```

---

#### Analicemos el hook línea por línea

```js
userSchema.pre('save', async function (next) {
```
- `pre` significa **antes de** (pre = previo)
- `'save'` es el evento: justo antes de que Mongoose guarde el documento
- `function (next)` — OJO: usamos `function` común, NO arrow function `=>`
  - ¿Por qué? Porque necesitamos `this`, y las arrow functions no tienen su propio `this`
  - Aquí `this` = el documento que se está guardando (el usuario)
- `next` = función que le dice a Mongoose "ya terminé, puedes seguir"

```js
  if (!this.isModified('password')) return next()
```
- `this` es el usuario que se está guardando
- `isModified('password')` pregunta: ¿el campo `password` cambió en esta operación?
- Si **no cambió** (el usuario solo editó su nombre, por ejemplo), saltamos el hash y llamamos `next()` para continuar
- Si **sí cambió** (registro nuevo o cambio de contraseña), seguimos ejecutando el hook

> *"Sin esta línea, cada vez que alguien actualice su nombre, Mongoose re-hashearía el hash anterior. Quedaría un hash de un hash — inútil. Nadie podría volver a iniciar sesión."*

```js
  const salt = await bcrypt.genSalt(12)
```
- Un **salt** es un texto aleatorio que bcrypt agrega al password antes de hashearlo
- El `12` es el **número de rondas** de encriptación (cost factor)
- Más rondas = más seguro, pero más lento. 12 es el estándar de producción
- Cada vez que se llama, genera un salt diferente → dos usuarios con el mismo password tendrán hashes distintos

```js
  this.password = await bcrypt.hash(this.password, salt)
```
- `bcrypt.hash(texto, salt)` genera el hash del password mezclado con el salt
- Sobreescribimos `this.password` con el hash
- Lo que se guarda en MongoDB ya NO es la contraseña real: es algo como `$2a$12$xkQo3eaBC...`

```js
  next()
```
- Le decimos a Mongoose que el hook terminó y puede proceder a guardar
- Sin `next()`, el guardado se congela para siempre

---

#### Visualización completa del flujo:

```
Usuario se registra con password: "Password123"
                │
                ▼
        User.create({ ...datos })
                │
                ▼
    Mongoose intercepta → dispara pre('save')
                │
                ▼
    isModified('password')? → Sí → continúa
                │
                ▼
    bcrypt.genSalt(12)  → genera salt aleatorio: "$2a$12$xkQo3e..."
                │
                ▼
    bcrypt.hash("Password123", salt) → "$2a$12$xkQo3eaBCdef..."
                │
                ▼
    this.password = "$2a$12$xkQo3eaBCdef..."  (sobreescrito)
                │
                ▼
              next()
                │
                ▼
    MongoDB guarda: { password: "$2a$12$xkQo3eaBCdef..." }
                │
                ▼
    Nadie (ni los administradores de la DB) conoce la contraseña real
```

---

#### ¿Y el método [compararPassword](file:///home/luneska/Developer/mi-huerta/backend/src/models/User.js#57-61)?

```js
userSchema.methods.compararPassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password)
}
```

- `schema.methods.X` agrega un método que todos los documentos User tendrán disponible
- En el login, el usuario escribe `"Password123"` en texto plano
- No podemos desencriptar el hash (bcrypt es **irreversible**)
- `bcrypt.compare()` re-hashea el texto plano con el mismo salt del hash guardado y compara
- Retorna `true` si coinciden, `false` si no
- Se usa así en el service de login:

```js
const usuario = await User.findOne({ email }).select('+password')
//                                             ↑ trae el password (select:false)

await usuario.compararPassword('Password123')  // → true o false
```

> *"Esta es la magia de bcrypt: nunca necesitas la contraseña real para verificarla. Eso significa que aunque hackeen tu base de datos, los usuarios siguen seguros."*

---

### Otros conceptos clave del schema:

| Concepto | Qué dices |
|----------|-----------|
| `select: false` | *"El password NUNCA viene en ninguna query. Si haces `User.findById(id)`, el password no aparece. Tienes que pedirlo explícitamente con `.select('+password')` — eso solo lo hacemos en el login."* |
| `timestamps: true` | *"Mongoose agrega automáticamente `createdAt` y `updatedAt` en cada documento. Gratis, sin código extra."* |
| `versionKey: false` | *"Por defecto Mongoose agrega un campo `__v` (versión del documento). Lo desactivamos — no lo necesitamos y ensúcia la respuesta."* |
| `enum` | *"Limita los valores posibles. Si alguien manda `rol: 'hacker'`, Mongoose lanza un error de validación automáticamente."* |

---

### 5B — [src/models/Huerta.js](file:///home/luneska/Developer/mi-huerta/backend/src/models/Huerta.js)

```js
import mongoose from 'mongoose'

const huertaSchema = new mongoose.Schema(
  {
    nombre:      { type: String, required: [true, 'El nombre es obligatorio'], trim: true },
    descripcion: { type: String, trim: true },
    ubicacion: {
      direccion: { type: String, required: true },
      ciudad:    { type: String, required: true },
      coordenadas: {
        latitud:  { type: Number, default: null },
        longitud: { type: Number, default: null },
      },
    },
    responsable: {
      type: mongoose.Schema.Types.ObjectId,   // referencia a User
      ref: 'User',
      required: true,
    },
    voluntarios: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
    estado: {
      type: String,
      enum: ['activa', 'inactiva', 'en_preparacion'],
      default: 'activa',
    },
    areaM2: { type: Number, default: 0 },
  },
  {
    timestamps: true,
    versionKey: false,
    toJSON: { virtuals: true },
  }
)

// Virtual: no se guarda en DB, se calcula cuando se pide
huertaSchema.virtual('totalVoluntarios').get(function () {
  return this.voluntarios?.length ?? 0
})

const Huerta = mongoose.model('Huerta', huertaSchema)
export default Huerta
```

### Muestra populate en vivo:

```js
// Sin populate → { responsable: "65abc123ef..." }
// Con populate  → { responsable: { nombre: "Monica", email: "..." } }

await Huerta.findById(id).populate('responsable', 'nombre email')
```

> *"populate() es como un JOIN de SQL pero en MongoDB. Mongoose resuelve la referencia y trae el documento completo."*

---

### PAUSA (10 min)

---

## BLOQUE 6 — Utils (15 min)

### [src/utils/appError.js](file:///home/luneska/Developer/mi-huerta/backend/src/utils/appError.js)

```js
export class AppError extends Error {
  constructor(message, statusCode) {
    super(message)
    this.statusCode = statusCode
    this.isOperational = true
    Error.captureStackTrace(this, this.constructor)
  }
}
```

> *"Cuando algo sale mal en un service, lanzamos `throw new AppError('mensaje', 404)`. Express lo captura automaticamente."*

---

### [src/utils/catchAsync.js](file:///home/luneska/Developer/mi-huerta/backend/src/utils/catchAsync.js)

```js
export const catchAsync = (fn) => {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next)
  }
}
```

### El problema que resuelve (escribe esto en pantalla):

```js
// SIN catchAsync — try/catch repetido en CADA controller
export const listar = async (req, res, next) => {
  try {
    const huertas = await Huerta.find()
    res.json({ data: huertas })
  } catch (err) {
    next(err)   // repetido en cada funcion...
  }
}

// CON catchAsync — limpio, DRY, profesional
export const listar = catchAsync(async (req, res) => {
  const huertas = await Huerta.find()
  res.json({ data: huertas })
  // si falla, catchAsync lo manda a next(err) automaticamente
})
```

### Pregunta a los estudiantes:

> *"¿Que es DRY? ¿Por que catchAsync aplica ese principio?"*

**Respuesta:** DRY = Don't Repeat Yourself. En lugar de copiar y pegar try/catch en 20 controllers, lo escribimos una vez.

---

## BLOQUE 7 — Middlewares (15 min)

### [src/middleware/errorHandler.js](file:///home/luneska/Developer/mi-huerta/backend/src/middleware/errorHandler.js)

```js
import { AppError } from '../utils/appError.js'

export const notFound = (req, res, next) => {
  next(new AppError(`Ruta no encontrada: ${req.originalUrl}`, 404))
}

export const errorHandler = (err, req, res, next) => {
  let statusCode = err.statusCode || 500
  let message    = err.message

  if (err.name === 'CastError') {
    statusCode = 400
    message = `ID invalido: ${err.value}`
  }

  if (err.code === 11000) {
    statusCode = 409
    const campo = Object.keys(err.keyValue)[0]
    message = `El ${campo} ya esta registrado`
  }

  if (err.name === 'ValidationError') {
    statusCode = 400
    message = Object.values(err.errors).map(e => e.message).join('. ')
  }

  res.status(statusCode).json({
    success: false,
    message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
  })
}
```

> *"CUATRO parametros en la firma = Express sabe que es un error handler. Con 3 parametros es un middleware normal."*

---

### [src/middleware/auth.middleware.js](file:///home/luneska/Developer/mi-huerta/backend/src/middleware/auth.middleware.js)

```js
import jwt from 'jsonwebtoken'
import User from '../models/User.js'
import { AppError } from '../utils/appError.js'
import { catchAsync } from '../utils/catchAsync.js'

export const proteger = catchAsync(async (req, res, next) => {
  // 1. Extraer token del header
  const { authorization } = req.headers
  if (!authorization?.startsWith('Bearer ')) {
    throw new AppError('No autenticado. Inicia sesion.', 401)
  }

  const token = authorization.split(' ')[1]

  // 2. Verificar que el token es valido
  let decoded
  try {
    decoded = jwt.verify(token, process.env.JWT_SECRET)
  } catch (err) {
    const msg = err.name === 'TokenExpiredError'
      ? 'Sesion expirada. Inicia sesion de nuevo.'
      : 'Token invalido.'
    throw new AppError(msg, 401)
  }

  // 3. Verificar que el usuario existe
  const usuario = await User.findById(decoded.id)
  if (!usuario || !usuario.activo) {
    throw new AppError('Usuario no valido.', 401)
  }

  // 4. Inyectar el usuario en la request
  req.user = { id: usuario._id, email: usuario.email, rol: usuario.rol }
  next()
})

export const restringirA = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.rol)) {
    return next(new AppError(`Acceso denegado. Se requiere: ${roles.join(' o ')}`, 403))
  }
  next()
}
```

### Diagrama del flujo JWT (dibuja en pizarra):

```
Cliente: Authorization: Bearer eyJhbGci...

Middleware proteger:
  1. Extrae el token
  2. jwt.verify() → { id: "65abc...", exp: ... }
  3. User.findById("65abc...") → { nombre: "Monica", rol: "docente" }
  4. req.user = { id, email, rol }
  5. next() → sigue al controller
```

---

## BLOQUE 8 — Service + Controller + Rutas Auth (30 min)

> *"Ahora ensamblamos todo. Van a ver claramente la separacion de capas."*

### [src/services/auth.service.js](file:///home/luneska/Developer/mi-huerta/backend/src/services/auth.service.js)

```js
import jwt from 'jsonwebtoken'
import User from '../models/User.js'
import { AppError } from '../utils/appError.js'

const generarToken = (userId) =>
  jwt.sign({ id: userId }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN || '7d',
  })

export const registrar = async ({ nombre, apellido, email, password, rol }) => {
  const existe = await User.findOne({ email })
  if (existe) throw new AppError('Este email ya esta registrado.', 409)

  const usuario = await User.create({ nombre, apellido, email, password, rol })
  const token = generarToken(usuario._id)

  return {
    token,
    usuario: { id: usuario._id, nombre: usuario.nombre, email: usuario.email, rol: usuario.rol }
  }
}

export const login = async ({ email, password }) => {
  const usuario = await User.findOne({ email }).select('+password')

  if (!usuario || !(await usuario.compararPassword(password))) {
    throw new AppError('Email o contraseña incorrectos.', 401)
  }

  const token = generarToken(usuario._id)
  return {
    token,
    usuario: { id: usuario._id, nombre: usuario.nombre, email: usuario.email, rol: usuario.rol }
  }
}
```

---

### [src/controllers/auth.controller.js](file:///home/luneska/Developer/mi-huerta/backend/src/controllers/auth.controller.js)

```js
import * as authService from '../services/auth.service.js'
import { catchAsync } from '../utils/catchAsync.js'

export const registro = catchAsync(async (req, res) => {
  const resultado = await authService.registrar(req.body)
  res.status(201).json({ success: true, data: resultado })
})

export const login = catchAsync(async (req, res) => {
  const resultado = await authService.login(req.body)
  res.status(200).json({ success: true, data: resultado })
})
```

> *"¿Ven que limpio quedo el controller? No sabe nada de MongoDB. Solo recibe, delega, responde."*

---

### [src/routes/auth.routes.js](file:///home/luneska/Developer/mi-huerta/backend/src/routes/auth.routes.js)

```js
import { Router } from 'express'
import * as authController from '../controllers/auth.controller.js'
import { proteger } from '../middleware/auth.middleware.js'

const router = Router()

router.post('/registro', authController.registro)
router.post('/login',    authController.login)
router.get('/perfil',    proteger, authController.perfil)

export default router
```

---

### [src/routes/index.js](file:///home/luneska/Developer/mi-huerta/backend/src/routes/index.js)

```js
import { Router } from 'express'
import authRoutes from './auth.routes.js'

const router = Router()

router.use('/auth', authRoutes)
// (huertas, cultivos, tareas se agregan aqui en siguientes clases)

export default router
```

---

### [src/app.js](file:///home/luneska/Developer/mi-huerta/backend/src/app.js)

```js
import express from 'express'
import cors    from 'cors'
import helmet  from 'helmet'
import morgan  from 'morgan'

import routes from './routes/index.js'
import { errorHandler, notFound } from './middleware/errorHandler.js'

const app = express()

app.use(helmet())
app.use(cors({ origin: process.env.CORS_ORIGIN }))
app.use(express.json())
app.use(morgan('dev'))

app.get('/health', (_req, res) => {
  res.json({ success: true, message: '🌱 Mi Huerta API activa' })
})

app.use('/api/v1', routes)

app.use(notFound)
app.use(errorHandler)

export default app
```

---

### [src/server.js](file:///home/luneska/Developer/mi-huerta/backend/src/server.js)

```js
import 'dotenv/config'           // <- asi se carga dotenv con ES Modules
import app from './app.js'
import connectDB from './db/connection.js'

const PORT = process.env.PORT || 3000

const start = async () => {
  await connectDB()
  app.listen(PORT, () => {
    console.log(`🌱 Servidor en http://localhost:${PORT}`)
    console.log(`📌 Entorno: ${process.env.NODE_ENV}`)
  })
}

start()
```

### Levanta el servidor:

```bash
npm run dev
```

Salida esperada:
```
✅ MongoDB conectado: cluster0.xxxxx.mongodb.net
🌱 Servidor en http://localhost:3000
📌 Entorno: development
```

---

## BLOQUE 9 — Pruebas en Vivo con Thunder Client (20 min)

### Test 1 — Health Check

```http
GET http://localhost:3000/health
```
✅ 200 → `{ "success": true, "message": "🌱 Mi Huerta API activa" }`

---

### Test 2 — Registrar usuario

```http
POST http://localhost:3000/api/v1/auth/registro
Content-Type: application/json

{
  "nombre": "Monica",
  "apellido": "Garcia",
  "email": "monica@huerta.com",
  "password": "Password123",
  "rol": "docente"
}
```
✅ 201 → recibe `token` y datos del usuario

---

### Test 3 — Login

```http
POST http://localhost:3000/api/v1/auth/login
Content-Type: application/json

{
  "email": "monica@huerta.com",
  "password": "Password123"
}
```
✅ 200 → token JWT

> Guarden este token. En las siguientes pruebas lo usan como `Authorization: Bearer <token>`

---

### Test 4 — Email duplicado (caso de error)

```http
POST http://localhost:3000/api/v1/auth/registro
Content-Type: application/json

{
  "nombre": "Otro",
  "email": "monica@huerta.com",
  "password": "Password123"
}
```
✅ 409 → `{ "success": false, "message": "El email ya esta registrado" }`

---

### Test 5 — Ruta inexistente

```http
GET http://localhost:3000/api/v1/algo-inventado
```
✅ 404 → `{ "success": false, "message": "Ruta no encontrada: /api/v1/algo-inventado" }`

---

## Errores Comunes con ES Modules

| Error | Solucion |
|-------|---------|
| `Cannot use import statement` | Falta `"type": "module"` en package.json |
| `Must use import to load ES Module` | Estas usando `require()` en un proyecto ESM. Cambialo por `import` |
| `ERR_MODULE_NOT_FOUND: './connection'` | Falta el [.js](file:///home/luneska/Developer/mi-huerta/backend/src/app.js) → escribe `'./connection.js'` |
| `__dirname is not defined` | En ESM no existe. Usa: `import { fileURLToPath } from 'url'` |
| `dotenv is not defined` | Usa `import 'dotenv/config'` en vez de `require('dotenv').config()` |
| `MongoNetworkError` | URI de Atlas incorrecta o IP bloqueada en Network Access |
| `password` viene en la respuesta | Falta `select: false` en el schema del User |

---

## BLOQUE 10 — Cierre (5 min)

### Lo que construimos hoy:

```
✅ Proyecto Node.js con ES Modules nativos ("type": "module")
✅ Conexion a MongoDB Atlas con Mongoose
✅ Modelo User — hash de contrasena, roles, select: false
✅ Modelo Huerta — referencias (ObjectId), populate, virtuals
✅ AppError — errores con codigo HTTP personalizado
✅ catchAsync — nunca mas try/catch en controllers
✅ Error Handler global — CastError, duplicados, validaciones
✅ Auth Middleware JWT — proteger + restringirA por rol
✅ Auth API: POST /registro, POST /login
✅ Arquitectura en capas: Routes -> Controller -> Service -> Model
```

### Proxima clase (Angular):

```
Frontend: ng new frontend --standalone --routing --style=scss
HttpClient + Interceptor de JWT automatico
Guards de rutas protegidas
Componentes del Dashboard
Docker Compose full stack (backend + frontend)
```

---

## Tarea para los Estudiantes

1. Agrega el modelo `Cultivo` siguiendo el patron de [Huerta](file:///home/luneska/Developer/mi-huerta/backend/src/services/tarea.service.js#4-23)
2. Crea [src/services/huerta.service.js](file:///home/luneska/Developer/mi-huerta/backend/src/services/huerta.service.js) con funciones [crear](file:///home/luneska/Developer/mi-huerta/backend/src/services/tarea.service.js#34-37) y [obtenerTodas](file:///home/luneska/Developer/mi-huerta/backend/src/services/huerta.service.js#4-25)
3. Crea [src/controllers/huerta.controller.js](file:///home/luneska/Developer/mi-huerta/backend/src/controllers/huerta.controller.js) usando [catchAsync](file:///home/luneska/Developer/mi-huerta/backend/src/utils/catchAsync.js#1-6)
4. Crea [src/routes/huerta.routes.js](file:///home/luneska/Developer/mi-huerta/backend/src/routes/huerta.routes.js) y montalo en [index.js](file:///home/luneska/Developer/mi-huerta/backend/src/routes/index.js)
5. Prueba con Thunder Client: crear una huerta autenticado con el token del login

---

## Orden de creacion de archivos hoy

```
1.  .env
2.  package.json  ← agregar "type": "module"
3.  src/utils/appError.js
4.  src/utils/catchAsync.js
5.  src/db/connection.js
6.  src/models/User.js
7.  src/models/Huerta.js
8.  src/middleware/errorHandler.js
9.  src/middleware/auth.middleware.js
10. src/services/auth.service.js
11. src/controllers/auth.controller.js
12. src/routes/auth.routes.js
13. src/routes/index.js
14. src/app.js
15. src/server.js   <- siempre el ultimo
```

---

*Huertas Comunitarias - Fase 1 - ES Modules - 2024*
