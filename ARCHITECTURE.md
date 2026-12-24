# How HyperFrames Studio works

A map of this repository: what runs when you open Studio, how an edit reaches your files, how a video is rendered,
and which technologies do each job. For day-to-day commands, see [OPERATOR.md](OPERATOR.md). Before changing Studio
code, read [packages/studio/AGENTS.md](packages/studio/AGENTS.md), which names the file behind each step below.

Written against version 0.10.66 (2026-12-23).

## The idea in one paragraph

A video is a web page. A **composition** is an HTML file whose elements carry timing in `data-*` attributes
(`data-start`, `data-duration`, `data-track-index`) and whose animations sit on a paused timeline. Nothing plays in
real time during a render: HyperFrames asks the page to **seek** to frame 0, 1, 2 and so on, captures each one, and
encodes them with FFmpeg. Studio is an editor for those same HTML files. There is no separate project format, so your
editor, an AI agent and Studio can all work on the same project.

## The big picture

```mermaid
flowchart LR
  subgraph Browser
    UI["Studio UI<br/>(React)"]
    PV["Preview iframe<br/>(your composition + runtime)"]
    UI <-->|"direct access or postMessage"| PV
  end
  subgraph CLI["hyperframes preview (Node)"]
    GATE["Key gate"] --> API["studio-server API<br/>(Hono)"]
    API --> HIST["Edit history"]
    API --> PROD["Producer<br/>(render pipeline)"]
    WATCH["File watcher"]
  end
  FILES[("Project folder<br/>HTML, media, renders/")]
  UI -->|"HTTP /api"| GATE
  PV -->|"HTTP /api/.../preview"| GATE
  API <--> FILES
  FILES --> WATCH
  WATCH -->|"server-sent events"| UI
  PROD --> CH["Headless Chrome"]
  PROD --> FF["FFmpeg"]
  FF --> FILES
```

## The stack

| Area                       | Technology                                                                                  | Used for                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Language                   | TypeScript 5.9; type checks run on the native TypeScript 7 compiler                         | Everything                                                |
| Workspace                  | Bun workspaces (`packages/*`)                                                               | Installing, building, running scripts                     |
| Runtime                    | Node.js 22.19 or newer                                                                      | The CLI, the preview server, rendering                    |
| UI                         | React 19, Zustand 5, Tailwind CSS 4, Base UI, Phosphor icons                                | Studio's interface and its state                          |
| Panels                     | Dockview                                                                                    | The movable preview, timeline and side panels             |
| Code editor                | CodeMirror 6                                                                                | The Code panel                                            |
| Long lists                 | TanStack Virtual                                                                            | Drawing only what is visible in large lists and timelines |
| Browser media              | Mediabunny                                                                                  | Reading media inside the browser                          |
| Server                     | Hono, server-sent events, sharp                                                             | The Studio API, live updates, image thumbnails            |
| Reading and editing source | linkedom and parse5 (HTML), PostCSS (CSS), acorn, recast and Babel parser (JavaScript)      | Changing one value in a file without rewriting the rest   |
| Animation                  | GSAP 3.15 first; also CSS, Web Animations, anime.js, Lottie, Three.js, D3, TypeGPU and maps | Motion inside compositions, through runtime adapters      |
| Rendering                  | Puppeteer driving headless Chrome, FFmpeg                                                   | Capturing frames, encoding video, mixing audio            |
| Bundling                   | Vite 6, tsup, esbuild                                                                       | The Studio app, libraries, the browser runtime            |
| Tests                      | Vitest, `bun test`, node:test, happy-dom, Puppeteer                                         | Unit, browser and render tests                            |
| Code checks                | oxlint, oxfmt, fallow, knip, lefthook, commitlint                                           | Lint, format, code quality, commit hooks                  |

## The packages

| Layer       | Package                       | Job                                                                                                             |
| ----------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Foundations | `parsers`                     | Reads and edits HTML, CSS and GSAP code; finds FFmpeg                                                           |
|             | `lint`                        | The rules behind `hf lint`                                                                                      |
|             | `core`                        | Types, the composition compiler, audio and colour logic, and the **runtime** that runs inside every composition |
| Playing     | `player`                      | The `<hyperframes-player>` web component                                                                        |
|             | `shader-transitions`          | WebGL transitions between scenes                                                                                |
| Editing     | `sdk`                         | An editing engine with no interface: opens a composition, applies operations, writes it back                    |
|             | `studio-server`               | The HTTP API: projects, files, edits, history, thumbnails, render jobs                                          |
|             | `studio`                      | The editor in the browser                                                                                       |
|             | `inspector`                   | Finds the source lines behind an element on the page; the CLI's `check` uses it                                 |
| Rendering   | `engine`                      | Launches Chrome, seeks and captures frames, encodes with FFmpeg                                                 |
|             | `producer`                    | The whole render, from project folder to finished file                                                          |
|             | `aws-lambda`, `gcp-cloud-run` | The same render, split across cloud machines                                                                    |
| Entry point | `cli`                         | The `hyperframes` (`hf`) command; bundles the packages above, including the built Studio                        |
| Sharing     | `share`                       | Review links and version uploads                                                                                |
| Development | `sdk-playground`              | A small page for trying the SDK; not published                                                                  |

Two folders outside `packages/` matter too: `registry/` holds the ready-made blocks and components, and `skills/`
holds the instructions AI agents use.

## What happens when you open Studio

1. `hf preview <dir>` starts a local server (port 3002 by default) and prints a link with an access key. Requests
   without the key are refused, except for a few public files such as the runtime and icons.
