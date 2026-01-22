# CPE 411L Activity #3: VibeCheck API + Button Smash UI (Node.js + GitHub Workflow)

In this activity, you will build a tiny **Node.js + Express** backend API and a simple **frontend page** with buttons that fetch data from your API. You will also practice a real GitHub workflow using **feature branches** and **Pull Requests**.

---

## Quick view (what you will build)

### Backend API (Express)
Required endpoints:
- `GET /api/fortune` -> returns `{ fortune: "..." }`
- `GET /api/joke` -> returns `{ joke: "..." }`
- `GET /api/vibe?mood=happy|tired|stressed` -> returns `{ mood, emoji, message }`
- `POST /api/smash` -> increases a counter and returns `{ smashes: number }`
- `GET /api/smashes` -> returns `{ smashes: number }`
- `GET /api/secret?code=411L` -> returns a hidden message if code is correct

### Frontend UI (HTML + JS)
A page with buttons that:
- calls the API (fetch)
- prints the returned JSON on screen
- includes a **SMASH** button (counter goes up)

---

## Learning goals
- Understand what a server is (listen on a port, respond to requests)
- Create API routes that return JSON
- Use npm to install packages
- Practice GitHub workflow: branch -> commits -> PR -> merge

---

## Requirements
- Node.js installed (check: `node -v` and `npm -v`)
- Git installed
- A GitHub account
- VS Code (recommended)

---

## Required project structure
Your repository must look like this:

```
VibeCheck-<yourname>/
  backend/
    index.js
    package.json
  frontend/
    index.html
    app.js
```

---

## Part 0: Create your GitHub repository

1. Create a new GitHub repository named: `VibeCheck-<yourname>`
2. Clone it to your computer.
3. Inside the repo, create two folders: `backend/` and `frontend/`.

---

## Part A: Backend setup (Express API)

### A1) Install packages
Open a terminal inside the `backend/` folder:

```bash
npm init -y
npm install express cors
```

### A2) Create `backend/index.js`
Copy-paste this starter code. You may edit the arrays/messages to make it more fun.

```js
/**
 * VibeCheck API (CPE 411L)
 *
 * This server:
 * - runs on your computer (localhost)
 * - listens on a port (default: 3000)
 * - responds to browser requests (endpoints) using JSON
 */

const express = require("express");
const cors = require("cors");

const app = express();
const PORT = 3000;

// CORS lets your frontend page call your backend API.
app.use(cors());

// This allows Express to read JSON bodies (used for POST requests).
app.use(express.json());

// Data pools (random picks). You can customize these.
const fortunes = [
  "You will debug it in 5 minutes... after 55 minutes of panic.",
  "Your next commit will be clean and meaningful.",
  "A bug will disappear when you add one console.log().",
  "You passed the vibe check today. 😎",
];

const jokes = [
  "Why did the developer go broke? Because they used up all their cache.",
  "My code has two moods: works or why-is-this-happening.",
  "I told my program a joke... it just threw an exception.",
];

const vibeMap = {
  happy: { emoji: "😄", message: "Keep going - you're shipping greatness!" },
  tired: { emoji: "🥱", message: "Hydrate. Stretch. Then commit." },
  stressed: { emoji: "😵‍💫", message: "Breathe. One bug at a time." },
};

// Smash counter (stored in memory for now)
let smashes = 0;

// GET /api/fortune -> returns one random fortune
app.get("/api/fortune", (req, res) => {
  const pick = fortunes[Math.floor(Math.random() * fortunes.length)];
  res.json({ fortune: pick });
});

// GET /api/joke -> returns one random joke
app.get("/api/joke", (req, res) => {
  const pick = jokes[Math.floor(Math.random() * jokes.length)];
  res.json({ joke: pick });
});

// GET /api/vibe?mood=happy|tired|stressed
app.get("/api/vibe", (req, res) => {
  const mood = (req.query.mood || "").toLowerCase();
  const vibe = vibeMap[mood];

  if (!vibe) {
    return res.json({
      mood: mood || "unknown",
      emoji: "🤔",
      message: "Try mood=happy, tired, or stressed.",
    });
  }

  res.json({ mood, ...vibe });
});

// POST /api/smash -> increases counter and returns the updated value
app.post("/api/smash", (req, res) => {
  smashes += 1;
  res.json({ smashes });
});

// GET /api/smashes -> returns current counter
app.get("/api/smashes", (req, res) => {
  res.json({ smashes });
});

// GET /api/secret?code=411L -> hidden message if code is correct
app.get("/api/secret", (req, res) => {
  const code = req.query.code;

  if (code === "411L") {
    return res.json({ message: "🎉 Secret unlocked: +10 luck on your next merge!" });
  }

  res.status(403).json({ message: "Nope 😄 Try code=411L" });
});

// Start server
app.listen(PORT, () => {
  console.log(`VibeCheck API running at http://localhost:${PORT}`);
});
```

### A3) Run the backend

```bash
node index.js
```

Expected terminal output:

```
VibeCheck API running at http://localhost:3000
```

### A4) Quick endpoint tests (browser)
Open these in your browser:
- `http://localhost:3000/api/fortune`
- `http://localhost:3000/api/joke`
- `http://localhost:3000/api/vibe?mood=happy`
- `http://localhost:3000/api/smashes`

