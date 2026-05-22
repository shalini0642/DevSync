# DevSync - Unified Coding Profile & Progress Tracker

DevSync is a high-fidelity competitive programming and coding statistics aggregator designed to serve as a unified dashboard for developers. It consolidates your submissions, contest ratings, active streaks, and problem-solving analytics from **LeetCode**, **Codeforces**, and **GitHub** into a single, cohesive interface.

This project was built for a **Third-Year B.Tech Web Development** course, demonstrating:
- Interfacing with third-party public/unofficial APIs using asynchronous JavaScript.
- Complex data parsing, aggregation, and caching inside browser `localStorage`.
- High-fidelity interactive UI using Vanilla HTML5 and modern CSS3 (glassmorphic dark theme, CSS custom properties, grid layouts, and micro-animations).
- Client-side data visualization using **Chart.js** and icon styling using **Lucide Icons**.

---

## Key Features

1. **Unified Activity Heatmap**: A combined grid (similar to GitHub's contribution board) showing your daily solved problems and commits across LeetCode, Codeforces, and GitHub.
2. **Platform Performance Cards**: Live statistics cards showing your current ratings, ranking, total solved count, and platform-specific profile summary.
3. **Interactive Visual Charts**:
   - Donut charts representing difficulty distribution (Easy, Medium, Hard).
   - Horizontal bar charts showcasing problem-solving distribution per platform.
4. **Interactive Submission Feed**: A consolidated list of all submissions across all platforms with searching, filtering (by platform, difficulty, tag), and clickable direct links.
5. **Stalk / Compare Mode**: Compare handles side-by-side with another user to compare solved rates and ratings.
6. **Smart Problem Recommender**: Suggests active problems tailored to your Codeforces rating or general LeetCode difficulty.

---

## Technical Architecture

DevSync is designed as a high-performance **Single Page Application (SPA)** that runs entirely on the client-side. This architecture ensures zero server-side maintenance, fast load times, and simple hosting capabilities.

- **Frontend Structure**: `index.html` (Semantic HTML5 structures, modal forms, navigation).
- **Styles**: `style.css` (Glassmorphic panels, CSS variable themes, responsive grid design).
- **Core Logic**: `app.js` (Asynchronous fetches, API aggregators, state management, UI controller).
- **Visual Libraries (CDN)**:
  - **Chart.js** (for rendering analytics).
  - **Lucide Icons** (for beautiful visual interface icons).

---

## Setup & Running Locally

Since this is an SPA, you can run it directly in any modern browser.

### Option 1: Using Python (Recommended)
If you have Python installed, navigate to this project folder in your command prompt and run:
```bash
python -m http.server 8000
```
Then, open your web browser and navigate to:
```
http://localhost:8000
```

### Option 2: Direct Open
Simply double-click the `index.html` file in your file explorer to run it directly inside your default web browser (`file:///.../index.html`).