2. The browser loads the Studio app that was built into the CLI.
3. Studio mounts a `<hyperframes-player>`, which loads the composition in an **iframe**. The server bundles the
   project's scenes into one page and adds the **runtime**, the script that controls time.
4. The runtime reads the timing attributes, registers the animations, and reports the clips it found. The timeline
   panel is drawn from that report.
5. The server watches the project folder. When a file changes outside Studio, it sends an event and Studio reloads
   the affected part. Studio recognises its own saves, so they don't trigger a second reload.

The selection box, handles and guides are drawn in Studio's own page, on top of the iframe. They are never part of the
composition, so they can't end up in a render.

## How an edit is saved

```mermaid
sequenceDiagram
  participant You
  participant Studio
  participant Preview as Preview iframe
  participant Server as studio-server
  participant File as HTML file
  You->>Studio: Drag, type or change a value
  Studio->>Preview: Show the change at once
  Studio->>Server: Save the edit (/api/projects/...)
  Server->>File: Change only that part of the source
  Server->>Server: Record a history step
  Server-->>Studio: Saved
  Studio->>Preview: Keep, patch or reload
```

- **Does GSAP control it?** Studio first checks whether an animation controls the property. If so, it edits the
  animation code; otherwise it edits the element's own style or attribute.
- **Three ways to save:**
  - A single edit goes through the `sdk` when it supports that edit. Otherwise it uses the server's `patch-element`
    route.
  - Several edits that must succeed together use `patch-element-batches`.
  - Animation changes use `gsap-mutations`, or the `sdk`.
- **Undo:** the server keeps the history outside your project, in `~/.cache/hyperframes/history`. The project's own `.hyperframes/` folder holds an id
  that links to it (`history-id`) and some caches. The CLI's `hf history` works with the same history.

### Where Studio keeps its state

| State                                    | Where                                                 |
| ---------------------------------------- | ----------------------------------------------------- |
| Your video                               | The project's files; always the source of truth       |
| Playback, selection, timeline, keyframes | The player store: `packages/studio/src/player/store/` |
| Panel layout, zoom, theme, track height  | The browser's local storage                           |
| Undo history                             | `~/.cache/hyperframes/history`                        |
| Finished videos                          | `renders/` in the project                             |

## How a video is rendered

The **Export** button and `hf render` use the same producer, so they run the same steps. From Studio, the render runs
inside the preview server and sends its progress to the browser as it goes.

1. **Compile:** bundle the scenes, fonts and scripts into one page.
2. **Probe:** open it in Chrome to find the real duration and media.
3. **Extract video:** decode source clips into frames.
4. **Audio:** cut, adjust and mix the sound.
5. **Capture:** seek to each frame and capture it, usually with several Chrome workers in parallel.
6. **Encode:** turn the frames into video. This often runs at the same time as capture.
7. **Assemble:** join picture and sound into the final file.

The stages live in `packages/producer/src/services/render/stages/`.

**Capture modes.** On Linux, Chrome is normally driven one frame at a time (`beginframe`). Otherwise the engine takes
a screenshot per frame. A render's summary line says which one it used.

**Where the GPU helps.** There are two separate switches:

- `--browser-gpu` lets Chrome use the GPU to draw frames. It is chosen automatically on local renders.
- `--gpu` uses the GPU to encode the video. It is off by default. It tries NVENC, VideoToolbox, VAAPI, QSV and AMF in
  that order and falls back to the CPU. On Linux with several GPUs, VAAPI uses the first one that can encode
  (`packages/engine/src/utils/gpuEncoder.ts`).

## Rules the design depends on

- **Same input, same frames.** No `Date.now()`, no unseeded `Math.random()`, and no network requests while rendering.
  Everything that moves must be a function of the current time.
- **One paused timeline per composition**, registered on `window.__timelines`, so the runtime can seek it.
- **The file is the truth.** Studio changes the source in place and keeps the rest of your code as it was.
- **Packages use each other's builds.** Under Node, most packages load each other from `dist/`, so rebuild a package
  after changing it and before testing the ones that depend on it.

## Where to start for a change

| You want to change               | Start in                                                                        |
| -------------------------------- | ------------------------------------------------------------------------------- |
| A Studio panel or button         | `packages/studio/src/components/`                                               |
| The timeline                     | `packages/studio/src/player/components/` (sizes: `timelineLayout.ts`)           |
| How a canvas edit is saved       | `packages/studio/src/hooks/`, then `packages/studio-server/src/routes/files.ts` |
| An API route                     | `packages/studio-server/src/routes/`                                            |
| The preview server               | `packages/cli/src/server/studioServer.ts`                                       |
| Playback inside a composition    | `packages/core/src/runtime/`                                                    |
| Support for an animation library | `packages/core/src/runtime/adapters/`                                           |
| Export options                   | `packages/studio/src/components/renders/`, then `packages/producer`             |
| Capture or encoding              | `packages/engine/src/services/`                                                 |
| A CLI command                    | `packages/cli/src/commands/`                                                    |

## Read more

- [Compositions](docs/concepts/compositions.mdx), [determinism](docs/concepts/determinism.mdx) and
  [frame adapters](docs/concepts/frame-adapters.mdx)
- Package guides: [Studio](docs/packages/studio.mdx), [studio-server](docs/packages/studio-server.mdx),
  [producer](docs/packages/producer.mdx), [engine](docs/packages/engine.mdx)
- [The runtime's contract](packages/core/src/runtime/README.md)
