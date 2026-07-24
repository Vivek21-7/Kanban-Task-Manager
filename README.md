# Kanban Task Manager

A full-stack Kanban board app — React (Vite + Tailwind) frontend, Node/Express backend, MySQL database, JWT authentication, and drag-and-drop powered by `@dnd-kit`.

## Features implemented

- **Auth**: Register, Login, JWT-protected routes, Logout
- **Boards**: Create, rename, delete, favorite/star boards
- **Columns**: Add, rename, delete columns (new boards seed Todo / In Progress / Review / Completed)
- **Tasks**: Title, description, priority, due date, labels, checklist, comments, created/updated timestamps
- **Drag & drop**: Move tasks between columns and reorder within a column; position + column persisted to MySQL on drop
- **Labels**: Per-board labels with colors, assignable to tasks
- **Checklist**: Per-task checklist items with completion state
- **Comments**: Per-task comment thread
- **Search**: Live filter of tasks by title
- **Dark mode**: Toggle, persisted to localStorage, respects system preference by default
- **Favorite boards**: Starred boards shown in their own sidebar section
- **Responsive UI**: Sidebar collapses on small screens, horizontally scrolling board on mobile

### Not yet built (natural next steps)
Calendar view, analytics dashboard, due-date notifications, file upload/attachments UI (backend table exists), team member invites (backend table exists), activity log (backend table exists), undo last move. The database schema and some backend scaffolding already anticipate these (`attachments`, `board_members`, `activity_log` tables) so they're straightforward to wire up next.

## Project structure

```
kanban-task-manager/
├── client/              React + Vite + Tailwind frontend
│   └── src/
│       ├── components/  Navbar, Sidebar, Board, Column, TaskCard, TaskModal, etc.
│       ├── pages/        Login, Register, Dashboard
│       ├── context/      AuthContext, ThemeContext
│       └── services/     axios API client
├── server/               Node + Express backend
│   ├── controllers/      auth, board, column, task, label, comment
│   ├── routes/
│   ├── middleware/        JWT auth guard, error handler
│   └── config/db.js       MySQL connection pool
└── database/
    └── schema.sql         Full MySQL schema (users, boards, columns, tasks, labels, comments, checklist, etc.)
```

## Getting started

### 1. Database

```bash
mysql -u root -p < database/schema.sql
```

This creates the `kanban_db` database and all tables.

### 2. Backend

```bash
cd server
cp .env.example .env      # then edit DB_PASSWORD, JWT_SECRET, etc.
npm install
npm run dev                # starts on http://localhost:5000
```

### 3. Frontend

```bash
cd client
cp .env.example .env       # VITE_API_URL, defaults to http://localhost:5000/api
npm install
npm run dev                # starts on http://localhost:5173
```

Open http://localhost:5173, register an account, and create your first board.

## API reference

| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Create account, returns JWT |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/me` | Current user (auth required) |
| GET | `/api/boards` | List boards |
| POST | `/api/boards` | Create board |
| PUT | `/api/boards/:id` | Rename / favorite board |
| DELETE | `/api/boards/:id` | Delete board |
| GET | `/api/boards/:id/columns` | Columns + tasks + labels for a board |
| GET | `/api/boards/:id/labels` | Labels for a board |
| POST | `/api/columns` | Create column |
| PUT | `/api/columns/:id` | Rename / reorder column |
| DELETE | `/api/columns/:id` | Delete column |
| GET | `/api/columns/:id/tasks` | Tasks in a column |
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks/:id` | Full task detail (labels, checklist, comments) |
| PUT | `/api/tasks/:id` | Update task fields / labels / checklist |
| PATCH | `/api/tasks/:id/move` | Drag-and-drop: update column + position |
| DELETE | `/api/tasks/:id` | Delete task |
| POST | `/api/tasks/:id/comments` | Add a comment |
| DELETE | `/api/comments/:id` | Delete own comment |
| POST | `/api/labels` | Create a board label |
| DELETE | `/api/labels/:id` | Delete a label |

All routes except register/login require an `Authorization: Bearer <token>` header.

## Notes on the drag-and-drop implementation

`Board.jsx` wraps all columns in a single `DndContext` (from `@dnd-kit/core`). Each column is a droppable zone (`useDroppable`) and each task card is sortable (`useSortable`). `onDragOver` optimistically moves the task between columns in React state as the user drags; `onDragEnd` finalizes the position and calls `PATCH /api/tasks/:id/move` to persist the new `column_id` and `position` to MySQL, matching the "Update Database → Update UI" flow.
