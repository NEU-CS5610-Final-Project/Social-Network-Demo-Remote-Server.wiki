# System Architecture

This document explains the overall system architecture of the MovieNetwork application.

## Configuration and Environment Management

The system uses environment variables for configuration management, enabling different deployment environments and secure credential storage.

| Variable | Purpose | Default/Example |
|----------|---------|-----------------|
| `NODE_ENV` | Environment mode | `development` |
| `NETLIFY_URL` | Frontend base URL | `http://localhost:5173` |
| `NODE_SERVER_DOMAIN` | Backend base URL | `http://localhost:4000` |
| `SESSION_SECRET` | Session encryption key | Configured secret |
| `MONGO_CONNECTION_STRING` | MongoDB connection | `mongodb://127.0.0.1:27017/movie-network` |
| `TMDB_V4_TOKEN` | TMDB API authentication | TMDB token |

## Core Architectural Patterns

The application implements the Data Access Object (DAO) pattern to abstract database operations and provide a clean separation between business logic and data persistence.

We also implements server-side session management using Express sessions with MongoDB persistence.