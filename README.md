# Blog API

A Node.js + Express + Mongoose API for a simple blog application.

## Prerequisites
- Node.js >= 18
- npm >= 9
- A running MongoDB instance (local or cloud)

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Configure environment variables:
- Create a `.env` file in the project root, based on `.env.example`:

```bash
cp .env.example .env
```

- Update values as needed.

3. Start the API in development mode:

```bash
npm run dev
```

The server will start using the port from `PORT` or default to 5000.

## Environment Variables
The app reads configuration from environment variables via `dotenv` loaded in `src/configs/config.js`.

- `PORT` (optional): HTTP port for the API (default: 5000)
- `MONGODB_URI` (required): MongoDB connection string
- `JWT_SECRET` (recommended): Secret used for signing JWTs
- `JWT_EXPIRATION` (optional): JWT expiration duration (e.g., `1d`)
- `CORS_ORIGIN` (optional): Allowed CORS origin (default: `http://localhost:3000`)
- `API_BASE_URL` (optional): Base URL for API (default: `http://localhost:5000/api`)
- `FRONTEND_BASE_URL` (optional): Base URL for frontend (default: `http://localhost:3000`)

## Project Structure

```
src/
  configs/
    config.js     # Loads env, exposes configuration
    db.js         # Mongoose connection helper
  controllers/    # Request handlers (to be implemented)
  middleware/     # Express middlewares (to be implemented)
  models/         # Mongoose models
  routes/         # Express routes (to be implemented)
  service/        # Service layer (to be implemented)
index.js          # App entrypoint
```

## Scripts
- `npm run dev`: Start development server with nodemon

## Development Notes
- Ensure MongoDB is running and `MONGODB_URI` points to a reachable database.
- Nodemon is used for auto-reload during development.

## Deployment
- Set all required environment variables in your hosting platform.
- Use a process manager or container to run `node index.js` in production.

## License
ISC 