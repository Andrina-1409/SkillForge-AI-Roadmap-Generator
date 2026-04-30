# SkillForge AI Roadmap Generator

SkillForge is a full-stack web app that generates personalized learning roadmaps from a user goal, experience level, and learning style. It includes authentication, saved roadmaps, module completion tracking, and AI-provider fallback support.

## Stack

- Frontend: React, Axios, CSS
- Backend: Java 17, Spring Boot 3, Spring Security, Spring Data JPA
- Database: MySQL
- Auth: JWT
- AI providers: Gemini, OpenRouter, local failsafe fallback

## Features

- Register and log in with JWT-based auth
- Generate tailored learning roadmaps
- Save roadmaps per user
- Mark modules complete and track progress
- Automatic provider fallback:
  - Gemini primary
  - Additional Gemini keys via `GEMINI_API_KEYS`
  - OpenRouter free backup
  - Local failsafe roadmap generation
- Resource links normalized before returning to the UI

## Project Structure

```text
backend/   Spring Boot API
frontend/  React client
```

## Prerequisites

- Java 17
- Node.js 18+
- MySQL 8+
- Maven 3.9+ or use the included Windows launcher with local Maven setup

## Environment Setup

### Backend

Copy the example file and fill in your local values:

```bat
copy backend\local-dev.cmd.example backend\local-dev.cmd
```

Required values:

- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`
- `JWT_SECRET`
- `GEMINI_API_KEY` or `GEMINI_API_KEYS`
- `OPENROUTER_API_KEY` if you want cloud fallback

Reference example: [backend/local-dev.cmd.example](backend/local-dev.cmd.example)

You can also use [backend/.env.example](backend/.env.example) if you prefer environment-variable based setup outside the batch file.

### Frontend

Create a `.env` file inside `frontend/` if needed:

```env
REACT_APP_API_URL=http://localhost:8080
```

Reference example: [frontend/.env.example](frontend/.env.example)

## Database Setup

Create the database once:

```sql
CREATE DATABASE skillforge;
```

Hibernate is configured with `ddl-auto=update`, so tables are created or updated automatically on first boot.

## Running Locally

### Backend

```bat
start-backend.cmd
```

### Frontend

```bat
start-frontend.cmd
```

Open:

```text
http://localhost:3000
```

## API Overview

- `POST /auth/register`
- `POST /auth/login`
- `POST /ai/generate-roadmap`
- `GET /ai/roadmaps`
- `GET /modules/{roadmapId}`
- `PUT /modules/{id}/complete`
- `GET /progress/{roadmapId}`

## Notes

- JWT is stored in `localStorage` under `sf_token`
- All non-`/auth/**` routes are protected
- Resource links are normalized and repaired server-side when possible
- Saved roadmaps belong to the authenticated user only

## Repository Safety

This repository is intended to be public-safe:

- local secrets should stay in `backend/local-dev.cmd`
- `node_modules`, build output, logs, and local tool folders are ignored
- do not commit real API keys or database passwords
