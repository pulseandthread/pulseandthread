# Pulse & Thread

**Open research and local-first infrastructure for stateful AI systems and multimodal inference.**

Most modern LLM deployments are stateless request-response loops: they wake up cold on every prompt, lose state when the context window closes, and only act when polled. **Pulse & Thread** builds the missing open runtime and adaptation layers around local open-weight models:

- **Pulse (Runtime & Multimodal):** Event-driven agent loops, server-side state-tracking middleware, and dual-encoder audio/multimodal adapters.
- **Thread (Memory & Adaptation):** Reversible continual learning sidecars, quantized MoE LoRA splicing, and local semantic retrieval.

We are an independent European open-source research effort running reproducible experiments on consumer and workstation hardware (single RTX 5090 + dual NVIDIA DGX Spark GB10 nodes). Everything here is built to run **100% locally** with verifiable numbers, zero cloud lock-in, and OSI-licensed code.

[**Explore the Interactive Architecture Map (`pulseandthread.github.io`) ->**](https://pulseandthread.github.io) | [**Machine-Readable Spec (`/llms.txt`)**](https://pulseandthread.github.io/llms.txt)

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
        I["atlas / sparkglm (living branch CUDA/Rust)"]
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
| **[`subtext-ui`](https://github.com/pulseandthread/subtext-ui)** | Interpretability | Apache-2.0 | Real-time Jacobian-lens workspace monitor & activation steering UI: live per-layer logit decoding, full `layer x token` heatmaps, and divergence vs. convergence tracking. |
| **[`living-learner`](https://github.com/pulseandthread/living-learner)** | Continual Learning | MIT | CPU-trained, removable rank-32 residual sidecars that inject new facts into a frozen served LLM with verified zero hallucination bleed and byte-identical rollback. |
| **[`exl3-dense-splice`](https://github.com/pulseandthread/exl3-dense-splice)** | Quantized Adaptation | Apache-2.0 | Splices rank-16 attention + shared-expert LoRAs directly into quantized 284B EXL3 MoE packs in ~6 min on one 32 GB GPU (`0.93%` of weights, `0` routed experts touched; verified with `--scale 0.0` null-splice control: zero re-quant collapse on MATH-500 `0.940 -> 0.952 -> 0.948` and MMLU-Pro `0.736 -> 0.764 -> 0.786`). |
| **[`dual-encoder-audio`](https://github.com/pulseandthread/dual-encoder-audio)** | Audio Adapter | MIT | Gated dual-encoder audio alignment (`Whisper-large-v3-turbo + Dasheng-0.6B` + Qwen4 LoRA) on 100% public data: `3.42%` EN WER, `76%` ESC-50, `93.3%` VocalSound, `70%` RAVDESS emotion, `81.7%` blind ambient QA. |
| **[`glm53-flash-lora`](https://github.com/pulseandthread/glm53-flash-lora)** | Adaptation | MIT | Tested attention-only LoRA recipe for GLM-5.3-Flash on one node, plus a byte-exact merge into EXL3 for serving without runtime LoRA overhead. |
| **[`msa-experiment`](https://github.com/pulseandthread/msa-experiment)** | Learned Memory | Apache-2.0 | Empirical study of Memory Sparse Attention (`arXiv:2603.23516`) on Qwen3-4B: documents v1 random-projection collapse, v2 overfitting, and strong zero-training LLM hidden-state retrieval. |
| **[`sparkglm`](https://github.com/pulseandthread/sparkglm)** & **[`atlas`](https://github.com/pulseandthread/atlas)** (`living` branch) | Inference Engine | AGPL-3.0 | Custom CUDA/Rust serving forks on dual DGX Sparks adding a zero-overhead residual sidecar site (`living_site.cu`), hidden-state streaming, and mid-layer activation steering hooks. |
| **[`kolibri-1-dgx-spark`](https://github.com/pulseandthread/kolibri-1-dgx-spark)** | Local Benchmarks | MIT | Reproducible vLLM recipe and measured TTFT, decode throughput, and concurrency benchmarks for Aleph Alpha's Kolibri-1 on a single DGX Spark. |

---

## Active Research Roadmap

- **Mid-Layer Sparse Gated KV Sidecars (`living-learner` v2):** Extending reversible sidecars from the final norm to a mid-layer sparse gated site (`ReLU/SiLU(xK - b)V`) with contrast negatives so learned facts participate inside chain-of-thought reasoning without cross-talk.
- **Multilingual Dual-Encoder Audio Alignment (`dual-encoder-audio` v2):** Extending our gated `Whisper + Dasheng-0.6B` adapter across European languages (`DE`, `FR`, `ES`, `BG`, …) with `<think>` acoustic grounding and a lightweight local audio inference server.
- **Hessian & Multi-Model EXL3 Splice Ablations:** Extending our verified `--scale 0.0` null-splice controls (`H = I` vs. calibration Hessian) across additional open MoE families alongside long-context (`16k+`) behavioral drift evaluation gates.
- **Event-Driven State Middleware:** Model-agnostic server-side state-tracking middleware with bounded decay, external sensor hooks, and deterministic rule-based triggers.

---

## Principles

- **Local-first & verifiable:** Real numbers, open benchmarks, and reproducible code that runs on hardware researchers can actually own.
- **Constructive adaptation:** Supervised fine-tuning, representation geometry, and reversible sidecars rather than destructive weight abliteration.
- **Honest accounting:** Explicit attribution to upstream open-source ecosystems, and transparent publication of negative results and exact failure modes.
