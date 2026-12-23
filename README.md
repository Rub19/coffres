<!-- ░░ HEADER ░░ -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:38BDF8,100:0d1117&height=110&section=header" width="100%" />

  <h1>Coffres</h1>
  <p><strong>Count chests opened in Fortnite from match replays — WebAssembly web app &amp; Windows desktop client</strong></p>

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&pause=1400&color=38BDF8&center=true&vCenter=true&width=480&lines=In-browser+WebAssembly+replay+analysis;Windows+app+with+overlay+%26+auto-updater;French%2C+English+and+Spanish+support" alt="Coffres" />

  <br/><br/>

  <p>
    <a href="https://coffres.ethone.dev">
      <img src="https://img.shields.io/badge/Web%20App-coffres.ethone.dev-0d1117?style=for-the-badge&logo=cloudflare&logoColor=38BDF8&labelColor=161b22" alt="Web App" />
    </a>
    <img src="https://img.shields.io/badge/.NET-10%20%2F%20WASM-0d1117?style=for-the-badge&logo=dotnet&logoColor=38BDF8&labelColor=161b22" alt=".NET 10" />
    <img src="https://img.shields.io/badge/License-GPL%20v3-0d1117?style=for-the-badge&logo=gnu&logoColor=38BDF8&labelColor=161b22" alt="GPL v3" />
  </p>

  <p>
    <img src="https://skillicons.dev/icons?i=cs,dotnet,wasm,html,js,cloudflare" alt="Stack" />
  </p>
</div>

<br/>

<div align="center">
  <img src="docs/readme/site.jpg" alt="Coffres in the browser" width="860" />
</div>

<br/>

## Overview

**Coffres** counts the chests you open in Fortnite directly from the replay files saved after each match, available in **French**, **English**, and **Spanish**.

| Mode | Details |
| :--- | :--- |
| **Web** ([coffres.ethone.dev](https://coffres.ethone.dev)) | Runs on Chrome or Edge on PC. The analysis engine executes locally in the browser via **WebAssembly** — nothing is uploaded. |
| **Windows app** (`Coffres.exe`) | Reads the replays folder directly, counts in the background, provides an in-game overlay, tray icon, notifications, and self-updates. |

*Not affiliated with Epic Games.*

<br/>

## Project Layout

| Path | Role |
| :--- | :--- |
| `vendor/` | [LED-N/Fortnite-ChestCounter](https://github.com/LED-N/Fortnite-ChestCounter) git submodule |
| `patches/browser-aes.patch` | Managed AES-ECB implementation for the browser (.NET WASM lacks native AES); applied by `build.sh` |
| `wasm/` | WebAssembly build of the replay analysis engine (`Summary.cs` is shared with the desktop app) |
| `site/` | Web UI (`index.html`), Web Worker, and third-party licenses |
| `app/` | `Coffres.exe`: local server on `localhost:47821`, Edge app window, overlay, tray icon, updater |

<br/>

## Build &amp; Release

Requirements: **.NET 10 SDK** and **Git Bash**.

```bash
git clone --recursive https://github.com/Rub19/coffres
bash build.sh
dotnet publish app/Coffres.csproj -c Release -o dist
```

To build both targets, generate `site/version.json` (read by the app updater), and deploy via Cloudflare Wrangler:

```bash
bash release.sh "notes fr" "notes en" "notes es"
```

<br/>

## Credits &amp; License

Replay parsing relies on [Fortnite Chest Counter](https://github.com/LED-N/Fortnite-ChestCounter) by LED-N (MIT) via the `vendor/` submodule, using [FortniteReplayDecompressor](https://github.com/Shiqan/FortniteReplayDecompressor) (MIT) and **OozSharp** (GPL v3). Coffres is therefore licensed under the **GPL v3** — see [`LICENSE`](LICENSE) and [`LICENSES.txt`](LICENSES.txt).

## How it works

```mermaid
flowchart LR
    F[Fortnite] -->|end of match| R[Replay file]
    R --> Web[Web: WebAssembly<br/>in the browser]
    R --> App[Coffres.exe]
    Web --> N[Chest count]
    App --> N
    App --> O[In-game overlay]
```

<br/>

<!-- ░░ FOOTER ░░ -->
<div align="center">
  <br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:38BDF8,100:0d1117&height=80&section=footer" width="100%" />
</div>
