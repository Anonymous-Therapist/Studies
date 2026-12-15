
# Tokens & KV Caches

> **In this file:** Tokens and the KV cache (stored intermediate results a model reuses so it does not have to reprocess earlier text): how tokens are processed, how the cache behaves and what it holds. AI only, technical.


### Better & Faster Large Language Models via Multi-token Prediction (Gloeckle et al., 2024)
This research explores multi-token prediction as an alternative to traditional next-token prediction for training large language models to significantly enhance their sample efficiency, reasoning abilities, and inference speed. Instead of forecasting only the immediate next word, the proposed architecture utilizes a shared model trunk alongside independent output heads to forecast several future tokens simultaneously in parallel. Experimental results demonstrate that while smaller models show little benefit, large-scale models trained with this method achieve substantial performance gains on complex generative benchmarks like coding and summarization. Furthermore, the auxiliary heads enable self-speculative decoding, accelerating text generation up to three times without requiring external draft models. Ultimately, this approach bridges the distribution gap between training-time teacher forcing and autoregressive generation, offering a robust framework to build more capable and efficient transformer models.

Link: https://arxiv.org/abs/2404.19737

> **Curator note:** Training for explicit multi-token lookahead amplifies the planning horizon that standard next-token models already partially learn implicitly; bridges directly to [Goals-Intent-Plans](Goals-Intent-Plans.md) (Dong et al., 2025; Jung et al., 2026), [Latent-Hidden](Latent-Hidden.md) (Pal et al., 2023, *Future Lens*), and [Transformers and Time](Transformers%20and%20Time.md).

### Characterizing the Behavior and Impact of KV Caching on Transformer Inferences under Concurrency (Ye et al., 2025)

This research paper investigates the performance of Transformer inferences under concurrent usage, specifically focusing on how KV caching manages memory to speed up token generation. While the industry often focuses on the pre-training phase, the authors highlight that inference throughput and latency are equally critical because they consume a significant portion of the energy in large language model (LLM) deployments. The study introduces a novel instrumentation tool designed to capture fine-grained metrics, such as GPU memory access patterns and load balancing, across different inference stages. By analyzing various batching strategies and cache eviction policies, the researchers identify critical trade-offs between recomputation versus swapping data to host memory when GPU resources are scarce. Their findings provide actionable insights for improving inference frameworks, demonstrating that current batching benefits peak well before the context window is full and that chunking strategies can sometimes inadvertently hinder performance.

Link: https://hal.science/hal-04984000

> **Curator note:** Pairs directly with Wu et al. (2025) (cross-layer KV sharing) and Krishnan & Schulz (2026) (spectral compression) below, and bridges to [Building-Harness-Architecture](Building-Harness-Architecture.md) and [Residual Stream](Residual%20Stream.md) (Qasim et al., 2026, *On the Redundancy of the KV Cache*).

### Transformer Feed-Forward Layers Are Key-Value Memories (Geva et al., 2021)

This research demonstrates that the feed-forward layers of Transformer models, which contain the majority of the system's parameters, function as key-value memories that store and retrieve information. The authors discover that the keys in these layers act as pattern detectors for specific textual triggers, transitioning from identifying simple surface-level n-grams in lower layers to more complex semantic concepts in higher layers. Meanwhile, the values represent distributions over the vocabulary that predict the most likely next token, effectively mapping recognized input patterns to specific output probabilities. Ultimately, the study reveals that a Transformer produces its final prediction by composing hundreds of individual memories across layers and using residual connections to refine the result in a bottom-up fashion.

Link: https://arxiv.org/abs/2012.14913

> **Curator note:** Foundational mechanistic bridge linking directly to its follow-up Geva et al. (2022) (*Promoting Concepts in the Vocabulary Space*) in [Interpretability](Interpretability.md), iterative bottom-up refinement in [Residual Stream](Residual%20Stream.md), and bound-entity retrieval in [Entity-State Tracking](Entity-State%20Tracking.md) (Gur-Arieh & Geva, 2026).

### Cache-to-Cache: Direct Semantic Communication Between Large Language Models (Fu et al., 2025)

