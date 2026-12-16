<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="HackUDC 2026: Visual fashion search with fine-tuned OpenCLIP and FAISS." src="./assets/hero-light.svg" width="840" />
</picture>

<p>
  <a href="https://www.migueltaibo.com/hackudc26"><strong>migueltaibo.com/hackudc26</strong></a> &nbsp;·&nbsp;
  <a href="model/train.ipynb">Training notebook</a>
</p>

Built in one weekend at **HackUDC 2026** for the Inditex challenge by a team of first-year students at the FIC (University of A Coruña). Upload an editorial outfit photo by file or URL and retrieve the closest catalogue products by visual similarity alone, with no text tags required.

<p>
  <sub>
    <strong>Contents</strong> &nbsp;·&nbsp;
    <a href="#why-i-built-it">Why I built it</a> &nbsp;·&nbsp;
    <a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
    <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
    <a href="#how-it-was-built">How it was built</a> &nbsp;·&nbsp;
    <a href="#how-to-run">How to run</a>
  </sub>
</p>

## Why I built it

Inditex challenged teams to match editorial outfit photos ("bundles") to individual catalogue items purely from pixels.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/why-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/why-light.svg" />
  <img alt="Why HackUDC 2026 was built: search by appearance, CPU-friendly fine-tuning, millisecond retrieval, end-to-end weekend app." src="./assets/why-light.svg" width="840" />
</picture>

For the project breakdown and results, see [migueltaibo.com/hackudc26](https://www.migueltaibo.com/hackudc26).

## What it does

An input photo is encoded into a normalised 512-dimensional vector by our fine-tuned OpenCLIP ViT-B/32 encoder and matched against 4,012 pre-indexed catalogue items in FAISS.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/flow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/flow-light.svg" />
  <img alt="How HackUDC 2026 works: outfit photo encoded with OpenCLIP ViT-B/32, searched in FAISS IndexFlatIP, returning ranked matches." src="./assets/flow-light.svg" width="840" />
</picture>

## Architecture

Trained with contrastive loss on ~6,500 bundle/product pairs from a ~27,700-item catalogue, freezing the backbone and unfreezing only the last four vision transformer blocks so training ran on CPU.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="HackUDC 2026 repository components, training metrics and stack." src="./assets/architecture-light.svg" width="840" />
</picture>

<p>
  <sub>
    <strong>Browse</strong> &nbsp;·&nbsp;
    <a href="api.py">api.py</a> &nbsp;·&nbsp;
    <a href="web.html">web.html</a> &nbsp;·&nbsp;
    <a href="model/">model/</a> &nbsp;·&nbsp;
    <a href="data/">data/</a> &nbsp;·&nbsp;
    <a href="docker-compose.yaml">docker-compose.yaml</a>
  </sub>
</p>

## How it was built

Built from scratch over 48 hours in March 2026 (24 commits) by our FIC student team during HackUDC 2026, without dedicated GPU hardware, combining PyTorch, OpenCLIP, FAISS and FastAPI into a working demo by Sunday morning.

## How to run

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/run-docker-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/run-docker-light.svg" />
  <img alt="01 Local run: pull Git LFS weights and run with Docker Compose." src="./assets/run-docker-light.svg" width="840" />
</picture>

```bash
git clone https://github.com/mtaibo/hackUDC26_reto_inditex && cd hackUDC26_reto_inditex && git lfs pull && docker compose up --build
```

Full project overview at **[migueltaibo.com/hackudc26](https://www.migueltaibo.com/hackudc26)**.

---

<sub>Part of <a href="https://www.migueltaibo.com">migueltaibo.com</a> &nbsp;·&nbsp; <a href="https://github.com/mtaibo">GitHub</a></sub>
