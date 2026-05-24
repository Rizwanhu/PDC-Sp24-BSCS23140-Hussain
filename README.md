# RIZWAN HUSSAIN - BSCS23140

## Project Structure

SecureAIApp is a full-stack application featuring a React/Vite frontend and a FastAPI Python backend. It integrates with Clerk for authentication and Gemini API for AI-driven features.

---

## Getting Started

### 1. Prerequisites

Before running the project, ensure you have the following installed:
- **Node.js** (v18+ recommended) & **npm** for the frontend.
- **Python** (v3.13+) for the backend.
- **uv** (Python package installer and resolver) to manage backend dependencies.

### 2. Environment Variables

Both the frontend and backend require environment configurations (`.env` files).

**Frontend (`frontend/.env`):**
Required for Clerk Authentication and Vite configurations. You'll need to set up your Clerk keys.
```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

**Backend (`backend/src/.env` or `backend/.env`):**
Required for Gemini API, Clerk backend, and Database URLs.
```env
GEMINI_API_KEY=your_gemini_api_key
CLERK_SECRET_KEY=your_clerk_secret_key
DATABASE_URL=sqlite:///database.db
```

---

## Running the Application

### Running the Backend

The backend uses `uv` for dependency management and runs on FastAPI using Uvicorn.

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Sync/Install dependencies using `uv`:
   ```bash
   uv sync
   ```
   *(Alternatively, you can just run the app and `uv` will handle dependencies automatically).*
3. Start the FastAPI server:
   ```bash
   uv run python server.py
   ```
   The backend will typically be accessible at `http://localhost:8000` (or `http://0.0.0.0:8000`).

### Running the Frontend

The frontend uses Vite for fast development and HMR.

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install Node.js dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The frontend will be accessible at `http://localhost:5173`.

---

## Testing and Quality Checks

### Frontend Tests

The frontend currently uses ESLint to check for code quality and errors.
To run the linter:
```bash
cd frontend
npm run lint
```

*(Note: If you plan to add component testing in the future, it is highly recommended to install [Vitest](https://vitest.dev/) and `@testing-library/react`. Once installed, you would run them using `npm run test`).*

### Backend Tests

Currently, the backend has no explicit test runner installed (like `pytest`). To write and run tests for the backend, you should install `pytest` and `httpx`:

1. Install `pytest`:
   ```bash
   cd backend
   uv add --dev pytest httpx
   ```
2. Run your tests:
   ```bash
   uv run pytest
   ```

## Building for Production

**Frontend:**
To create an optimized production build of the React application:
```bash
cd frontend
npm run build
```
You can preview the built application locally using:
```bash
npm run preview
```

**Backend:**
For production, the backend should be run using a robust ASGI server configuration (e.g., Uvicorn with Gunicorn process managers) rather than directly running `server.py` in development mode.
