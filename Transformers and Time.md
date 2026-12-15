# Transformers and Time

> **In this file:** Two threads: the "Transformers are…" papers that recast the architecture as something else (recurrent networks, energy-based models and so on), and studies of how models represent time. AI only; human time-consciousness is in [Human-Consciousness](Human-Consciousness.md).

## "Transformers are" Series

### Autoregressive Language Models are Secretly Energy-Based Models: Insights into the Lookahead Capabilities of Next-Token Prediction (Blondel et al., 2026) - Google DeepMind

This research establishes a formal bridge between Autoregressive Models (ARMs), which predict the next token, and Energy-Based Models (EBMs), which evaluate entire sequences. By applying the chain rule of probability, the authors demonstrate an exact bijection in function space, proving that these two seemingly distinct frameworks are mathematically interchangeable. This relationship reveals that the next-token prediction paradigm used in modern LLMs is not inherently "myopic," but rather a specific implementation of the soft Bellman equation found in Maximum Entropy Reinforcement Learning. Consequently, the text provides a theoretical justification for teacher forcing and suggests that ARMs possess a hidden capacity to plan ahead and approximate global sequence distributions. This unified perspective ultimately reconciles the ease of training ARMs with the sophisticated lookahead capabilities typically associated with EBMs.

Link: https://arxiv.org/abs/2512.15605

> **Curator note:** Formal theoretical cornerstone countering the assumption that next-token prediction is strictly myopic; bridges directly to [Goals-Intent-Plans](Goals-Intent-Plans.md) (Dong et al., 2025; Jung et al., 2026; Arghal et al., 2026), [Tokens-KV Caches](Tokens-KV%20Caches.md) (Gloeckle et al., 2024; Pochinkov et al., 2024), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md) (soft Bellman / MaxEnt RL), and [Dynamical Systems](Dynamical%20Systems.md) (Friston & Ao, 2012).

### Transformers are Multi-State RNNs (Oren et al., 2024)

Transformers are considered conceptually different from the previous generation of state-of-the-art NLP models - recurrent neural networks (RNNs). In this work, we demonstrate that decoder-only transformers can in fact be conceptualized as unbounded multi-state RNNs - an RNN variant with unlimited hidden state size. We further show that transformers can be converted into bounded multi-state RNNs by fixing the size of their hidden state, effectively compressing their key-value cache. We introduce a novel, training-free compression policy - Token Omission Via Attention (TOVA). Our experiments with four long range tasks and several LLMs show that TOVA outperforms several baseline compression policies. Particularly, our results are nearly on par with the full model, using in some cases only 1/8 of the original cache size, which translates to 4.8X higher throughput. Our results shed light on the connection between transformers and RNNs, and help mitigate one of LLMs' most painful computational bottlenecks - the size of their key-value cache.

Link: https://arxiv.org/abs/2401.06104

> **Curator note:** Recasts decoder-only Transformers as unbounded multi-state RNNs and ties KV-cache compression directly to bounded recurrent state; pairs with Dao & Gu (2024) and Abbes et al. (2026) below, and bridges to [Tokens-KV Caches](Tokens-KV%20Caches.md) (Ye et al., 2025; Wu et al., 2025; Krishnan & Schulz, 2026), [Historical-Foundational AI](Historical-Foundational%20AI.md) (Elman, 1990; Dehghani et al., 2018), and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md).

### Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality (Dao & Gu, 2024)

While Transformers have been the main architecture behind deep learning's success in language modeling, state-space models (SSMs) such as Mamba have recently been shown to match or outperform Transformers at small to medium scale. We show that these families of models are actually quite closely related, and develop a rich framework of theoretical connections between SSMs and variants of attention, connected through various decompositions of a well-studied class of structured semiseparable matrices. Our state space duality (SSD) framework allows us to design a new architecture (Mamba-2) whose core layer is an a refinement of Mamba's selective SSM that is 2-8X faster, while continuing to be competitive with Transformers on language modeling.

Link: https://arxiv.org/abs/2405.21060

> **Curator note:** Establishes State Space Duality uniting structured attention and recurrent state-space models (Mamba-2); pairs directly with Oren et al. (2024) above and Abbes et al. (2026) below (which tests where Transformers and SSMs diverge mechanistically), and bridges to [Attention](Attention.md) and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Language in the Flow of Time: Time-Series-Paired Texts Weaved into a Unified Temporal Narrative (Li et al., 2026)

