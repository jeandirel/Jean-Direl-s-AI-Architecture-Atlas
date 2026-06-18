# AI Architecture Atlas

### *The Complete Visual Guide to Modern Artificial Intelligence*
**by Jean Direl** · AI & Data Science Engineer · [www.jeandirel.ai](https://www.jeandirel.ai)

---

A premium, enterprise-grade visual library of AI & ML architecture — designed to be **saved, shared, and used as a reference**. Each volume is a self-contained, 4K-quality handbook built to also work as a LinkedIn carousel.

> Quality target: better than Microsoft Learn, Azure / AWS / Google Cloud Architecture Centers, NVIDIA AI Blueprints and Databricks docs — with the polish of a Microsoft Design Team artifact.

## Design system

Everything is built in **HTML + CSS + inline SVG** — a deliberate engineering choice:

| Goal | Why HTML/SVG wins |
|------|-------------------|
| **4K crisp** | Vector diagrams scale infinitely, never pixelate |
| **PDF-ready** | Print-to-PDF produces the premium handbook |
| **Carousel-ready** | Every page is a fixed **1080 × 1350 (4:5)** frame — native LinkedIn size |
| **Editable & ownable** | No vendor lock-in; can later be pushed to Figma / Canva |

The shared visual DNA lives in [`assets/css/atlas.css`](assets/css/atlas.css): dark theme, blue → cyan → purple spectrum, Fluent-style rounded cards, glow filters and animated dotted connectors. Every volume inherits it.

## Repository structure

```
assets/
  css/atlas.css                         # the shared design system (all volumes)
  fonts/
volumes/
  volume-01-machine-learning-foundations/
    index.html                          # Vol. 1 — 30-page handbook / carousel
    mlops-toolchain.html                # Expert Companion — production MLOps stack
```

## Volume 01 — Machine Learning Foundations

**The Complete Enterprise Architecture — from Business Problem to Continuous Learning.**

A 30-page handbook covering the full ML lifecycle as a single system:

- Cover · Table of Contents · Introduction
- **The Big Architecture** (end-to-end lifecycle hero diagram)
- The 8 phases, each explained: Business Framing · Data Engineering · Feature Engineering · Training · Evaluation · Deployment · Monitoring · Continuous Learning
- Workflow diagrams (training pipeline · CI/CD/CT)
- Decision trees (do you need ML? · deployment pattern)
- Comparisons (learning paradigms · bias/variance)
- Best Practices · Anti-patterns · Common Mistakes
- Governance, Security & Responsible AI
- Enterprise Examples · Open-source ecosystem · Cloud ecosystem
- Interview Questions · Learning Roadmap · Summary & References

### Expert Companion — The Production MLOps Toolchain

A code-dense field guide (`mlops-toolchain.html`) with expert best practices, **precise examples** and **real use cases** for:

`GitHub / GitLab` · `DVC` · `MLflow` · `Airflow` · `Docker` · `Kubernetes` · `KServe` · `Prometheus & Grafana` · `Azure ML`

## How to view & export

**View:** open any `index.html` in a browser.

**Export to PDF / carousel images** (each page → one A4-sized PDF page or PNG slide):

```bash
# Recommended — headless Chrome, exact 1080×1350 pages
google-chrome --headless --print-to-pdf=vol-01.pdf \
  --no-pdf-header-footer \
  volumes/volume-01-machine-learning-foundations/index.html

# Or simply: open in Chrome → Print → Save as PDF → margins: none, background graphics: on
```

The print stylesheet emits **one physical page per `.page`**, so the PDF and the carousel are pixel-identical.

## The 50-volume roadmap

Foundations (1–7) → Engineering & MLOps (8–17) → Deep Learning & Vision (18–23) → Language & Generative AI (24–34) → Specializations & Enterprise AI (35–50).

---

© 2026 Jean Direl · AI Architecture Atlas · [www.jeandirel.ai](https://www.jeandirel.ai)
