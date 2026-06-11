# STL Library Wiki

A locally-hosted web app for cataloguing, browsing, and managing a large STL
model library — search, filter, tag, preview in 3D, and plan your prints.
Everything runs **locally**; your library never leaves your machine.

> Looking for the code, releases, or to file an issue? See the
> [main repository](https://github.com/RBStephenson/STL-Inventory).

## What it does, in one paragraph

Point STL Library at the folder(s) where your STL files live (external drives, a
NAS, wherever). It walks the folders, detects each model, pulls in preview
images and any metadata it can find, and builds a searchable library. From
there you can filter by creator, scale, type, or tag; mark favorites; queue
models to print; track what you've already printed; preview STLs in 3D;
assemble multi-part builds; and group models into named **collections**.

## Start here

| Page | What's inside |
|------|---------------|
| **[[Getting Started]]** | Download, run, point it at your drives, and run your first scan |
| **[[Feature Guide]]** | Every screen and what it does — Library, Triage, favorites, print queue, collections, Kit Builder, enrichment, Paint Shelf |
| **[[Scanning and Folder Structure]]** | How the scanner finds your models, the folder layout it expects, custom layouts, and automatic tagging |
| **[[Docker Drive Mounts]]** | Configuring drive mounts in Docker mode — container vs. host paths, read-only mounts, adding drives |
| **[[Troubleshooting and FAQ]]** | Models not showing up, wrong thumbnails, rescan vs. full scan, backups, and other common questions |
| **[[Roadmap]]** | What's shipped and what's planned next |

## Install in 30 seconds (standalone)

1. Download the binary for your OS from the
   [Releases page](https://github.com/RBStephenson/STL-Inventory/releases)
   (`stl-library-windows.exe` / `stl-library-linux`).
2. Run it — your browser opens to **http://localhost:8484**.
3. Open **Settings**, add the folder(s) where your STLs live.
4. Click **Scan Library**. Models appear within a few minutes.

Full walkthrough (and the Docker alternative) on **[[Getting Started]]**.

## Stack

- **Backend**: Python 3.12 + FastAPI + SQLAlchemy + SQLite
- **Frontend**: React 18 + Vite + TypeScript + TailwindCSS
- **Proxy**: nginx (Docker mode)

---

*This wiki mirrors the in-repo [`docs/`](https://github.com/RBStephenson/STL-Inventory/tree/main/docs)
folder and the in-app **Help** page. When features change, all three are kept in
sync.*
