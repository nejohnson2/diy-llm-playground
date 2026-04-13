# DIY LLM Playground

A hands-on learning curriculum for understanding modern AI — transformers, LLMs, VLMs, and activation steering — built for ML practitioners transitioning from classical machine learning.

## Overview

8 Jupyter notebooks that build from foundational concepts to cutting-edge alignment research techniques. Every notebook includes runnable code with detailed explanations, using GPT-2 small (124M parameters) on a MacBook with Apple Silicon.

## Curriculum

| # | Notebook | Topics |
|---|----------|--------|
| 00 | Essential PyTorch | Tensors, shapes, matmul, nn.Module, hooks, recurring transformer patterns |
| 01 | From Words to Vectors | Tokenization, embeddings, positional encoding, semantic similarity |
| 02 | The Attention Mechanism | Q/K/V, scaled dot-product attention, multi-head, causal masking |
| 03 | Inside a Transformer Block | Residual stream, layer norm, MLP, skip connections |
| 04 | The Full Forward Pass | End-to-end inference, unembedding, temperature, sampling, generation |
| 05 | Training and Alignment | Cross-entropy loss, perplexity, SFT, RLHF, DPO, Constitutional AI |
| 06 | Representations and Probing | Hidden state analysis, linear probes, concept directions, PCA |
| 07 | Activation Steering | Steering vectors, behavioral control, alignment applications |
| 08 | Vision-Language Models | Patch embeddings, ViT, CLIP, shared embedding spaces |

## Setup

```bash
# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook notebooks/
```

## Requirements

- Python 3.11+
- MacBook with Apple Silicon (MPS) or any machine with CPU
- ~2GB disk space for model downloads (GPT-2 + CLIP, cached after first run)

## How to Use

Work through the notebooks **in order** — each builds on concepts from the previous ones. Run every cell and read the explanations. Modify the code, change the inputs, and experiment.

The notebooks are designed to be interactive — play with prompts, change parameters, and observe how the model behaves differently.
