# EduBeacon developer guide

[Overview and risk rules](../README.md) · [Setup script](setup.js) · [Server entry point](server/server.js) · [Client entry point](client/src/index.js)

## Local development

Run commands from this directory, which contains `setup.js` and `package.json`. From a fresh clone, follow the [quick start](../README.md#quick-start).

| Command | Purpose |
| --- | --- |
| `npm run setup` | Create missing server configuration and install application, client and server dependencies |
| `npm run dev` | Start client and API together |
| `npm run server` | Run the Express server alone |
| `npm run client` | Run the React client alone |

If the API fails to start, check `MONGODB_URI` and `JWT_SECRET` in `server/.env` and verify database connectivity. A missing Gemini key affects live chat. If login fails, check the browser request origin and the server’s allowed origins.

## API paths

| Feature | Examples | Implementation |
| --- | --- | --- |
| Authentication | `POST /api/auth/login`, `GET /api/auth/me`, `POST /api/auth/logout` | [Auth](server/routes/auth.js) |
| Administration | `POST /api/admin/users`, `POST /api/admin/assign-mentor` | [Admin](server/routes/admin.js) |
| Mentor review | `GET /api/mentor/students`, `GET /api/mentor/analytics` | [Mentor](server/routes/mentor.js) |
| Student support | `GET /api/student/timetable`, `POST /api/student/chatbot` | [Student](server/routes/student.js) |

Role-specific routes use [authentication middleware](server/middleware/auth.js). Verify the session and assigned role when testing access.

## Deployment

| Component | Settings from the repository root |
| --- | --- |
| React | Use `EduBeacon/client`, run `npm run build` and serve `build/`. Set `REACT_APP_API_BASE` to the intended API origin before building. |
| Express | Use `EduBeacon/server`, run `npm start` and provide variables from the [server template](server/.env.example) through the host. |

Set `NODE_ENV=production` and configure `ALLOWED_ORIGINS` for the actual frontend. After creating the first administrator, set `DISABLE_PUBLIC_ADMIN_REGISTER=true`. Keep JWT and Gemini keys on the server.

Check `GET /api/health`, sign in with a test account and verify the browser contacts the expected API. The [CI workflow](../.github/workflows/ci.yml) builds the client. Test API behaviour separately.