This research introduces the concept of Chronological Textual Resonance (CTR), which reveals that textual descriptions paired with numerical data often mirror the periodic patterns and temporal dynamics of the underlying time series. To exploit this alignment, the authors propose Texts as Time Series (TaTS), a flexible framework that treats encoded text representations as auxiliary variables to augment standard multivariate datasets. This approach serves as a plug-and-play module that enhances the accuracy of existing forecasting and imputation models without requiring changes to their internal architectures. Furthermore, the paper provides the TT-Wasserstein metric to quantify the quality of cross-modal alignment, demonstrating that TaTS consistently achieves state-of-the-art performance across diverse real-world benchmarks.

Link: https://arxiv.org/abs/2502.08942

> **Curator note:** Connects linguistic sequences and quantitative time-series dynamics through *Chronological Textual Resonance*; bridges to [Dynamical Systems](Dynamical%20Systems.md) (Durstewitz et al., 2026) and [Rhythm-Oscillations](Rhythm-Oscillations.md) (Pouw et al., 2021) on cross-modal temporal alignment.

### Space-Time Embedded Intelligence (Orseau & Ring, 2012)
This research paper introduces a novel theoretical model called Space-Time Embedded Intelligence, which fundamentally rethinks how artificial agents relate to their surroundings by treating them as components of their environment rather than separate entities. Traditional artificial intelligence frameworks view the agent and the world as distinct systems running on independent resources, which ignores the physical reality that real-world agents are strictly bounded by computational limits, subject to environmental alterations, and ultimately mortal. To overcome these limitations, the authors merge previous universal intelligence measures and resource-bounded optimization theories into a single, elegant framework where the environment itself computes the agent's code and dictates its available memory and time. Ultimately, this approach provides a more realistic and practical foundation for building true artificial general intelligence that can successfully navigate the physical constraints and self-referential complexities of our actual universe.

Link: https://www.cs.utexas.edu/~ring/Orseau,%20Ring%3B%20Space-Time%20Embedded%20Intelligence,%20AGI%202012.pdf
DOI: https://doi.org/10.1007/978-3-642-35506-6_22

> **Curator note:** Direct companion to Orseau & Ring (2011) (*Self-modification and mortality in artificial agents*) in [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md); also bridges to [Historical-Foundational AI](Historical-Foundational%20AI.md) (Schmidhuber, 2006), [Self-Organizing](Self-Organizing.md) (Meulemans et al., 2026, *Embedded Universal Predictive Intelligence*), and Abramsky et al. (2025) below on physically embedded, resource-bounded agency.

### The Curved Spacetime of Transformer Architectures (Di Sipio et al., 2025)

We present a geometric framework for understanding Transformer-based language models, drawing an explicit analogy to General Relativity. Queries and keys induce an effective metric on representation space, and attention acts as a discrete connection that implements parallel transport of value vectors across tokens. Stacked layers provide discrete time-slices through which token representations evolve on this curved manifold, while backpropagation plays the role of a least-action principle that shapes loss-minimizing trajectories in parameter space. If this analogy is correct, token embeddings should not traverse straight paths in feature space; instead, their layer-wise steps should bend and reorient as interactions mediated by embedding space curvature. To test this prediction, we design experiments that expose both the presence and the consequences of curvature: (i) we visualize a curvature landscape for a full paragraph, revealing how local turning angles vary across tokens and layers; (ii) we show through simulations that excess counts of sharp/flat angles and longer length-to-chord ratios are not explainable by dimensionality or chance; and (iii) inspired by Einstein's eclipse experiment, we probe deflection under controlled context edits, demonstrating measurable, meaning-consistent bends in embedding trajectories that confirm attention-induced curvature.

Link: https://arxiv.org/abs/2511.03060

> **Curator note:** Models stacked transformer layers as discrete time-slices on a curved manifold where attention bends token trajectories; pairs directly with Asiimwe et al. (2026) and Karczewski et al. (2026) below, and bridges to [Geometry-Manifolds](Geometry-Manifolds.md), [Residual Stream](Residual%20Stream.md) (Bhattacharya & Kolli, 2026), and [Dynamical Systems](Dynamical%20Systems.md) (Farid, 2026, *The Three Clocks of Depth, Training, and Generation*).

### Depth as Time in One-Step Generative Models (Asiimwe et al., 2026)

When multi-step diffusion generative models are compressed into a single forward pass, the iterative process of removing noise is not actually lost; instead, it is reorganized across network depth. This phenomenon, known as depth as time, means that intermediate layers within a single evaluation progressively refine images from noise to clarity in a manner similar to traditional sampling steps. Furthermore, this depthwise computation is directly shaped by the specific transport task the model is trained to solve, exhibiting patterns like gradual denoising or a surprising denoise-then-renoise trajectory when target endpoints are still noisy. Consequently, models equipped with these explicit time-indexed transport tasks are more compressible, allowing engineers to replace multiple distinct layers with a single, highly efficient, time-conditioned block without sacrificing generation quality.

