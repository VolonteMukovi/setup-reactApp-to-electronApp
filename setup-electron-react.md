📦 Installation des dépendances Electron avec React + Vite

Exécutez la commande suivante dans votre terminal pour installer les dépendances nécessaires :
```bash
npm install electron@latest electron-builder@latest concurrently wait-on electron-is-dev --save-dev
```

---

🔧 Modifiez ensuite votre `package.json` comme suit :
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
  "mac": {
    "target": "dmg"
  },
  "win": {
    "target": "nsis"
  },
  "linux": {
    "target": "AppImage"
  }
}

```

---

⚙️ Ensuite, modifiez votre fichier `vite.config.js` comme ci-dessous :
```js

import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  base: './',
  plugins: [react()],
})

```

---

🧠 Créez maintenant un fichier `main.js` à la racine du projet avec le code suivant :
```js

import { app, BrowserWindow } from 'electron';
import isDev from 'electron-is-dev';
import path from 'path'; // 💡 pas {path}, juste path
import { fileURLToPath } from 'url';

// Ces lignes sont nécessaires pour __dirname en ES modules
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

let mainWindow;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 1080,
    height: 920,
    autoHideMenuBar: true,
    webPreferences: {
      nodeIntegration: true,
      contextIsolation: false,
      webSecurity: true,
    },
  });

  if (isDev) {
    mainWindow.loadURL('http://localhost:5173');
  } else {
    mainWindow.loadFile(path.join(__dirname, 'dist/index.html'));
  }

  mainWindow.on('closed', () => (mainWindow = null));

}

app.on('ready', createWindow);
app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});
app.on('activate', () => {
  if (mainWindow === null) {
    createWindow();
  }
});

```

---

🚀 Pour lancer votre app en mode développement :
```bash
npm run dev
```

📦 Pour créer une version de production :
```bash
npm run dist
```

💻 Plateformes spécifiques :
- Windows : `npm run dist -- --win`
- macOS : `npm run dist -- --mac`
- Linux : `npm run dist -- --linux`