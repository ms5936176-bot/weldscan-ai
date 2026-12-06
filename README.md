# WeldScan AI

Weld radiograph defect inspection with a bilingual (English / Arabic) repair assistant. Upload an X-ray image and WeldScan classifies the defect, shows where it is with a Grad-CAM heat-map, and explains the cause, the repair and the prevention.

Two ways to run the same site:

- **With the backend** (this folder): the Flask server runs the trained Keras model, and the page switches to **Server** mode automatically.
- **Without a backend** (GitHub Pages or any static host): the page runs the converted model in the browser with TensorFlow.js (**On device** mode). Images never leave the visitor's device.

If the backend is down or the model fails to load, the page falls back to On device mode by itself, so the demo does not break.

## Results

Evaluated on 3,294 held-out test radiographs (MobileNetV2, transfer learning and fine-tuning).

| Class | Precision | Recall | F1-score | Images |
|---|---|---|---|---|
| Crack | 96.0% | 93.6% | 94.8% | 1,031 |
| Lack of penetration | 94.9% | 98.4% | 96.6% | 853 |
| Porosity | 89.6% | 93.2% | 91.3% | 601 |
| No defect | 99.4% | 95.8% | 97.5% | 809 |

Overall accuracy **95.29%**, macro F1 95.07%. A classical baseline (hand-crafted features, PCA, RBF-SVM) reached 93.47% on the same test set.

## Quick start

Pick one.

**1. One click.** Needs Python 3.10 to 3.13.
- Windows: double-click `run.bat`
- macOS / Linux: `./run.sh`

The first run installs the packages (a few minutes), then opens http://localhost:8000.

**2. Docker.**
```
docker compose up --build
```

**3. Manual.**
```
python -m venv .venv
.venv\Scripts\activate          (Windows)   or   source .venv/bin/activate
pip install -r requirements.txt
python server.py
```

Check the install any time with `python server.py --selftest`.

## Settings (optional)

Copy `.env.example` to `.env` and edit it. Never commit `.env`.

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | 8000 | Port to listen on |
| `HOST` | 127.0.0.1 | Use `0.0.0.0` to share on your network |
| `ANTHROPIC_API_KEY` | none | Enables AI chat answers. Without it the built-in assistant answers. |
| `MODEL_PATH` | `best_model.keras` | Path to the trained model |

## API

| Endpoint | Description |
|---|---|
| `GET /api/health` | Status, whether the model is loaded, class list |
| `POST /api/analyze` | Multipart field `image`, returns label, confidence, probabilities, box, original and heat-map overlay |
| `POST /api/chat` | JSON `{message, lang, context}`, returns `{reply}` |

Uploads are limited to 10 MB, requests are rate-limited per IP, and only `index.html`, `model/` and `samples/` are served.

## Publish on GitHub Pages (static, no backend)

1. Create a public repository and upload this folder.
2. Settings, Pages, Deploy from a branch, `main` and `/ (root)`.

Pages serves static files only, so it uses On device mode. To keep the site on Pages and host only the API elsewhere, deploy this folder with Docker on any host and set `<meta name="api-base" content="https://your-api.example.com">` in `index.html`, then set the `CORS_ORIGIN` variable on the server to your Pages address.

## Sample images

Put four test radiographs in `samples/` named `crack.png`, `lack_of_penetration.png`, `porosity.png` and `no_defect.png`. Buttons for them appear on the page automatically.

## Troubleshooting

- **"Python 3.10 - 3.13 is required":** TensorFlow does not support newer Python versions yet. Install Python 3.12.
- **Install is slow or fails:** TensorFlow is a large download. Check your connection and run the script again.
- **Port already in use:** set `PORT=8001` in `.env`.
- **Header shows no Server button:** the model did not load. The site still works On device. Run `python server.py --selftest` to see why.

## Disclaimer

Educational prototype. Results are an aid and do not replace inspection by a certified NDT professional.
