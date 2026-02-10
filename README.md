# Fullstack App

A full-stack application with React, Express, and PostgreSQL.

## Project Structure

```
fullstack-app/
├── client/          # React + Vite + TypeScript (port 5173)
├── server/          # Express + TypeScript (port 3001)
│   ├── src/
│   │   ├── index.ts # Express server with example routes
│   │   └── db.ts    # PostgreSQL connection pool
│   ├── init.sql     # Database setup script
│   └── .env         # Database configuration
└── package.json     # Monorepo with workspaces
```

## Getting Started

### 1. Set up PostgreSQL database

This project uses PostgreSQL 16 (Homebrew) running on port 5433 to avoid conflicts with other PostgreSQL installations.

```bash
# Create database (specify port 5433)
createdb -p 5433 fullstack_db

# Initialize schema
psql -p 5433 -d fullstack_db -f server/init.sql
```

### 2. Configure database credentials

Update `server/.env` with your database credentials:

```
PORT=3001
DB_HOST=localhost
DB_PORT=5433
DB_NAME=fullstack_db
DB_USER=natalie
DB_PASSWORD=
```

Note: PostgreSQL 16 is configured with trust authentication for local connections, so no password is required.

### 3. Install dependencies

```bash
npm install
```

### 4. Run the development servers

```bash
npm run dev
```

This starts both client (localhost:5173) and server (localhost:3001) concurrently.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start both client and server in development mode |
| `npm run dev:client` | Start only the client |
| `npm run dev:server` | Start only the server |
| `npm run build` | Build both client and server for production |
| `npm run start` | Start the production server |

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/items` | Get all items |
| POST | `/api/items` | Create a new item |

## Key Features

- API requests from the client are proxied to the server (`/api/*` → port 3001)
- Hot reloading for both client and server
- TypeScript for type safety
- PostgreSQL with connection pooling
