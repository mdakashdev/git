# Step 

Scaffolding - only scaffolding without docker or any implementation. just run backend and frontend that stack. if need then i will correct that later

make one project folder like (hrms-app)

then open cluade in `hrms-app` folder

then put down prompt 

# old prompt; working now. 

- akta project folder create korechi - then sekhane claude diye prompt dilam.

i want to project scaffolding using tech (Backend: NestJS+prisma, Frontend:Next+TS, DB:PSQL, UI: Tailwind)

only scaffolding without docker or any implementation.

just run backend and frontend that stack. if need then i will correct that later

this scaffolding need for this srs - @docs/HRMS-SRS.pdf


## Expected Result

then i got 2 folder and 1 file (`Backend`, `Frontend`) , and `README.md`

```text
Backend (http://localhost:4000/api/v1/health, Swagger at /api/docs):
cd backend && cp .env.example .env && npm run start:dev

Frontend (http://localhost:3000):
cd frontend && cp .env.example .env && npm run dev
```

# Summary

ami new prompt diye kaj korechi, proven and expected output peyechi - backend, frontend, readme.md file 

so, ami readme.md file dekhe frontend and backend run kore dekhechi and run hoyeche.


---

# Task: Initial Project Scaffolding Only

Create the initial project scaffolding for an HRMS application based on @docs/HRMS-SRS.pdf.

## Technology Stack

- Backend: NestJS + TypeScript + Prisma
- Frontend: Next.js + TypeScript + Tailwind CSS
- Database: PostgreSQL

## Requirements
- Initialize separate backend/ and frontend/ applications.
- Configure Prisma for PostgreSQL using environment variables.
- Add necessary .env.example files.
- Keep the default framework starter functionality.
- Use standard framework conventions and minimal folder structures.
- Ensure both applications can run independently.

## Root README.md

Create a `README.md` file in the project root.

The README must document:

### 1. Project Overview
- Project name and technology stack.

### 2. Project Structure
- Show the actual generated directory structure.
- Briefly describe important directories and configuration files.
- Include relevant technology versions.

### 3. Database Setup
- Explain how to configure PostgreSQL.
- Document the required DATABASE_URL environment variable.
- Include the database creation command if applicable.

### 4. Run Instructions
- Backend installation and startup commands.
- Frontend installation and startup commands.
- Local development URLs.

### 5. Prisma Commands
- Document the available Prisma scripts and their purposes.

Keep the README concise and accurate.
Document only files, scripts, versions and configurations that actually exist.
Do not invent or claim that anything has been configured if it has not.
- Update the README.md whenever the actual project structure, scripts or configuration changes during scaffolding.

## Restrictions
- Scaffolding only. No HRMS business logic or feature implementation.
- No Prisma models or database migrations.
- No authentication, authorization, or HRMS UI.
- No Docker, CI/CD or deployment configuration.
- Do not implement SRS requirements yet.

Read the SRS only for general project context.

## Verification
- Install dependencies.
- Verify Prisma configuration.
- Verify both backend and frontend start successfully.
- Report the final project structure and run commands.
- Verify that the root README.md accurately reflects the generated project structure and run instructions.

Stop after scaffolding. Wait for my next instruction.


