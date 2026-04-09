# LiveFace

**Real-Time Photorealistic Facial Animation on Low-End Mobile Devices**

*Patent Pending (USPTO)*

---

## Overview

LiveFace is a patent-pending neural rendering system that achieves **photorealistic talking-head animation at 30 fps** on budget mobile devices — fully offline, no cloud required.

Upload a single photo → get a speaking, blinking, emotionally expressive AI avatar running entirely on your phone.

## Key Features

- **Photorealistic** — not cartoon, not stylized, looks like a real person
- **Real-time** — 30+ fps, ~19ms per frame
- **On-device** — runs offline on budget smartphones ($100+)
- **One photo** — create an avatar from a single selfie
- **Emotions** — happy, sad, surprised, calm, thinking
- **Compact** — ~20M INT8 parameters, ~14MB per avatar

## Architecture

LiveFace decomposes facial animation into four compact per-avatar neural decoders:

| Decoder | Region | Output |
|---------|--------|--------|
| MouthDecoder | Lips, jaw, chin | 128x96 RGBA |
| EyeDecoder | Both eyes, brows | 192x80 RGBA |
| HairDecoder | Hair with physics | 192x192 RGBA |
| BodyDecoder | Neck, shoulders | 256x64 RGBA |

A **Universal Compositor-Upscaler** (~7M params), shared across all avatars, assembles patches into a photorealistic 9:16 portrait output in a single forward pass.

Each decoder includes a **128-dimensional learnable identity embedding** that captures avatar-specific appearance.

## Training

Per-avatar decoders are trained via **knowledge distillation** from a large server-side teacher model. Training uses video-driven motion transfer from RAVDESS emotional speech videos, producing naturalistic head movement and lip synchronization.

A **per-frame quality filter** (Haar cascade + blur scoring + SSIM) ensures training data integrity.

## Performance

| Device | GPU | Latency | FPS |
|--------|-----|---------|-----|
| Snapdragon 439 | ~10 GFLOPS | ~19ms | 30+ |
| Snapdragon 665 | ~22 GFLOPS | ~12ms | 30+ |
| Snapdragon 778G | ~65 GFLOPS | ~4ms | 30+ |

## Publications

- **Zenodo**: [DOI: 10.5281/zenodo.19477081](https://doi.org/10.5281/zenodo.19477081)
- **TechRxiv**: Under review
- **arXiv**: Pending submission (cs.CV)

## Links

- **Website**: [creatora.app](https://creatora.app)
- **Contact**: business@creatora.app

## Intellectual Property

LiveFace technology is protected by a pending United States patent application. All rights reserved.

The source code and model weights are proprietary and not included in this repository. This repository contains documentation and technical overview only.

## Authors

- **Dmitry Rodin** — Founder & Lead Researcher, Creatora
- **Nikita Rodin** — Texas Tech University

## License

Copyright (c) 2026 Dmitry Rodin, Nikita Rodin. All rights reserved. Patent Pending.

This repository contains documentation only. No source code or model weights are distributed.
