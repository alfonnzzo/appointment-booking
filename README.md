# Sistema de turnos para negocios locales

Reserva de turnos online (peluquería, consultorio, gimnasio, etc.) con panel de administración para el dueño del negocio.

- Cliente: elige un servicio, ve los horarios realmente libres ese día y reserva con nombre y teléfono.
- Dueño del negocio: inicia sesión, ve los turnos, los confirma o cancela.

## Stack

- Backend: Node.js, Express, Sequelize, JWT, Express Validator.
- Base de datos: MySQL.
- Frontend: React, TypeScript, Tailwind CSS v4, React Router.

## Correr en local

Hace falta tener Node.js y MySQL instalados. Primero se crea una base de datos vacía en MySQL.

Después se prepara el backend:

```bash
cd server
cp .env.example .env
npm install
```

En el archivo `.env` se completan `DB_NAME`, `DB_USER`, `DB_PASSWORD` y `DB_HOST` con los datos de la base, y `JWT_SECRET` con un valor propio. También se completan `ADMIN_USERNAME` y `ADMIN_PASSWORD`, que son los datos de ingreso al panel.

El comando `seed` crea las tablas, los servicios de ejemplo y el usuario administrador. Si las tablas ya existen, las borra y las vuelve a crear.

```bash
npm run seed
npm run dev
```

La API queda en http://localhost:3000.

El frontend se inicia en otra terminal:

```bash
cd client
npm install
npm run dev
```

La página queda en http://localhost:5173. El frontend reenvía `/api` al backend en el puerto 3000 (ver `client/vite.config.ts`).

## Qué le falta para ser un producto

- El horario de atención es un archivo fijo (`server/src/constants/horarios.js`). Falta poder editarlo desde el panel.
- No envía email ni WhatsApp de confirmación al cliente. La confirmación se ve dentro del panel.
- Funciona para un solo negocio y un solo usuario administrador.
