# 🐎 Meadows of Wright Farm — HOA Website

**Official neighborhood website for the Meadows of Wright Farm Homeowners Association**  
*Springfield Township, Ohio — Thoroughbred Ln · Appaloosa · Clydesdale*

---

## 🌐 Live Site

Once published, your site will be available at:
```
https://<your-github-username>.github.io/meadows/
```

---

## 📋 How It Works

This site has two parts:

| Part | Where it runs | Purpose |
|------|--------------|---------|
| **Public website** (`index.html`) | GitHub Pages (free, always online) | Residents browse news, events, documents |
| **Admin panel** (`admin.html`) | Your local computer only | Trustees manage all content |

**The workflow:**
1. Run the server locally → make changes in the admin panel
2. `git push` → GitHub Pages updates the live site automatically

---

## 🚀 Publishing to GitHub Pages

### Step 1 — Make sure your repo is on GitHub
If you haven't already pushed this to GitHub:
```bash
git add .
git commit -m "Initial HOA website"
git push origin main
```

### Step 2 — Enable GitHub Pages
1. Go to your repo on GitHub: `github.com/<your-username>/meadows`
2. Click **Settings** → scroll down to **Pages** (left sidebar)
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait ~60 seconds — your site is live!

> **URL will be:** `https://<your-username>.github.io/meadows/`

---

## 💻 Managing Content (Admin Panel)

The admin panel requires the local Python server. No installation needed — Python 3 comes pre-installed on most computers.

### Start the server:
```bash
# Navigate to the project folder
cd /path/to/meadows

# Start the server
python3 server.py
```

Then open your browser to: **http://localhost:8080/admin**

### Stop the server:
Press `Ctrl + C` in the terminal.

---

## 📝 How to Update the Live Site

After making changes in the admin panel:

```bash
# 1. See what changed
git status

# 2. Stage all changes (data files, uploads, etc.)
git add .

# 3. Describe what you changed
git commit -m "Add July HOA meeting event"

# 4. Push to GitHub → site updates automatically in ~60 seconds
git push
```

That's it! Residents will see the updated content at your GitHub Pages URL.

---

## 📁 Project Structure

```
meadows/
├── index.html          ← Public website (what residents see)
├── admin.html          ← Admin panel (trustees only, local use)
├── style.css           ← Public site styles
├── admin.css           ← Admin panel styles
├── app.js              ← Public site JavaScript
├── admin.js            ← Admin panel JavaScript
├── server.py           ← Local Python server (no install needed)
├── start.sh            ← Shortcut to start the server
├── hero_banner.png     ← Homepage hero image
├── horse_logo.png      ← Site logo / favicon
├── .nojekyll           ← Tells GitHub Pages not to use Jekyll
├── data/               ← Content files (committed to git = published)
│   ├── announcements.json
│   ├── events.json
│   ├── board.json
│   └── documents.json
└── uploads/            ← Uploaded documents (committed = downloadable)
```

---

## 🛠️ Admin Panel Features

| Section | What you can do |
|---------|----------------|
| **Announcements** | Post news & alerts with Normal or High priority |
| **Events** | Schedule meetings, community events, planned improvements |
| **Documents** | Upload HOA bylaws, meeting minutes, forms, financials |
| **Board Members** | Keep the Board of Trustees directory current |

---

## 📂 Adding Documents

1. Open Admin → **Documents**
2. Drag & drop a file (PDF, Word, Excel, etc.) or click Browse
3. Fill in the title, category, and optional description
4. Click **Upload Document**
5. Run `git add uploads/ data/documents.json` → `git commit` → `git push`
6. Residents can now download the file from the live site

---

## ❓ Frequently Asked Questions

**Q: Do residents need to create accounts?**  
A: No. The public website is fully open — no login required.

**Q: Is the admin panel password-protected on the live site?**  
A: The admin panel is visible but all write operations are disabled on GitHub Pages (it shows a banner explaining this). Only trustees with local server access can make changes.

**Q: How do I update the number of homes in the stats bar?**  
A: Open `app.js` and find `homesEl.textContent = '—';` — change `'—'` to the actual number (e.g., `'47'`).

**Q: How do I change the HOA email address?**  
A: Open `index.html` and search for `board@meadowswrightfarm.org` — replace with your real email.

**Q: Can I add more streets to the contact form dropdown?**  
A: Yes — open `index.html`, find the `<select id="contact-street">` section, and add `<option>` entries.

---

## 🐴 About This Neighborhood

The Meadows of Wright Farm is situated on the grounds of the historic Wright Farm in Springfield Township, Ohio. The street names — **Thoroughbred Lane**, **Appaloosa**, and **Clydesdale** — pay homage to the farm's equestrian heritage.

---

*Built for the Meadows of Wright Farm HOA Board of Trustees*
