# Small Task REST API

A beginner-friendly REST API built with Node.js, Express, TypeScript, and MongoDB.

## Features

- Create a task
- Get all tasks
- Get a single task
- Update a task
- Delete a task
- MongoDB database integration
- RESTful API structure
- TypeScript

## Tech Stack

- Node.js
- Express.js
- TypeScript
- MongoDB
- Mongoose
- tsx

## Project Structure

small-api/
├── src/
│   ├── config/
│   │   └── db.ts
│   ├── controllers/
│   │   └── taskController.ts
│   ├── models/
│   │   └── Task.ts
│   ├── routes/
│   │   └── taskRoutes.ts
│   ├── app.ts
│   └── server.ts
├── .env
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get one task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

## Example Task

```json
{
  "title": "Learn REST API",
  "description": "My first Node.js API",
  "completed": false
}