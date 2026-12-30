# Project Disclosure and Submission Notes

**Team Drishti**: Bharat Saini (Lead), Bhavishya Jhalani
**Event:** HackTheFuture Hackathon, Round 2 (The Build).

## 1. Tests Performed

- Backend suite (`pytest backend/tests`): 83/83 passed on 30 Dec 2026.
- Frontend unit suite (`tests/frontend/run_unit_tests.mjs`): 15/15 passed.
- Frontend build (`npm run build --prefix frontend`): passed.
- The Playwright smoke script (`scripts/pw_smoke.mjs`) fails in CI. It was written for earlier button names and has not been updated.
- Manual testing of the deployed app: [list what you actually tried and the results].
- Moderated usability sessions with 3-5 people: not done yet.

## 2. AI Assistance
- The application itself calls Groq and Google Gemini for requirement extraction, with a rule-based Basic mode as fallback.


## 3. Libraries and Services

React, TypeScript, Vite, FastAPI, Pydantic, Uvicorn, httpx, google-genai, lucide-react, pytest, Docker and Render, all under their open-source or free-tier licences.

## 6. Team Contributions

### Bharat Saini (Team Lead)
- Deployed the app on Render, set up environment variables and health checks, and handled deployment errors.
- Re-ran the backend, frontend and build tests and reported the results.
- Wrote the submission documents: README, FEATURES and this disclosure.

### Bhavishya Jhalani
- Research
- Frontend
- Testing


## 7. Known Limitations

- Most of the application predates the Round 2 window and was written by someone else.
- No accounts or server database. Data stays in the browser.
- Rules work best in English. Mixed-language support is limited.
- Free hosting on Render sleeps when idle, so the first load can take up to 60 seconds.
- Accuracy numbers come from synthetic test sets, not real clients.


