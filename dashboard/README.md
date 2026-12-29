# AgentForge dashboard

React interface for AgentForge, and the Tauri shell that turns it into a desktop app. Setup for the whole project is in the [main README](../README.md).

```bash
npm ci
npm run dev            # browser version, needs the API on 127.0.0.1:8765
npm run desktop:dev    # desktop version, needs Rust
npm run lint
npm run build
```

Set `VITE_API_PROXY_TARGET` if the API runs on another address. The browser version has a [known issue](../README.md#run-from-source) with the local API session.

| Path | Contents |
| --- | --- |
| `src/App.tsx` | Main screens |
| `src/ConnectionWizard.tsx` | Agent sign-in |
| `src/i18n.tsx` | English and Vietnamese text |
| `src-tauri/` | Desktop shell |

To package the desktop app, see [Building](../docs/BUILDING.md).
