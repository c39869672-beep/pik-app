# Backend Server

Pik Backend API built with Node.js, Express, and PostgreSQL.

## Setup

```bash
npm install
```

## Environment Variables

Create `.env` file:

```
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/pik_db

# JWT
JWT_SECRET=your-super-secret-key-change-this
JWT_EXPIRES_IN=7d

# Redis
REDIS_URL=redis://localhost:6379

# API
API_URL=http://localhost:3000
FRONTEND_URL=http://localhost:3001

# Files
MAX_FILE_SIZE=52428800
```

## Database Setup

```bash
# Run migrations
npm run db:migrate

# Seed data (optional)
npm run db:seed

# Open Prisma Studio
npm run db:studio
```

## Development

```bash
npm run dev
```

Server runs on `http://localhost:3000`

## Production Build

```bash
npm run build
npm start
```

## API Endpoints

### Authentication
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `POST /api/v1/auth/refresh`

### Users
- `GET /api/v1/users/me`
- `PUT /api/v1/users/me`
- `GET /api/v1/users/:id`
- `POST /api/v1/users/avatar`

### Messages
- `GET /api/v1/messages/:chatId`
- `POST /api/v1/messages`
- `PUT /api/v1/messages/:id`
- `DELETE /api/v1/messages/:id`
- `POST /api/v1/messages/:id/read`
- `POST /api/v1/messages/:id/react`

### Chats
- `GET /api/v1/chats`
- `POST /api/v1/chats`
- `GET /api/v1/chats/:id`
- `DELETE /api/v1/chats/:id`

### Files
- `POST /api/v1/files/upload`
- `GET /api/v1/files/:id`
- `DELETE /api/v1/files/:id`

### Contacts
- `GET /api/v1/contacts`
- `POST /api/v1/contacts`
- `DELETE /api/v1/contacts/:id`

### Notifications
- `GET /api/v1/notifications`
- `POST /api/v1/notifications/:id/read`
