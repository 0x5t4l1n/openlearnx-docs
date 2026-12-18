# API reference

All routes are served by the Flask backend. In the Docker image Nginx exposes them at `/api/` on the
same origin as the frontend. Locally the backend listens on `http://127.0.0.1:5000`.

This list is generated from the route decorators in `backend/routes/`. Request and response bodies are
not documented here yet; read the handler in the source for the exact fields.

!!! note "Authentication"
    Send a JWT in the `Authorization: Bearer <token>` header. Admin routes need an admin credential.
    Do not rely on identity headers such as `X-Wallet-Address` or `X-User-ID`; see
    [advisory GHSA-p7p9-jc8p-p38m](security/advisories.md).

## Auth: `/api/auth`

| Method | Path | Purpose |
|---|---|---|
| POST | `/nonce` | Get a one-time nonce for a wallet address |
| POST | `/verify` | Verify the signed nonce and issue a JWT |
| POST | `/register` | Register with email |
| POST | `/login` | Log in with email |
| POST | `/verify-token` | Check a token |
| GET | `/me` | Current user |
| POST | `/profile/update` | Update profile |
| POST | `/metamask/add-email` | Attach an email to a wallet account |
| POST | `/upload-image` | Upload a profile image |

## Courses: `/api/courses` and `/api/modules`

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/courses` | List courses |
| GET | `/api/courses/<course_id>` | Course detail |
| GET | `/api/courses/<course_id>/modules` | Modules in a course |
| GET | `/api/courses/modules/<module_id>/lessons` | Lessons in a module |
| GET | `/api/courses/<course_id>/lessons/<lesson_id>` | One lesson |
| POST | `/api/courses/<course_id>/lessons/<lesson_id>/complete` | Mark a lesson complete |
| POST | `/api/courses/<course_id>/activity` | Record activity |
| POST | `/api/courses/<course_id>/register` | Enroll |
| GET | `/api/courses/<course_id>/registration` | Enrollment status |
| GET | `/api/courses/<course_id>/progress` | Progress |
| GET | `/api/modules/<module_id>/lessons` | Public lesson list for a module |

## Quiz rooms: `/api/quizzes`

| Method | Path | Purpose |
|---|---|---|
| GET | `/public-rooms` | List public rooms |
| POST | `/create-room` | Create a room |
| POST | `/join-room` | Join a room |
| GET | `/session/<session_id>/next-question` | Next question |
| POST | `/session/<session_id>/submit-answer` | Submit an answer |
| POST | `/generate-ai` | Generate AI questions |
| POST | `/room/<room_code>/generate-ai-questions` | Generate questions for a room |
| POST | `/room/<room_code>/add-question` | Add a question |
| DELETE | `/room/<room_code>/remove-question/<question_id>` | Remove a question |
| GET | `/room/<room_code>/info` | Room info |
| GET | `/debug/questions` | Debug listing. Disable in production |

## Adaptive quiz: `/api/adaptive-quiz`

| Method | Path | Purpose |
|---|---|---|
| POST | `/start` | Start a session |
| POST | `/<session_id>/answer` | Submit an answer |
| GET | `/<session_id>/stats` | Session statistics |
| POST | `/predict` | Predict performance |

## Exams: `/api/exam`

| Method | Path | Purpose |
|---|---|---|
| POST | `/create-exam` | Create an exam |
| POST | `/join-exam` | Join with a code |
| POST | `/start-exam` | Start |
| POST | `/submit-solution` | Submit a solution |
| POST | `/report-violation` | Report a proctoring violation |
| GET | `/leaderboard/<exam_code>` | Leaderboard |
| GET | `/get-problem/<exam_code>` | Fetch the problem |
| GET | `/host-dashboard/<exam_code>` | Host dashboard |
| GET | `/info/<exam_code>` | Exam info |
| GET | `/participants/<exam_code>` | Participants |
| POST | `/remove-participant` | Remove a participant |
| POST | `/stop-exam` | Stop an exam |
| POST | `/upload-question` | Upload a question |
| POST | `/update-duration` | Change duration |
| POST | `/debug-join-data`, GET `/test` | Debug helpers. Disable in production |

## Code execution: `/api/compiler` and `/api/test`

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/compiler/execute` | Run code |
| GET | `/api/compiler/languages` | Supported languages |
| POST | `/api/compiler/test` | Self-test |
| GET | `/api/compiler/health` | Health |

The coding-problem routes (`start-session`, `execute`, `submit-test`) live in `routes/coding.py`.
See [supported languages](https://github.com/th30d4y/OpenLearnX/blob/main/SUPPORTED_LANGUAGES.md).

!!! danger
    These routes run user-supplied code. Keep `ENABLE_CODE_EXECUTION=false` unless the sandbox is
    isolated from the host and the network. See [Hardening](security/hardening.md).

## Certificates: `/api/certificate`

| Method | Path | Purpose |
|---|---|---|
| POST | `/mint` | Mint a certificate |
| GET | `/<certificate_id>` | Certificate detail |
| GET | `/verify/<share_code>` | Public verification |
| GET | `/user/<user_id>` | A user's certificates |
| GET | `/download/<certificate_id>` | Download |
| POST | `/share/<certificate_id>` | Create a share link |
| GET | `/list-all`, `/test-db`, `/test-generation` | Diagnostics. Restrict or remove in production |

## Dashboard: `/api/dashboard`

| Method | Path | Purpose |
|---|---|---|
| GET | `/comprehensive-stats` | Learner statistics |
| GET | `/recent-activity` | Recent activity |
| GET | `/global-leaderboard` | Leaderboard |
| POST | `/set-username` | Set username |
| GET, PUT | `/social-links` | Social links |
| POST | `/update-profile` | Update profile |

## Admin: `/api/admin`

All admin routes must be restricted to administrators.

| Area | Paths |
|---|---|
| Overview | `/dashboard`, `/stats`, `/health`, `/alerts`, `/recent-actions`, `/initialize` |
| Users | `/users` (GET, POST), `/users/<id>` (PUT, DELETE), `/users/<id>/status`, `/users/<id>/role`, `/users/<id>/reset-password` |
| Courses | `/courses`, `/courses/<id>`, `/courses/<id>/modules`, `/courses/<id>/lessons` |
| Modules and lessons | `/modules/<id>`, `/modules/<id>/lessons`, `/lessons/<id>` |
| Database | `/database/overview`, `/database/collections/<name>`, `/database/collections/<name>/<doc_id>` |
| Logs | `/logs`, `/logs/executions`, `/logs/client-event` |
| Reports | `/analytics/activity`, `/reports/usage`, `/reports/security`, `/reports/export` |
| Firewall | `/firewall/rules` (GET, POST), `/firewall/rules/<id>` (DELETE) |

The `/database/collections/*` routes read and write raw documents. Treat them as the most sensitive
endpoints in the application.

## Health

Container deployments expose `/api/health`, which returns 503 when MongoDB is unreachable.
