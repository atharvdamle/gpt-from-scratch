# gpt-from-scratch

Building GPT from first principles in plain PyTorch.

## Contents

| Path | What it is |
| --- | --- |
| [`shakespeare-char/`](shakespeare-char) | Character-level bigram model and a small GPT trained on Tiny Shakespeare |
| [`inference-from-scratch/01-kv-cache/`](inference-from-scratch/01-kv-cache) | GPT-2 small inference with a KV cache, loading Hugging Face weights into hand-written modules |

## Setup

Requires Python 3.14 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

## Run

```bash
# Tiny Shakespeare
cd shakespeare-char && uv run python v2.py

# GPT-2 inference, KV cache vs. no cache
cd inference-from-scratch/01-kv-cache && uv run python gpt2.py
```
