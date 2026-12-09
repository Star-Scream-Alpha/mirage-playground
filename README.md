<div align="center">

# MIRAGE PLAYGROUND

**Tech Side Quest — Experiment 001**

A neo-brutalist, real-time vision AI playground for Cactus Compute's 22 MB Mirage model.<br>
Local inference, object detection, segmentation, OCR, spatial relationships and performance benchmarking.

[Quick start](#quick-start) · [Screenshots](#screenshots) · [Benchmarks](#benchmarks) · [Architecture](#architecture) · [Limitations](#limitations) · [Troubleshooting](docs/TROUBLESHOOTING.md)

![MIRAGE PLAYGROUND: live object detection, segmentation and relations on a desk photo, with the performance panel](docs/assets/dashboard.png)

</div>

> [!NOTE]
> MIRAGE PLAYGROUND is an independent community project. It is **not** an official Cactus Compute product. Mirage and the Cactus engine are made by [Cactus Compute](https://cactuscompute.com).

## Overview

Point your webcam at something and watch a 22 MB model describe it live on your laptop's CPU. You get boxes, masks, OCR, a scene graph, the model's own reasoning trace and honest latency numbers, with nothing sent to the cloud.

The project has three layers. This repository is only the first:

| Layer | What it is | Who makes it | In this repo? |
|---|---|---|---|
| **MIRAGE PLAYGROUND** | Browser dashboard plus a small local FastAPI server: camera capture, frame pacing, overlays, panels, metrics, benchmarks | this project (MIT) | ✅ |
| **Cactus engine** | Native inference runtime (`libcactus`) and the `cactus-compute` Python SDK | Cactus Compute (Apache-2.0) | ❌ installed by `./setup.sh` |
| **Mirage** | The 51.3M-parameter vision model (`mirage.cact`) | Cactus Compute (Apache-2.0) | ❌ downloaded by `./setup.sh` |

The dashboard draws only what the model returned. Detections, scores and timings are never invented, smoothed into fake values or padded. If a section is empty, the model returned nothing for it.

## What is Mirage?

[Mirage](https://cactuscompute.com/blog/mirage) is a small vision model from Cactus Compute for image understanding and structured extraction. One call returns a scene description, objects with boxes, masks and attributes, OCR text, relations and events, and a short reasoning trace as JSON. It is built to run on-device: phones, wearables, robots and laptops.

Facts below are from Cactus Compute's [announcement](https://cactuscompute.com/blog/mirage), [model card](https://huggingface.co/Cactus-Compute/mirage) and [`config.json`](https://huggingface.co/Cactus-Compute/mirage/blob/main/config.json). The ✔ ones were also checked locally by `backend/verify.py` against the downloaded file:

- **About 51.3M parameters.** ✔ The `.cact` tensor directory counts exactly 51,258,312.
- **About 22 MB on disk.** ✔ The file is 21,611,043 bytes.
- **Mixed precision with 2-bit Cactus Quants.** ✔ 83.5% of parameters are stored as 2-bit codebook-quantised matrices and 9.1% as 4-bit (token embedding and mHC routing). The rest are fp16/fp32, including the HConvGLU bands.
- **Grouped-query attention (GQA).** Key/value projections are shared across query heads.
- **HConvGLU blocks.** Fixed Walsh-Hadamard transforms surround learned 65-channel banded convolutions, with a gate. The decoder uses Hadamard MLPs.
- **Convolutional stem plus attention encoder, and an 8-layer decoder** with visual cross-attention. A CTC reader handles text and a mask head handles segmentation.
- **Scene descriptions in seven languages:** en, de, fr, es, it, nl, pl. OCR reads Latin script.
- **On-device inference.** Cactus Compute's published figure is 74 ms on a Samsung Galaxy S26 NPU and 107 ms on its CPU. Those numbers are theirs, not measured here. See [Benchmarks](#benchmarks) for what this laptop actually does.

Official links: [announcement & playground](https://cactuscompute.com/blog/mirage) · [model weights](https://huggingface.co/Cactus-Compute/mirage) · [Python API](https://cactuscompute.com/blog/needle-python-docs) · [runtime binaries](https://huggingface.co/Cactus-Compute/cactus) · [source code](https://github.com/cactus-compute/cactus)

## Features

Everything below is implemented and was exercised against the real model during release testing.

**Vision output, drawn on the live frame**
- Object detection: boxes, confidence scores, IDs and attributes (colour, material, position…). Instances of one entity share an ID and are grouped.
- Segmentation: four mask formats (`largest`, `merged`, `polygons`, `bitmap` RLE) with an adjustable fill opacity.
- OCR: text lines with boxes and scores, plus copy-all.
- Scene attributes, regions, and relations and events, shown as a list or a graph with arrows between objects on the canvas.
- The model's reasoning trace, labelled as model-generated.
- Extract mode: structured `form` extraction (enums, integers, short strings, linked boxes) with a JSON editor.
- Raw Output drawer: the unmodified `describe()` JSON and the exact options sent, with copy and download.

**Inspection**
- Hover any box, mask, OCR line, relation or panel row to highlight it everywhere.
- Click to pin it (Esc to clear). Pins are tied to the frame they came from.
- Three views: **SYNC** draws predictions on the exact frame they were computed from; **LIVE** shows the live camera and hides stale predictions; **CLEAN** shows the camera only.

**Performance, all measured**
- Model latency per frame, rolling average and P95, inference FPS, camera FPS, end-to-end latency.
- Pipeline breakdown: capture, JPEG encode, WebSocket, queue, decode, model, draw.
- Process RSS, CPU use and dropped frames, plus a 60-sample latency chart.
- Presets: **Performance** (objects only), **Balanced** (scene, objects, text), **Full** (everything, polygon masks).
- Settings for confidence, language, sections, fields, limits, NMS, input resolution, frame pacing and JPEG quality.

**Presentation and capture**
- Presentation stage for recording: 16:9 (1920×1080) and 9:16 (1080×1920), scaled to fit, with fullscreen.
- Annotated screenshot, video recording (WebM via MediaRecorder), Snap UI (screen capture of the dashboard), freeze frame, upload a still image, mirror.
- Resizable camera and panel split, remembered between visits.
- Keyboard: `Space` pause · `F` freeze · `S` shot · `Shift+S` snap UI · `R` record · `P` present (toggle 16:9/9:16) · `1` `2` `3` presets · `V` cycle view · `M` mirror · `Esc` clear pin / exit.

**Privacy**
- Inference runs locally on the CPU. After setup, the server makes no network requests: telemetry is off and Hugging Face is forced offline.
- The server binds to `127.0.0.1`. It rejects requests addressed to any other host name (DNS-rebinding protection) and WebSocket connections opened by other websites. Camera frames never leave your machine.
- Nothing is written to disk unless you click Screenshot, Record or Download.

## Screenshots

All screenshots are real output on CC0 stock photos. No webcam footage was used. Model mistakes are left in. See [provenance](docs/assets/ATTRIBUTION.md).

| Pin an object to inspect it | Raw `describe()` output |
|---|---|
| ![An object pinned in the Objects panel; other detections are dimmed](docs/assets/inspection-pinned.png) | ![Raw Output drawer with the unmodified JSON](docs/assets/raw-json.png) |

| Presentation 16:9 | Presentation 9:16 |
|---|---|
| ![Presentation mode 1920×1080](docs/assets/presentation-landscape.png) | ![Presentation mode 1080×1920](docs/assets/presentation-portrait.png) |

## Quick start

```sh
git clone https://github.com/Star-Scream-Alpha/mirage-playground.git
cd mirage-playground
./setup.sh      # one time: isolated .venv, pinned deps, official model download + checksum, smoke test
./start.sh      # opens http://localhost:8000
```

Click **Start camera** and allow camera access. No camera? Click **Upload** and pick an image.

What `./setup.sh` does:
1. Checks the platform (macOS on Apple Silicon is the tested configuration).
2. Finds Python 3.11–3.13, or uses `MIRAGE_PYTHON=/path/to/python`, or `uv` if installed. It then creates an isolated `./.venv`; nothing is installed globally.
3. Installs exact pinned versions from `requirements.lock.txt`.
4. Downloads `mirage.cact` (21.6 MB) and the Cactus engine (1.6 MB) from Cactus Compute's Hugging Face repositories at pinned commits. It checks SHA-256 against the pins in `cactus-compute`, then stores them in `./models`.
5. Runs an offline smoke test on a bundled CC0 photo.

Setup took about one minute on the test machine with a fast connection. After that, `./start.sh` works offline.

Options: `MIRAGE_PORT=8001 ./start.sh` · `MIRAGE_THREADS=0 ./start.sh` (engine-chosen thread count) · `./start.sh --no-browser`

## System requirements

| | Tested | Notes |
|---|---|---|
| Hardware | **MacBook Air, Apple M4 (4P + 6E cores), 16 GB** | Other Apple Silicon Macs should work; not tested |
| OS | **macOS 27.2** | |
| Python | **3.12 and 3.13** (3.11 accepted by setup, untested) | Any install method: Homebrew, python.org, uv. Conda is not needed. |
| Browser | **Google Chrome** | Safari and Firefox are expected to work (standard `getUserMedia`, ES modules, canvas) but were not tested |
| Disk | about 160 MB | `.venv` (about 135 MB) plus 23 MB of model files |
| Network | Only during `./setup.sh` | |
| Node.js | 18+ only for the frontend tests | |

**Windows, Linux and Intel Macs are untested.** Cactus publishes engines for other platforms and nothing here is deliberately macOS-only, but setup stops unless you opt in with `MIRAGE_ALLOW_UNTESTED=1 ./setup.sh`. Reports are welcome.

## Benchmarks

Measured with [`scripts/benchmark.py`](scripts/benchmark.py) from a fresh clone of this repository. The full report is in [benchmarks/RESULTS.md](benchmarks/RESULTS.md) and the raw data in [benchmarks/results.json](benchmarks/results.json). These numbers come from one machine on one day, so treat them as indicative, not as a spec.

| Test conditions | |
|---|---|
| Hardware | MacBook Air, Apple M4 (4 performance + 6 efficiency cores), 16 GB, fanless |
| OS / Python | macOS 27.2.1 · Python 3.13.4 · `cactus-compute` 4.3.0 · engine 4.2.2 |
| Backend | CPU, ARM64 NEON. The engine links only libc++ and libSystem: no Metal, Neural Engine or Accelerate |
| Threads | 4 (engine default for the app) |
| Model | `mirage.cact`, 21,611,043 bytes, 51,258,312 parameters, 2-bit CQ for 83.5% of parameters (SHA-256 verified) |
| Method | 5 warm-up + 40 measured calls per configuration · `time.perf_counter_ns()` around `Mirage.describe()` |
| Conditions | **On battery, with background load** (macOS storage and indexing services; load average 5.3 → 8.9 during the run). Expect equal or better numbers on AC power on an idle machine. |

**Model latency per preset** (`describe()` call only, warm, milliseconds):

| Preset | Image (input size) | Mean | Median | P95 |
|---|---|---:|---:|---:|
| Performance | COCO street scene (640×426) | 171 | 174 | 231 |
| Performance | COCO cats (640×480) | 106 | 95 | 145 |
| Balanced | COCO street scene (640×426) | 219 | 219 | 309 |
| Balanced | synthetic text (960×640) | 154 | 132 | 215 |
| Full | COCO street scene (640×426) | 224 | 195 | 320 |
| Full | COCO stop sign (375×500) | 269 | 284 | 341 |
| Full | synthetic text (960×640) | 186 | 159 | 286 |

| Other measurements | Result |
|---|---|
| Sustained throughput, Full preset, 60 s back-to-back | **3.6 inferences/s** (216 calls); median 268 ms in the first 10 s, 290 ms in the last 10 s; P95 383 ms |
| Threads (Full, street scene, median) | 1: 388 ms · 2: 264 ms · **4: 200 ms** · 6: 350 ms · 10: 573 ms · engine auto: 300 ms |
| Cold start (fresh process, 3 runs) | import 55–64 ms · model load 16–23 ms · first inference 148–206 ms |
| Memory (process RSS) | 38 MB before load → 118 MB after load → 156 MB at the end of the benchmark |
| Input resolution, Full preset (320 → 1280 px long side) | Model medians 267–368 ms with no consistent trend (the 960 px input was fastest). JPEG encode 0.3–3.1 ms and decode 0.4–3.4 ms |

What the numbers suggest:
- **4 threads is the sweet spot on the M4.** That matches its 4 performance cores; adding efficiency cores makes it slower.
- **Latency depends on content more than on input size.** The decoder writes the description, reasoning and object references token by token, so busy scenes take longer. Larger inputs did not cost more model time in this sweep. That is consistent with `config.json` listing a fixed 512 px `canvas`, but the internal resize was not verified here.
- **The official 74 ms / 107 ms figures were measured by Cactus Compute on a Samsung Galaxy S26** (NPU / CPU). They are not comparable to these laptop CPU numbers.

### Model, end-to-end and camera FPS

The dashboard shows three rates. They measure different things:

| Metric | What it measures |
|---|---|
| **Model latency** / **inference FPS** | Time inside `Mirage.describe()` only, and how many results come back per second. This is what the table above measures. |
| **End-to-end latency** | From grabbing a camera frame in the browser to having its result ready to draw: capture, JPEG encode, WebSocket, queue, server decode, model, return. The pipeline bar breaks it down per frame. |
| **Camera FPS** | How often the webcam delivers frames (about 30). The camera always plays at full rate; the model takes the newest frame whenever it is free, and skipped frames are counted as *Dropped*. |

For example, one live reading in the [dashboard screenshot](docs/assets/dashboard.png) shows model 92.7 ms, end-to-end 101 ms and camera 31 fps. That is a single moment, not an average. The steps outside the model added under 10 ms of that frame's end-to-end time.

Reproduce:

```sh
./scripts/fetch_samples.sh                 # 3 COCO val2017 photos (not redistributed here)
./.venv/bin/python scripts/benchmark.py    # about 5 minutes; stop the server first
```

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser · frontend/ (vanilla ES modules, no build step)"]
        CAM["Webcam<br/>getUserMedia"] --> CAP["Capture + resize<br/>JPEG encode"]
        UP["Upload<br/>still image"]
        UI["Dashboard<br/>canvas overlays · panels · metrics · presentation"]
    end
    subgraph Server["Local server · backend/ (FastAPI on 127.0.0.1:8000)"]
        WS["/ws WebSocket<br/>latest-frame mailbox<br/>(stale frames dropped)"]
        HTTP["POST /api/describe"]
        DEC["Decode to RGB<br/>sanitise options"]
        EXE["Single inference worker"]
    end
    subgraph Engine["On-device inference · CPU"]
        SDK["cactus-compute SDK<br/>Mirage.describe()"]
        LIB["libcactus engine<br/>ARM64 NEON"]
        W[("mirage.cact<br/>21.6 MB · 2-bit")]
    end
    CAP -- "binary frame:<br/>JSON header + JPEG" --> WS
    UP --> HTTP
    WS --> DEC
    HTTP --> DEC
    DEC --> EXE --> SDK --> LIB
    W -. loaded once .-> LIB
    LIB -- "structured JSON<br/>scene · objects · masks · text<br/>relations · events · reasoning" --> EXE
    EXE -- "result + timings" --> UI
```

- **One frame in flight per stage.** The server keeps only the newest frame per connection. If the model is busy, older frames are replaced and counted as dropped, so latency never builds up into a queue.
- **SYNC rendering.** Each result carries the ID of its source frame. The browser keeps that frame, so overlays are drawn on exactly the pixels the model saw.
- **No build step.** The frontend is plain HTML, CSS and ES modules. The neo-brutalist design system in `design-system/` (tokens, typography, components, layout) is reusable on its own.

## Project structure

```
mirage-playground/
├── setup.sh                 one-time install (venv, deps, model, smoke test)
├── start.sh                 launch the server + open the browser
├── backend/
│   ├── server.py            FastAPI app: /ws, /api/describe, /api/status, static files
│   ├── model.py             Mirage wrapper (load, describe, timing)
│   ├── verify.py            checksum, .cact parameter count, engine backend inspection
│   └── config.py            paths, presets, option validation, offline environment
├── frontend/
│   ├── index.html
│   ├── css/app.css
│   └── js/                  main · link (WebSocket) · overlay (canvas) · panels · scene
│                            inspection (hover/pin) · metrics · split · json · colors · util
├── design-system/           tokens.css · typography.css · components.css · layout.css · fonts/ (OFL)
├── scripts/
│   ├── fetch_model.py       official download + verification (called by setup.sh)
│   ├── smoke_test.py        offline end-to-end check
│   ├── benchmark.py         reproducible benchmark → benchmarks/
│   ├── fetch_samples.sh     downloads the COCO benchmark photos
│   └── ui_check.py …        headless-Chrome UI checks with a fake camera
├── tests/                   pytest (backend) + node:test (frontend hit-testing)
├── samples/                 CC0 demo photos, a synthetic OCR image, recorded model JSON
├── benchmarks/              RESULTS.md + results.json from the test machine
├── docs/                    TROUBLESHOOTING.md · assets/ (screenshots + provenance)
└── models/                  filled by setup.sh, never committed
```

## Troubleshooting

The most common fixes are below. More are in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

- **No camera prompt.** Use `http://localhost:8000` (not a LAN IP). On macOS, allow your browser under *System Settings → Privacy & Security → Camera*. Close other apps that hold the camera.
- **Port in use.** Run `MIRAGE_PORT=8001 ./start.sh`.
- **Setup can't find Python.** Run `brew install python@3.12`, or `MIRAGE_PYTHON=/path/to/python3 ./setup.sh`.
- **Slow.** Plug in the power cable, close heavy apps, and try the **Balanced** or **Performance** preset or a lower input resolution.
- **Checking the model.** Open http://localhost:8000/api/status to see every verification check.

## Limitations

Mirage is a 22 MB model running in real time on a CPU, and it makes mistakes. The dashboard shows them as they are:

- **Misclassification.** Objects can get the wrong name. On the desk demo, crumpled paper is reported as "leaf".
- **OCR errors.** Printed text works best. Handwriting, stylised fonts, small or blurred text are often misread. OCR covers Latin script only.
- **Wrong relations.** Spatial relations and events are model guesses and can be implausible or reversed.
- **Imperfect segmentation.** Masks can bleed into the background or miss thin parts.
- **The reasoning trace is model-generated text, not an explanation.** It is not a verified account of how the model reached its output.
- **Scores are not calibrated probabilities.**
- **Latency varies** with scene content (busier scenes produce more tokens), preset, input size, power source, thermals and background load.

![Café photo: handwritten chalkboard OCR is largely misread, and the chalkboard mask spills into the background](docs/assets/ocr-handwriting.png)
<sub>A real failure case: handwritten chalk menu (CC0 photo). Most OCR lines are wrong, and the chalkboard mask covers much of the out-of-focus background.</sub>

Also: only one camera stream at a time, and the server is meant for your own machine. Don't expose it on a network.

## Tests

```sh
./.venv/bin/python -m pytest -q            # 17 backend tests (2 need the model from ./setup.sh)
node --test tests/inspection.test.mjs      # 9 frontend hit-testing tests
```

## Credits

- **[Cactus Compute](https://cactuscompute.com)** for the Mirage model, the Cactus engine and the `cactus-compute` SDK (Apache-2.0). This project only builds a dashboard around their work.
- Fonts: [Space Grotesk](https://github.com/floriankarsten/space-grotesk), [IBM Plex Mono](https://github.com/IBM/plex) and [Inter](https://github.com/rsms/inter), all under SIL OFL 1.1.
- Demo photos: Lauren Mancke and Peter Miranda (CC0, via Unsplash / Wikimedia Commons).

Full details are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

The original code in this repository is released under the [MIT License](LICENSE). That license does not extend to the Mirage weights, the Cactus engine or SDK, the fonts or the demo photos; each keeps its own license as listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The model weights and engine are not redistributed here. `./setup.sh` downloads them from Cactus Compute's official repositories.

## About Tech Side Quest

Tech Side Quest explores interesting open-source projects, AI research, experimental technology and unusual engineering ideas through hands-on demonstrations.

**MIRAGE PLAYGROUND is Experiment 001.**

Instagram: _link coming soon_ <!-- INSTAGRAM_URL: replace this line with the channel link -->
