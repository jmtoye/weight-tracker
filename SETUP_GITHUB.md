# GitHub Pages Setup for Weight Tracker

## One-Time Setup (5 minutes)

### Step 1: Create a GitHub Repository
1. Go to https://github.com/new
2. Name it `weight-tracker` (or whatever you like)
3. Set it to **Public** (required for free GitHub Pages)
4. Click **Create repository**

### Step 2: Clone and Push Files
Open Terminal on your Mac and run these commands:

```bash
# Navigate to your weight files folder
cd ~/path/to/James\ weight\ files

# Initialize git
git init
git branch -M main

# Add your GitHub repo as remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/weight-tracker.git

# Add the dashboard files
git add index.html weight_data.json
git commit -m "Initial weight tracker dashboard"
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repo on GitHub → **Settings** → **Pages**
2. Under "Source", select **Deploy from a branch**
3. Select **main** branch, **/ (root)** folder
4. Click **Save**
5. Wait 1-2 minutes, then visit: `https://YOUR_USERNAME.github.io/weight-tracker/`

### That's it! Your dashboard is now live.

---

## How the Automation Works

The Cowork shortcut "Update Weight Tracker" will:
1. Scan your folder for new PDF files
2. Extract body composition data from each new PDF
3. Update `weight_data.json` with the new readings
4. Push changes to GitHub (auto-updates the dashboard)

The shortcut runs on your chosen schedule (e.g., daily at 9am).

## Updating After Setup

Each time the shortcut runs, it:
- Reads any new PDFs not already in weight_data.json
- Appends the extracted metrics
- Commits and pushes to GitHub
- Your dashboard at GitHub Pages auto-updates within minutes
