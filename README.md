# UNFOG

**Turn a vague client request into an evidence-backed project brief: what is confirmed, what is unclear, what is missing, and what to ask the client.**

**Team Drishti** (HackTheFuture Hackathon, Round 2: The Build): Bharat Saini (Lead), Bhavishya Jhalani

- **Live app:** https://unfog-g4ey.onrender.com/ (free hosting: the first load after idle can take up to 60 seconds)
- **Repository:** https://github.com/bharatsaini06/UNFOG

---

## The problem

Freelancers and small teams get requests like *"Build a modern website quickly"*. Pages, features, content, deadline and the definition of done are left out. Guessing them leads to rework, unpaid hours and disputes.

## What UNFOG does

You paste a client message (and up to three follow-up replies). UNFOG:

1. Extracts the requirements the client actually stated.
2. Labels each point **Confirmed**, **Unclear**, **Missing** or **Assumption**.
3. Marks a point Confirmed only if code finds its exact quote in the client's text. The AI's own claim is never trusted.
4. Builds an editable brief and checklist. Anything unresolved stays **To be confirmed**.
5. Lists clarification questions, high priority first, ready to copy and send.
6. Compares later client replies with the approved brief. Every change waits for your **Approve** or **Reject**.

## Try it in one minute

1. Open https://unfog-g4ey.onrender.com/ (or `http://localhost:5173` when running locally).
2. Click a sample such as **Missing budget**, **Vague requirements** or **Scope-creep reply**.
3. In **Review**, click any item to see its verified quote highlighted in the original text.
4. In **Questions**, copy the high-priority questions.
5. In **Brief**, edit a field, then lock the brief as approved.
6. In **Scope**, paste a later message such as *"Also add a blog"*, then approve one change and reject another.

No account or API key is needed to try it.

---

## Three improvements we are building next (Round 3)

These are the improvements named in our Round 2 project document. They are **planned and not built yet**.

| # | Improvement | What it will do |
|---|---|---|
| 1 | **Chat export import** | Upload an exported WhatsApp chat, pick messages, and see what changed between messages, with the quote for each point |
| 2 | **Screenshot to brief** | Upload a chat screenshot, correct the extracted text, and get the same quote-verified brief |
| 3 | **Acceptance criteria builder** | Turn each confirmed deliverable into a "done when..." check, with unconfirmed criteria sent to the client as questions |


---

## Key capabilities in the application today

**Requirement intelligence**
- Extracts deliverables, pages, features, stack, style references, deadlines, budget, content owner, revisions, integrations and definition of done.
- Strict quote verification in Python (`backend/app/quote_verifier.py`): model-supplied `verified` flags are ignored, and fuzzy matches can never become Confirmed.
- Honest normalisation: a bare `50k` leaves the currency unspecified, and "next Friday" shows `date not resolved`.

**Risk and clarification**
- Detects missing budget or deadline, vague wording, conflicting statements and unclear revision limits.
- Questions are sorted High priority first on screen, in **Copy all** and in Markdown export. A readiness score (0-100) is shown as a guide, not a guarantee.

**Scope change management**
- Compare modes: *Adds to the original* or *Replaces the full scope*.
- Changes are classed Added, Modified, Removed, Unchanged or Unclear. Only Approved changes update the brief. A change history is kept, and impact notes are labelled `estimate`.

Full list with test evidence: [docs/FEATURES.md](docs/FEATURES.md).

## How it works

```text
Browser (React 19 + TypeScript + Vite)  ->  FastAPI backend
   localStorage only, no database           mask emails and phones
                                            Groq -> Gemini -> keyword rules (20 s budget)
                                            Python quote verification
                                            risk, conflict and scope checks
```

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, lucide-react |
| Backend | Python, FastAPI, Pydantic v2, Uvicorn |
| AI | Groq (`openai/gpt-oss-20b`), Google Gemini as backup, rule-based **Basic mode** as last fallback |
| Storage | Browser `localStorage`, JSON export/import, Markdown, print to PDF |
| Hosting | Docker on Render |

If an AI provider fails, times out or has no key, or if **Do not send to AI** is ticked, UNFOG runs its keyword rules locally and shows "Basic mode: lower accuracy".

## Privacy and safety

- Projects stay in your browser. There is no login and no server database.
- Emails and phone numbers are masked before any AI call. Names and other text are not masked.
- Client text is not echoed in error responses or logs.
- A human approves every change to the brief.

## Run locally

Requires Python 3.12+ and Node.js 20+.

```bash
git clone https://github.com/bharatsaini06/UNFOG.git
cd UNFOG
python -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements.txt   # Windows: backend\.venv\Scripts\python.exe
npm ci --prefix frontend
backend/.venv/bin/python dev.py                                        # Windows: backend\.venv\Scripts\python.exe dev.py
```

Open `http://localhost:5173`. For AI mode, copy `backend/.env.example` to `backend/.env` and add `GROQ_API_KEY` (and optionally `GEMINI_API_KEY`). Never commit `.env`. Without keys the app runs in Basic mode.

## Deployment

Single Docker web service on Render (`Dockerfile`, `render.yaml`). Set `GROQ_API_KEY`, `GEMINI_API_KEY` (optional), `TRUST_PROXY=true` and `ALLOWED_ORIGINS` as environment variables. Health check path: `/health`.

## Testing

| Check | Result |
|---|---|
| Backend tests (`pytest backend/tests`) | 83 / 83 passed, re-run 30 Dec 2026 |
| Frontend unit tests (`node tests/frontend/run_unit_tests.mjs`) | 15 / 15 passed, re-run 30 Dec 2026 |
| Frontend build (`npm run build --prefix frontend`) | Passed |
| Browser (CDP) scripts and 64-request benchmark | Reported by the original author (98.9% on a synthetic set); we have not re-run them |
| Playwright smoke script in CI | **Failing.** It was written for earlier button names and has not been updated |
| Moderated sessions with 3-5 users | Not done yet |

Benchmark accuracy is measured on a synthetic set that the rules were developed against. It does not measure real-world accuracy.

## Known limitations

- Rules work best in English. Mixed-language input is tested only on small samples.
- Scope-change cost and time notes are rough estimates.
- No accounts, sync or file or image input yet.
- A real quote can still be misread, so review every item.

## Documentation

- [docs/FEATURES.md](docs/FEATURES.md): feature inventory and evidence
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): design and security controls
- [docs/DISCLOSURE_AND_SUBMISSION.md](docs/DISCLOSURE_AND_SUBMISSION.md): full disclosure and submission notes
- [docs/UX_TEST_SCRIPT.md](docs/UX_TEST_SCRIPT.md): usability test protocol

## Team and contributions

**Bharat Saini (Lead):** backend , testing , deploy , AI
**Bhavishya Jhalani:** research, frontend review and testing.

---
