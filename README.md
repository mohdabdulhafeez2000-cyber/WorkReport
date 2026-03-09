# Work Reporter

A clean, private daily & weekly work reporting tool. Built as a static website — no backend needed.

## Features

- 🔐 Password-protected login (session-based)
- 📅 Daily reports with date logging
- 📆 Weekly reports with week number & date range
- ✏️ Rich text editor: bold, italic, underline, font size, text colour, bullet lists, alignment
- 💾 Persistent storage via `localStorage` (survives page refresh)
- 🖊️ Edit any past entry via modal
- 🗑️ Delete entries
- 📱 Responsive layout

---

## Getting Started

### Open locally
Just open `index.html` in your browser. No server required.

### Open in VS Code
```
File → Open Folder → select the `work-reporter` folder
```
Install the **Live Server** extension, then right-click `index.html` → **Open with Live Server**.

---

## Deploy to GitHub Pages

1. Create a new GitHub repository (public or private)
2. Push all files:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
3. Go to **Settings → Pages → Source**: select `main` branch, root `/`
4. Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`

---

## Changing the Password

### Option A — Change default in code
Open `js/app.js` and find this line near the top:

```js
const DEFAULT_PASSWORD = "reporter2024";
```

Change `reporter2024` to your preferred password, save, and re-deploy.

> **Note:** If you've already logged in once, the old hash is cached in `localStorage`. Clear it by opening the browser console and running:
> ```js
> localStorage.removeItem("wr_password_hash");
> ```

### Option B — Set via browser console (one-time)
After opening the site, open the browser console (F12) and run:
```js
localStorage.setItem("wr_password_hash", simpleHash("your_new_password"));
```

---

## File Structure

```
work-reporter/
├── index.html          # Main HTML
├── css/
│   └── style.css       # All styles
├── js/
│   └── app.js          # All logic
└── README.md
```

---

## Data Storage

All reports are stored in your **browser's `localStorage`**. They persist across page refreshes but are:
- Tied to the browser and device
- Not synced between devices

If you need multi-device sync, consider deploying and using the same browser profile, or upgrading to a backend solution.

---

## Privacy Note

The password protection is session-based — it prevents casual access but is not cryptographically secure. For sensitive workplace data, consider hosting on a private server with HTTPS.