Link: https://arxiv.org/abs/2610.03626

> **Curator note:** Shows iterative denoising trajectories reorganize across network depth inside a single forward pass; pairs with Di Sipio et al. (2025) above, Karczewski et al. (2026) below, [Dynamical Systems](Dynamical%20Systems.md) (Farid, 2026 on depth as an internal clock), and [Historical-Foundational AI](Historical-Foundational%20AI.md) (Dehghani et al., 2018, *Universal Transformers*).

### Language Models Represent Space and Time (Gurnee & Tegmark, 2024)

This research demonstrates that large language models do not merely memorize surface-level text statistics, but instead develop internal world models that represent the literal dimensions of space and time. By using linear probes to analyze the hidden layers of models like Llama-2, researchers successfully extracted accurate coordinates for global landmarks and historical events across multiple scales. These findings reveal the existence of specialized "space and time neurons" that reliably track geographic locations and chronological dates, suggesting that models organize information into a coherent, linear geometry. Ultimately, the study provides evidence that these systems build a structured understanding of reality as a byproduct of learning to predict the next word in a sequence.

Link: https://arxiv.org/abs/2310.02207

> **Curator note:** Landmark mechanistic anchor for internal spatiotemporal world models—pairs directly with Govindan et al. (2026), Feuerstein et al. (2026), and Li et al. (2025) below, and bridges to [World-Models](World-Models.md) (Tehenan et al., 2025, *Linear Spatial World Models*) and [Representations and Vectors](Representations%20and%20Vectors.md).

### What Does Layer-Importance Reveal About Transformers and State-Space Models? (Abbes et al., 2026)

This research investigates why analytical tools designed for Transformers often fail when applied to State-Space Models (SSMs) like Mamba, revealing that the two architectures organize information in fundamentally different ways. The authors decompose the concept of "layer importance" into two distinct metrics: Necessity, which measures how much a pretrained model relies on a specific layer to function, and Plasticity, which identifies where the model prefers to absorb new information during fine-tuning. Their key finding is that in Transformers, these two traits are negatively aligned, meaning the early layers are the most necessary but the final layers are the most adaptable. In contrast, Mamba-style SSMs exhibit positive alignment, where necessary and plastic regions overlap across the network's depth, creating a more distributed internal structure. These structural differences serve as a reliable predictor of downstream behavior, specifically showing that Transformers suffer from catastrophic forgetting when multiple tasks compete for the same plastic layers—a bottleneck effect that is largely absent in SSMs.

Link: https://arxiv.org/abs/2609.16537

> **Curator note:** Important mechanistic counterweight to Dao & Gu (2024) above: despite mathematical duality, Transformers and Mamba-style SSMs exhibit opposite necessity-versus-plasticity profiles across depth; bridges to [Residual Stream](Residual%20Stream.md), [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), [Interpretability](Interpretability.md), and [Measurement](Measurement.md).

### The Spacetime of Diffusion Models: An Information Geometry Perspective (Karczewski et al., 2026)

This paper introduces a novel information geometry perspective to understand and navigate the latent space of diffusion models by viewing them as a (D + 1)-dimensional spacetime. The authors demonstrate that the standard "pullback" geometric approach is fundamentally flawed because it forces shortest paths to decode as straight lines in data space, effectively ignoring the intrinsic structure of the data. To solve this, they propose using the Fisher-Rao metric to measure how the entire denoising distribution changes, identifying that these distributions form an exponential family which allows for efficient, simulation-free calculation of curve lengths. This framework enables the creation of a Diffusion Edit Distance to quantify the cost of transforming one image into another and provides a principled method for transition path sampling in complex systems like molecular dynamics. Ultimately, the work transforms the "memoryless" noise of diffusion into a structured geometric manifold where spacetime geodesics represent the most natural and efficient sequences of edits between data points.

Link: https://arxiv.org/abs/2505.17517

> **Curator note:** Pairs directly with Di Sipio et al. (2025) and Asiimwe et al. (2026) above on treating generative trajectories as curved spacetime, and bridges to [Geometry-Manifolds](Geometry-Manifolds.md) and [Dynamical Systems](Dynamical%20Systems.md) on Fisher-Rao information geometry.

### Identifying Temporal Features within Transcoders for Time Sensitive Factual Recall (Govindan et al., 2026)

This research paper explores how large language models process and retrieve time-sensitive factual information internally by investigating the neural pathways responsible for temporal reasoning. The authors introduce a novel dataset called ChronosAlign to systematically track model performance over time and apply transcoder circuit tracing to map individual MLP features rather than relying on broader components like attention heads. Through this detailed feature-level analysis, the study uncovers three distinct categories of neural nodes—common temporal, common to the year, and chrono-semantic features—that operate in a parallel and non-hierarchical structure across various model layers. Furthermore, the paper demonstrates the causal necessity of these temporal pathways by performing targeted ablation and steering interventions on models like Gemma 2, LLaMA, and Qwen, revealing that manipulating these specific internal representations can effectively alter temporal grounding and improve factual recall accuracy.

