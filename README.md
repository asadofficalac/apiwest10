# apiwest10
apiwest10
```markdown
# API West10

A secure, production-ready web app to register/login and generate/manage API keys.

Stack
- Backend: Node.js, Express, TypeScript, Prisma, PostgreSQL
- Frontend: Next.js (TypeScript)
- Auth: JWT (access tokens), bcrypt for passwords
- API Keys: Secure random tokens presented once; hashed (HMAC-SHA256) in DB
- Rate limiting: Per-API-key using express-rate-limit
- Logging: Usage logs stored in DB (timestamp, path, method, IP)
- API docs: Swagger (OpenAPI)

Quickstart (development)
1. Copy environment:
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env

2. Start with Docker Compose:
   docker-compose up --build

3. Run Prisma migrations (first boot):
   docker exec -it api-west10-backend npm run prisma:migrate

4. Visit:
   - Frontend: http://localhost:3000
   - Swagger: http://localhost:4000/api/docs

Notes
- API keys are shown once at creation. Only a hashed representation is stored.
- Admin/production notes are in DEPLOYMENT section below.

Deployment
- The project is containerized. You can deploy to Render, AWS ECS, or similar.
- Ensure secrets (JWT_SECRET, HMAC_APIKEY_SECRET, DATABASE_URL) are set in environment.
- Use HTTPS termination (cloud load balancer or reverse proxy).
- Rotate HMAC_APIKEY_SECRET if required (revoking all keys will be needed).

Security Highlights
- Input validation using Zod (backend).
- Helmet, CORS enabled.
- Store secrets in environment variables.
- Rate limiting per API key and global rate limits.
- API key verification is constant-time via HMAC-SHA256.

Files included (partial list)
- backend/: Express app, Prisma model, Swagger
- frontend/: Next.js app with dashboard and auth
- docker-compose.yml
- README.md

If you want, I can:
- Add GitHub Actions CI for tests and deployment
- Add Postman / cURL examples to the docs (or embed them in Swagger)
- Expand frontend UI/UX and add usage charts
```
[files.zip](https://github.com/user-attachments/files/21908006/files.zip)
