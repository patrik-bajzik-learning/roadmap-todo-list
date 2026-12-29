# Todo List API

A full-stack task management application developed in June 2025
as part of the Roadmap.sh backend learning path.

**Original assignment:**
[Todo List API](https://roadmap.sh/projects/todo-list-api)

## Features

- User registration and authentication
- JWT-based authorization
- Password hashing with bcrypt
- Task creation, editing, and deletion
- Paginated task listing
- User-specific task management
- Responsive user interface
- Request validation with Zod

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Axios |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB, Prisma ORM |
| Authentication | JWT, bcrypt |
| Validation | Zod |
| Styling | Tailwind CSS, CSS, React Icons |

## API Endpoints

| Method | Endpoint | Authentication |
| --- | --- | --- |
| POST | `/auth/register` | No |
| POST | `/auth/login` | No |
| GET | `/api/todos?page=1&limit=10` | Yes |
| POST | `/api/todos` | Yes |
| PUT | `/api/todos/:id` | Yes |
| DELETE | `/api/todos/:id` | Yes |

## Project Structure

```text
backend/
  prisma/          Database schema
  src/
    middleware/    Authentication middleware
    routes/        REST API endpoints
    utils/         Backend utilities
    validations/  Request validation schemas
src/
  api/             HTTP API clients
  assets/          Static assets
  components/      Reusable UI components
  layouts/         Page layouts
  pages/           Application pages
```

## Environment Variables

The backend requires the following environment variables:

```dotenv
DATABASE_URL=mongodb://localhost:27017/todolist
JWT_SECRET=replace_with_a_secure_secret
PORT=3000
```

The frontend requires a `.env` file in the repository root:

```dotenv
VITE_AUTH_BASE_URL=http://localhost:3000/auth
VITE_API_BASE_URL=http://localhost:3000/api
```

## Historical Deployment

The application was originally deployed using:

- Vercel for the frontend
- Render for the backend
- MongoDB Atlas for the database

The original deployment was not fully functional.

## Project Status

This project is preserved as a historical learning project.

The original implementation and Git history are retained.
Dependencies and deployment configurations are not actively
maintained. The application is not intended for production use.

## Historical Variants

This repository preserves two independently developed
implementations of the original Roadmap.sh assignment:

- `main`: The original standalone application with a more
  extensive frontend implementation.
- [`legacy-monorepo`](../../tree/legacy-monorepo): An alternative
  implementation recovered from the historical backend monorepo,
  including backend refactoring and test infrastructure.

Both histories are preserved separately and intentionally
remain unmerged.

## Author

Patrik Bajzik

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