Link: https://arxiv.org/abs/2609.33183

> **Curator note:** Extends Gurnee & Tegmark (2024) above from linear probes to causal transcoder circuit tracing and steering (`ChronosAlign`); bridges directly to [Interpretability](Interpretability.md), [World-Models](World-Models.md), and [Measurement](Measurement.md).

### Recovering Temporal and Geographic Signals from Language Model Embeddings (Feuerstein et al., 2026)

This research paper investigates how real-world space and time coordinates are encoded within the vector representations generated by large language models. The authors introduce a black-box, projection-based methodology that evaluates model outputs directly through cosine similarity without requiring internal network access, auxiliary training, or specialized probes. By utilizing carefully chosen anchor points, the technique successfully recovers chronological orderings and geographic regularities from text embeddings across multiple datasets. Ultimately, this approach provides a lightweight tool for model interpretability while demonstrating significant practical value for downstream retrieval-oriented tasks such as spatial and temporal tagging.

Link: https://arxiv.org/abs/2609.05721

> **Curator note:** Lightweight black-box projection complement to the white-box probing of Gurnee & Tegmark (2024) and Govindan et al. (2026) above; bridges to [World-Models](World-Models.md), [Representations and Vectors](Representations%20and%20Vectors.md), and [Measurement](Measurement.md).

### The Other Mind: How Language Models Exhibit Human Temporal Cognition (Li et al., 2025)

This research paper investigates human-like temporal cognition in large language models, demonstrating that advanced models spontaneously develop a subjective temporal reference point and process time according to the Weber-Fechner law, where perceived temporal distance logarithmically compresses as years move further from the present. To uncover how this behavior arises, the authors conduct a multi-level analysis revealing that these temporal patterns stem from specialized temporal-preferential neurons utilizing a logarithmic coding scheme, a hierarchical representational structure that evolves from basic numerical values in shallow layers to abstract temporal orientations in deep layers, and an inherent non-linear temporal structure embedded within the training data. Ultimately, the study champions an experientialist perspective which views artificial intelligence cognition as a subjective world-building process rather than mere statistical mimicry, warning that AI safety must move beyond simple behavioral control to actively guide how models internally construct their understanding of reality.

Link: https://arxiv.org/pdf/2507.15851

> **Curator note:** Also listed in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md); extends Gurnee & Tegmark (2024) above from linear coordinates to Weber-Fechner logarithmic temporal compression, bridging straight to [Human-Consciousness](Human-Consciousness.md) (human temporal perception) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Open Questions about Time and Self-reference in Living Systems (Abramsky et al., 2025)

This research paper explores how living systems are fundamentally defined by their active, self-referential and self-modifying natures, characteristics that traditionally cause paradoxes in conventional science. To resolve these contradictions, the authors introduce a crucial distinction between natural time (the continuous present of physical reality) and representational time (the framework of past, present, and future that emerges with life to enable memory, learning, and prediction). Through biological processes like evolution, embryogenesis, and metamorphosis, the text demonstrates how living organisms navigate these dynamics by transforming static self-reference into ongoing developmental processes. Because standard computational and mathematical tools struggle to model systems that can alter their own foundational rules, the paper examines alternative formalisms—such as domain theory, coalgebra, genetic programming, and Memory Evolutive Systems—to better capture life's open-ended creativity. Ultimately, the work advocates for an extended scientific paradigm and new theoretical frameworks to properly investigate the dynamic evolution of biological, cognitive, and social systems.

Link: https://arxiv.org/html/2508.11423v1

> **Curator note:** Distinguishes physical "natural time" from organismic "representational time" (memory, learning, prediction)—bridging directly to [Human-Consciousness](Human-Consciousness.md) (discrete/postdictive temporal experience), [Self-Organizing](Self-Organizing.md) (autopoiesis and self-modeling networks), [Rhythm-Oscillations](Rhythm-Oscillations.md) (Northoff & Ventura, 2025), and [World-Models](World-Models.md) (life-mind continuity).

## Time and consciousness

See [Human-Consciousness](Human-Consciousness.md) for a variety of human time-consciousness theories.

## SEE ALSO - [Rhythm-Oscillations](Rhythm-Oscillations.md), [Human-Consciousness](Human-Consciousness.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Dynamical Systems](Dynamical%20Systems.md), [World-Models](World-Models.md), [Residual Stream](Residual%20Stream.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Self-Organizing](Self-Organizing.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md)