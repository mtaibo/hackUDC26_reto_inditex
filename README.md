<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="HackUDC 2026 — Visual fashion search with fine-tuned OpenCLIP and FAISS." src="./assets/hero-light.svg" width="640" />
</picture>

<p>
  <a href="https://www.migueltaibo.com/hackudc26"><strong>Read more</strong></a> &nbsp;·&nbsp;
  <a href="model/train.ipynb">Training notebook</a>
</p>

Built in one weekend at **HackUDC 2026** for the Inditex challenge by a team of first-year Computer Engineering and Data Engineering students at the FIC (University of A Coruña). Upload an editorial outfit photo — by file or URL — and the system returns the closest matching catalogue items ranked by visual similarity, with no tags or text metadata required.

## The challenge

Inditex provided thousands of full-outfit editorial photos ("bundles") alongside individual product shots. The goal was to retrieve every catalogue product appearing in an outfit from pixels alone — solving catalogue discovery by appearance rather than keyword search.

## What's inside

| Component | What it does | Stack |
|---|---|---|
| **[`model/`](model/)** | OpenCLIP ViT-B/32 fine-tuned with contrastive loss on bundle–product pairs, plus the training notebook ([`train.ipynb`](model/train.ipynb)), weights (`best_model.pt` via Git LFS) and FAISS index. | `PyTorch · OpenCLIP · FAISS` |
| **[`api.py`](api.py)** | FastAPI inference server exposing `/predict` (file upload), `/predict_url` and `/health`, returning ranked products with images, descriptions and cosine scores. | `Python · FastAPI · Uvicorn` |
| **[`web.html`](web.html)** | Single-page vanilla frontend with drag-and-drop upload, URL lookup and similarity percentages. | `HTML · CSS · JavaScript` |

## How it works

```
Outfit photo (file upload or URL)
        │
        ▼
Fine-tuned OpenCLIP ViT-B/32 image encoder  ──▶  512-dim L2-normalised embedding
        │
        ▼
FAISS IndexFlatIP inner-product search across 4,012 catalogue embeddings
        │
        ▼
Top-k catalogue items ranked by cosine similarity
```

### Training details

Because we had no GPU during the hackathon, the entire fine-tune ran on CPU in Google Colab — freezing the backbone and unfreezing only the last four transformer blocks of the image encoder.

| Parameter | Value |
|---|---|
| **Base model** | OpenCLIP ViT-B/32 (`openai` pretrained weights) |
| **Dataset** | ~6,500 bundle–product pairs · ~27,700 catalogue products |
| **Objective** | Contrastive loss between bundle and product embeddings |
| **Fine-tuning** | Last 4 vision transformer blocks unfrozen (`AdamW`, lr `1e-5`, batch `32`) |
| **Vector index** | 4,012 products · 512-dim · `IndexFlatIP` + Parquet metadata |
| **Best recall@5** | `31.1%` |

## Tech stack

| Layer | Technology |
|---|---|
| **Model & Search** | PyTorch · OpenCLIP (ViT-B/32) · FAISS · pandas · Parquet |
| **API & Web** | FastAPI · Uvicorn · HTML · CSS · vanilla JavaScript |
| **Deployment** | Docker · Docker Compose · Git LFS |

## How to run

Model weights are tracked with Git LFS, so pull them before starting:

```bash
git clone https://github.com/mtaibo/hackUDC26_reto_inditex && cd hackUDC26_reto_inditex
git lfs pull
docker compose up --build
```

- **API**: `http://localhost:8001`
- **Web**: `http://localhost:3000/web.html`

Without Docker:

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn api:app --host 0.0.0.0 --port 8001   # API
python3 -m http.server 3000                  # frontend (second terminal)
```

---

<sub>Part of <a href="https://www.migueltaibo.com">migueltaibo.com</a> &nbsp;·&nbsp; <a href="https://github.com/mtaibo">GitHub</a></sub>
