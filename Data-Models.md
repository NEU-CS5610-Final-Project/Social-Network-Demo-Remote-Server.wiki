# Data Models

This document provides a comprehensive overview of the database schema and data structures used throughout the MovieNetwork application. It covers the MongoDB collections, document structures, relationships between entities, and data integrity patterns implemented in the codebase.

## Database Architecture Overview

The MovieNetwork application uses MongoDB as its primary data store with six core collections that support the social movie networking functionality. The database follows a document-oriented approach where related data is embedded when appropriate, while maintaining references for complex relationships.

**Core Collections and Their Purposes**

| Collection | Purpose | Key Relationships |
|------------|---------|-------------------|
| `users` | User profiles, authentication, privacy settings | Referenced by all other collections |
| `reviews` | User-generated movie reviews | Links users to TMDB movies |
| `follows` | Social following relationships | Connects users to users |
| `liked` | Binary movie preferences | Links movies to TMDB movies |
| `movieVotes` | Numeric movie ratings | Links movies to TMDB movies |
| `reviewVotes` | Review voting aggregations | Links to reviews |

## Collection Relationships

[Data Diagram](https://lucid.app/lucidchart/72f11a66-db6e-4edb-ac81-481e805b0542/edit?viewport_loc=16%2C29%2C1933%2C937%2C0_0&invitationId=inv_0ebb9967-9b5a-43bf-a484-10a2e20a478e)