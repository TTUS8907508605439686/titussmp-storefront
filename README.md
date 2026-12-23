# TitusSMP Store Desktop App

Windows desktop wrapper for https://app.titussmp.net.

## Build locally
Requires Node.js 22 or newer.

```powershell
npm install
npm run build:win
```

The installer is written to `dist/`. GitHub Actions builds it on every push to `main`; download the EXE from the Actions run's Artifacts section.
