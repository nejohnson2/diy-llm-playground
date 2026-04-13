# Project Status

## Current State: Complete (initial curriculum)

## What Was Completed
- 8 Jupyter notebooks covering transformers from embeddings to activation steering and VLMs
- Project setup: requirements.txt, .gitignore, README.md
- All notebooks use GPT-2 small (124M) and CLIP, designed to run locally on MacBook with MPS

## Notebook Status
- All 8 notebooks created with code cells and markdown explanations
- **Not yet run/validated** — need to set up venv, install deps, and run through each notebook to verify code executes correctly

## What's Left To Do
1. **Create venv and install dependencies** — `python3 -m venv .venv && pip install -r requirements.txt`
2. **Run through each notebook** to verify all cells execute without errors
3. **Fix any runtime issues** (import errors, API changes, MPS compatibility)
4. **Iterate on content** based on what's confusing or unclear during first run-through

## Known Issues
- Notebooks haven't been executed yet — may have minor bugs
- CLIP model in Notebook 08 uses simple colored test images (no internet image downloads) — works offline but less visually interesting
- GPT-2 is a base model (no instruction tuning) — its outputs in Notebook 05 SFT section may be unpredictable
