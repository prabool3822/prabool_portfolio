# Prabool Bharti — Portfolio

This is a modern, responsive single-page portfolio built with HTML & CSS (Bootstrap-inspired styles).  
It showcases projects, skills (animated skill bars), education and contact details. The hero uses a personal photo (`myimage.jpg`) — keep that file in the same folder as `index.html`.

## Project Structure

portfolio/
├─ index.html
├─ myimage.jpg
├─ README.md
└─ (optional assets / images)


## Features

- Modern responsive design
- Hero with personal photo
- Animated skill bars (AWS, DevOps, Prometheus/Grafana)
- Hover & animated project cards
- Simple contact form (demo)
- Works locally with Live Server
- Can be hosted free on Firebase Hosting

## How to run locally (VS Code)

1. Open the project folder in VS Code.
2. Install the **Live Server** extension (Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server** or click **Go Live** at bottom-right.
4. Site opens at `http://127.0.0.1:5500/` (or similar). Edit files and Live Server auto-reloads.

## How to deploy to Firebase Hosting (quick)

> Prerequisites: Node.js & npm installed, a Google account.

1. Install Firebase CLI:
   ```bash
   npm install -g firebase-tools
