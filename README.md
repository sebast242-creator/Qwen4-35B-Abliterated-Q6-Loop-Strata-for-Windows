# Qwen4 35B · Abliterated UD-Q6_K_XL Loop ShaetherLm Kit for Strata on Windows

**Suzette** is the higher-precision option in the ShaetherLm Windows kit family. Choose Q6 to try a less compressed version of the same SC117 Qwen4-35B-A3B model, with the Strata Loop adapter. It needs more disk space and memory headroom than IQ4 or Q5. The kit runs locally and is optional: ShaetherLm is a separate download.

[Open the ShaetherLm release and Windows kits](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.6.3) · [Strata 0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37)

## Local test

**GeForce RTX 5070 Ti · 16 GB VRAM · 32 GB RAM**

| Drafting mode | Generation observed |
| --- | ---: |
| **Auto** | **50–60 tok/s** |
| DFlash 2 | ~20 tok/s |
| MTP | ~10 tok/s |

Prompt reading was **180–220 tok/s**. These are local observations, not a standardized benchmark or guaranteed speeds. Auto gave the best generation speed in this test and is the kit default.

[<img src="https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-Q6-K-XL-STRATA/resolve/main/q6%20x2.png" alt="Suzette (Q6) in Strata Console with Loop ×2" width="640">](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-Q6-K-XL-STRATA/resolve/main/q6%20x2.png)

*Strata Console · Q6 · Loop ×2 · click to enlarge.*

## Windows kit v1.2

| Setting | Default |
| --- | --- |
| Strata | 0.2.37 · Control 0.1.89 · q4-lite CUDA 13 engine 0.1.89 |
| Reasoning | Loop ×2 · Auto drafting |
| Starter context | 8,192 tokens |
| Local API | `http://127.0.0.1:8194/v1` |
| Model ID | `qwen4-35b-a3b-aether-abliterated-ud-q6_k_xl` |

1. On the [ShaetherLm release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.6.3), open **Assets** and get the **UD-Q6_K_XL Windows Kit v1.2** ZIP and its matching `.zip.sha`. The ZIP does not include GGUF weights.
2. Extract into a writable SSD folder with at least **90 GB free**. You need 64-bit Windows and a CUDA 13-compatible NVIDIA driver. Run `INSTALL.cmd` to download and verify the **52.2 GB** of original GGUF shards, or reuse them with `INSTALL.cmd -GGUFDirectory "D:\Models"`.
3. Run `START.cmd`, or start Strata from **Settings → Connection → Strata** in ShaetherLm using the generated JSON profile. Use one launch method. **Close the IQ4 server first**: both kits use port 8194 by default.

## Sources

- Quantized weights: [SC117 · UD-Q6_K_XL](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/main/UD-Q6_K_XL)
- Loop adapter: [Strata · Qwen4-35B-A3B](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

**FR** · Suzette est l’option Q6, moins compressée que l’IQ4 et le Q5. Le kit Windows v1.2 se trouve dans les Assets de la release ShaetherLm. Il utilise Auto, Loop ×2 et le port 8194, partagé avec Paulette. Les poids sont téléchargés séparément.

[Model card on Hugging Face](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-Q6-K-XL-STRATA)