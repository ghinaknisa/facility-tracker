# Facility Service Request System

Web-based system for submitting, tracking, and resolving campus facility complaints.

**Course:** Information Systems Agile Project Management with DevOps (IS 2026)
**Client (Case 4):** Campus Facilities Unit

## Problem
Complaints are sent through WhatsApp or verbal reports. Reporters cannot track progress, and staff cannot prioritize requests, assign work, or review unresolved issues.

## Features
| Role | What they can do |
|---|---|
| **Reporter** | Create an account, log in, submit a complaint (category, location, description, optional photo), edit or cancel it while it is still *New*, follow its status timeline |
| **Admin** | See all complaints, filter them, set priority, assign a technician, change status, delete complaints, manage categories and users, view reports |
| **Technician** | See assigned complaints and update their status (New, In Progress, Resolved) |

Pages: Home, Dashboard, Complaints, Service Requests, Reports (admin), Admin (admin).

## Tech stack
- **Frontend:** HTML5, CSS3, vanilla JavaScript (no build step)
- **Backend and database:** Supabase (PostgreSQL + Auth + Storage). Access rules are enforced by Row Level Security, not by the browser
- **CI:** GitHub Actions (lint, unit tests, build) on every push and pull request
- **Hosting:** Vercel (static site, free plan)

## Project structure
```
index.html                page shell
css/style.css             design system (cream, Cosmos Blue, red accents)
js/config.js              Supabase URL and anon key (you fill these in)
js/store.js               pure logic: validation, status rules, statistics (unit tested)
js/api.js                 all Supabase calls (Auth, database, storage)
js/app.js                 UI, routing, role-based views
supabase/schema.sql       tables, triggers, RLS policies, storage bucket, seed data
test/store.test.js        unit tests
docs/screenshots/         screenshots of the final app
postman/                  API validation collection, environment and guide
.github/workflows/ci.yml  CI pipeline
```

## Tests and CI
```bash
npm run lint
npm test        # Node.js 18+
```
CI runs the same commands (see `.github/workflows/ci.yml`).

## Security notes
- Passwords are handled by Supabase Auth and never stored in this project.
- Row Level Security limits reporters to their own complaints and technicians to assigned ones. Database triggers block role escalation and invalid status changes.
- Photos go to a private bucket (JPG/PNG, max 2 MB) and are shown through short-lived signed links.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the branching strategy.
