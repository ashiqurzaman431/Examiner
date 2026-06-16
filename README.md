# Examiner 📋

**Examiner** is an open source HTML-based web app created by **Ashiqur Zaman Arshad** — a botany graduate, self-made developer.

Examiner allows its users — teachers and students — to build and manage digital exam systems in advanced, imaginable ways.

---

## Features (v0.1 — Foundation)

- **Login Screen** — Google sign-in UI (currently bypassed for direct access)
- **Dashboard** — Recent exam sets and question banks with quick-access cards
- **Exam Window** — Full exam-taking interface with timer, question navigation, answer selection, and progress tracker
- **Question Bank Window** — Topic-based browsing with per-question correct-answer display
- **PWA Ready** — Installable on device, works offline

---

## File Structure

```
examiner/
├── index.html      ← Entire app — HTML, CSS, and JS in one file
├── sw.js           ← Service worker (offline / PWA)
├── manifest.json   ← PWA manifest
└── README.md       ← This file
```

> Everything lives in `index.html` — by design. One file to send, one file to edit, one file to rule them all.

---

## Run Locally

No build step. No framework. No nonsense.

Open `index.html` directly in a browser — or for service worker support, run a local server:

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080`

---

## Deploy on GitHub Pages

1. Push all files to a public GitHub repository
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch → main → / (root)**
4. Click **Save**
5. Visit `https://yourusername.github.io/your-repo-name/`

---

## Roadmap

- [ ] Persistent data (localStorage)
- [ ] Real Google OAuth login
- [ ] Create / Edit exam sets
- [ ] Add / Edit questions in bank
- [ ] Exam result screen with score breakdown
- [ ] Timer auto-submit
- [ ] Import questions from CSV / JSON
- [ ] Tags and difficulty levels on questions

---

## License

Open source. Free to use, modify, and build on.

---

*Built with zero frameworks. Just HTML, CSS, and JavaScript — the way it should be.*
