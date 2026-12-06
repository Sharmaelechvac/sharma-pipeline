# Pipeline

Daily lead-to-won queue for Sharma Electric & HVAC.

This repository holds **code only**. Do not commit client data, bid prices, passcodes, connect codes, encrypted blobs, or `.env` files.

The live app is not pointed here until Sanjay says go live. Until then, work lands on branches (`build/p1`, `build/p2`, `build/p3`). Lead Tracker write-through is a separate branch on `sharma-lead-tracker`.

## Layout

- `app/` — phone-first queue (P2)
- `worker/` — tables and endpoints (P1); Steve deploys this, Jarvis does not run deploy tools
- `migrate/` — import tools and fake fixtures only (P3)
- `mock/` — local mock of the API for UI work

Full build plan: `/workspace/pipeline-phase1/JARVIS-PIPELINE-PLAN.md` on the box.
