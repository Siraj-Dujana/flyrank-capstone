# FlyRank AI Portfolio

Capstone project for the **FlyRank AI Internship** — an AI-assisted portfolio website built with the MERN stack.

## Overview

This repository tracks the development of a modern, responsive portfolio site that showcases projects, skills, and experience. The application pairs a React frontend with a Node.js/Express API and MongoDB for content management, with AI-assisted workflows integrated throughout the internship.

## Tech Stack

| Layer      | Technology                          |
| ---------- | ----------------------------------- |
| Frontend   | React, Tailwind CSS                 |
| Backend    | Node.js, Express                    |
| Database   | MongoDB                             |
| Tooling    | ESLint, Conventional Commits        |

## Features

- [ ] Responsive portfolio layout
- [ ] Project showcase and case studies
- [ ] Skills and experience sections
- [ ] Contact form with backend integration
- [ ] AI-assisted content and development workflows

> Feature checklist will be updated as development progresses.

## Project Structure

```
flyrank-capstone/
├── client/          # React frontend (Vite or CRA)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── utils/
│   └── public/
├── server/          # Express API
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── middleware/
├── .env.example     # Environment variable template
├── Cursor.md        # AI assistant and coding guidelines
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- [MongoDB](https://www.mongodb.com/) (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas))
- npm or yarn

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Siraj-Dujana/flyrank-capstone.git
cd flyrank-capstone
```

### 2. Install dependencies

```bash
# Frontend
cd client && npm install

# Backend
cd ../server && npm install
```

### 3. Configure environment variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

| Variable            | Description                          |
| ------------------- | ------------------------------------ |
| `MONGODB_URI`       | MongoDB connection string            |
| `PORT`              | Express server port (default: 5000)  |
| `NODE_ENV`          | `development` or `production`        |

### 4. Run the development servers

```bash
# Terminal 1 — API
cd server && npm run dev

# Terminal 2 — Frontend
cd client && npm run dev
```

The frontend typically runs at `http://localhost:5173` and the API at `http://localhost:5000`.

## Scripts

| Command              | Location | Description                |
| -------------------- | -------- | -------------------------- |
| `npm run dev`        | client   | Start React dev server     |
| `npm run build`      | client   | Production build           |
| `npm run dev`        | server   | Start API with hot reload  |
| `npm start`          | server   | Start API (production)     |
| `npm run lint`       | both     | Run ESLint                 |

## Conventional Commits

This project follows the [Conventional Commits](https://www.conventionalcommits.org/) specification. Commit messages use this format:

```
<type>(<optional scope>): <short description>

[optional body]

[optional footer]
```

### Commit types

| Type       | When to use                                      |
| ---------- | ------------------------------------------------ |
| `feat`     | A new feature                                    |
| `fix`      | A bug fix                                        |
| `docs`     | Documentation only                               |
| `style`    | Formatting, no logic change (whitespace, etc.)   |
| `refactor` | Code change that is neither a fix nor a feature  |
| `test`     | Adding or updating tests                         |
| `chore`    | Build, tooling, or dependency updates            |

### Examples

```bash
feat(client): add hero section with responsive layout
fix(server): handle missing MongoDB connection gracefully
docs: update README with environment variable table
chore(deps): bump express to 4.21.0
```

## Development Guidelines

- Write clean, readable code and follow ESLint rules.
- Prefer reusable React components over duplicated markup.
- Explain intent before major refactors (see `Cursor.md` for full AI assistant rules).
- Keep commits small and scoped to a single logical change.

## Author

**Siraj Dujana** — FlyRank AI Internship Capstone

- GitHub: [@Siraj-Dujana](https://github.com/Siraj-Dujana)

## License

This project is licensed under the terms specified in the [license](./license) file.
