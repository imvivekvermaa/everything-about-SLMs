# everything-about-SLMs

A hands-on, **step-by-step** journey into Small Language Models (SLMs) — built one notebook at a time.

## Goal

The aim of this repo is to learn **everything about SLMs** by doing, not just reading. We start from the absolute basics (loading a tiny pretrained model and generating text) and gradually work our way up through the core techniques — tokenization, fine-tuning, evaluation, optimization, and eventually serving models for real use.

Each topic is a self-contained, well-commented notebook so you can run it top to bottom, understand exactly what every line does, and build intuition before moving on.

This is a **practice repo** — a learning sandbox. The roadmap will grow organically as I explore new techniques, so nothing here is set in stone.

## Naming convention

Notebooks follow a simple `CHxx_NByy_Topic` pattern:

- `CHxx` — the chapter / theme it belongs to
- `NByy` — the notebook number within that chapter
- `Topic` — a short description

Example: `CH01_NB01_GPT2_Basics.ipynb` → Chapter 1, Notebook 1, GPT-2 basics.

## Progress

| Notebook | Topic | What it covers |
| --- | --- | --- |
| `CH01_NB01_GPT2_Basics.ipynb` | GPT-2 basics | The 5-step inference flow: load tokenizer → load model → encode prompt → generate → decode. Runs on CPU; no GPU required. |

> More notebooks will be added as the learning continues. The table above is updated as new material lands.

## Getting started

```bash
pip install transformers torch
```

Open any notebook and run the cells top to bottom. Most of the early material runs comfortably on a laptop CPU (or Apple Silicon / NVIDIA GPU if available).
