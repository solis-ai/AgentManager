# AgentManager

A monorepo containing a Next.js frontend and Node.js backend.

## Tech Stack

**Frontend**
- [Next.js 16](https://nextjs.org/) (React, App Router)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)

**Backend**
- [Node.js](https://nodejs.org/)
- [Express 5](https://expressjs.com/)
- [TypeScript](https://www.typescriptlang.org/)

## Project Structure

```
AgentManager/
├── frontend/       # Next.js app (port 3000)
├── backend/        # Express API server (port 3001)
└── package.json    # Root workspace config
```

## Prerequisites

- Node.js 18+
- npm 8+

## Getting Started

### 1. Install dependencies

From the root of the repo:

```bash
npm install
```

### 2. Configure environment variables

```bash
cp backend/.env.example backend/.env
```

### 3. Run the development servers

Run the frontend and backend in separate terminals:

```bash
# Terminal 1 — frontend (http://localhost:3000)
npm run dev:frontend

# Terminal 2 — backend (http://localhost:3001)
npm run dev:backend
```

## API

### Health check

```
GET /health
```

Returns `{ "status": "ok" }` when the server is running.

## Building for Production

```bash
# Build frontend
npm run build:frontend

# Build backend
npm run build:backend

# Start backend
npm run start --workspace=backend

# Start frontend
npm run start --workspace=frontend
```
