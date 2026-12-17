# Artem Clava — Art Meets Architecture

A responsive creative-studio website for **Artem Clava**, showcasing bespoke wall murals, original paintings, sculptural art and art-inspired interiors. The project includes customer enquiries, account registration and login, an admin enquiry dashboard, and a Dockerized FastAPI backend.

**Repository:** https://github.com/Rithu04/Demo-Artem-Clava.git
**Local website:** http://localhost:8080
**Backend API:** http://localhost:8001
**API documentation:** http://localhost:8001/docs

---

## Project overview

Artem Clava presents creative services and selected work for residential, commercial and hospitality spaces. Visitors can explore the studio, browse services and projects, preview sample wall colours, and submit project enquiries.

### Website sections

- **Home** — studio introduction, featured services, selected work and creative process.
- **About** — studio information and approach.
- **Services** — overview of the studio's creative services.
- **Projects** — selected project showcase.
- **Wall Murals** — mural services and examples.
- **Wall Paintings** — custom painting services.
- **Interiors** — art-infused interior design.
- **Wall Preview Studio** — interactive sample-room preview with selectable wall colours. This is an illustrative colour preview, not an AI-based measurement or exact rendering tool.
- **Contact** — project enquiry form.
- **Customer Account** — registration, login, profile and personal enquiry history.
- **Admin Dashboard** — view, update and delete submitted enquiries.

## Creative services

1. **Wall Murals** — hand-painted interior and exterior murals.
2. **Custom Paintings** — original fine art, bespoke canvas work and mixed-media paintings.
3. **Sculptures & 3D Relief** — dimensional wall features and sculptural finishes.
4. **Art-Infused Interiors** — interiors combining artwork, materials, furnishings and lighting.
5. **Commercial & Experiential Art** — brand-led murals, hospitality art, installations and facade projects.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Web server / reverse proxy | Nginx |
| Backend | Python, FastAPI, Uvicorn |
| Database | SQLite |
| Authentication | Cookie-based sessions, password hashing with PBKDF2-HMAC-SHA256 |
| API validation | Pydantic, EmailStr |
| Configuration | Environment variables, python-dotenv |
| Containers | Docker, Docker Compose |

## Main functionality

### Customer experience
- Browse studio information, services and project pages.
- Use the sample wall-colour preview.
- Submit a project enquiry.
- Create an account and log in.
- View account details and enquiries associated with the signed-in account.
- Log out and end the active session.

### Admin experience
- Access the admin dashboard with an authorized admin account.
- View submitted enquiries.
- Change an enquiry's service category.
- Delete an enquiry.
- Review enquiry totals and unique client email counts.

### Backend and security basics
- REST API built with FastAPI.
- Request validation using Pydantic models.
- Passwords are stored as salted PBKDF2-HMAC-SHA256 hashes.
- Session tokens are stored as SHA-256 digests in the database and delivered through an HTTP-only cookie.
- Customer and admin routes enforce role-based access checks.
- CORS is configured for local development origins.
- A separate API-key-protected set of legacy enquiry endpoints is retained for the existing demo integration.

> This is a demonstration project. Before production use, configure strong unique secrets, secure cookie settings, HTTPS, database backups, and production-grade access controls. Do not use demo credentials in a public deployment.

## Repository structure

```text
Demo-Artem-Clava/
├── frontend/
│   ├── images/                 # Website image assets
│   ├── index.html              # Homepage
│   ├── about.html
│   ├── services.html
│   ├── projects.html
│   ├── wall-murals.html
│   ├── wall-paintings.html
│   ├── interior-design.html
│   ├── virtual-studio.html     # Sample wall-colour preview
│   ├── contact.html
│   ├── account.html            # Login and registration
│   ├── dashboard.html          # Customer account
│   ├── admin.html              # Admin enquiry dashboard
│   ├── auth.js                 # Frontend authentication and dashboard logic
│   ├── styles.css
│   ├── account-styles.css
│   ├── script.js
│   ├── nginx.conf              # /api reverse proxy
│   └── Dockerfile
├── artem-clava-backend/
│   ├── main.py                 # FastAPI application and routes
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example            # Safe environment-variable template
├── docker-compose.yml
├── .gitignore
└── README.md
```

Local runtime files such as `.env`, SQLite database files, caches and virtual environments are intentionally excluded from Git.

## Run the project with Docker

### Requirements
- Windows, macOS or Linux
- Docker Desktop (or Docker Engine with the Compose plugin)
- Git

### 1. Clone the repository

```powershell
git clone https://github.com/Rithu04/Demo-Artem-Clava.git
cd Demo-Artem-Clava
```

### 2. Configure the backend environment

```powershell
Copy-Item artem-clava-backend\.env.example artem-clava-backend\.env
```

Open `artem-clava-backend/.env` and set a long, random `ARTEM_API_KEY`. Configure unique admin credentials and production settings through environment variables before deploying beyond a local demo. Never commit the real `.env` file.

### 3. Create the local SQLite database file

```powershell
New-Item -ItemType File artem-clava-backend\artem_clava.db -Force
```

### 4. Build and start the containers

```powershell
docker compose up --build -d
```

### 5. Open the application

| Service | URL |
|---|---|
| Website | http://localhost:8080 |
| Backend root | http://localhost:8001 |
| Swagger API docs | http://localhost:8001/docs |
| ReDoc API docs | http://localhost:8001/redoc |

The browser sends API requests to the same-origin `/api` path. Nginx forwards these requests to the `backend` service on port `8000` inside the Docker Compose network.

## Useful Docker commands

```powershell
# Check container status
docker compose ps

# Follow logs
docker compose logs -f

# View logs for one service
docker compose logs -f frontend
docker compose logs -f backend

# Rebuild and restart after source changes
docker compose up --build -d

# Stop and remove the Compose containers/network
docker compose down
```

The SQLite database is mounted from the host so local demo data can persist when containers are recreated. Back up the database before making changes or removing local runtime data.

## API reference

The FastAPI application exposes these main routes:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend health message |
| GET | `/about` | Basic API information |
| POST | `/auth/register` | Register a customer |
| POST | `/auth/login` | Sign in and create a session |
| GET | `/auth/me` | Get the current signed-in user |
| POST | `/auth/logout` | End the current session |
| GET | `/auth/my-enquiries` | Get the signed-in customer's enquiries |
| POST | `/enquiries` | Submit a project enquiry |
| GET | `/admin/enquiries` | List enquiries (admin only) |
| PUT | `/admin/enquiries/{enquiry_id}` | Update an enquiry category (admin only) |
| DELETE | `/admin/enquiries/{enquiry_id}` | Delete an enquiry (admin only) |

Additional API-key-protected legacy enquiry routes are retained in the backend for the existing demo integration. See the interactive Swagger documentation at `/docs` for request schemas and responses.

## Development notes

- The frontend is a static HTML/CSS/JavaScript application served by Nginx.
- The backend is a separate FastAPI service.
- The frontend Nginx configuration proxies `/api/` requests to the Docker Compose backend service.
- The backend initializes the account and session tables at startup and supports the existing enquiries table.
- Do not put API keys, passwords, database files or private customer information in source control.

## Project status

The repository contains the active frontend and FastAPI backend source used by the local Docker Compose application. Historical backups and the unused Flask implementation are not part of the active Compose build.

---

**Artem Clava — Art Meets Architecture**
Creative spaces shaped by art, imagination and thoughtful design.
