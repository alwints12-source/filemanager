HEAD
# filemanager
filemanager
# Cloud File Storage System

A secure web app to upload, organise, download, rename, and delete files. Built on Node.js, React, MongoDB (GridFS) with JWT auth.

## Live URL
http://<EC2_PUBLIC_IP>/

Test account for marking:
- Email: demo@example.com
- Password: Demo@1234

## Jira Board
<YOUR JIRA URL>

## Local Setup
```bash
# backend
cd backend
cp .env.example .env
npm i
npm run dev
# frontend
cd ../frontend
cp .env.example .env
npm i
npm run dev
```
## API (Authenticated)
- POST /api/files (form-data `file`)
- GET /api/files
- GET /api/files/:id/download
- PATCH /api/files/:id
- DELETE /api/files/:id

## CI/CD
GitHub Actions deploys to EC2 via SSH; PM2 keeps API alive; Nginx serves frontend and proxies /api.

## Env Vars
Backend: PORT, MONGO_URI, JWT_SECRET, CORS_ORIGIN, MAX_FILE_MB
Frontend: VITE_API_BASE
>>>>>>> 1da8cf6 (chore: add local README)
