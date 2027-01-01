# Academic Records Manager

A coursework prototype with a React interface and a Node.js/Express API backed by MongoDB.

## Scope

- React pages for faculty and department records
- Express API routes for faculties, departments, instructors, students, subjects, and results
- Mongoose models for the main records
- Separate frontend and backend packages

## Stack

React · Vite · React Router · Node.js · Express · MongoDB · Mongoose

## Run locally

Prerequisites: Node.js 20+ and a MongoDB instance.

1. Create `backend/.env` with your local database URL and port:

   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/academic_records
   PORT=5005
   ```

2. In one terminal, install and start the API:

   ```bash
   cd backend
   npm install
   npm run dev
   ```

3. In a second terminal, start the interface:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

The frontend currently points to the local API at `http://localhost:5005`. Use synthetic records in demos and keep real student information out of public repositories.
