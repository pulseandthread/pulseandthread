# Pulse & Thread

**Open research and local-first infrastructure for stateful AI systems and multimodal inference.**

Modern agent harnesses already add prompt-level memory and scheduling on top of LLMs, but at the lower local open-weight serving layer, weights are usually left frozen, internal representations opaque, and audio bolted on via separate transcription pipelines. **Pulse & Thread** builds and stress-tests open tooling directly at that lower local-model layer:

- **Pulse (Runtime & Multimodal):** Event-driven agent loops, server-side state-tracking middleware, and dual-encoder audio/multimodal adapters.
- **Thread (Memory & Adaptation):** Reversible continual learning sidecars, quantized MoE LoRA splicing, and local semantic retrieval studies.

**Pulse & Thread** is an independent home-lab project running local experiments on owned hardware (1× RTX 5090 + 2× NVIDIA DGX Spark GB10) and publishing the code, raw evaluation logs, and honest failure modes in the open. Code is **100% OSI-licensed** (`MIT`, `Apache-2.0`, `AGPL-3.0`); released model weights follow upstream dataset licenses where required (e.g., `CC-BY-NC-4.0` for audio adapters trained on non-commercial research corpora).

[**Interactive Architecture Map (`pulseandthread.github.io`) ->**](https://pulseandthread.github.io) | [**Hugging Face Weights (`Pulseandthread`) ->**](https://huggingface.co/Pulseandthread) | [**Machine-Readable Spec (`/llms.txt`)**](https://pulseandthread.github.io/llms.txt)

---

## How the Pieces Connect

```mermaid
flowchart TB
    subgraph L1["1. Model Adaptation & Serving"]
        A["glm53-flash-lora (Attention LoRA + EXL3 Merge)"]
        B["exl3-dense-splice (284B Dense-Only EXL3 Splice)"]
    end
    subgraph L2["2. Interpretability & Steering"]
        C["subtext-ui (Live J-Lens Workspace Monitor)"]
        D["Mid-Layer Activation Steering & ReFT"]
    end
    subgraph L3["3. Continual Learning & Memory"]
        E["living-learner (Removable Sidecars)"]
        F["msa-experiment (Memory Sparse Attention Study)"]
    end
    subgraph L4["4. Multimodal & State Middleware"]
        G["dual-encoder-audio (Whisper + Dasheng-0.6B Adapter)"]
        H["Event-Driven State Middleware (spec)"]
    end
    subgraph L5["5. Inference Engines & Benchmarks"]
        I["atlas / sparkglm (living branch forks)"]
        J["kolibri-1-dgx-spark (Aleph Alpha Bench)"]
    end

    C --> D
    D --> I
    A --> B
    E --> I
    F --> E
    G --> A
    H --> D
```

---

## Published Open-Source Repositories

| Repository | Layer | License | What It Does |
| :--- | :--- | :---: | :--- |
| **[`subtext-ui`](https://github.com/pulseandthread/subtext-ui)** | Interpretability | Apache-2.0 | Real-time interpretability UI built on Jacobian Lens (Apache-2.0) and Logit Lens (nostalgebraist): live per-layer logit decoding, full `layer x token` heatmaps, and divergence vs. convergence tracking. |
| **[`living-learner`](https://github.com/pulseandthread/living-learner)** | Continual Learning | MIT | Removable rank-32 residual sidecar learner adapting **Ash Hart's** TensorFold "Sliding Weights" / Living Weights concept (`ashhart/TensorFold`) and **Chad Hurley's** sidecar layout (PRs #574/#575): `0/12` fake-fact bleed and `0/16` history bleed on synthetic-fact tests, with byte-identical rollback when removed. |
| **[`exl3-dense-splice`](https://github.com/pulseandthread/exl3-dense-splice)** | Quantized Adaptation | Apache-2.0 | Splices rank-16 attention + shared-expert LoRAs directly into quantized 284B EXL3 MoE packs in ~6 min on one 32 GB GPU using ExLlamaV3 (MIT) and verified against TensorFold's reference decoder (Apache-2.0): `0.93%` of weights, `0` routed experts touched; `--scale 0.0` null-splice proves zero re-quant collapse (MATH-500 `0.940 -> 0.952 -> 0.948`, MMLU-Pro `0.736 -> 0.764 -> 0.786`). |
| **[`dual-encoder-audio`](https://github.com/pulseandthread/dual-encoder-audio)** | Audio Adapter | MIT *(weights CC-BY-NC-4.0)* | Gated dual-encoder audio alignment (adapting SALMONN with `Whisper-large-v3-turbo` + `Dasheng-0.6B`) on public corpora: Stage 5 Qwen4 ([HF weights](https://huggingface.co/Pulseandthread/dual-encoder-audio-qwen4-35b-a3b-en): `3.42%` EN WER, `76%` ESC-50, `93.3%` VocalSound, `70%` RAVDESS, `1.02/2` LLM-judged blind ambient QA) plus controlled 2-arm Gemma 4 12B ablation (`14.86%` vs. `28.04%` noisy-BG WER, `+7` ESC-50). |
| **[`glm53-flash-lora`](https://github.com/pulseandthread/glm53-flash-lora)** | Adaptation | MIT | Tested attention-only LoRA recipe for GLM-5.3-Flash on one node, plus a byte-exact merge into EXL3 for serving without runtime LoRA overhead. |
| **[`msa-experiment`](https://github.com/pulseandthread/msa-experiment)** | Learned Memory | Apache-2.0 | Independent empirical study and stress-test of Memory Sparse Attention (`arXiv:2603.23516`) on Qwen3-4B: documents v1 random-projection collapse, v2 overfitting, and strong zero-training LLM hidden-state retrieval. |
| **[`sparkglm`](https://github.com/pulseandthread/sparkglm)** & **[`atlas`](https://github.com/pulseandthread/atlas)** (`living` branch) | Inference Engine | AGPL-3.0 | Forks of **`Enntity/atlas`** & **`Enntity/sparkglm`** (Reiner Schmidt & Jason McCartney, built on Azeez's `Atlas-Inf/atlas`) adding one CUDA sidecar kernel (`living_site.cu`), hidden-state streaming, and mid-layer activation steering hooks. |
| **[`kolibri-1-dgx-spark`](https://github.com/pulseandthread/kolibri-1-dgx-spark)** | Local Benchmarks | MIT | Reproducible vLLM serving recipe and measured TTFT, decode throughput, and concurrency benchmarks for Aleph Alpha's Kolibri-1 on a single DGX Spark. |

---

## Active Research Roadmap

- **Mid-Layer Sparse Gated KV Sidecars (`living-learner` v2):** Extending our sidecar adaptation of Ash Hart's Living Weights concept from the final norm to a mid-layer sparse gated site (`ReLU/SiLU(xK - b)V`) with contrast negatives so learned facts participate inside chain-of-thought reasoning without cross-talk.
- **Multilingual & Multi-Backbone Dual-Encoder Audio (`dual-encoder-audio` v2):** Extending gated dual-encoder alignment across European languages (`DE`, `FR`, `ES`, `BG`) and deaf/native Gemma 4 backbones with `<think>` acoustic grounding and multi-seed evaluation.
- **Hessian & Multi-Model EXL3 Splice Ablations:** Extending `--scale 0.0` null-splice controls (`H = I` vs. calibration Hessian) across additional open MoE families alongside long-context (`16k+`) behavioral drift evaluation gates.
- **Event-Driven State Middleware:** Model-agnostic server-side state-tracking middleware with bounded decay, external sensor hooks, and deterministic rule-based triggers.

---

## Principles

- **Local-first & verifiable:** Real numbers, raw evaluation JSONs, open benchmarks, and reproducible code that runs on hardware researchers can own.
- **Constructive adaptation:** Focused on supervised fine-tuning, representation geometry, and reversible sidecars rather than preference/push-down training.
- **Honest accounting:** Explicit attribution to every upstream open-source project, model, paper, and dataset we build on, alongside transparent publication of negative results, sample sizes, and exact failure modes.
