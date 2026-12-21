# open_source_models/

Local Hugging Face / ModelScope weights for `backend: local` model aliases.
The directory is git-ignored.

```bash
python scripts/setup_workspace.py

# Base model. ModelScope by default; use --source hf outside mainland China
python scripts/download_models.py --models qwen3.8-27b --source modelscope
HF_ENDPOINT=https://hf-mirror.com python scripts/download_models.py --models qwen3.8-27b --source hf

# FactorLLM 1.0 checkpoints (comma-separated aliases)
python scripts/download_models.py --source modelscope \
    --models factorllm-1.0-qwen3.8-27b-report,factorllm-1.0-qwen3.8-27b-library,factorllm-1.0-qwen3.8-27b-distill
```

Layout convention: one directory per alias, `open_source_models/<alias>/`,
containing `config.json` and the weight files. The default `model_path` values
in `configs/default.yaml` follow this layout.

| Alias | Weights |
|---|---|
| `qwen3.8-27b` | Base model `Qwen/Qwen3.8-27B` (downloaded by the script) |
| `factorllm-1.0-qwen3.8-27b-report` | Fine-tuned on 200 report examples ([HF](https://huggingface.co/alphaend-labs/factorllm-1.0-qwen3.8-27b-report), [ModelScope](https://modelscope.cn/models/alphaendlabs/factorllm-1.0-qwen3.8-27b-report)) |
| `factorllm-1.0-qwen3.8-27b-library` | Fine-tuned on 200 factor-library examples ([HF](https://huggingface.co/alphaend-labs/factorllm-1.0-qwen3.8-27b-library), [ModelScope](https://modelscope.cn/models/alphaendlabs/factorllm-1.0-qwen3.8-27b-library)) |
| `factorllm-1.0-qwen3.8-27b-distill` | Fine-tuned on 200 distilled examples ([HF](https://huggingface.co/alphaend-labs/factorllm-1.0-qwen3.8-27b-distill), [ModelScope](https://modelscope.cn/models/alphaendlabs/factorllm-1.0-qwen3.8-27b-distill)) |

All four aliases are downloaded by the script.

To keep weights elsewhere, set `FACTORLLM_MODEL_ROOT` in `.env`:

```bash
FACTORLLM_MODEL_ROOT=/absolute/path/to/model_root
```

or point an individual `model_path` at any absolute directory.
