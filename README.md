# Generation Tree

An interactive, visual **Generation Tree** web app built for large family trees.

## Features
- **Name-only compact cards** with auto-arranged generations and orthogonal connectors.
- **Branch collapse & expand** (`-` / `+`) plus Expand All / Collapse Outer controls for big trees.
- **Person photo uploads** (auto-cropped to crisp circular thumbnails and resized for lightweight storage).
- **Optimized Account Access**:
  - **First-Time Admin Setup**: The first account created becomes the **Admin** (full add, rename, delete, photo upload, suggestion approval, and user-role management).
  - **Viewer**: Any additional Sign Up starts as **Viewer** (browse, add notes, and submit name or photo suggestions for Admin approval).
  - **Guest**: Clean read-only viewing.
- **Search, List view, Print / PDF, and JSON backup import/export**.
- **Custom app icon & PWA manifest** included (`icons/icon-192.png`, `icons/icon-512.png`).

> **Note on storage:** Accounts, roles, photos, and tree data are currently saved locally in the browser (`localStorage`). To sync one shared live tree across multiple phones, connect a backend such as Firebase or Supabase.

## Deploy on GitHub Pages
1. Upload these files to the `main` branch of your GitHub repository.
2. Go to **Settings -> Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch** (`main` / `/ (root)`) and click **Save**.
