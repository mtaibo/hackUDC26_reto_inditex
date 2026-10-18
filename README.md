<div align="center">

# 👕 HackUDC26: Inditex challenge

**Find every catalogue product in a fashion photo, by how it looks.**

<br/>

![Event](https://img.shields.io/badge/HackUDC-2026-orange)
![Made with](https://img.shields.io/badge/made%20with-Python%20%7C%20PyTorch-blue)
![Model](https://img.shields.io/badge/model-CLIP%20ViT--B%2F32-lightgrey)

</div>

---

This is what my team built in one weekend at **HackUDC 2026** for the Inditex challenge. We were a group of first-year Computer Engineering and Data Engineering students from the FIC (Faculty of Computer Science, University of A Coruña). Upload a photo of an outfit, by file or by URL, and the system returns the most similar products from the catalogue, ranked by visual similarity.

## The challenge

Inditex gave us thousands of editorial photos ("bundles", a model wearing a full look) and a catalogue of products, each with a single product shot. The goal was to match each bundle with the products that appear in it, from the image alone, without relying on tags or text.

That's a real problem for a fashion retailer: categorising and linking a huge inventory by hand doesn't scale, and searching a catalogue by how something looks is a lot more natural than searching by its name.

## How it works

```
Photo of an outfit (file or URL)
        │
        ▼
Fine-tuned CLIP image encoder  →  512-dim embedding, L2-normalised
        │
        ▼
FAISS inner-product search over the catalogue index
        │
        ▼
Top-k products with their image, description and similarity score
```

<table>
<tr>
<td width="33%" valign="top">

### 🧠 Model
OpenCLIP **ViT-B/32** (OpenAI weights), fine-tuned on bundle–product pairs with a contrastive loss so a look and the products in it land close together in embedding space.

**PyTorch · OpenCLIP**

</td>
<td width="33%" valign="top">

### 🔎 Search
Every catalogue product is embedded once and stored in a **FAISS** flat inner-product index. With normalised vectors that's cosine similarity, and a query returns in milliseconds.

**FAISS · pandas · Parquet**

</td>
<td width="33%" valign="top">

### 🌐 App
A **FastAPI** backend with `/predict` (file upload), `/predict_url` and `/health`, and a single-page vanilla frontend with drag and drop, URL input and similarity percentages.

**FastAPI · HTML · CSS · JS**

</td>
</tr>
</table>

## Training

| | |
|---|---|
| **Base model** | OpenCLIP ViT-B/32, `openai` pretrained weights |
| **Data** | ~6,500 bundle–product pairs, ~27,700 catalogue products |
| **Objective** | Contrastive loss between bundle and product embeddings |
| **Fine-tuning** | Last 4 transformer blocks of the image encoder, rest frozen |
| **Optimiser** | AdamW, lr `1e-5`, batch size 32 |
| **Index** | 4,012 products, 512-dim embeddings, `IndexFlatIP` |
| **Best recall@5** | 31.1% |

We had no GPU, so the whole fine-tune ran on CPU in Google Colab. That's why we only unfroze the last four blocks of the image encoder and kept the rest of the network fixed. The full process, from downloading the images to building the index, is in [`model/train.ipynb`](model/train.ipynb).

## Project structure

```
hackUDC26/
├── api.py               # FastAPI inference server
├── web.html             # Frontend
├── data/                # Challenge datasets: products, bundles and their matches
├── model/
│   ├── train.ipynb      # Data download, fine-tuning, embedding and indexing
│   ├── best_model.pt    # Fine-tuned CLIP weights (Git LFS)
│   ├── product_index.faiss
│   ├── catalog_meta.parquet
│   └── config.json      # Model settings and best recall@5
├── Dockerfile
└── docker-compose.yaml
```

## Tech stack

| Layer | Technology |
|---|---|
| **Model** | PyTorch · OpenCLIP (ViT-B/32) |
| **Vector search** | FAISS |
| **Data** | pandas · Parquet |
| **API** | FastAPI · Uvicorn |
| **Frontend** | HTML · CSS · vanilla JavaScript |
| **Deployment** | Docker · Docker Compose |

## How to run

The model weights are stored with Git LFS, so pull them before running:

```bash
git clone https://github.com/mtaibo/hackUDC26_reto_inditex
cd hackUDC26_reto_inditex
git lfs pull
docker compose up --build
```

- **API** at `http://localhost:8001`
- **Web** at `http://localhost:3000/web.html`

Without Docker:

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn api:app --host 0.0.0.0 --port 8001   # API
python3 -m http.server 3000                  # frontend, in another terminal
```
