# Third-party notices

MIRAGE PLAYGROUND's own code is MIT-licensed (see [LICENSE](LICENSE)). The repository
license does **not** change the license of anything listed here.

## Cactus Compute: SDK, engine and Mirage model (not redistributed)

| Component | How it is used | License |
|---|---|---|
| `cactus-compute` Python SDK 4.3.0 | installed from PyPI by `./setup.sh` | Apache-2.0 ([cactus-compute/cactus](https://github.com/cactus-compute/cactus)) |
| Cactus engine `libcactus.dylib` 4.2.2 | downloaded by `./setup.sh` from [huggingface.co/Cactus-Compute/cactus](https://huggingface.co/Cactus-Compute/cactus) at a pinned commit, SHA-256 checked | Apache-2.0 (Cactus Compute) |
| Mirage weights `mirage.cact` | downloaded by `./setup.sh` from [huggingface.co/Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage) at a pinned commit, SHA-256 checked | Apache-2.0 (as declared on the model card) |

None of these binaries or weights are committed to this repository; they are fetched from
Cactus Compute's official distribution on your machine. `backend/verify.py` contains an
independent reader for the `.cact` tensor directory, written from the documented format
in `cactus/model/export.py`; it does not copy Cactus source code.

MIRAGE PLAYGROUND is an independent community project. It is not made, endorsed or
supported by Cactus Compute. "Cactus" and "Mirage" are used only to identify the model
and software this dashboard runs.

## Fonts (bundled, unmodified)

Files in `design-system/fonts/` are the unmodified WOFF2 subsets distributed by
[Fontsource](https://fontsource.org). Each family's license text is bundled next to it.

| Family | Copyright | License | Bundled license file |
|---|---|---|---|
| Space Grotesk | © 2020 The Space Grotesk Project Authors | SIL Open Font License 1.1 | `design-system/fonts/OFL-SpaceGrotesk.txt` |
| IBM Plex Mono | © 2017 IBM Corp., Reserved Font Name "Plex" | SIL Open Font License 1.1 | `design-system/fonts/OFL-IBMPlexMono.txt` |
| Inter | © 2016 The Inter Project Authors | SIL Open Font License 1.1 | `design-system/fonts/OFL-Inter.txt` |

## Images

| File | Author / source | License |
|---|---|---|
| `samples/demo_desk.jpg` | Lauren Mancke, via [Unsplash](https://unsplash.com/photos/aOC7TSLb1o8) / [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Laptop_and_coffee_on_a_desk.jpg) | CC0 1.0 (public domain dedication) |
| `samples/demo_cafe_menu.jpg` | Peter Miranda, via [Unsplash](https://unsplash.com/photos/ZpneNlSUyXQ) / [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cafe_menu_%28Unsplash%29.jpg) | CC0 1.0 (public domain dedication) |
| `samples/synthetic_text.png` | generated for this project | MIT (this repository) |
| `docs/assets/*.png` | screenshots of this app running on the two CC0 photos above | MIT (this repository); photo content CC0 |

Both photos were downscaled to 1280 px and re-saved without metadata.

**COCO images are not redistributed.** `scripts/fetch_samples.sh` downloads three images
from the [COCO 2017 validation set](https://cocodataset.org) for benchmarking only. COCO
images come from Flickr under a mix of licenses; check
[cocodataset.org/#termsofuse](https://cocodataset.org/#termsofuse) before reusing them.
The `samples/*_raw.json` files contain only model output (labels, boxes, text strings),
not image data.

## Python dependencies

Installed from PyPI by `./setup.sh`, not vendored. Pinned versions are in
`requirements.lock.txt`. Each package keeps its own license, as declared in its
package metadata: FastAPI, Pydantic and pytest are MIT; Starlette, Uvicorn, websockets,
psutil and httpx are BSD-3-Clause; NumPy is BSD-3-Clause with bundled
0BSD/MIT/Zlib/CC0 parts; Pillow is MIT-CMU; cactus-compute and opentelemetry-api are
Apache-2.0.
