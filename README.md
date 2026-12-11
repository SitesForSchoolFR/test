# The Consent Loop

A procedural, single-page psychological-horror prototype built for static hosting. All geometry is assembled from Three.js primitives; material maps and signage are generated with CanvasTexture; audio is synthesized through Web Audio. No asset files or backend are required. The only runtime external dependencies are the Three.js 0.160.0 module and the Inter/JetBrains Mono Google Fonts stylesheets specified in `index.html`.

## Run locally

Serve the directory over HTTP (ES modules do not work reliably from `file://`):

```sh
python -m http.server 8000
```

Open `http://localhost:8000` in a current browser. A user gesture starts the audio context. Click Begin session, then use WASD and the mouse; E is not required in this build. Press Enter during the server-room acknowledgment. The initial UI can be used without pointer lock.

## GitHub Pages

Push the project to a GitHub repository, then choose **Settings → Pages → Deploy from a branch**, select the branch and root (`/`) folder, and save. The site is a static root-level SPA; there is no build step. If deploying from a project subpath, all module imports and resource references are relative or absolute CDN imports and work without server rewrites.

## Pacing and adding scenes

`main.js` owns transitions in `runTimedMilestone()`. Adjust the phase transition triggers there to change pacing; `scenes.js` owns each named room's layout and procedural prop placement. To add a set piece, add a named branch to `SceneDirector.enter()`, construct its mundane room from `addRoom()` and the prop builders in `geometry.js`, then add its entry/exit behavior to `transition()` in `main.js`. Keep set-piece layouts fixed in code and attach explicit audio/UI events at their triggers. The mandatory 17-minute timeline is enforced by elapsed session time in `main.js`: the initial room gives way to the corridor at 0:30; corridor loop passes occur at 3:00, 4:00, 5:00, and 6:00; the break room begins at 7:00, bathroom at 9:00, server room at 12:00, copy room at 15:00, and handoff at 17:00. The server-room acknowledgment is forced; if the operator delays acknowledgment beyond 15:00, the copy room still receives its full two-minute interval before handoff. Adjust the milestone seconds in `runTimedMilestone()` to tune pacing; do not replace this with player-driven scene progression.

## Procedural assets

- `geometry.js`: desk, chair, mug, monitor, hinged door, lights, server rack, sink, cabinet, sticky note, and room shell, assembled from Three.js primitives.
- `textures.js`: pixel noise, concrete, carpet, scanlines, terminal screen, exit sign, name plate, and sticky-note CanvasTextures.
- `audio.js`: impulse-response generation, ambient pad, oscillator tones, filtered-noise cues, room rumble, and silence cuts.
- `scenes.js`: fixed room arrangements and scene lighting.
- `ui.js`, `style.css`: HTML terminal, audit log, progress display, consent prompt, and final handoff document.

To use offline after initial load, vendor the permitted Three.js module and font files locally and update those dependency references; the game itself downloads or loads no media assets.