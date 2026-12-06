# MattDay

Habit tracker, one-day tasks, time tracker, daily time-blocking planner and a dashboard, all in one offline-first app that works on phone and PC. No server, no build step, no dependencies.

## Deploy on GitHub Pages
1. Create a new GitHub repository and upload every file in this folder to the root.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Open `https://<your-username>.github.io/<repo-name>/` and use your browser's **Install** option (Chrome/Edge: install icon in the address bar; iOS Safari: Share → Add to Home Screen).

## Features
- **Today**: habits with streaks, plus tasks that belong to a single day (move one to the next day with →).
- **Planner**: 24-hour timeline for time blocks, with your tracked time shown beside it.
- **Timer**: start and stop sessions by label.
- **Dashboard**: completion rings, 7-day chart, 12-week habit heatmap, streaks, time per label.
- **Offline**: a service worker caches the app; data lives in your browser's localStorage.

## Moving data between devices
Data stays on each device. Use **Export data** on one device and **Import data** on another (import replaces the data there).

## Updating
Change `CACHE` name `mattday-v1` in `sw.js` when you ship a new version so installed copies refresh.
