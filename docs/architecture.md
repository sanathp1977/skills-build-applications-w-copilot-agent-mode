# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep data fetching in the shared API client and capability-specific React views. Use relative `/api` URLs and render accessible loading, success, empty, and error states.
- Logic tier decision: Keep HTTP parsing, validation, status codes, and response shapes in Express routes; put capability behavior in explicit service functions. Return deliberate 4xx responses for invalid input and missing resources rather than allowing cast errors to become 500s.
- Data tier decision: Enforce required fields and valid values in Mongoose schemas. Keep seed fixtures stable and idempotent with upserts; preserve unrelated records and reconcile seeded user/team membership when a fixture moves.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and `minutes`; validate ID format and that both records exist before creating an activity. Store the corresponding user and team references, submitted activity fields, computed points, and occurrence time.
- Team management approach: List and create teams through the API, preserving submitted names and mascots and exposing members. Reject a missing team name with `400`.
- Leaderboard approach: Aggregate activity points by team, sort totals descending, and return `teamName`, `totalPoints`, and sequential 1-based ranks.
- Workout suggestions approach: Find the user by email, use their goal and recent activity to select a matching workout, and include a reason that explains the recommendation. Return a deliberate 4xx response when no user matches.

## Test plan

- Data tier: `npm run test:data --prefix octofit-tracker/backend` checks schema validation and repeatable, non-destructive seeding. Failures indicate invalid/missing model constraints or seed behavior that is not safe to rerun. Last run: 4 failed, 1 passed; required-field validation failed for users, teams, activities, and workouts, while the seed test passed.
- API: `npm run test:api --prefix octofit-tracker/backend` checks activity and team create/list behavior, leaderboard totals/ranks, and personalized workout suggestions including invalid input. Failures indicate route/service contract mismatches or incorrect status/response data. Last run: 4 failed; activity/team creation returned `501`, the leaderboard was empty, and a workout suggestion lacked its reason.
- Frontend: `npm test --prefix octofit-tracker/frontend` checks API-backed rendering and accessible loading, empty, and error states on each capability route. Failures indicate a route that does not fetch/render its contract data or announce its state accessibly. Last run: 15 failed; routes displayed `Implementation pending`.
- Backend build: `npm run build --prefix octofit-tracker/backend` runs the TypeScript compiler; failures indicate backend type errors.
- Frontend build: `npm run build --prefix octofit-tracker/frontend` runs the TypeScript compiler and Vite production build; failures indicate frontend type or bundling errors.
## San test1