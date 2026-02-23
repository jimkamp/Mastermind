# 🎮 Mastermind · University of Michigan

A Michigan-themed Mastermind code-breaking puzzle game with per-player stat tracking.

## Features

- 🎨 Configurable slots (2–8), colors (4–8), and max guesses (4–15)
- 👤 Per-profile statistics for **Jim**, **Carla**, and **Other**
- 🖱️ Click-to-cycle, drag-and-drop, and color picker controls
- 📊 Persistent stats via localStorage
- 📱 Mobile-friendly responsive design
- ⚡ Installable as a Progressive Web App (PWA)

---

## 🚀 Deploy in 1 Minute

### Option 1: Netlify (Recommended — Free, No Account Needed)

1. Go to **[netlify.com/drop](https://app.netlify.com/drop)**
2. Drag and drop this entire `mastermind-app` folder onto the page
3. Your game is live at a `*.netlify.app` URL instantly ✅

To get a custom URL, create a free Netlify account and rename the site.

---

### Option 2: Vercel (Free)

```bash
npm install -g vercel
vercel
```

Follow the prompts — your app deploys in ~30 seconds at a `*.vercel.app` URL.

---

### Option 3: GitHub Pages (Free, Static Only)

1. Create a new GitHub repository
2. Push this folder's contents to the `main` branch
3. Go to **Settings → Pages → Source: main branch / root**
4. Your game is live at `https://yourusername.github.io/your-repo-name`

> Note: For GitHub Pages, no server is needed — `index.html` works as a static file.

---

### Option 4: Railway (Free tier available)

1. Go to **[railway.app](https://railway.app)** and sign in with GitHub
2. Click **New Project → Deploy from GitHub Repo**
3. Select this repository — Railway auto-detects Node.js
4. Your app is live at a `*.railway.app` URL

---

### Option 5: Run Locally

```bash
# Install dependencies
npm install

# Start the server
npm start

# Open your browser to:
# http://localhost:3000
```

---

## 📁 File Structure

```
mastermind-app/
├── index.html        ← The entire game (self-contained)
├── manifest.json     ← PWA manifest
├── server.js         ← Express server (for Node deployments)
├── package.json      ← Node.js project config
├── netlify.toml      ← Netlify deployment config
├── vercel.json       ← Vercel deployment config
├── .gitignore
└── README.md
```

---

## 🛠️ Customization

- **Add profiles**: Edit the profile buttons in `index.html` (search for `profileJim`)
- **Change colors**: Edit `ALL_COLORS` array in `index.html`
- **Change branding**: Update the title, subtitle, and Block M in the `<header>`

---

## 📱 Install as App (PWA)

On mobile, tap **Share → Add to Home Screen** to install Mastermind as a native-feeling app icon. On desktop Chrome, click the install icon in the address bar.

---

*Go Blue! 〽️*
