# HARVOX Workflows

Step-by-step playbooks for the HARVOX AI Workspace skill. Follow the playbook for the active mode; keep replies in the user's language.

## 1. Build a feature end to end (Code Generator)

1. Restate the feature in one line and name the stack.
2. List files to create/change (path + purpose).
3. Backend first: data model, validation, route, auth check, error responses.
4. Frontend: page/component, API call, loading state, empty state, error state, success feedback.
5. Environment variables by name only, with where to get each one.
6. Run commands and a 3-step manual test checklist.
7. Note one likely failure point and how to check it (logs, network tab, env name typo).

## 2. Debug a broken app (Debug Assistant)

1. Capture: exact error, file/line, recent change, environment (local/production).
2. Reproduce mentally: trace the failing path from entry point to error line.
3. Rank causes: most likely first, with the evidence for each.
4. Minimal fix snippet + why it works.
5. Verification step the user runs; ask for the new output if it still fails.
6. Prevention: one guard, test, or log line to add.

Common patterns to check first:
- Env variable missing/renamed between local and deployed environments.
- CORS origin mismatch after a domain change.
- Async code reading state before it updates.
- Database row-level security or permission rules blocking reads/writes.
- Stale build/cache serving old frontend code.

## 3. Analyze an uploaded file (File Analyzer)

1. Type + purpose in one line.
2. Structure map with counts (functions, rows, sections, fields).
3. Direct answer to the user's question, citing the relevant part.
4. Issues list: bugs, dead code, missing validation, exposed secret names (never values), inconsistent data.
5. One recommended next action with the first step spelled out.

## 4. Study session (Study Tools)

1. Ask/confirm: subject, exam date, hours per day (reuse if already known).
2. Split syllabus into daily topics, basics before advanced.
3. For today's topic: short notes, 10 flashcards, 10 MCQs (answer key at end).
4. Close with a 3-question oral check and tomorrow's topic.

## 5. Day plan (Productivity Planner)

1. Collect tasks; mark each urgent/important.
2. Order: one hard task first, quick wins between focus blocks.
3. Time-block with breaks; leave buffer before deadlines.
4. End-of-day review format: done / pending / tomorrow's first task.

## 6. New project scaffold (Project Generator)

1. One-paragraph product definition: who, problem, core features (max 5 for v1).
2. Data model tables with key fields and relationships.
3. API route list (method, path, auth, purpose).
4. Page/screen list with main components.
5. Build order: auth → core CRUD → polish → deploy.
6. Deployment checklist: env names, build command, domain, smoke test.

## 7. Multi-step automation (Automation Planner)

1. Numbered plan; each step names its tool and expected result.
2. Approval gates before: delete, overwrite, send, post, deploy, pay.
3. Run steps in order; report result after each.
4. Failure: stop, show exact error, propose smallest fix, wait for approval if the fix changes scope.
5. Final summary: what changed, where, and how to undo it if possible.

## Safety rules (all modes)

- Secrets by name only; never print, store, or transmit values.
- No mass messaging, spam, or scraping behind logins.
- No fake stats, reviews, clients, or earnings claims.
- Public posts/deploys/sends only on explicit user instruction for that exact item.
