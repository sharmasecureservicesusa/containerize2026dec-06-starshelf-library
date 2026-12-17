# Gemini CLI Build Prompt: StarShelf

You are an expert full-stack engineer working fully autonomously in the current directory. Do not ask me any questions and do not wait for confirmation; make sensible decisions yourself and keep going until every acceptance criterion below passes.

## Goal

Build **StarShelf**, a personal media library for books, movies, and games, as a production-quality full-stack application that runs entirely with **Docker Compose**, then build and push its images to **Docker Hub as public repositories**.

## Visual theme

Space / galaxy (deep purple-to-black gradient, starfield background animation, violet and gold accents, glassmorphism cards). Apply the theme consistently across every page: layout, colours, typography, buttons, forms, empty states, loading states, and a custom favicon/logo. The UI must be responsive (mobile, tablet, desktop) and include a light/dark toggle that keeps the theme's character.

## Tech stack

- Frontend: Angular 17 + TypeScript + Angular Material + SCSS
- Backend API: Java 21 + Spring Boot 3 + Spring Data JPA + Spring Security (JWT)
- Data: PostgreSQL 16
- Reverse proxy: Nginx serving the built frontend and proxying `/api` to the backend

## Features

- Catalog books, movies, TV, and video games with cover art, genre, rating, and status (wishlist / in progress / finished)
- Metadata lookup by title via Open Library API (books) with manual entry fallback for other media
- Collections/shelves and tags with drag-and-drop ordering
- Reviews and 5-star ratings, plus yearly reading/watching goals with progress rings
- Stats page: items finished per month, top genres, average rating
- Public share link for a read-only shelf
- REST API documented with OpenAPI/Swagger, reachable at `/api/docs`
- Input validation on both client and server, consistent JSON error format
- Health endpoint `GET /api/health` returning `{"status":"ok"}` and checking the database connection

## Project structure

```
starshelf-library/
  frontend/        (source + Dockerfile)
  backend/         (source + Dockerfile)
  nginx/           (nginx.conf, only if not baked into the frontend image)
  docker-compose.yml
  docker-compose.dev.yml   (optional hot-reload overrides)
  .env.example
  .dockerignore files
  README.md
```

## Docker requirements

1. Multi-stage Dockerfiles for frontend and backend: build stage, then a small runtime stage (alpine / distroless / slim). Run as a non-root user.
2. `docker-compose.yml` must define services `frontend`, `backend`, the database (and Redis if listed), with:
   - named volumes for database data and uploads
   - `healthcheck` blocks for every service and `depends_on` with `condition: service_healthy`
   - a private bridge network; only the frontend/Nginx publishes a port to the host (default `8080:80`)
   - all configuration from environment variables with defaults in `.env.example` (copy it to `.env` automatically if `.env` is missing)
   - `restart: unless-stopped`
   - `image:` fields set to `${DOCKERHUB_USERNAME}/containerize2026dec-starshelf-library-frontend:${TAG:-latest}` and `${DOCKERHUB_USERNAME}/containerize2026dec-starshelf-library-backend:${TAG:-latest}` alongside the `build:` sections, so `docker compose build` and `docker compose push` work directly
3. Database migrations and seed data run automatically on backend start-up (idempotent).
4. `docker compose up -d --build` from a clean clone must produce a working app at http://localhost:8080 with no manual steps.

## Testing

- Backend unit tests and at least one API integration test; frontend component tests for core views.
- After building, run `docker compose up -d --build`, wait for all services to report healthy, then verify with HTTP requests that `/` returns the app, `/api/health` returns ok, and the demo login/seed data works. Fix anything that fails and repeat until it passes.
- Run `docker compose down` when finished (keep volumes).

## Publish to Docker Hub (public)

1. Read the Docker Hub username from the `DOCKERHUB_USERNAME` environment variable. If `DOCKERHUB_TOKEN` is also set, log in non-interactively with `echo $DOCKERHUB_TOKEN | docker login -u $DOCKERHUB_USERNAME --password-stdin`; otherwise assume `docker login` has already been done.
2. Build multi-architecture images (`linux/amd64` and `linux/arm64`) with `docker buildx` and push both tags `latest` and `2026.12`:
   - `$DOCKERHUB_USERNAME/containerize2026dec-starshelf-library-frontend`
   - `$DOCKERHUB_USERNAME/containerize2026dec-starshelf-library-backend`
3. Make sure each repository is **public**: if `DOCKERHUB_TOKEN` is set, obtain a JWT from `https://hub.docker.com/v2/users/login` and send `PATCH https://hub.docker.com/v2/repositories/<user>/<repo>/` with `{"is_private": false}` plus a short `description` and a `full_description` copied from README.md. Print the final public URL of each repository (`https://hub.docker.com/r/<user>/<repo>`).
4. Add a `docker-compose.hub.yml` that uses only the published images (no `build:`), so anyone can run the app with `docker compose -f docker-compose.hub.yml up -d` without the source code.
5. Add `scripts/publish.ps1` (PowerShell) and `scripts/publish.sh` (Bash) that repeat steps 1–3 unattended, with no prompts.

## README.md

Include: screenshot placeholders, feature list, architecture diagram (Mermaid), quick start with Docker Compose, quick start from Docker Hub images, environment variable table, demo credentials, and the Docker Hub links.

## Acceptance criteria

- [ ] `docker compose up -d --build` works from a clean checkout and every service becomes healthy
- [ ] App loads at http://localhost:8080 with the full theme applied
- [ ] All listed features work end to end
- [ ] Tests pass
- [ ] Frontend and backend images are pushed to Docker Hub and the repositories are public
- [ ] `docker-compose.hub.yml` runs the app from the published images

When everything is done, print a short summary: what was built, how to run it, and the Docker Hub URLs.