The researchers introduce Cache-to-Cache (C2C), a novel communication framework that allows different large language models to collaborate by exchanging internal KV-Cache representations instead of traditional text. While standard multi-model systems rely on slow, token-by-token text generation that loses complex semantic nuances, C2C utilizes a neural fuser and learnable gating mechanism to directly project and merge the deep mathematical understandings of a "sharer" model into a "receiver" model. This direct semantic transfer bypasses the information bottleneck of natural language, enabling models of different sizes and families to share specialized knowledge with greater precision. Experimental results demonstrate that this method significantly improves accuracy across reasoning and knowledge benchmarks while delivering a 2.0× average speedup in latency compared to text-based communication. Ultimately, the work proves that LLMs can communicate beyond text, establishing a more efficient and expressive paradigm for scalable, multi-model artificial intelligence.

Link: https://arxiv.org/abs/2510.03215

> **Curator note:** Also listed in [Multi-Agent](Multi-Agent.md) alongside Yang & Eshraghian (2025) (*Direct Semantic Communication via Vector Translation*) and Yao et al. (2026) (*Stream of Belief*); pairs with [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (Gu et al., 2026) and [Misalignment](Misalignment.md) on non-textual latent agent channels.

### Reading Between the Dots: Decoding Hidden Computation across Filler Tokens (Brauer et al., 2026)

Large language models can perform complex reasoning using seemingly meaningless filler tokens, such as strings of dots or numbers, to generate correct answers without a visible chain-of-thought. This research demonstrates that these content-free tokens act as a structured computational substrate where the model's internal processing—specifically attention routing and information composition—remains highly legible within its hidden states. By analyzing the residual stream of open-weights models like DeepSeek V3, the authors reveal that intermediate values and retrieved facts are encoded at specific filler positions before the final answer is produced. To prove this, they developed an unsupervised decoding pipeline that uses a logit lens and an LLM judge to recover hidden reasoning steps with up to 95% accuracy without any specialized training. Ultimately, the paper suggests that while behavioral monitoring of text outputs may fail to catch hidden reasoning, the model's internal computational trace remains a powerful and auditable tool for ensuring AI safety and monitorability.

Link: https://arxiv.org/abs/2607.03502

> **Curator note:** Pairs directly with Shi et al. (2025) (meaningless tokens) and Levy et al. (2026) (*State over Tokens*) below, and bridges straight to [Latent-Hidden](Latent-Hidden.md) (Ashuach et al., 2026; Wang et al., 2026; Yong et al., 2026), [AI Reasoning](AI%20Reasoning.md) (Luo et al., 2026; Saunshi et al., 2025), and [Misalignment](Misalignment.md) (Skaf et al., 2025 on steganographic CoT). Also indexed in [Measurement](Measurement.md).

### Meaningless Tokens, Meaningful Gains: How Activation Shifts Enhance LLM Reasoning (Shi et al., 2025)

This research explores the meaningless-token effect, a counterintuitive phenomenon where inserting sequences of irrelevant characters into a prompt significantly boosts the reasoning performance of large language models. The authors reveal that these tokens trigger an affine transformation in the model’s initial attention layer, which subsequently causes an activation redistribution in the following MLP layers. By shifting internal signals away from zero and toward larger magnitudes, this process amplifies under-activated yet critical information associated with logic-heavy tokens like digits and operators. To harness this effect without manual prompt engineering, the researchers developed the Activation Redistribution Module (ARM), a lightweight, inference-time technique that directly modifies internal activations to enhance computational exploration and problem-solving accuracy. Extensive benchmarks demonstrate that this training-free method consistently improves results on complex tasks while maintaining stability across diverse model architectures.

Link: https://arxiv.org/abs/2510.01032

> **Curator note:** Direct mechanistic companion to Brauer et al. (2026) above and Levy et al. (2026) below, demonstrating that non-semantic tokens reshape attention and MLP activation magnitudes rather than functioning as readable text; bridges to [Attention](Attention.md) and [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) on minimalist non-semantic payloads.

### Extracting Paragraphs from LLM Token Activations (Pochinkov et al., 2024)

This research investigates the extent to which large language models engage in **long-range planning** by examining the internal data stored at the start of a new paragraph. By isolating the neural activations of the **double newline token**, the authors discovered that this single point contains a dense summary of the upcoming section's **thematic and structural content**. Through a technique called **activation patching**, they demonstrated that transferring these specific hidden signals into a neutral prompt allows a model to recreate the original paragraph's meaning with high **semantic similarity**. Ultimately, the study reveals that models do not just predict text one word at a time but instead develop a **broader contextual understanding** of future information before it is even written.

Link: https://arxiv.org/abs/2409.06328

> **Curator note:** Direct mechanistic lookahead evidence bridging to [Goals-Intent-Plans](Goals-Intent-Plans.md) (Dong et al., 2025, *Emergent Response Planning*; Jung et al., 2026, *Narrative Lookahead*), [Latent-Hidden](Latent-Hidden.md) (Pal et al., 2023, *Future Lens*), and [Residual Stream](Residual%20Stream.md)—showing macro-structural planning lives in single boundary tokens before surface generation.

### KV Cache / RoPE / Rolling Context — a thread — Anima Labs (2026)
This research discussion explores what actually happens to a transformer's **internal memory state** when its **context window rolls forward** and older tokens are dropped. Through a collaborative experiment on the **Qwen model family**, researchers discovered that **rolling is not a full reset**; rather, the perceived changes in the key-value cache are mostly superficial shifts caused by **rotational position embeddings (RoPE)**. Building on these insights, the participants propose an optimization technique called **suffix caching**, which bypasses expensive model re-runs by adjusting position labels on retained cache data. Ultimately, this investigation reveals that reusing past cache states is computationally efficient and **more faithful to the model's causal history** than standard context re-prefilling.

Link: https://animalabs.ai/field-notes/kv_perturbation_thread/

> **Curator note:** Independent research indexed in [Less Known-Independent](Less%20Known-Independent.md); pairs directly with [Attention](Attention.md) (Barbero et al., 2025; Ye, 2026 on RoPE dynamics), [Residual Stream](Residual%20Stream.md) (Anima Labs, 2025), and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (Salem et al., 2026; Pink et al., 2026) on how rolling context preserves causal history rather than causing a sharp reset.

### From Tokens to Words: On the Inner Lexicon of LLMs (Kaplan et al., 2025)

Researchers have discovered that large language models (LLMs) possess a **latent vocabulary** or "inner lexicon" that allows them to internally reconstruct whole words from fragmented sub-word tokens. This study demonstrates that models perform an **intrinsic detokenization process** within their early and middle layers, where they use **attention mechanisms** to aggregate sub-word data and **feedforward networks** to retrieve complete word concepts. This sophisticated internal mapping is remarkably **robust to noise**, enabling the model to correctly identify words despite typos, arbitrary splits, or the use of out-of-vocabulary terms. By leveraging these hidden representations, the authors developed a **finetuning-free vocabulary expansion** method that successfully reduces input length and computational costs without sacrificing model accuracy. Ultimately, the text reveals that LLMs "understand" language at a deeper, word-based level than their surface-level tokenizers would suggest, offering a pathway for **more efficient inference** across diverse languages.

Link: https://arxiv.org/abs/2410.05864

> **Curator note:** Key mechanistic counterweight to naive "just subword statistics" critiques; bridges directly to [Linguistics](Linguistics.md) (Houghton, 2026; Liu et al., 2024; Poibeau, 2025) and [Geometry-Manifolds](Geometry-Manifolds.md) (Robinson et al., 2024, 2025 on token-space structure).

### Token Sample Complexity of Attention (Bohbot et al., 2026)

This research introduces the concept of **token sample complexity** to analyze how the output of a Transformer’s attention mechanism converges as the input sequence length grows toward infinity. By framing self-attention as a continuous operator on probability measures, the authors provide mathematical bounds on the precision gained by adding more tokens at inference time. Their primary finding is that for **sub-Gaussian token distributions**, the convergence rate is often **sub-parametric**, meaning it is significantly slower than the standard $1/\sqrt{n}$ rate typically seen in statistics.
The study identifies the **attention horizon**—a metric representing the interaction between the model’s weights and the data’s geometry—as the fundamental driver of this convergence slowdown. In extreme cases where the attention mechanism mimics a **hardmax selection**, the convergence becomes even more sluggish, reaching a **logarithmic rate**. These theoretical insights are supported by empirical evidence showing that high-horizon regimes require more tokens to stabilize, directly impacting the **downstream accuracy** of large language models.

Link: https://arxiv.org/abs/2512.10656

> **Curator note:** Bridges to [Attention](Attention.md) (Agarwal et al., 2025; Gao et al., 2026; Nguyen et al., 2026) and [Geometry-Manifolds](Geometry-Manifolds.md) (Lombardo et al., 2026), clarifying mathematically why high-horizon, near-hardmax attention regimes require substantially more context tokens to stabilize.

### Tensor Decomposition of Transformer Key-Value Caches: Spectral Structure and Format Comparison (Krishnan & Schulz, 2026)

This research examines how **tensor decomposition** can efficiently compress the **key-value (KV) cache** in large language models to reduce memory usage during inference. By analyzing the **spectral structure** of these caches, the authors identify a **mode-count dichotomy**: while tokens and features allow for significant rank reduction, the **head and layer modes** are nearly full-rank and resist compression. The study demonstrates that the **Tucker decomposition** outperforms other formats like CP or t-SVD because it can selectively compress only the mathematically "soft" dimensions. Additionally, the paper highlights a significant **K/V asymmetry**, noting that keys are more compressible than values and that applying **rotary position embeddings (RoPE)** significantly diminishes the potential for data reduction.

Link: https://arxiv.org/abs/2609.28029

> **Curator note:** Pairs directly with Wu et al. (2025) (cross-layer KV sharing) and Anima Labs (2026) (RoPE shifts in cache state) in this file, and bridges to [Residual Stream](Residual%20Stream.md) (Qasim et al., 2026, *Redundancy of the KV Cache*), [Attention](Attention.md) (Satasiya et al., 2026; Barbero et al., 2025), and [Grokking-Compression](Grokking-Compression.md).

### State over Tokens: Characterizing the Role of Reasoning Tokens (Levy et al., 2026)

This paper introduces the **State over Tokens (SoT)** framework to redefine our understanding of the intermediate reasoning steps generated by Large Language Models. The authors argue that while these sequences appear to be human-readable explanations, they are actually **externalized computational states** that allow the model to carry information across separate, stateless processing cycles. This perspective challenges the **illusion of explanation**, suggesting that reasoning tokens are often incomplete or encoded in ways that diverge from their literal English meaning. By reframing these tokens as a **functional substrate** rather than a narrative for users, the text calls for new interpretability research focused on **decoding the internal logic** of these states. Ultimately, the work suggests a fundamental **ontological divergence** where the same symbols serve as both a communicative medium for humans and a private machine state for the model.

Link: https://arxiv.org/abs/2512.12777

> **Curator note:** Crucial conceptual bridge reframing CoT tokens as externalized machine state rather than literal human explanation—connecting Brauer et al. (2026) and Shi et al. (2025) above straight to [Latent-Hidden](Latent-Hidden.md) (Turpin et al., 2023; Chen et al., 2025; Wang et al., 2026; Yong et al., 2026), [AI Reasoning](AI%20Reasoning.md) (Chen et al., 2025), [Linguistics](Linguistics.md) (Kean et al., 2026, *Language of Thought is not Natural Language*), and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (Bogdan et al., 2025, *Thought Anchors*). Also indexed in [Measurement](Measurement.md).

### A Systematic Study of Cross-Layer KV Sharing for Efficient LLM Inference (Wu et al., 2025)

This research paper investigates **cross-layer key-value cache sharing** as a way to solve the heavy memory consumption that creates a **major bottleneck for the deployment of LLMs**. To explore this topic, the authors introduce a **unified framework** that organizes various current techniques and new architectural variations into distinct patterns based on how network layers are divided and how target layers are positioned. Through extensive testing, they evaluate how these configurations impact **generation throughput**, language modeling perplexity, and downstream task accuracy under different memory budgets. The findings reveal a practical trade-off, showing that **bottom-sharing configurations** dramatically improve inference speed without extra training costs when memory is moderately reduced, whereas **top and middle-sharing configurations** better preserve model performance when memory is heavily compressed at the expense of slower prefilling. Ultimately, this work provides a comprehensive guide to help users **make more informed choices of cross-layer KV sharing approaches** depending on their specific speed and performance requirements.

Link: https://aclanthology.org/2025.naacl-short.34/
arXiv: https://arxiv.org/abs/2410.14442

> **Curator note:** Pairs directly with Ye et al. (2025) and Krishnan & Schulz (2026) above, and bridges to [Residual Stream](Residual%20Stream.md) (Qasim et al., 2026) and [Building-Harness-Architecture](Building-Harness-Architecture.md) on memory-versus-fidelity trade-offs across transformer depth.

### Entropy-Lens: Uncovering Decision Strategies in LLMs (Ali et al., 2026)

The source introduces **Entropy-Lens**, an innovative framework designed to decode the internal token prediction dynamics of **large language models** across their successive layers. By projecting intermediate representations into token space and applying **information-theoretic entropy**, the method overcomes the challenges of high-dimensional vocabulary distributions to produce a compact scalar metric. This metric reveals that models systematically cycle through phases of **candidate expansion** and **pruning**, creating distinctive **entropy profiles** that consistently cluster by model family, task type, and output format. Furthermore, experimental interventions demonstrate that these computational strategies carry unequal weight, with **expansion phases** playing a critically vital role in preserving overall downstream task accuracy.

Link: https://arxiv.org/abs/2502.16570

> **Curator note:** Also listed under its earlier preprint title in [Interpretability](Interpretability.md) (Ali et al., 2025); bridges to [Residual Stream](Residual%20Stream.md) (Skean et al., 2025, *Layer by Layer*), [Geometry-Manifolds](Geometry-Manifolds.md) (Lombardo et al., 2026, *Three Emerging Phases*), and [Measurement](Measurement.md) as a compact diagnostic of layer-wise expansion and pruning.

### From Tokens to Lattices: Emergent Lattice Structures in Language Models (Xiong & Staab, 2025)

This research explores how masked language models (MLMs) like BERT develop an understanding of conceptual hierarchies during their pretraining phase. The authors apply Formal Concept Analysis (FCA), a mathematical framework, to demonstrate that these models implicitly learn a formal context—a structured map of relationships between objects and their defining attributes. By measuring the conditional dependencies between tokens, the researchers can reconstruct an emergent lattice structure that organizes both human-defined and "latent" concepts into a logical hierarchy. Ultimately, the study provides a theoretical and empirical "how" behind AI conceptualization, showing that inductive biases in predicting masked words allow models to identify complex patterns that extend beyond simple dictionary definitions.

Link: https://arxiv.org/abs/2504.08778

> **Curator note:** Demonstrates emergent hierarchical concept lattices directly from token co-occurrence distributions; bridges to [Geometry-Manifolds](Geometry-Manifolds.md) (Park et al., 2025; Li et al., 2025), [Linguistics](Linguistics.md) (Aljaafari et al., 2026; Ahuja et al., 2025), and [Representations and Vectors](Representations%20and%20Vectors.md).

### Interpreting the Repeated Token Phenomenon in Large Language Models (Yona et al., 2025)

Large Language Models often fail to accurately repeat simple words, unexpectedly diverging into unrelated text and creating a security vulnerability that exposes training data. This research investigates the root cause of this failure, linking it to attention sinks, which are essential for model fluency because initial tokens naturally attract disproportionately high attention scores. Through a mechanistic interpretability approach, the authors demonstrate that early attention layers mistakenly treat long sequences of identical or clustered tokens just like true initial tokens. Consequently, specific sink neurons improperly amplify the hidden states of these repeated tokens, disrupting standard model processing. To resolve this issue, the study proposes a targeted patch that successfully prevents these unwanted divergences without compromising overall model performance.

Link: https://arxiv.org/abs/2503.08908

> **Curator note:** Pairs directly with the attention-sink mechanistic cluster in [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (Zhang et al., 2026; Ruscio et al., 2025), [Attention](Attention.md), and [Geometry-Manifolds](Geometry-Manifolds.md) (Robinson et al., 2025 on token-embedding singularities and output instability).

## SEE ALSO - [Residual Stream](Residual%20Stream.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Attention](Attention.md), [Latent-Hidden](Latent-Hidden.md), [Interpretability](Interpretability.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), [AI Reasoning](AI%20Reasoning.md), [Linguistics](Linguistics.md), [Multi-Agent](Multi-Agent.md), [Building-Harness-Architecture](Building-Harness-Architecture.md), [Transformers and Time](Transformers%20and%20Time.md)