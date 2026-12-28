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
    subgraph L3["3. Thread: Reversible Continual Learning"]
        E["living-learner (Removable Sidecars)"]
        F["atlas / sparkglm (living branch CUDA/Rust)"]
    end
    subgraph L4["4. Pulse: Senses & Autonomic State"]
        G["dual-ear-hearing (Whisper + Dasheng-0.6B)"]
        H["Autonomic Limbic Protocol (clean-room spec)"]
    end

    C --> D
    D --> A
    B --> A
    E --> F
    F --> A
    G --> A
    H --> D
```

---

## Featured Open-Source Repositories

| Repository | Layer | License | What It Does |
| :--- | :--- | :---: | :--- |
| **[`subtext-ui`](https://github.com/pulseandthread/subtext-ui)** | Introspection | Apache-2.0 | Real-time Jacobian-lens global workspace monitor & activation steering UI: live per-layer concept decoding, full `layer x token` heatmaps, and divergence vs. convergence tracking. |
| **[`living-learner`](https://github.com/pulseandthread/living-learner)** | Continual Learning | MIT | CPU-trained, removable rank-32 residual sidecars that teach a frozen served LLM new facts with verified zero hallucination bleed and byte-identical rollback. |
| **[`glm53-flash-lora`](https://github.com/pulseandthread/glm53-flash-lora)** | Adaptation | MIT | Tested attention-only LoRA recipe for GLM-5.3-Flash on one node, plus a byte-exact merge into EXL3 for serving without runtime LoRA overhead. |
| **[`sparkglm`](https://github.com/pulseandthread/sparkglm)** & **[`atlas`](https://github.com/pulseandthread/atlas)** (`living` branch) | Inference Engine | AGPL-3.0 | Custom CUDA/Rust serving forks on dual DGX Sparks adding a zero-overhead residual sidecar site (`living_site.cu`), hidden-state streaming, and mid-layer activation steering hooks. |
| **[`kolibri-1-dgx-spark`](https://github.com/pulseandthread/kolibri-1-dgx-spark)** | Local Benchmarks | MIT | Reproducible vLLM recipe and measured TTFT, decode throughput, and concurrency benchmarks for Aleph Alpha's Kolibri-1 on a single DGX Spark. |

---

## Clean-Room Research Releases & Roadmap

- **`dual-ear-hearing` *(preparing release)*:** Gated dual-encoder audio alignment (`Whisper + Dasheng-0.6B` + frozen/LoRA Qwen4) trained 100% on public datasets on one 32 GB GPU — `3.42%` EN `test.clean` WER, `76.0%` unseen 50-class ESC-50, `93.3%` VocalSound, `70.0%` RAVDESS emotion, `81.7%` blind ambient QA, with a per-frame residual gate that opens `9.3x` wider on ambient scenes vs. clean speech.
- **`exl3-dense-splice` *(preparing release)*:** Extends our EXL3 merging work to 284B MoE packs in ~6 minutes on one 32 GB GPU by splicing rank-16 attention + shared-expert LoRAs into only the 280 high-bit dense matrices (`0.93%` of weights, `0` routed experts touched; `0.985-1.005` subspace projection retention verified against TensorFold's Apache-2.0 reference decoder; `+5.0` pts MMLU-Pro and `+1.6+` pts MATH-500 on served 2.25 bpw packs). Built on ExLlamaV3 (MIT) and TensorFold (Apache-2.0).
- **Mid-Layer Sparse Gated KV Sidecars *(next milestone)*:** Extending `living-learner` from the final norm to a mid-layer sparse gated site (`ReLU/SiLU(xK - b)V`) with contrast negatives so learned facts participate inside chain-of-thought reasoning without cross-talk.
- **Autonomic Limbic Protocol *(design)*:** Model-agnostic, server-held involuntary state loops and reflex arcs separating genuine state transitions from scripted roleplay.

---

## Principles

- **Local-first & verifiable:** Real numbers, open benchmarks, and reproducible weights/code that run on hardware people can actually own.
- **Demonstration over punishment:** SFT, representation geometry, and reversible sidecars rather than destructive obliteration or adversarial suppression.
- **Honest accounting:** Explicit attribution to upstream open-source ecosystems, and transparent publication of negative results and exact failure modes.
