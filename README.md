> **Note:** This is an earlier ULTRON UI prototype. The main, actively developed project is **[Ultra-Ultron-UI-](https://github.com/Hunter70707/Ultra-Ultron-UI-)** — start there.

# ULTRON — Stitch Sci-Fi Desktop Interface

**Think • Command • Achieve** — Your Intelligent Digital Assistant

![ULTRON Stitch Interface](assets/banner.jpg)

The Google Stitch design export of ULTRON, packaged as a runnable Windows app:
**25 full-size screens** in one cinematic sci-fi interface — Home Command Center,
AI Chat, Voice Assistant, Command Center, AI Agents, Model Center, Research Studio,
Knowledge Base, Computer Control, Browser, File Manager, Developer Studio,
Workflow Builder, Automation Center, Integrations, Projects & Tasks, Memory Center,
Task History, Notifications, System Monitor, Security Center, API & Free Usage,
Authentication, Floating Assistant and Settings.

## Download

Windows exe is in **[Releases](https://github.com/Hunter70707/ULTRON-Stitch/releases)** —
download `ULTRON-Stitch.exe`, double-click, keep the console window open.
The exe carries the ULTRON icon and serves the interface locally in your browser.

## Honest state

Interactive UI prototype from the Stitch export. No AI model, cloud backend or
PC-control bridge is connected yet. Free-only policy: no paid models, no paid
fallback. Tailwind is bundled locally (`assets/tailwind.js`); Google Fonts load
online and fall back to system fonts offline.

## Structure

- `index.html` — app shell with screen navigation
- `screens/<name>/code.html` — the 25 Stitch screens (original export code)
- `assets/` — deduplicated, compressed screen images + icon + Tailwind
- `DESIGN_SYSTEM.md` — the Stitch design system document
- `main.go` — Windows exe wrapper (local server + browser launch)
- `ultron.ico` — exe icon source

Original export: `stitch_ultron_sci_fi_desktop_interface.zip` (Google Stitch).
Duplicate images across screens were deduplicated and compressed for the exe;
screen code is otherwise the export's own.
