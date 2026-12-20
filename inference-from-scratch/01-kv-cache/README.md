# 01 – KV cache

GPT-2 small (124M) inference written in plain PyTorch. Pretrained Hugging Face
weights are loaded into the modules defined in `gpt2.py`; generation is a
hand-written sampling loop (no `generate()`).

- **KV cache:** each attention layer caches keys/values. Generation runs a
  prefill pass over the prompt, then decodes one token at a time.
- **Toggle:** `model.use_kv_cache(False)` disables the cache; `model.reset_cache()`
  clears it between prompts.
- **Benchmark:** `python gpt2.py` compares generation time with and without the cache
  using `torch.utils.benchmark`.

## Run

```bash
uv run python gpt2.py
```
