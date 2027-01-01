# Qwen4 35B · Abliterated UD-Q6_K_XL Loop ShaetherLm Kit for Strata on Windows

**UD-Q6_K_XL** is the higher-precision option in the ShaetherLm Windows kit family. Choose Q6 to try a less compressed version of the same SC117 Qwen4-35B-A3B model, with the Strata Loop adapter. It needs more disk space and memory headroom than IQ4 or Q5. The kit runs locally and is optional: ShaetherLm is a separate download.

[Open ShaetherLm 1.8.0 and Windows kits](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0) · [Strata 0.2.49](https://github.com/Niko1221/Strata/releases/tag/v0.2.49)

## Local benchmarks · UD-Q6_K_XL

**RTX 5070 Ti (16 GB VRAM) · 32 GB RAM · Windows · Strata 0.2.45 · Engine 0.1.97 · XHigh · 138,240-token context window**

| Passes | Read (tok/s) | Generate (tok/s) | RAM (GiB) | Strata Console (click to enlarge) |
| --- | ---: | ---: | ---: | --- |
| **×1** | 683.3 | 39.7 | 26.0 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q6-k-xl-x1.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q6-k-xl-x1.png" alt="UD-Q6_K_XL ×1 console" width="230"></a> |
| **×2** | 384.2 | 22.6 | 25.6 | <a href="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q6-k-xl-x2.png"><img src="https://raw.githubusercontent.com/sebast242-creator/ShaetherLm/efc831f056f4915bf6d13d5b8f6a9a26da0674de/benchmarks/qwen4-35b/ud-q6-k-xl-x2.png" alt="UD-Q6_K_XL ×2 console" width="230"></a> |

**×1** offers the highest throughput in these local Q6 tests; **×2** remains the kit default, with Auto drafting.

All configurations ran the same Moltbook task with occasional web browsing. Reading excludes tokens reused from cache. Generation uses the Strata Console run average. RAM shows total system usage at capture time.

## Windows kit v1.5

| Setting | Default |
| --- | --- |
| Strata | 0.2.49 · Control 0.1.101 · [q4-lite CUDA 13 engine 0.1.101](https://github.com/Niko1221/Strata/releases/tag/v0.2.49) |
| Reasoning | Loop ×2 · Auto drafting |
| Starter context | 32,768 tokens |
| Local API | `http://127.0.0.1:8194/v1` |
| Model ID | `qwen4-35b-a3b-aether-abliterated-ud-q6_k_xl` |

**Native T1 protection:** the v1.5 installer automatically enforces `--spec 2` minimum and `STRATA_PREFILL_LAYER_MAJOR=0` for single-pass launches without the Loop adapter. The T1 layer-major safeguard is retained as a precaution. T1 and T2 use `--prefill auto`. The layer-major safeguard is kept at T1, with automatic selection at T2/T3. On the previous q4-lite 0.1.97 release, local GPU checks at the starter context of 32,768 tokens verified correct responses in ×1 and ×2 modes. T3 remains unchanged. Current kit validation is offline (package and launch-plan checks); no new Q6_K_XL throughput measurements under 0.2.49. Idle conversation SSD persistence remains opt-in.

1. On the [ShaetherLm 1.8.0 release](https://github.com/sebast242-creator/ShaetherLm/releases/tag/1.8.0), open **Assets** and get the **UD-Q6_K_XL Windows Kit v1.5** ZIP and its matching `.zip.sha`. The ZIP does not include GGUF weights.
2. Extract into a writable SSD folder with at least **90 GB free**. You need 64-bit Windows and a CUDA 13-compatible NVIDIA driver. Run `INSTALL.cmd` to download and verify the **52.2 GB** of original GGUF shards, or reuse them with `INSTALL.cmd -GGUFDirectory "D:\Models"`.
3. Run `START.cmd`, or start Strata from **Settings → Connection → Strata** in ShaetherLm using the generated JSON profile. Use one launch method. **Close the IQ4 server first**: both kits use port 8194 by default.

## Sources

- Quantized weights: [SC117 · UD-Q6_K_XL](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF/tree/main/UD-Q6_K_XL)
- Loop adapter: [Strata · Qwen4-35B-A3B](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)

**FR** · Le Q6 est l’option Q6, moins compressée que l’IQ4 et le Q5. Le kit Windows v1.5 se trouve dans les Assets de la release ShaetherLm. Il utilise Auto, Loop ×2 et le port 8194, partagé avec le kit IQ4. Les poids sont téléchargés séparément. Le kit v1.5 intègre les deux protections T1 natives : `--spec 2` minimum et `STRATA_PREFILL_LAYER_MAJOR=0`.

[Model card on Hugging Face](https://huggingface.co/sebast242/LOOPED-ABLITERATED-QWEN4-35B-SC117-Q6-K-XL-STRATA)