# Altrion website

Company site for **Altrion**: guided ML, VLSI, Robotics and Embedded programs for undergraduate engineers.

- `index.html`: home page
- `careers.html`: careers page with role search and filters (roles are listed in the `JOBS` array inside the file)
- `styles.css`: shared styles
- `favicon.svg`: site icon

Static site, no build step.

## Deploy on Vercel
1. Import this repo at vercel.com/new
2. Framework preset: **Other**, leave build command empty, output directory `.`
3. Deploy

## Editing roles
Open `careers.html`, find `const JOBS = [`, and add, edit or remove entries. Each role has a title, team, location, type, skills, summary, what you will do, and what we are looking for.
