# Diffusion Model — Text-to-Image Generation with Stable Diffusion

A hands-on notebook introducing **Stable Diffusion** for text-to-image generation. The notebook walks through loading pretrained diffusion models via the HuggingFace `diffusers` library, generating images from custom text prompts, tuning key generation parameters, and comparing outputs across multiple model variants.

---

## Table of Contents

1. [Overview](#overview)
2. [Topics Covered](#topics-covered)
   - [Simple Inference with Stable Diffusion 1.5](#1-simple-inference-with-stable-diffusion-15)
   - [Multi-Model Comparison](#2-multi-model-comparison)
3. [Generation Parameters](#generation-parameters)
4. [Model Variants](#model-variants)
5. [Sample Prompts & Results](#sample-prompts--results)
6. [Getting Started](#getting-started)
7. [Usage](#usage)
8. [Results Summary](#results-summary)
9. [Author](#author)

---

## Overview

This notebook demonstrates **Stable Diffusion** — a latent diffusion model that generates high-quality images from natural language text prompts. It covers end-to-end inference using the `diffusers` pipeline, experimentation with generation hyperparameters, and a qualitative comparison across four pretrained model variants including photorealistic and animation-style models.

---

## Topics Covered

### 1. Simple Inference with Stable Diffusion 1.5

Loads `runwayml/stable-diffusion-v1-5` and generates images from a user-entered text prompt.

**Steps:**

| Step | Description |
|------|-------------|
| 1 | Install and import required libraries (`diffusers`, `transformers`, `accelerate`) |
| 2 | Load the pretrained `StableDiffusionPipeline` model |
| 3 | Accept a text prompt as user input |
| 4 | Generate image(s) with configurable inference steps and guidance scale |
| 5 | Save the output image to disk and display it inline |

### 2. Multi-Model Comparison

Repeats the generation pipeline across multiple Stable Diffusion variants to compare image quality, style, and prompt relevance.

---

## Generation Parameters

| Parameter | Description | Effect |
|-----------|-------------|--------|
| `num_inference_steps` | Number of denoising steps | Higher → better quality, slower |
| `guidance_scale` | How strictly the model follows the prompt | Higher → more prompt-faithful output |
| `num_images_per_prompt` | Number of images generated per prompt | Produces multiple variations |

**Default values used in this notebook:** `num_inference_steps=50`, `guidance_scale=10`

---

## Model Variants

| Model | Description |
|-------|-------------|
| `runwayml/stable-diffusion-v1-5` | Standard baseline — general purpose image generation |
| `CompVis/stable-diffusion-v1-4` | Earlier version of Stable Diffusion |
| `stabilityai/stable-diffusion-2-1` | Larger, improved version with better quality |
| `dreamlike-art/dreamlike-photoreal-2.0` | Optimised for photorealistic images |
| `nitrosocke/mo-di-diffusion` | Animation / cartoon style generation |

---

## Sample Prompts & Results

### Prompt 1 — `runwayml/stable-diffusion-v1-5`
> *"a person sitting near the river near the village surrounded by trees and green areas and enjoy his loneliness"*

- `num_inference_steps`: 50 | `guidance_scale`: 10 | `num_images_per_prompt`: 2
- Generation time: **~1906 seconds** (CPU)
- Output saved as: `generated_image.png`

### Prompt 2 — `dreamlike-art/dreamlike-photoreal-2.0`
> *"an astronaut stuck in Milky Way Galaxy"*

- `num_inference_steps`: 50 | `guidance_scale`: 10
- Generation time: **~2704 seconds** (CPU)
- Output saved as: `generated_image_2.png`

### Model Comparison Observation

> **`dreamlike-art/dreamlike-photoreal-2.0`** produced a more realistic and prompt-faithful image — clearly depicting an astronaut stranded in the Milky Way. **`runwayml/stable-diffusion-v1-5`** generated a more generic astronaut image that did not capture the specific context of the prompt as effectively.

---

## Getting Started

### Prerequisites

```bash
pip install diffusers transformers accelerate safetensors scipy
```

### Clone and Run

```bash
git clone <your-repo-url>
cd <repo-folder>
jupyter notebook Diffusion_Model.ipynb
```

> **Note:** GPU runtime (e.g., Google Colab T4) is **strongly recommended**. CPU inference takes 30–45 minutes per image.

---

## Usage

1. Open `Diffusion_Model.ipynb` in Jupyter or Google Colab.
2. Run the **setup cells** to install dependencies and import libraries.
3. Run the **model loading cell** — the first load may take several minutes.
4. Enter your text prompt when prompted.
5. The generated image is saved to disk and displayed inline.

### Try Your Own Prompt

```python
prompt = "a futuristic city floating above the clouds at sunset"
result = pipe(prompt, num_inference_steps=50, guidance_scale=10)
result.images[0].save("my_image.png")
```

### Switch to a Different Model

```python
pipe = StableDiffusionPipeline.from_pretrained("stabilityai/stable-diffusion-2-1")
```

---

## Results Summary

| Model | Prompt Style | Generation Time (CPU) | Output Quality |
|-------|--------------|-----------------------|---------------|
| `stable-diffusion-v1-5` | General | ~1906 sec | Good — general purpose |
| `dreamlike-photoreal-2.0` | Photorealistic | ~2704 sec | ✅ Best prompt fidelity |
| `stable-diffusion-2-1` | General (larger) | Higher | Improved over v1.5 |
| `mo-di-diffusion` | Animation style | Moderate | Stylised outputs |

---

## Author

**Sayed Hamidullah Fazlly**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/sayed-hamidullah-fazlly-382489170)
