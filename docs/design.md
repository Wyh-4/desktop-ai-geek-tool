# Desktop AI Geek Tool: Tech Stack and Implementation Checklist

> BYOK mode · 100% local execution · borderless dark UI · zero environment setup

This document consolidates the technology selection, the four-phase implementation checklist and the release requirements into a plan that can be executed directly. The underlying idea is straightforward: **web technology solves the visual side of the product, Python handles rule evaluation and model invocation, and the desktop shell provides one-click startup and packaging**, so that end users need no development environment at all.

> Note: the items in §2.1–2.3 are expanded from the stack summary table in §2.5, and the §3 checklist items were written from each phase's stated goal. Corrections welcome.

---

## 1. Project Positioning and Architecture

### 1.1 Project Positioning

The application follows the **BYOK (Bring Your Own Key)** pattern: users supply their own large model API key, and neither the cost nor the data passes through a third-party server. The application runs **entirely on the local machine**, presents a dark, borderless interface, and is delivered as an **installer that works immediately after download**. No Python, Node.js or Docker installation is required on the user side.

In functional terms it is a class of "geek tool" that always takes the same shape: **process local data → apply rule-based judgement → invoke a model when needed → emit a structured result**. The model only does the language-level summarising and judging; everything deterministic is handled by if-else rules.

### 1.2 Architecture

| Layer | Responsibility | Boundary |
| --- | --- | --- |
| Interface | Visual presentation and interaction | Never touches system capabilities directly |
| Container | Window management, silent background process startup, packaging | Carries no business logic |
| Logic | File operations, rule judgement, model calls | Renders no interface |

The three layers communicate over **local HTTP**. Clear responsibility boundaries mean each layer can be developed, packaged and verified on its own: the interface layer runs fully in a browser, and the logic layer is accepted with curl alone.

---

## 2. Technology Stack

### 2.1 Frontend UI Layer

- **React 18** — component-based UI composition; the largest ecosystem means the lowest cost when searching for answers.
- **Vite** — fast dev-time HMR and production bundling; integrating with Electron only requires setting `base` to `'./'` so the build loads from the local filesystem.
- **Tailwind CSS** — atomic styling; the dark theme is driven by CSS variables plus the `dark` class, so no custom CSS scatters across the repository.
- **shadcn/ui** — component source is copied into the repository, built on Radix primitives, freely restylable, with no runtime code intrusion. For a product where the look matters, this beats pulling in a whole component library.
- **Extra requirement for a borderless window** — the title bar must be drawn by the app (`-webkit-app-region: drag` for the drag area), with window controls and the theme toggle grouped at its right edge.

### 2.2 Desktop Container Layer

- **Electron** — provides the native window, process management and system capabilities, and ships its own Chromium, so users need no browser environment.
- **electron-builder** — produces a Windows installer (NSIS) and a portable archive, supports multiple platform targets, and leaves room for code signing later.
- **Main process responsibilities**:
  - create a borderless window: `frame: false`;
  - enable `contextIsolation: true` and disable `nodeIntegration: false`;
  - expose only the necessary capabilities through `preload`, never the whole `ipcRenderer`;
  - launch the backend silently as a child process and capture the port it prints;
  - make sure the backend process is terminated when the window closes.

### 2.3 Backend Logic Layer

- **Python 3.11+** — expressive for rule judgement and file operations, and the richest AI ecosystem.
- **FastAPI + Uvicorn** — declarative routing, Pydantic validation and built-in `/docs`, so phase 1 can be accepted without any frontend.
- **PyInstaller (or Nuitka)** — packages the interpreter and dependencies into an executable, so users need no Python. Single-file mode is convenient but easily flagged by antivirus; see §4.3.
- **OpenAI Python SDK with a custom `base_url`** — any service speaking the OpenAI protocol can be plugged in; the key is supplied by the user.
- **Configuration storage** — `config.json` (API key plus preferences) under the application data directory, never the installation directory.

### 2.4 Runtime and Communication

The user side has no environment dependency: download the installer, double-click it, and the application runs.

Startup order is the easiest thing to get wrong in this architecture and must be fixed:

1. the Electron main process launches `backend.exe` silently as a **child process**, with no console window;
2. the backend **selects a free port** at launch and reports it back to the main process;
3. the frontend sends HTTP requests to that port.

Dynamic port selection prevents collisions when several instances run at the same time. Doing it the other way round — creating the window before starting the backend — makes the frontend issue requests before the backend is ready.

### 2.5 Technology Stack Summary

Table 1 summarises the technology chosen for each layer and the role it plays.

**Table 1　Technology stack summary**

