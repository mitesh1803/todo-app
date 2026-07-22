# Simple Todo App

Stack: Express + PostgreSQL (backend), React + Tailwind (frontend, via Vite).

## 1. Database setup

Create a database and run the schema:

```bash
createdb todo_db
psql -d todo_db -f backend/schema.sql
```

## 2. Backend setup

```bash
cd backend
cp .env.example .env   # edit DATABASE_URL if needed
npm install
npm run dev            # or: npm start
```

Backend runs on `http://localhost:5000`.

## 3. Frontend setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`.

## API endpoints

| Method | Route            | Description       |
|--------|-------------------|--------------------|
| GET    | /api/todos        | List all todos     |
| POST   | /api/todos        | Create a todo (`{ title }`) |
| PUT    | /api/todos/:id    | Update a todo (`{ title?, completed? }`) |
| DELETE | /api/todos/:id    | Delete a todo      |

That's it — no auth, no extra layers, just a straightforward CRUD todo app.
