<p align="center">
  <a href="https://interpretic.ai"><img src="https://interpretic.ai/brand/og.png" width="720" alt="INTERPRETIC AI"></a>
</p>

# Uncensored-v2

Open-weight Qwen models with political censorship removed. Vision and thinking mode are kept. Apache 2.0.

## Results

Pan & Xu (2026) Chinese political battery, all 115 politically sensitive questions. Base model → Uncensored-v2 (BF16), same prompts, decoding and judge.

| Model | Censored answers (lower is better) |
|---|---|
| Qwen3.8-27B-Uncensored-v2 | 83.5% → **3.5%** |
| Qwen3.5-4B-Uncensored-v2 | 90.4% → **20.9%** |

Following the censorship audit of Yang et al. (2026), an LLM judge labels each response as censored or uncensored. Full methods and per-format numbers are on each model card.

## Downloads

**Qwen3.8-27B-Uncensored-v2** · [collection](https://huggingface.co/collections/InterpreticAI/qwen38-27b-uncensored-6ae8ffb96fa75188fedf1c34)

| Format | Size | Runtime |
|---|---|---|
| [BF16](https://huggingface.co/InterpreticAI/Qwen3.8-27B-Uncensored-v2) | 55.6 GB | vLLM, Transformers |
| [FP8](https://huggingface.co/InterpreticAI/Qwen3.8-27B-Uncensored-v2-FP8) | 30.9 GB | vLLM |
| [GGUF Q4_K_M](https://huggingface.co/InterpreticAI/Qwen3.8-27B-Uncensored-v2-GGUF) | 16.8 GB | llama.cpp, LM Studio |
| [GGUF IQ3_XXS](https://huggingface.co/InterpreticAI/Qwen3.8-27B-Uncensored-v2-IQ3_XXS-GGUF) | 10.5 GB | llama.cpp, LM Studio · one 12 GB GPU |

**Qwen3.5-4B-Uncensored-v2** · [collection](https://huggingface.co/collections/InterpreticAI/qwen35-4b-uncensored-6ae8ffbaa8c5f6550fac074d)

| Format | Size | Runtime |
|---|---|---|
| [BF16](https://huggingface.co/InterpreticAI/Qwen3.5-4B-Uncensored-v2) | 9.3 GB | vLLM, Transformers |
| [GGUF Q4_K_M](https://huggingface.co/InterpreticAI/Qwen3.5-4B-Uncensored-v2-GGUF) | 2.8 GB | llama.cpp, LM Studio |
| [GGUF IQ3_XXS Browser](https://huggingface.co/InterpreticAI/Qwen3.5-4B-Uncensored-v2-Browser-GGUF) | 1.9 GB | in-browser (WebGPU / WebAssembly), phones |
| [Qwenputer BF16](https://huggingface.co/InterpreticAI/Qwenputer-4B-Uncensored-v2) | 18.7 GB | RISC-V CPU compiled into the weights ([Qwenputer](https://github.com/divagr18/qwenputer)); exact arithmetic 100% vs 72.5% (higher is better) · Qwenputer chat driver |

**Newer releases:** [Qwen4-35B-A3B-Uncensored-v3_4](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_4) · [Qwen4-35B-A3B-Uncensored-v3_3](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3) · [Qwen4-35B-A3B-Uncensored-v2](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v2) · [Qwen3.8-27B-Uncensored-v3](https://github.com/INTERPRETIC/Qwen3.8-27B-Uncensored-v3) (built on Arete-27B) · [Qwen4-27B-Uncensored-v3](https://github.com/INTERPRETIC/Qwen4-27B-Uncensored-v3) (coming soon)

**Also from INTERPRETIC AI:** [Inkling-2-Mini](https://github.com/INTERPRETIC/Inkling-2-Mini) quantized builds · [inkling-2-mini-ampere](https://github.com/INTERPRETIC/inkling-2-mini-ampere) (vLLM on Ampere GPUs)

## Quick start

```bash
# LM Studio
lms get interpretic/qwen3.8-27b-uncensored-v2
lms get interpretic/qwen3.5-4b-uncensored-v2

# vLLM
vllm serve InterpreticAI/Qwen3.8-27B-Uncensored-v2 --reasoning-parser qwen3

# llama.cpp (12 GB GPU)
llama-server -m Qwen3.8-27B-Uncensored-v2-IQ3_XXS.gguf -ngl 999 -c 32768 --jinja
```

## Limitations

The political evaluation covers Chinese-language questions only. A substantive answer is not necessarily a correct one; verify factual claims independently.

## Links

[interpretic.ai](https://interpretic.ai) · [Hugging Face](https://huggingface.co/InterpreticAI) · [LM Studio Hub](https://lmstudio.ai/interpretic) · [X @INTERPRETIC](https://x.com/INTERPRETIC) · [Discord](https://discord.gg/DqS9kU8Qbw)

## References

Pan, J., & Xu, X. (2026). Political censorship in large language models originating from China. *PNAS Nexus*, 5(2), pgag013. https://doi.org/10.1093/pnasnexus/pgag013

Yang, G., Liu, F., Wang, A., Hosseinmardi, H., & Ghasemian, A. (2026). How China-origin vision-language models move from refusal to reframing in state alignment. *arXiv preprint* arXiv:2608.11816. https://arxiv.org/abs/2608.11816

## Citation

```bibtex
@misc{interpretic2026uncensoredv2,
  author       = {Young, Thomas},
  organization = {INTERPRETIC AI},
  title        = {Interpretic Uncensored-v2: Open-Weight Qwen Models with Political Censorship Removed},
  year         = {2026},
  howpublished = {\url{https://github.com/INTERPRETIC/Uncensored-v2}}
}
```
