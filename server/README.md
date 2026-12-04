# Backend API & AI Service — Campus ReUse AI (`server/`)

The backend is an Express.js server (`server.js`) hosted on Render (`https://campus-reuse-ai-v2.onrender.com`) that serves the static frontend and acts as a secure proxy between the client, Supabase listings, and the Gemini API.

## API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/ai/chat` | Conversational campus marketplace assistant with context-aware guidance |
| `POST` | `/api/ai/search` | Natural-language search grounded against live Supabase product listings |
| `POST` | `/api/ai/estimate` | Indian student resale price estimator returning an INR range and suggested price |
| `POST` | `/api/ai/generate-listing` | Generates clean product titles and descriptions from short seller notes |
| `POST` | `/api/ai/rewrite` | Polishes draft item descriptions for clarity and buyer trust |

## Environment Variables

| Variable | Description |
| :--- | :--- |
| `GEMINI_API_KEY` | Server-side API key for Gemini model inference |
| `SUPABASE_URL` | Project URL for reading live marketplace listings |
| `SUPABASE_ANON_KEY` | Public anon key used for read-only listing context |
| `ALLOWED_ORIGIN` | CORS origin policy for frontend API requests |
