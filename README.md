# Video Motion Tools

Two browser-based video analysis tools in plain HTML + JavaScript — no backend, no build step, no install. All processing (ML inference and video encoding) runs client-side in the visitor's browser, so any static file host can serve this to many users at once. Videos never leave the user's machine.

| Tool | File | What it does |
|------|------|--------------|
| **Depth Map** | [`index.html`](index.html) (site root) | Upload a video → Depth Anything V2 estimates per-frame depth → live side-by-side preview with selectable colormaps → download the depth video as **MP4** |
| **3D Skeleton** | [`skeleton.html`](skeleton.html) | Upload a video → MediaPipe Pose extracts 3D skeletal coordinates (33 landmarks) per frame → live 3D stick-figure animation in Three.js → export the motion as **JSON**, **CSV**, or a rendered **MP4** |

## Features

**Depth Map (`index.html`)**
- Depth Anything V2 Small via Transformers.js — WebGPU-accelerated, WASM fallback
- Grayscale / Turbo / Inferno colormaps, invert toggle, selectable output frame rate (10–30 fps)
- Temporally smoothed depth normalization to avoid frame-to-frame flicker
- Streaming H.264 encode (WebCodecs + mp4-muxer) — flat memory usage regardless of clip length; Stop keeps a downloadable partial result

**3D Skeleton (`skeleton.html`)**
- MediaPipe `PoseLandmarker` (lite) — world coordinates in meters, hip-centered, for all 33 landmarks
- Live 2D overlay on the video during analysis + real-time 3D stick figure (joint spheres, bone lines, motion trail)
- Playback with timeline scrubbing, loop, and 0.25–2× speed
- Exports: JSON (with landmark names, bone topology, coordinate-system docs), CSV (one row per frame per landmark), MP4 (offline-rendered 3D animation, 1280×720 @ 30 fps)

## Run locally

Serve the folder with any static server (browsers restrict some APIs on `file://`):

```sh
python -m http.server 8123
# then open http://localhost:8123
```

## Deploy

**GitHub Pages** (easiest): push this repo to GitHub → repo **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save. Done — Pages provides the HTTPS the browser APIs require.

**Any VPS / static host**: copy the files to your web root. **HTTPS is mandatory** — WebGPU and WebCodecs only work in secure contexts, so put it behind a TLS certificate (e.g., Caddy, or nginx + Let's Encrypt). No server-side runtime, GPU, or dependencies are needed; the server only serves static files.

## Browser requirements (per visitor)

| Capability | Requirement |
|------------|-------------|
| Pose tracking | Any modern browser (WASM/WebGL) |
| Depth estimation (fast) | WebGPU — Chrome/Edge 113+; falls back to slow CPU WASM elsewhere |
| MP4 export | WebCodecs — Chrome, Edge, Safari 16.4+ (skeleton tool falls back to WebM via MediaRecorder on Firefox) |

Performance depends on the **visitor's** hardware, not the server. First use downloads the ML models to the browser (~5 MB pose, ~50 MB depth), cached afterwards.

## Dependencies

Loaded at runtime from public CDNs (jsDelivr, Google, Hugging Face) — nothing to install:
[Three.js](https://threejs.org/) · [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) · [Transformers.js](https://huggingface.co/docs/transformers.js) with [Depth Anything V2 Small](https://huggingface.co/onnx-community/depth-anything-v2-small) · [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) · [Tailwind CSS](https://tailwindcss.com/)

Visitors need access to those CDNs; for fully offline/self-contained hosting you would need to vendor these assets (~150 MB with models).
