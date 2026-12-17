# Artem Clava Website

This repository contains the source code used by the currently running Artem Clava website (`http://localhost:8080`) and its FastAPI backend.

## Project structure

- `frontend/` — active website HTML, CSS, JavaScript, images, and Nginx reverse-proxy configuration. This folder is the frontend Docker build context.
- `artem-clava-backend/` — active FastAPI application, requirements, and backend Dockerfile.
- `docker-compose.yml` — starts the frontend and backend containers.
- `.gitignore` — excludes local secrets, SQLite databases, virtual environments, and caches.

Legacy snapshots and unrelated Flask files are not part of the active Docker build.

## Run locally with Docker Desktop

1. Clone this repository:

   ```powershell
   git clone https://github.com/Rithu04/Demo-Artem-Clava.git
   cd Demo-Artem-Clava
   ```

2. Create the private backend environment file:

   ```powershell
   Copy-Item artem-clava-backend\.env.example artem-clava-backend\.env
   ```

3. Edit `artem-clava-backend/.env` and replace the sample API key with a long random secret. Never commit this file.
4. Create the local database file if it does not exist:

   ```powershell
   New-Item -ItemType File artem-clava-backend\artem_clava.db -Force
   ```

5. Build and start:

   ```powershell
   docker compose up --build -d
   ```

6. Open:
   - Website: http://localhost:8080
   - Backend API: http://localhost:8001
   - Backend API docs: http://localhost:8001/docs

The frontend uses same-origin `/api` requests. Nginx forwards those requests to the `backend` Compose service on port 8000.

## Useful commands

```powershell
docker compose ps
docker compose logs -f
docker compose down
```

The SQLite database and `.env` file are local runtime data and are intentionally excluded from Git.
