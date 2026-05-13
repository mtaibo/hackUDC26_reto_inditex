# Reconocimiento de prendas - Reto Inditex

Este proyecto fue desarrollado para el reto de Inditex durante el HackUDC 2026 por un grupo de estudiantes de primer curso de Ingeniería Informática e Ingeniería de Datos de la FIC (Facultad de Informática de A Coruña). Su objetivo es la clasificación automática de prendas en imágenes de catálogo mediante visión computacional, utilizando un modelo CLIP fine-tuned y búsqueda por similitud en una base de datos vectorial con FAISS.

El sistema permite subir una imagen de una prenda (por archivo o URL) y obtener como resultado los productos más similares del catálogo, ordenados por nivel de semejanza visual.

---

## Inspiración

El proyecto aborda el problema de la categorización masiva de inventario en el sector textil. En lugar de depender exclusivamente de etiquetas manuales o metadatos, se explora cómo la visión artificial puede identificar prendas a partir de su apariencia visual, facilitando la indexación automática y mejorando la experiencia de búsqueda en catálogos digitales.

## Características

- **Detección y clasificación visual:** El modelo CLIP fine-tuned genera descriptores (embeddings) de las imágenes, capturando características visuales semánticas que permiten comparar prendas más allá de etiquetas textuales.
- **Búsqueda por similitud:** FAISS permite realizar consultas rápidas sobre un índice de miles de productos, devolviendo los más parecidos en milisegundos.
- **API REST:** Backend construido con FastAPI que expone endpoints para predicción por subida de archivo (`/predict`) y por URL (`/predict_url`), ademas de un endpoint de salud (`/health`).
- **Interfaz web:** Frontend minimalista en HTML, CSS y JavaScript vanilla con soporte para arrastrar y soltar imágenes, carga por URL y visualización de resultados con porcentajes de similitud.
- **Arquitectura contenerizada:** Tanto la API como el frontend se despliegan mediante Docker Compose, facilitando su ejecucion en cualquier entorno.

## Stack tecnologico

- **Lenguaje:** Python
- **Modelos:** Open CLIP (ViT-B-32) fine-tuned, PyTorch
- **Indexacion vectorial:** FAISS
- **API:** FastAPI + Uvicorn
- **Frontend:** HTML, CSS y JavaScript vanilla
- **Contenerizacion:** Docker y Docker Compose

## Desafios tecnicos

Debido a la falta de una GPU dedicada, el entrenamiento del modelo CLIP se realizo en CPU utilizando Google Colab. Esto implico optimizar el uso de memoria y la eficiencia del pipeline de entrenamiento. El modelo final alcanza una precision del 28.55% en recall@5 bajo estas condiciones de hardware limitadas.

---

## Instalacion rapida (Docker)

La forma mas rapida de ejecutar el proyecto es usando Docker Compose. Asegurate de tener Docker abierto y ejecuta:

```bash
docker compose up --build
```

Esto levantara dos servicios:
- **API** en `http://localhost:8001` — el backend de inferencia
- **Web** en `http://localhost:3000` — la interfaz de usuario

---

## Instalacion manual (Python)

Si prefieres no usar Docker, puedes configurar el entorno localmente:

### 1. Crear y activar el entorno virtual

```bash
python -m venv venv
source venv/bin/activate   # macOS/Linux
# .\venv\Scripts\activate  # Windows
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecutar la API

```bash
uvicorn api:app --host 0.0.0.0 --port 8001
```

### 4. Servir el frontend

```bash
python3 -m http.server 3000
```

Abre `http://localhost:3000/web.html` en tu navegador.
