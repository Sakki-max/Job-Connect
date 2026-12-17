# JobConnect — Vanilla HTML, CSS & JavaScript

A premium dark-and-neon job portal frontend built with plain HTML, CSS and JavaScript.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a browser, or use VS Code Live Server for the best local development experience.

No npm install or build step is required.

## Pages
- `index.html` — landing page and featured opportunities
- `jobs.html` — search, filters and sorting
- `job-details.html` — job details, save and apply
- `login.html` / `register.html` — demo account flow
- `dashboard.html` — candidate applications and saved jobs
- `recruiter.html` — post and manage job listings

## Demo functionality
- Jobs, accounts, saved jobs and applications persist in browser LocalStorage.
- Register as a job seeker or recruiter.
- A signed-in job seeker can save and apply to jobs.
- A signed-in recruiter can publish and delete their own listings.
- Search and filters work against the local job dataset.

## Important production note
This is a frontend-only demo. Authentication is not secure because demo passwords are stored in LocalStorage. Data is only available in the current browser. Before production, connect a real backend/database, secure authentication, file upload/storage for resumes, server-side validation, and authorization rules.

## Customize
Edit the seed job data in `js/app.js`, colors and typography in `css/style.css`, and page markup in the HTML files.
