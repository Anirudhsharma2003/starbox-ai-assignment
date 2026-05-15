# File Explorer

A VS Code-style file explorer built as a single-page web app.

## Features

- ✅ Create files (root-level via toolbar, or inside any folder via hover actions)
- ✅ Create folders (root-level via toolbar, or inside any folder via hover actions)
- ✅ Edit files (click a file to open it in the editor with live content editing)
- ✅ Rename files and folders (inline rename on hover → "Rename" button)
- ✅ Delete files and folders (with confirmation modal)
- ✅ Nested folders (unlimited depth)
- ✅ Multi-tab editor with close buttons
- ✅ Breadcrumb navigation
- ✅ Line numbers in editor
- ✅ VS Code dark theme aesthetic

## Setup

No build step required. This is a self-contained single HTML file.

### Option A — Open directly
Just open `index.html` in any modern browser.

### Option B — Serve locally
```bash
npx serve .
# or
python3 -m http.server 8080
```
Then open http://localhost:8080

## Deployment

Deploy the `index.html` file to any static host:
- **GitHub Pages**: push to a repo, enable Pages in settings
- **Netlify**: drag & drop the folder at netlify.com/drop
- **Vercel**: `npx vercel` in this directory

## Tech Stack

- React 18 (via CDN, no build step)
- Babel standalone (JSX transform in browser)
- Plain CSS (VS Code design tokens)
- No file-tree libraries used

## No LLM used

*(Replace this line with your actual chat history file as per submission rules.)*
