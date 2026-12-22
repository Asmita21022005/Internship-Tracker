# Internship Application Tracker (MERN)

Full-stack CRUD app built with MongoDB Atlas, Express, React (Vite), and Node.js to track internship applications.

## Architecture & API Routes
- `backend/`: Express server (`server.js`), Mongoose model, and CRUD routes (`GET`, `POST`, `PUT`, `DELETE`).
- `frontend/`: React + Vite UI (`App.jsx`) for creating, filtering, editing, and deleting applications.

## Setup
1. **Backend:** Create `backend/.env` with `MONGO_URI=<your-atlas-uri>` and `PORT=5000`, install dependencies, and start the server.
2. **Frontend:** Install dependencies and run Vite (`http://localhost:5173/`).

## Known Limitations
- No authentication or multi-user accounts.
- Local development configuration; production CORS/deployment hardening is pending.

## Activity 4 Log (AI Review)
- **Suggested:** Document setup steps, required env vars (`MONGO_URI`), start commands, API routes/request fields, status codes, and CORS/deployment config.
- **Verified:** Confirmed CRUD routes, `.gitignore` exclusions for `backend/.env` and `node_modules/`, and live persistence (OpenRouter OAuth in CodeZero was bypassed after callback errors; Copilot completed the review).
- **Outcome:** Recorded recommendations in `README.md` without unintended source edits.
## Screenshots

### Application UI
![Internship Application Tracker UI](Screenshots/app-ui.png)

### Backend Running & Connected to MongoDB Atlas
![Backend Terminal](Screenshots/backend-terminal.png)

### Frontend Running (Vite)
![Frontend Terminal](Screenshots/frontend-terminal.png)

## Additional AI Development Logs (Activities 1–3)

### Activity 1 – Project Structure & Architecture Understanding
- **How Code0 helped:** Reviewed the separation between `backend/` (Express + Mongoose) and `frontend/` (React + Vite) to keep API routes, models, and UI components organized.
- **Independently verified:** Confirmed folder layout, `package.json` scripts in both directories, and `.gitignore` exclusions for `backend/.env` and `node_modules/`.
- **Outcome:** Clean, maintainable full-stack repository structure.

### Activity 2 – Backend API & MongoDB Atlas Integration
- **How Code0 helped:** Assisted in reviewing Express CRUD routes (`GET`, `POST`, `PUT`, `DELETE`) and Mongoose schema validation inside `backend/models/Application.js` and `backend/server.js`.
- **Independently verified:** Tested API responses, resolved the MongoDB Atlas IP whitelisting `ServerSelectionError`, and verified live database persistence.
- **Outcome:** Fully functional REST API connected to MongoDB Atlas with proper error handling.

### Activity 3 – Frontend UI Polish & Responsive Layout
- **How Code0 helped:** Suggested cleaner CSS variables, grid form alignment, card elevation, and focus states in `frontend/src/index.css`.
- **Independently verified:** Removed conflicting Vite starter rules from `frontend/src/App.css`, fixed a typo in a test entry (`Frigga Cloud`), and checked the live UI at `http://localhost:5173`.
- **Outcome:** A cleaner, more readable, and easier-to-use interface.