---

## Part B: Frontend setup (Button UI)

### B1) Create `frontend/index.html`

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>VibeCheck 411L</title>
</head>
<body>
  <h1>VibeCheck 411L</h1>
  <p>Click buttons. This page will fetch data from your Node.js API.</p>

  <div>
    <button id="btnFortune">🔮 Fortune</button>
    <button id="btnJoke">😂 Joke</button>
    <button data-mood="happy" class="btnMood">😄 Happy</button>
    <button data-mood="tired" class="btnMood">🥱 Tired</button>
    <button data-mood="stressed" class="btnMood">😵‍💫 Stressed</button>
    <button id="btnSmash">💥 SMASH!</button>
    <button id="btnSecret">🕵️ Secret</button>
  </div>

  <h2>Output</h2>
  <pre id="out">Ready...</pre>

  <script src="app.js"></script>
</body>
</html>
```

### B2) Create `frontend/app.js`

```js
// This file controls the buttons.
// Each button calls the backend API and prints the result on screen.

const out = document.getElementById("out");

// If your backend runs locally, keep this.
const API_BASE = "http://localhost:3000";

function show(obj) {
  out.textContent = typeof obj === "string" ? obj : JSON.stringify(obj, null, 2);
}

async function getJSON(url) {
  const res = await fetch(url);
  return res.json();
}

document.getElementById("btnFortune").addEventListener("click", async () => {
  const data = await getJSON(`${API_BASE}/api/fortune`);
  show(data);
});

document.getElementById("btnJoke").addEventListener("click", async () => {
  const data = await getJSON(`${API_BASE}/api/joke`);
  show(data);
});

document.querySelectorAll(".btnMood").forEach(btn => {
  btn.addEventListener("click", async () => {
    const mood = btn.dataset.mood;
    const data = await getJSON(`${API_BASE}/api/vibe?mood=${mood}`);
    show(data);
  });
});

document.getElementById("btnSmash").addEventListener("click", async () => {
  const res = await fetch(`${API_BASE}/api/smash`, { method: "POST" });
  const data = await res.json();
  show({ message: "SMASH registered 💥", ...data });
});

document.getElementById("btnSecret").addEventListener("click", async () => {
  const data = await getJSON(`${API_BASE}/api/secret?code=411L`);
  show(data);
});
```

### B3) Run/test the frontend
- Make sure your backend is running.
- Open `frontend/index.html` in your browser.
- Click at least 2 buttons and confirm the output changes.

---

## GitHub workflow requirements (graded)

### Branching rules (minimum 3)
Create and use these branches:
1. `feature/api-routes`
2. `feature/smash-counter`
3. `feature/frontend-ui`

### Commit rules
- At least **2 commits per feature branch**
- Commit messages must be meaningful (example: `add fortune and joke endpoints`)

### Pull Request rules
- Open a PR from each feature branch into `main`
- Partner must leave **at least 1 comment** on each PR (example: "tested locally")
- Merge the PR after review

---

## Screenshot evidence (required)
You will submit a completed DOCX Evidence Sheet with screenshots of:
- folder structure
- `npm install` success
- server running (`node index.js` + terminal message)
- endpoint outputs in browser
- UI output with at least 2 button clicks
- GitHub branches, commit history, PRs merged
- README present

---

## Submission
Submit BOTH:
1. GitHub repo link
2. Completed DOCX Evidence Sheet

---

## Rubric (40 points)
- Backend endpoints complete and correct: **15**
- Frontend buttons fetch and display results: **10**
- GitHub workflow (branches, commits, PRs, merges, comments): **10**
- README quality (run steps + endpoint list): **5**

---

## Tips (common fixes)
- Stop the server with `Ctrl + C`.
- If port 3000 is already used, change `PORT` to 3001.
- If you see `Cannot find module 'express'`, run `npm install` inside `backend/`.

Have fun - make your fortunes/jokes extra creative.
