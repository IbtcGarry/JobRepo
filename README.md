# JobTest: Startup Job Board with Map Search

**Live site:** https://jobtest-beta.vercel.app

JobTest is a full-stack job board for early-stage startups. Job seekers can search and filter
jobs, browse them on a map like an apartment-hunting site, and apply with their profile and
resume. Employers can create a company page, post jobs, and review applicants on a pipeline
board.

![JobTest front page](docs/screenshots/home.png)

## Features

- **Accounts:** sign up and log in with a username and password, with separate onboarding for job seekers and employers.
- **Job board:** keyword and location search plus filters for role, workplace (remote / hybrid / on-site), job type, experience, company size, salary, skills, date posted, equity and visa sponsorship.
- **Map search:** salary "price tag" pins, pins that cluster as you zoom out, "Near me", a distance radius, and "search as I move the map". The whole search is saved in the URL so it can be shared.
- **Companies:** company pages with logo, locations and bio; owners can invite recruiters by username.
- **Posting jobs:** every job needs a real street address, checked against OpenStreetMap and saved with latitude/longitude for the map.
- **Applications:** apply with screening questions, track your applications, and let employers move applicants through a drag-and-drop pipeline.
- **Messaging, alerts and moderation:** live messages, job alerts from saved map searches, and a reports page for moderators.

![Map search](docs/screenshots/map-search.png)

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | Angular 21, TypeScript, SCSS |
| Backend | Appwrite (auth, database, file storage) and a Node.js Appwrite Function for notifications |
| Maps | Leaflet with OpenStreetMap tiles and geocoding |
| Hosting | Vercel: every push to `main` deploys automatically |

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a diagram of how the pieces connect.

## How I Built It

I started by scaffolding the Angular frontend and connecting it to an Appwrite project, then set
up Vercel so every push to GitHub goes live. Next I built the login system with route guards, so
logged-out users can't open private pages. I designed the front page and job board, then built
the data side: profiles, companies, job posts and applications, all stored in Appwrite. The map
search was the biggest feature: it reuses the same filters as the job board, but also tracks the
map's visible area, clusters nearby pins, and keeps the search in the URL. Finally I added a
Node.js Appwrite Function that runs every hour to send job alerts and close expired jobs.

## Timeline

| Date | Milestone |
|---|---|
| Oct 17, 2026 | Scaffolded the Angular app, connected Appwrite, deployed to Vercel, and added the login system |
| Oct 18, 2026 | Built the front page and job board with in-depth filters |
| Oct 19, 2026 | Added profiles, companies, job posting, applications, the company admin page and map search |
| Oct 20, 2026 | Finished the roadmap: onboarding, saved jobs, the application pipeline, messaging, job alerts and moderation |

The full task list is in [CHECKLIST.md](CHECKLIST.md) and future plans are in [ROADMAP.md](ROADMAP.md).

## Bugs Fixed and Challenges

- **Vercel builds failing:** the build broke on platform-specific dependencies, so I switched the Vercel install step to `npm install` and moved the Vercel config to the repo root.
- **Appwrite SDK build warnings:** Angular rejected the Appwrite SDK's CommonJS dependencies until I allowed them in the build settings.
- **Phone list on the map page:** on phones the map is hidden, but the list was still being limited to the hidden map's area, so jobs were missing. The list now ignores the map's bounds when the map isn't shown.
- **Equity filter:** jobs with an equity value of "0" or "none" were counted as offering equity. They're now treated as no equity.
- **Simplifying login:** email verification and password reset added complexity a demo site didn't need, so I switched to username + password accounts.

## Run It Locally

```bash
git clone https://github.com/IbtcGarry/JobRepo.git
cd JobRepo/frontend
npm install
npm start
```

Then open http://localhost:4200. See [DEVELOPING.md](DEVELOPING.md) for the full developer guide.
