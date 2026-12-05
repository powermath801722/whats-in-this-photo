# What's in this photo?

An AI object detector that runs entirely in the browser. It finds things like people, cats, cars and cups in a photo and draws a labelled box around each one. The photo never leaves your computer, and the app makes no requests to Hugging Face or any other server: the model, the engine and the library are all stored in this repository.

## Run it

- **On your computer:** double-click `index.html` (Chrome, Edge or Firefox). No server or internet needed.
- **On the web:** this repo deploys to Netlify as it is (see below).

## What's inside

| File | What it is | Size |
|---|---|---|
| `index.html` | The app | 14 KB |
| `app-data/model.js` | The AI model: `Xenova/detr-resnet-50` (8-bit), pinned to one commit | 57 MB |
| `app-data/onnxruntime.js` | ONNX Runtime Web, the engine that runs the model (WebAssembly) | 36 MB |
| `app-data/transformers.js` | Transformers.js 4.3.2, the library that drives it | 0.6 MB |
| `app-data/sample.js` | The sample photo | 0.6 MB |
| `MANIFEST.json` | Exact versions and SHA-256 checksums of every original file | |
| `LICENSES.txt` | Licences for the model and libraries | |
| `netlify.toml` | Netlify settings (no build step) | |

The model and engine are packed into plain `.js` files because Chrome won't let a double-clicked page load model files any other way. `index.html` unpacks them in memory.

## Deploy to Netlify

1. In Netlify, choose **Add new project → Import an existing project → GitHub** and pick this repository.
2. Leave the build command empty and the publish directory as `.` (`netlify.toml` already sets this).
3. Click **Deploy**.

Every push to `main` redeploys the site automatically.

## Credits

Model: [facebook/detr-resnet-50](https://huggingface.co/facebook/detr-resnet-50) (Apache-2.0), converted to ONNX by [Xenova](https://huggingface.co/Xenova/detr-resnet-50). Built in `Lain_HuggingFace.ipynb`.
