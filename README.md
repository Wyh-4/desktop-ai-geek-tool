# Desktop AI Geek Tool

> BYOK · 100% local · borderless dark UI · download and run, zero setup

**This is an idea-sharing repository, not working code.** What lives here is a technology selection and a four-phase implementation checklist — a blueprint you could actually build from. Disagreements are welcome in the Issues.

> 中文说明：方案正文见 [docs/design.zh.md](docs/design.zh.md)。

## The problem

Building an AI tool that *feels* like desktop software usually fails at one of two points. Native UI toolkits cannot produce a modern look, and web technology forces the user to install a runtime first. "Runs right after download" and "looks good" rarely hold at the same time.

The trade-off taken here: build the interface with web technology (it looks good), put the logic in Python (it gets work done), and package everything into a single Electron installer (the user installs nothing). Data stays on the local machine, and the model runs on the user's own API key — cost and data never pass through a server.

## Three layers

```
┌─ Electron main process　container
│    borderless window, process management, silent backend launch, port hand-off
├─ React + Vite + Tailwind + shadcn/ui　interface
│    Axios ──► http://127.0.0.1:<dynamic-port>/api
├─ FastAPI + Uvicorn　logic
│    file operations, if-else rules, model calls via the OpenAI SDK
└─ the two sides talk only over local HTTP; the port is chosen dynamically
```

The interface never touches system capabilities, and the backend never renders the interface. That boundary is the one thing this design will not compromise on.

## Tech stack

| Layer | Choice | What the user installs |
| --- | --- | --- |
| Interface | React + Vite + Tailwind CSS + shadcn/ui | nothing |
| Container | Electron + electron-builder | nothing, Chromium is bundled |
| Logic | Python 3.11+, FastAPI, Uvicorn | nothing |
| Backend build | PyInstaller (or Nuitka) | nothing |
| AI access | OpenAI SDK with a custom `base_url` | only their own API key |
| Configuration | JSON in the application data directory | transparent |

## Four phases

- [ ] **1 · Backend API** — the full business loop is reachable with curl, without any frontend
- [ ] **2 · Frontend UI** — every feature is verifiable in a browser; dark theme and custom title bar done right the first time
- [ ] **3 · Container integration** — start the backend, read the port, then create the window; show "engine starting" until it is ready
- [ ] **4 · Packaging and release** — installer, portable archive, changelog; the README opens with "download and run"

## Full design

- English: [docs/design.md](docs/design.md)
- 中文: [docs/design.zh.md](docs/design.zh.md)
- Original documents: [docs/source/](docs/source/)

## License

[MIT](LICENSE)
