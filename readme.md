
# ⚡ setup-reactApp-to-electronApp

**Transformez votre application React + Vite en une application desktop multiplateforme grâce à Electron.**  
Ce projet est une base moderne, rapide et intuitive pour créer des applications desktop avec une interface web réactive.

---

## ✨ Fonctionnalités

- ⚛️ Frontend ultra-rapide avec **React + Vite**
- 🖥️ Emballage en application desktop via **Electron**
- 🔁 Développement simultané React + Electron avec **concurrently**
- 📦 Build multiplateforme : **Windows**, **macOS**, **Linux**
- 🧩 Configuration simple et extensible

---

## 📦 Installation des dépendances

```bash
npm install electron@latest electron-builder@latest concurrently wait-on electron-is-dev --save-dev
```

---

## 🔧 Configuration du `package.json`

```json
"scripts": {
  "dev": "concurrently \"npm run dev:react\" \"npm run dev:electron\"",
  "dev:react": "vite",
  "dev:electron": "wait-on http://localhost:5173 && electron .",
  "build": "vite build",
  "start": "electron .",
  "pack": "npm run build && electron-builder --dir",
  "dist": "npm run build && electron-builder"
},
"main": "main.js",
"build": {
  "appId": "com.tonapp.reactelectron",
  "productName": "ReactElectronApp",
  "directories": {
    "buildResources": "assets",
    "output": "release"
  },
  "files": [
    "main.js",
    "dist/**/*"
  ],
  "mac": { "target": "dmg" },
  "win": { "target": "nsis" },
  "linux": { "target": "AppImage" }
}
```

---

## ⚙️ Configuration de Vite

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  base: './',
  plugins: [react()],
})
```

---

## 🧠 Fichier principal Electron (`main.js`)

```js
import { app, BrowserWindow } from 'electron';
import isDev from 'electron-is-dev';
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

let mainWindow;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 1080,
    height: 920,
    autoHideMenuBar: true,
    webPreferences: {
      nodeIntegration: false,
      contextIsolation: true,
    },
  });

  if (isDev) {
    mainWindow.loadURL('http://localhost:5173');
  } else {
    mainWindow.loadFile(path.join(app.getAppPath(), 'dist', 'index.html'));
  }

  mainWindow.on('closed', () => (mainWindow = null));
}

app.on('ready', createWindow);
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});
app.on('activate', () => {
  if (mainWindow === null) createWindow();
});
```

---

## 🚀 Démarrage rapide

### Mode développement

```bash
npm run dev
```

### Build production

```bash
npm run dist
```

### Plateformes spécifiques

```bash
npm run dist -- --win    # Windows
npm run dist -- --mac    # macOS
npm run dist -- --linux  # Linux
```

---

## 🧪 À propos

Ce projet est idéal pour les développeurs souhaitant créer des applications desktop modernes avec une base web.  
N'hésitez pas à forker, contribuer ou proposer des améliorations ! 💬

