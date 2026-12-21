# Cost Manager REST API

A Node.js and Express backend for recording expenses and viewing monthly reports. It uses MongoDB through Mongoose and splits the API into four services that run separately.

| Service | Port | Main endpoints |
| --- | ---: | --- |
| [Users](users_service) | 3002 | `GET /api/users`, `GET /api/users/:id`, `POST /api/add` |
| [Costs](costs_service) | 3003 | `POST /api/add`, `GET /api/report` |
| [Logs](logs_service) | 3001 | `GET /api/logs` |
| [Admin](admin_service) | 3004 | `GET /api/about` |

The users service aggregates costs by user. The costs service caches past monthly reports in MongoDB and invalidates a cached report when a new expense changes it. The services use Pino for application logging.

## Run locally

Install Node.js and npm and have a MongoDB instance available. Use a development database.

```bash
npm install
cp env.template .env
```

Set `MONGODB_URI` in `.env`. Start these commands in separate terminals from the repository root:

```bash
npm run start:logs
npm run start:users
npm run start:costs
npm run start:admin
```

To check that the users service is responding:

```bash
curl http://localhost:3002/api/users
```

See [env.template](env.template) for port, initial-user, and team settings. Shared connection, validation, error-handling, and logging code lives in [shared](shared).