| Layer | Technology | Role | User installation required |
| --- | --- | --- | --- |
| Frontend UI | React, Vite, Tailwind CSS, shadcn/ui | Minimal, modern, borderless interface | No, bundled with the installer |
| Desktop shell | Electron, electron-builder | Native window, process management, installer packaging | No, Chromium runtime included |
| Backend logic | Python 3.11+, FastAPI, Uvicorn | Rule logic, file operations, model invocation | No, bundled with the installer |
| Backend compiler | PyInstaller or Nuitka | Package the interpreter and dependencies into an executable | No, bundled with the installer |
| Communication | Local HTTP, Axios to FastAPI | Data exchange between frontend and backend | Transparent |
| AI access | OpenAI Python SDK with custom base_url | Call models with a user-supplied key | API key required |
| Configuration | Local JSON file | Store the API key and user preferences | Transparent |

The frontend and the backend are both bundled by the container layer, so the user downloads a single installer. The only item the user must prepare is the model API key, which is inherent to the BYOK pattern.

---

## 3. Implementation Checklist

Work proceeds through four phases: **verify the backend interface on its own first, build the interface next, and finish with container integration and packaging**, so that environment problems do not repeatedly interrupt frontend debugging.

### 3.1 Phase 1: Backend API

- [ ] Settle the minimal API surface: `GET /health`, configuration read/write, the core business endpoint
- [ ] Fix every input and output with Pydantic models — agree the contract before writing the implementation
- [ ] Run one concrete sample end-to-end, with a response structure matching what the frontend will consume
- [ ] Select a free port at startup and print it for the container layer
- [ ] Accept the phase through `/docs` or curl, with no frontend involved

**Completion criterion**: the full business loop can be finished through the API alone, with a response structure that matches what the frontend will consume.

### 3.2 Phase 2: Frontend UI

- [ ] Wrap Axios around the phase 1 contract and validate every feature in a plain browser
- [ ] Get the dark theme and the custom title bar right the first time, avoiding a whole-app rework later
- [ ] Give all three states a real interface: loading, request failure, key not configured
- [ ] Set `base: './'` for the production build so the output uses relative paths and can be loaded locally in phase 3

**Completion criterion**: the interface can be validated fully in the browser at this stage, without introducing Electron early. The build output is later loaded by the main process in phase 3.

### 3.3 Phase 3: Electron Integration

- [ ] Main process: spawn the backend → read the port → then create the window; the order must not be reversed
- [ ] Show "engine starting" until the health check passes, then switch to the main interface
- [ ] Re-check the preload surface: only the necessary capabilities, never the whole `ipcRenderer`
- [ ] Terminate the backend process when the window closes, so no orphan process holds the port

**Completion criterion**: double-click startup reliably reaches the main interface, and repeated open/close cycles leave no orphan process and cause no port collision.

### 3.4 Phase 4: Packaging and Release

- [ ] Package the backend with PyInstaller (or Nuitka) and confirm the executable runs on its own
- [ ] Ship it as `extraResources` inside the installer, with the main process resolving both dev and packaged paths
- [ ] Produce the installer and the portable archive, with a changelog
- [ ] Handle antivirus false positives: prefer directory mode, keep the source build route, and explain it honestly in the documentation
- [ ] Open the README with "download and run, just add your key", backed by a screenshot or short animation

---

## 4. Key Considerations and Risk Mitigation

### 4.1 Startup Experience

A packaged backend needs a few seconds on first launch while the runtime is unpacked. The main window should **display an "engine starting" message first**, then switch to the main interface once the health check endpoint responds. Without this step, users face a long blank window and reasonably conclude that the application has frozen.

### 4.2 Security and Compliance

The window must enable **context isolation** and **disable Node integration** in the renderer, exposing only the necessary capabilities through the preload script. This is the baseline for a desktop application.

The API key belongs in a JSON file under the application data directory, **not the installation directory**, where writes may fail on a restricted drive. The documentation should state plainly that keys stay on the local machine and are never uploaded.

### 4.3 Packaging and False Positives

Single-file packaging is convenient to distribute, but its self-extraction behaviour is easily flagged as suspicious by antivirus software. Practical responses are:

1. package in directory mode;
2. or compile the backend with Nuitka;
3. if false positives persist, publish the source build route and explain the situation honestly.

The port should also stay dynamic rather than hard-coded, to avoid conflicts with other local services.

### 4.4 README and Distribution

The README should not open with a list of dependency installations. It should state directly that **the download runs as-is, needs no environment setup, and only requires the user to enter an API key**. A screenshot or short animation of the dark borderless interface substantially improves how readers judge the finished quality.

Release the installer and a compressed package together, include a changelog, and introduce the project to technical communities with a short demonstration, which makes feedback and sharing easier.

---

## 5. Suggested Business Scenarios

Before starting, fix one concrete scenario and settle its rule logic and interface information structure, then move into implementation. Two entry points are comparatively safe:

1. **A local folder organiser** — sort and archive files by extension, creation time and keywords; clear rules and verifiable results.
2. **A local log analyser** — read log files, extract anomalies by rule, and ask the model to summarise them into a structured report.

If another direction is chosen, keep the input and output of a single run explicit, so the first version does not carry too many business branches.
