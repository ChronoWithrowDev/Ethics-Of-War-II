# Ethics of War II — Walsenburg Protocol: Windows Build Kit

This build kit packages the supplied Vite/React tactical RPG as a Windows desktop application using Electron.

## Build on GitHub

1. Create a new empty GitHub repository, for example `Ethics-of-War-II`.
2. Extract this ZIP.
3. Upload **everything inside the extracted folder** directly to the repository root. Do not upload the enclosing folder itself.
4. Confirm that `.github`, `desktop`, `src`, `package.json`, `package-lock.json`, and `vite.config.ts` appear at the repository root.
5. Commit the files. The workflow starts automatically on `main` or `master`.
6. Open **Actions**, select the latest successful run, then open **Summary → Artifacts**.
7. Download `Ethics-of-War-II-Windows-Installers` and extract it to find the Setup and Portable EXE files.

## Workflow file

`.github/workflows/build-windows-installer.yml`

## Build behavior

The workflow searches for the project folder, runs `npm install`, then runs `npm run dist:win`. That script builds the Vite app and packages both an NSIS installer and a portable executable.

## Runtime notes

- The packaged app opens in its own Electron window.
- Campaign save slots use browser localStorage, which persists in the Electron app's user-data profile.
- Multiplayer uses PeerJS/WebRTC and therefore requires an internet connection and compatible network conditions.
- The supplied archive did not include the original HTML's preloaded `/images/walsenburg-hangar.jpg` or `/fonts/orbitron-black.ttf` files. Those preload hints have been removed to avoid requesting missing files; the game's system-font styling remains available.
- The actual Windows EXE build and multiplayer playtest must still be verified by the GitHub Actions build and on target machines.
