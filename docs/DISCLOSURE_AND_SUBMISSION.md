# Project Disclosure and Submission Notes

**Team Drishti**: Bharat Saini (Lead), Bhavishya Jhalani
**Event:** HackTheFuture Hackathon, Round 2 (The Build). Window: 28 Dec 2026, 10:00 AM IST to 31 Dec 2026, 10:00 AM IST.

## 1. Original Prototype (existed before the Round 2 window)

- **Project name:** UNFOG (originally released under the name BriefReady)
- **Original author:** Bapanapalli Lakshmi Narasimha Joshitha (Team HackAgnt). Her documentation dates development from 7 December 2026.
- **Original repository:** https://github.com/bapanapallijoshitha/UNFOG
- **Our repository:** https://github.com/bharatsaini06/UNFOG. Its first commit is dated 25 December 2026, before the Round 2 window opened.
- **Original features (all pre-existing):** paste request and replies; Confirmed / Unclear / Missing / Assumption labels; code-verified quotes; Groq, Gemini and Basic-mode fallback; editable brief and checklist; risk and conflict detection; clarification questions; readiness score; scope change comparison with approve/reject; multi-project dashboard; JSON, Markdown and print export; backend and frontend tests; Docker deployment files. See [FEATURES.md](FEATURES.md).

Team Drishti did not write the core application. We are presenting it with this disclosure and, where the organiser has allowed it, are building on top of it.

## 2. Round 2 Work by Team Drishti (after 28 Dec 2026, 10:00 AM IST)

- Renamed the application from BriefReady to UNFOG in the interface and metadata.
- Added a new visual theme (`frontend/src/theme.css`, generated with Claude's help, reviewed by us).
- Frontend debugging and fixes (commit "UNFOG forntend debug and resolve the issue"): [describe exactly what you fixed].
- Deployed our own instance on Render: https://unfog-g4ey.onrender.com
- Updated README and documentation: [list what changed].
- [Add anything else you changed, with commit links. Remove any line that is not true.]

## 3. Tests Performed

- Backend suite (`pytest backend/tests`): 83/83 passed on 30 Dec 2026.
- Frontend unit suite (`tests/frontend/run_unit_tests.mjs`): 15/15 passed.
- Frontend build (`npm run build --prefix frontend`): passed.
- The Playwright smoke script (`scripts/pw_smoke.mjs`) fails in CI. It was written for earlier button names and has not been updated.
- Manual testing of the deployed app: [list what you actually tried and the results].
- Moderated usability sessions with 3-5 people: not done yet.

## 4. AI Assistance

- Claude was used for the theme, documentation, presentation material and deployment guidance.
- The application itself calls Groq and Google Gemini for requirement extraction, with a rule-based Basic mode as fallback.
- [Add any other AI tools you used.]

## 5. Libraries and Services

React, TypeScript, Vite, FastAPI, Pydantic, Uvicorn, httpx, google-genai, lucide-react, pytest, Docker and Render, all under their open-source or free-tier licences.

## 6. Team Contributions

Write only what each person actually did.

### Bharat Saini
[Your real contribution in Round 2, such as frontend debugging, rename, deployment, documentation.]

### Bhavishya Jhalani
[Their real contribution.]

## 7. Known Limitations

- Most of the application predates the Round 2 window and was written by someone else.
- No accounts or server database. Data stays in the browser.
- Rules work best in English. Mixed-language support is limited.
- Free hosting on Render sleeps when idle, so the first load can take up to 60 seconds.
- Accuracy numbers come from synthetic test sets, not real clients.

## 8. Submission Checklist

- [ ] Organiser's written answer on reusing the earlier prototype (save the email)
- [ ] Sections 2, 3 and 6 filled with true details
- [ ] Live link opens in an incognito window
- [ ] PPT, README, this file and the submission form all tell the same story
- [ ] Both members submitted the form with the same team name and link
