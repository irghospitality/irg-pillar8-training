# Pillar 8 — People Management & HR Excellence (Training Portal)

A static web app for the **Pillar 8: People Management & HR Excellence** certification, part of the IRG Legacy Leadership Institute. Trainees log in with an Employee ID, work through the modules for each of the four certification levels, and the reviewer signs off their work — all in the browser, no server required.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Entry point — loads fonts, data, and the app |
| `styles.css` | All styling (the parchment / gold certification look) |
| `modules.js` | All module content + the four certification tracks (`CERTS`) |
| `app.js` | The app: login, tracks, modules, progress, manager mode |
| `test_smoke.js` | Optional headless test (`node test_smoke.js`) — not needed to run the site |

## Deploy to GitHub Pages

1. Create a new repo, e.g. **`irg-pillar8-training`**, under the `irghospitality` account.
2. Upload `index.html`, `styles.css`, `modules.js`, and `app.js` to the repo root and commit.
3. **Settings → Pages → Source: Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, Save.
4. Live at **`https://irghospitality.github.io/irg-pillar8-training/`**.

The course-link modules already point to your existing trainings (handbook, harassment, Sling, Branch, Toast).

## How it works

- **Login** — a trainee enters their Employee ID and name. Returning with the same ID resumes where they left off.
- **Leadership Development Path** — the four certification tracks (Shift Leader → Business Leader → General Manager → Performance Coach). Each level unlocks when the previous one is complete.
- **Modules** — each has a self-paced Part 1 (why it matters, objectives, content, an "Apply It" scenario, and a knowledge check with model answers and self-ratings) and a Part 2 review/sign-off. Answers save automatically.
- **Manager mode** — reached from the login screen and **protected by a password (currently `1306`)**. Look up a trainee, read their answers, and mark each module *reviewed & signed off* with your name and the date. A level shows **Certified** once every module in it is signed off.

### Changing the manager password

Open `app.js` and edit this line near the top:

```js
var MGR_PASS = "1306";
```

**Note on the password:** because this is a static site, the check runs in the browser and the password is visible to anyone who reads the page source or the public repo. It's a light gate to keep trainees out of manager mode on a shared device — not strong security. No trainee data is stored on GitHub (it lives on each device), so nothing sensitive is exposed. For true access control you'd add a backend (see below).

## Data, privacy & moving between devices

Progress is stored in the browser's **localStorage**, keyed by Employee ID — so it lives on the device where the trainee worked. To review a trainee's work on a different device: in manager mode, open the trainee, click **Export this trainee's progress** (downloads a small `.json`), then on your device use **Import progress file**.

## Optional upgrade: cross-device sync + a central roster

To have progress sync automatically and see the whole roster from one screen, add a lightweight backend (Firebase or Supabase, both free tiers). The seam is small: all reads/writes go through `readJSON` / `writeJSON` and `loadProgress` / `saveProgress` in `app.js`.

## Customizing

- **Colors** — defined once at the top of `styles.css` under `:root`.
- **Certification names / roles** — the `CERTS` map in `modules.js`.
- **Course links** — the `courses` arrays in `modules.js`.
- **Module content** — the `MODULES` array in `modules.js`.

> Minimum-wage / labor-law figures in Module 8.17 are current as of mid-2026. Florida's minimum wage rises on September 30, 2026 — the module flags this. Review periodically.
