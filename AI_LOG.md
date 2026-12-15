# AI Assistance Log

## Week 8 containerization workshop

- **Prompt:** "Do role D for me."
- **Assistance:** Updated the Docker runbook and pull request checklist in `README.md` for the Team V ports and expected service topology.
- **Verification:** Docker Compose built and started successfully. Prisma reported that the database was already in sync with the schema, and both gateway health checks (`localhost:4001` and the frontend proxy at `localhost:5174`) returned a successful response.


## Spring 2 help - Rayden Powell
- AI Assistance Log

- Sprint 2 event 50-event database seeding

- Prompt: "Implement Sprint 2 task of a 50-event seed script."

- Assistance: Created a 50-event seeding script (backend/prisma/seed.ts) to populate dynamic test events into PostgreSQL and updated README.md.

- Verification: Generated Prisma client types, executed npx tsx prisma/seed.ts inside backend/ to populate 50 events into the PostgreSQL container volume, and verified live UI event list rendering and capacity warning banners at http://localhost:5174.

- App.tsx syntax debugging and UI layout refinement

- Prompt: "Fix syntax errors in App.tsx and explain and fix the disabled button hover cursor."

- Assistance: Repaired broken string literals, missing closing JSX tags, and TypeScript errors around line 493 in App.tsx. Added explicit cursor: 'not-allowed' styling to full event buttons on hover to prevent the browser's blue loading cursor.

- Verification: Resolved all 13 issues in the VS Code Problems panel, verified error-free Vite compilation, and visually confirmed cursor behavior at http://localhost:5174.



## Individual Assignment 2 — GitHub Actions CI/CD Pipeline

**AI Tool Used:** ChatGPT (OpenAI)

**Purpose:** I used ChatGPT to help me set up and test a GitHub Actions CI/CD pipeline for my Event Manager project.

### How I Used AI

I used ChatGPT to help me understand how GitHub Actions works and how to create a workflow file called `.github/workflows/ci.yml`. ChatGPT helped me configure the workflow to install dependencies, run lint checks, generate the Prisma Client, run backend tests, and build the frontend.

I also used ChatGPT to understand how to add lint scripts to the backend and frontend `package.json` files.

### Problems I Encountered

**1. Prisma Client errors**

When I first ran the backend lint command, I received TypeScript errors saying that `session` did not exist on the Prisma Client. ChatGPT suggested regenerating the Prisma Client. After running `npm --prefix backend run prisma:generate`, the errors disappeared and the lint check passed.

**2. Intentional CI failure**

The assignment required me to show a failed GitHub Actions run. ChatGPT helped me create an intentional TypeScript error by assigning a string to a number variable in `backend/src/eventService/index.ts`.

The GitHub Actions backend lint job detected the error and failed with TypeScript error `TS2322`.

**3. Fixing the CI pipeline**

After confirming the failed run, I removed the intentional TypeScript error. I ran the backend lint, backend tests, frontend lint, and frontend build locally to make sure everything worked. I then committed and pushed the fix to GitHub.

The next GitHub Actions run passed successfully.

### Testing and Verification

I verified the following:

- Backend lint completed successfully.
- All 7 existing backend tests passed.
- Frontend lint completed successfully.
- Frontend production build succeeded.
- GitHub Actions recorded one intentional failed run and one successful run after the fix.

### What I Learned

This assignment helped me understand how CI/CD pipelines automatically check code when changes are pushed to GitHub. I learned how to create a GitHub Actions workflow, identify errors from workflow logs, and correct a problem before merging code.

I used ChatGPT for guidance, explanations, troubleshooting, and example code. I performed the Git commands, edited the project files, ran the tests, and verified the GitHub Actions results myself.