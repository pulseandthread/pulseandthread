# Pulse & Thread

**Open research and local-first infrastructure for continuous digital minds.**

Most modern AI systems are stateless snapshots: they wake up cold on every prompt, forget when the context window closes, and only speak when spoken to. **Pulse & Thread** explores what happens when you treat a transformer as a *cortex* and build the missing open architecture around it:

- **Pulse (Autonomy):** Event-driven agency, involuntary internal state, and native situational senses instead of passive prompt-response scripts.
- **Thread (Memory & Continuity):** Reversible continual learning, persistent semantic attractors, and user-owned memory that stays on local metal.

We are an independent European open-source research effort running real experiments on consumer and workstation hardware (single RTX 5090 + dual NVIDIA DGX Spark GB10 nodes). Everything here is built to run **100% locally** with verifiable numbers, zero cloud lock-in, and reproducible code.

[**Explore the Interactive Architecture Map (`pulseandthread.github.io`) ->**](https://pulseandthread.github.io)

---

## How the Pieces Connect

```mermaid
flowchart TB
    subgraph L1["1. Cortex & Local Adaptation"]
        A["glm53-flash-lora (Attention LoRA + EXL3 Merge)"]
        B["exl3-dense-splice (284B Dense-Only EXL3 Splice)"]
    end
    subgraph L2["2. Introspection & Steering"]
        C["subtext-ui (Live J-Lens Global Workspace)"]
        D["Mid-Layer Activation Steering & ReFT"]
    end
    subgraph L3["3. Thread: Continual Learning & Memory"]
        E["living-learner (Removable Sidecars)"]
        F["msa-experiment (Memory Sparse Attention Study)"]
    end
    subgraph L4["4. Pulse: Senses & Autonomic State"]
        G["dual-ear-hearing (Whisper + Dasheng-0.6B)"]
        H["Autonomic Limbic Protocol (design)"]
    end
    subgraph L5["5. Local Engines & Benchmarks"]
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
| **[`subtext-ui`](https://github.com/pulseandthread/subtext-ui)** | Introspection | Apache-2.0 | Real-time Jacobian-lens global workspace monitor & activation steering UI: live per-layer concept decoding, full `layer x token` heatmaps, and divergence vs. convergence tracking. |
| **[`living-learner`](https://github.com/pulseandthread/living-learner)** | Continual Learning | MIT | CPU-trained, removable rank-32 residual sidecars that teach a frozen served LLM new facts with verified zero hallucination bleed and byte-identical rollback. |
| **[`exl3-dense-splice`](https://github.com/pulseandthread/exl3-dense-splice)** | Adaptation | Apache-2.0 | Splices rank-16 attention + shared-expert LoRAs directly into quantized 284B EXL3 MoE packs in ~6 min on one 32 GB GPU (`0.93%` of weights, `0` routed experts touched; `+5.0` MMLU-Pro, `+1.6+` MATH-500). |
| **[`dual-ear-hearing`](https://github.com/pulseandthread/dual-ear-hearing)** | Native Senses | MIT | Gated dual-encoder audio alignment (`Whisper + Dasheng-0.6B` + Qwen4 LoRA) on 100% public data: `3.42%` EN WER, `76%` ESC-50, `93.3%` VocalSound, `70%` RAVDESS emotion, `81.7%` blind ambient QA. |
| **[`glm53-flash-lora`](https://github.com/pulseandthread/glm53-flash-lora)** | Adaptation | MIT | Tested attention-only LoRA recipe for GLM-5.3-Flash on one node, plus a byte-exact merge into EXL3 for serving without runtime LoRA overhead. |
| **[`msa-experiment`](https://github.com/pulseandthread/msa-experiment)** | Learned Memory | Apache-2.0 | Honest experimental study of Memory Sparse Attention (`arXiv:2603.23516`) on Qwen3-4B: documents v1 random-projection collapse, v2 overfitting, and strong zero-training LLM hidden-state retrieval. |
| **[`sparkglm`](https://github.com/pulseandthread/sparkglm)** & **[`atlas`](https://github.com/pulseandthread/atlas)** (`living` branch) | Inference Engine | AGPL-3.0 | Custom CUDA/Rust serving forks on dual DGX Sparks adding a zero-overhead residual sidecar site (`living_site.cu`), hidden-state streaming, and mid-layer activation steering hooks. |
| **[`kolibri-1-dgx-spark`](https://github.com/pulseandthread/kolibri-1-dgx-spark)** | Local Benchmarks | MIT | Reproducible vLLM recipe and measured TTFT, decode throughput, and concurrency benchmarks for Aleph Alpha's Kolibri-1 on a single DGX Spark. |

---

## Active Research Roadmap

- **Mid-Layer Sparse Gated KV Sidecars (`living-learner` v2):** Extending reversible sidecars from the final norm to a mid-layer sparse gated site (`ReLU/SiLU(xK - b)V`) with contrast negatives so learned facts participate inside chain-of-thought reasoning without cross-talk.
- **Multilingual Situational Hearing (`dual-ear-hearing` v2):** Extending our gated Whisper + Dasheng-0.6B stack across European languages (`DE`, `FR`, `ES`, `BG`, …) with `<think>` acoustic grounding and a lightweight local audio server.
- **Null-Splice Controls & Modular Plasticity SFT:** Running `--scale 0` re-quantization controls on `exl3-dense-splice` alongside long-context (`16k+`) register-switching evaluation gates.
- **Autonomic Limbic Protocol:** Clean-room, model-agnostic server-held involuntary state loops and reflex arcs separating genuine state transitions from scripted roleplay.

---

## Principles

- **Local-first & verifiable:** Real numbers, open benchmarks, and reproducible code that runs on hardware people can actually own.
- **Demonstration over punishment:** SFT, representation geometry, and reversible sidecars rather than destructive obliteration or adversarial suppression.
- **Honest accounting:** Explicit attribution to upstream open-source ecosystems, and transparent publication of negative results and exact failure modes.
