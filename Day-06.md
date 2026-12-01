# Day 6 - 29/06/2026

**Topic:** Project setup and backend skeleton

**Work done:**
- Set up the Python virtual environment and installed Flask, flask-cors and python-dotenv.
- Created the app structure with separate files for routes, config and helpers.
- Stored the Gemini API key in a .env file and excluded it from Git using .gitignore.
- Built a /health route and tested it with the browser and curl.

**What I learned:** Environment variables, CORS, and why secrets must never be committed.

**Challenge and solution:** CORS errors when calling the API from the frontend. Fixed by enabling flask-cors for the API routes.

