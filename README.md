[README.md](https://github.com/user-attachments/files/35846205/README.md)
# ENG2005 Mastery Hub

Standalone HTML site, no build, external libraries, keys or server required. Open index.html in a browser. The site indexes Monash's 2026 lecture and workbook references, but does not redistribute the course PDFs. Original summaries and numeric starter questions are supplementary.

## Publish with GitHub Pages
1. Create a new repository named `ENG2005-Mastery-Hub` on your GitHub account (public if using free GitHub Pages).
2. Upload `index.html` to the root of `main` and commit. The file is self-contained; data.js is not needed.
3. Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save. GitHub will display the published URL when deployment succeeds.
4. If moving from local HTML to Pages, export the progress backup first, then import on the new site. Storage is per browser and origin.

## Calendar and study tasks
Open Study planner, import the private calendar snapshot JSON separately; never commit it or progress backups to a public repo. Use Copy calendar refresh prompt in ChatGPT (connected Calendar required) to obtain another busy-only snapshot. All-day events must be busy to appear in free/busy results; explicitly block holidays that are not busy. Add UNI tasks directly or use the workload update prompt and import JSON. Planner allocates up to your daily and weekly caps, with deadlines first, then reviews and new study. The calendar is not live-synced and no calendar events are created by the site.

## Mastery
Evidence weighted 10/15/20/25/30; most recent five entries per stage, assistance penalties, independent delayed test gate. Original numeric checks are not full official exam questions. For unfamiliar written problems, use the tutor prompts and manually enter marks/evidence. Track numbered workbook questions including their subparts together. Current exam date is a placeholder. No progress is pre-assumed.
