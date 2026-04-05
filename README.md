# LANDrive 🌐

A Google Drive-like LAN file sharing desktop app built with Electron.

---

## Features
- 📁 Browse, upload, download, rename, delete files & folders
- 🔄 Real-time updates across all connected clients via Socket.io
- 🌐 Browser access — anyone on your WiFi can visit your IP to access files
- 🖱️ Drag & drop upload with progress bar
- 📊 Grid & list view
- ⚙️ Change shared folder from settings
- 🖥️ Native Windows app (.exe installer)

---

## Requirements

- **Node.js** v18 or newer → https://nodejs.org
- **Windows** (for .exe build) — also works on Mac/Linux

---

## Setup

```bash
# 1. Enter the project folder
cd landrive

# 2. Install dependencies (takes 1-2 minutes)
npm install

# 3. Run in dev mode (no build needed)
npm start
```

---

## Build the .exe installer

```bash
npm run build
```

The installer will be created in the `dist/` folder:
- `dist/LANDrive Setup 1.0.0.exe` — Windows NSIS installer

Double-click the `.exe` to install. It creates a Start Menu shortcut and optionally a desktop shortcut.

---

## How to use

1. **Launch LANDrive** — the app starts and automatically:
   - Creates a `LANDrive` folder in your home directory
   - Starts a local HTTP server on port **7070**

2. **Share files** — copy the URL shown at the top (e.g. `http://192.168.1.5:7070`)

3. **Access from phone/laptop** — open that URL in any browser on the same WiFi

4. **Change shared folder** — click Settings (⚙️) in the sidebar → Change Folder

---

## Project Structure

```
landrive/
├── src/
│   └── main/
│       ├── main.js        ← Electron main process
│       ├── server.js      ← Express + Socket.io file server
│       └── preload.js     ← IPC bridge (main ↔ renderer)
├── public/
│   └── index.html         ← Full UI (renderer process)
├── package.json
└── README.md
```

---

## Troubleshooting

**Port 7070 already in use?**
Edit `serverPort` in `src/main/main.js` to any free port.

**Firewall blocking access?**
Allow Node.js or port 7070 through Windows Firewall when prompted.

**Build fails?**
Make sure you have enough disk space and run `npm install` again.
