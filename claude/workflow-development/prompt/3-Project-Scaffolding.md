# Step 

Scaffolding - only scaffolding without docker or any implementation. just run backend and frontend that stack. if need then i will correct that later

make one project folder like (hrms-app)

then open cluade in `hrms-app` folder

then put down prompt 

# old prompt; working now. 

- akta project folder create korechi - then sekhane claude diye prompt dilam.

i want to project scaffolding using tech (Backend: NestJS+prisma, Frontend:Nuxt+TS, DB:PSQL, UI: Tailwind)

only scaffolding without docker or any implementation.

just run backend and frontend that stack. if need then i will correct that later

this scaffolding need for this srs - @doc/HRMS-SRS.pdf


## Expected Result

then i got 2 folder and 1 file (`Backend`, `Frontend`) , and `README.md`

```text
Backend (http://localhost:4000/api/v1/health, Swagger at /api/docs):
cd backend && cp .env.example .env && npm run start:dev

Frontend (http://localhost:3000):
cd frontend && cp .env.example .env && npm run dev
```

---

# Task: Project Scaffolding Only

I want to create the initial project scaffolding for an HRMS application based on the following SRS document:

`@doc/HRMS-SRS.pdf`

## Technology Stack

**Backend**

- NestJS
- TypeScript
- Prisma ORM

**Frontend**

- Nuxt
- TypeScript
- Tailwind CSS

**Database**

- PostgreSQL

## Scope

Create ONLY the initial project scaffolding.

### Backend

- Initialize a NestJS project.
- Configure TypeScript.
- Install and configure Prisma.
- Configure PostgreSQL connection using environment variables.
- Create a clean and minimal folder structure.
- Ensure the backend application can start successfully.

### Frontend

- Initialize a Nuxt project.
- Configure TypeScript.
- Install and configure Tailwind CSS.
- Create a clean and minimal folder structure.
- Ensure the frontend application can start successfully.

### Project Structure

- Keep backend and frontend organized separately.
- Add appropriate `.env.example` files.
- Add basic project documentation if necessary.

## Strict Restrictions

DO NOT:

- Implement any business logic.
- Create API endpoints for HRMS features.
- Create database models based on the SRS.
- Implement authentication or authorization.
- Create any HRMS pages or components.
- Implement any feature or functionality.
- Create Docker or Docker Compose configuration.
- Generate unnecessary boilerplate.

## SRS Usage

Read the SRS only to understand the project's general context.

Do not implement any requirements from the SRS at this stage.

## Verification

After scaffolding:

1. Install dependencies.
2. Verify the backend starts successfully.
3. Verify the frontend starts successfully.
4. Report any missing environment configuration.
5. Show the final project structure.

## Completion Criteria

The task is complete only when both backend and frontend can run successfully.

Do not proceed to layout development, user stories, sprint planning, or feature implementation.

Wait for my next instruction.
