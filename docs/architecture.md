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

Record your plan here before editing code.

- Presentation tier decision: Keep route components focused on rendering and forms, and use the shared API client for relative `/api` requests. Each capability must expose accessible loading, success, empty, and error states.
- Logic tier decision: Keep HTTP parsing, validation, and deliberate 4xx responses in Express routes; put reusable business operations in typed service functions. Do not add authentication.
- Data tier decision: Use Mongoose schemas for required fields, references, and value validation. Seed fixtures with upserts, without clearing user data; when moving a seeded user, remove that user's reference from the previous team.
- Activity tracking approach: Validate the request shape, ObjectId formats, and existence of both referenced records before writing. Store the user, team, type, minutes, computed points, and occurrence time; calculate points deterministically as one point per minute.
- Team management approach: Require a non-empty name and mascot, default members to an empty array, and retain valid submitted member references when creating and listing teams.
- Leaderboard approach: Aggregate activity points by team, include teams with no activities at zero points, and return descending totals with 1-based ranks. Break ties by team name for stable results.
- Workout suggestions approach: Find the user by email and return 404 when absent. Prefer workouts matching the user's fitness goal, otherwise infer a focus from recent activities; put matching workouts first and include a reason tied to the goal or activity pattern.

## Test plan

Run the focused contract suites from the data tier outward, then build both applications:

- `npm run test:data --prefix octofit-tracker/backend` — checks Mongoose field validation and seed behavior. Failures point to missing/incorrect schema constraints, non-idempotent fixture writes, or seed logic that damages existing data or team membership.
- `npm run test:api --prefix octofit-tracker/backend` — checks route input validation, deliberate 4xx responses, persistence, response shapes, leaderboard totals/ranks, and personalized workout suggestions. Failures indicate route/service logic or data-query behavior that violates the API contract.
- `npm test --prefix octofit-tracker/frontend` — checks API-backed rendering and accessible loading, empty, and error states. Failures indicate client integration, route rendering, or state/accessibility behavior that does not meet the presentation contract.
- `npm run build --prefix octofit-tracker/backend` — runs the backend TypeScript check. Failures indicate compile-time/type errors in backend code.
- `npm run build --prefix octofit-tracker/frontend` — type-checks and builds the Vite application. Failures indicate frontend TypeScript or production-bundling errors.

The last full test runs found 8 backend failures and 1 pass (the seed test), and 15 frontend failures. The backend failures covered missing model validation and incomplete API behavior; the frontend failures showed the routes still rendering the pending implementation state. Re-run the focused suites above as the implementation progresses, then run both builds before considering the work complete.
