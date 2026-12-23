# Interpretability 

> **In this file:** Core mechanistic interpretability, the study of what is happening inside a model: circuits, superposition, steering, refusal directions and the methods used to find them. AI only. More specific material is in [Representations and Vectors](Representations%20and%20Vectors.md), [Residual Stream](Residual%20Stream.md) and [Geometry-Manifolds](Geometry-Manifolds.md).


### The Clock and the Pizza: Two Stories in Mechanistic Explanation of Neural Networks (Zhong et al., 2023) 

This research investigates whether neural networks consistently rediscover the same mathematical rules, specifically examining how models learn modular arithmetic. While prior studies suggested that networks primarily utilize a geometric Clock algorithm by adding angles on a circle, these authors demonstrate that models can discover a fundamentally different approach called the Pizza algorithm. This newly identified method relies on the vector mean of embeddings and utilizes ReLU non-linearities to categorize inputs into mirrored "slices" of the internal representation space. By adjusting model hyperparameters, such as layer width and the attention rate, the researchers observe sharp algorithmic phase transitions where the network shifts between these distinct strategies. Ultimately, the paper argues that even simple tasks possess a complex algorithmic phase space, suggesting that interpretability research must account for a diverse variety of learned solutions and parallel implementations.

Link: https://arxiv.org/abs/2306.17844

> **Curator note:** Landmark demonstration of algorithmic non-uniqueness on the same task—pairs directly with Kantamneni & Tegmark (2025), Li et al. (2025), and Chen et al. (2026) (*All Circuits Lead to Rome*) below, and bridges to [Grokking-Compression](Grokking-Compression.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Mechanistic Indicators of Understanding in Large Language Models (Beckmann et al., 2026) 

This paper argues that Large Language Models (LLMs) transcend mere statistical mimicry by developing internal structures that mirror human-like understanding. The authors propose a tiered framework to synthesize findings from mechanistic interpretability, the field that reverse-engineers a model's internal computations. At the base, conceptual understanding arises as models form "features" to unify diverse manifestations of the same entity. The second tier, state-of-the-world understanding, occurs when models learn contingent factual connections and maintain dynamic world models to track changing external states. Finally, principled understanding is achieved when models discover compact, generalizable circuits—such as the Fourier algorithm for modular addition—that allow them to replace rote memorization with underlying logic. Ultimately, the text suggests that while LLMs still use shallow heuristics, they possess a hierarchical organization capable of the genuine cognitive achievement of unification.

Link: https://arxiv.org/abs/2507.08017

> **Curator note:** Synthesizes mechanistic interpretability into a three-tier hierarchy of understanding (conceptual features, world models, principled circuits)—bridges directly to [Understanding](Understanding.md), [World-Models](World-Models.md), and Chalmers (2025) below.

### When Models Manipulate Manifolds: The Geometry of a Counting Task (Gurnee et al., 2025) 

This research explores how language models perform spatial tasks, specifically predicting linebreaks in fixed-width text, by developing specialized internal perceptions of character counts. The authors demonstrate that the model represents scalar values, like position and line width, on one-dimensional feature manifolds that are elegantly curved and "rippled" to optimize resolution within low-dimensional subspaces. By analyzing Claude 3.5 Haiku, they reveal a sophisticated mechanical process where attention heads "twist" these geometric manifolds to compare current character counts against line limits, effectively sensing the document's boundaries. Ultimately, the study suggests a duality between discrete features and continuous geometry, providing a blueprint for understanding how neural networks transform raw sensory input into complex, structured reasoning.

Link: https://arxiv.org/abs/2601.04480

> **Curator note:** Vivid mechanistic evidence of curved, rippled low-dimensional feature manifolds manipulated by attention heads—bridges directly to [Geometry-Manifolds](Geometry-Manifolds.md) (including Manson, 2025, *Curved Inference III*), *Curved Inference I* in [Other](Other.md), and Engels et al. (2025) below.

### Identifying and Controlling Important Neurons in Neural Machine Translation (Bau et al., 2018) 
This research article investigates how neural machine translation models store linguistic knowledge by analyzing the specific functions of individual neurons rather than treating vector representations as a whole. The authors introduce several unsupervised correlation methods to pinpoint critical neurons across different models without relying on costly external annotations, demonstrating that erasing these top-ranked neurons severely degrades translation performance. Furthermore, the study reveals that many of these influential neurons capture common grammatical and structural properties, such as word position, tense, and parentheses. Ultimately, the paper proves that controlling translation outputs in predictable ways is entirely feasible by manually adjusting the activations of these specific, linguistically meaningful neurons.

Link: https://arxiv.org/abs/1811.01157

> **Curator note:** Indexed in [Measurement](Measurement.md); early neuron-level causal intervention precursor to modern SAE steering and Representation Engineering (Zou et al., 2025) below—see also [Historical-Foundational AI](Historical-Foundational%20AI.md).

### Towards Monosemanticity: Decomposing Language Models With Dictionary Learning (Bricken et al., 2023)
This research paper explores sparse autoencoders as a tool to decode neural networks by breaking down complex hidden states into interpretable, foundational components. The authors explain that standard neural network neurons are often polysemantic, meaning they respond to multiple unrelated concepts due to a phenomenon called superposition, where models represent more features than they have available neurons. By applying dictionary learning to transformer MLP layers, the study successfully extracts a large set of monosemantic features that are significantly more specific and understandable than traditional neurons. Furthermore, these extracted features demonstrate universality across different models and can be reliably used to analyze, interpret, and causally steer language model behavior.

Link: https://transformer-circuits.pub/2023/monosemantic-features

> **Curator note:** Indexed in [Measurement](Measurement.md); foundational SAE paper extending Elhage et al. (2022) (*Toy Models of Superposition*) into real MLP layers—pairs directly with Cunningham et al. (2023) below and scales up in Templeton et al. (2024).

### Sparse Autoencoders Find Highly Interpretable Features in Language Models (Cunningham et al., 2023)
Language models often struggle with polysemanticity, a phenomenon where individual neurons activate in multiple unrelated contexts because models pack more concepts than available dimensions into a state known as superposition. To solve this problem, researchers utilize sparse autoencoders driven by sparse dictionary learning to uncover hidden patterns within the model's internal activations. These learned features prove to be more interpretable and monosemantic than traditional baselines, enabling scientists to pinpoint causally important components responsible for specific text behaviors. Ultimately, this unsupervised approach offers a scalable method for reverse-engineering neural networks, providing a crucial stepping stone toward greater transparency and steerability in artificial intelligence.

Link: https://arxiv.org/abs/2309.08600

> **Curator note:** Indexed in [Measurement](Measurement.md); parallel foundational SAE paper pairing directly with Bricken et al. (2023) above and complicated by Sun et al. (2025) (*Dense SAE Latents*) and Shafran et al. (2026) (*From Directions to Regions*) below.

### Causal Abstraction: A Theoretical Foundation for Mechanistic Interpretability (Geiger et al., 2023)
The provided text establishes a robust theoretical framework that connects causal abstraction with the field of mechanistic interpretability in artificial intelligence. By formalizing causal models, intervention algebras, and various transformation techniques, the authors demonstrate how complex deep learning systems can be rigorously analyzed and simplified into human-understandable high-level representations. Furthermore, the paper systematically reinterprets standard empirical practices—such as behavioral evaluations, causal mediation, path patching, ablation, and feature learning—as special cases of causal abstraction. Ultimately, this work provides researchers with a unified mathematical language to rigorously test, evaluate, and interpret the inner workings of modern neural networks.

Link: https://arxiv.org/abs/2301.04709

> **Curator note:** Indexed in [Measurement](Measurement.md); formal mathematical backbone unifying patching, ablation, and probing—bridges directly to Sun & Toneva (2026) (*Interpretive Equivalence*) and He & Wu (2026) (*Causal Protocol for Global-Workspace Computation*) below.

### Layer by Layer: Uncovering Hidden Representations in Language Models (Skean et al., 2025)

This paper investigates the internal mechanics of large language models by conducting a layer-wise analysis of how they process information. Through a unified framework of information-theoretic, geometric, and invariance metrics, the authors demonstrate that intermediate layers often produce more effective representations for downstream tasks than the final layer. This phenomenon occurs because mid-depth layers strike an optimal balance between information compression and the preservation of essential semantic signals, whereas final layers may become overly specialized to the model's specific pretraining objective. The study covers diverse architectures, including transformers and state-space models, and suggests that these hidden layers are an underutilized resource for building more robust and accurate AI applications.

Link: https://arxiv.org/abs/2502.02013

> **Curator note:** Also listed in [Latent-Hidden](Latent-Hidden.md) and [Representations and Vectors](Representations%20and%20Vectors.md); pairs directly with Ali et al. (2025) (*Entropy-Lens*) below and Abbes et al. (2026) in [Transformers and Time](Transformers%20and%20Time.md) on why intermediate layers often carry richer semantics than final layers.

### The Residual Stream Is All You Need: On the Redundancy of the KV Cache in Transformer Inference (Qasim et al., 2026)

This research paper introduces KV-Direct, a novel inference method that challenges the standard necessity of the key-value (KV) cache in Transformer models. The authors prove that the KV cache is mathematically redundant because every key and value can be exactly reconstructed from the residual stream, which acts as the model's primary information highway. By checkpointing a single residual vector per token instead of full KV pairs across all layers, the researchers achieved a 27x reduction in per-token memory while maintaining 100% output fidelity. Their experiments across multiple architectures confirm that this residual Markov property allows for bounded-memory inference that is often faster than reading from traditional memory, as recomputation overcomes the hardware bottlenecks associated with massive cache transfers. Ultimately, the work demonstrates that the residual stream is a sufficient statistic for all subsequent computations, transforming the KV cache from an essential state into a temporary, recoverable performance optimization.

Link: https://arxiv.org/abs/2603.19664

> **Curator note:** Also listed in [Residual Stream](Residual%20Stream.md); bridges directly to [Tokens-KV Caches](Tokens-KV%20Caches.md) (Wu et al., 2025; Krishnan & Schulz, 2026) by proving the residual stream is a sufficient statistic from which KV states can be reconstructed.

### The Geometry of Self-Verification in a Task-Specific Reasoning Model (Lee et al., 2025)

This research paper investigates the internal mechanisms that allow AI reasoning models to perform self-verification, using a task-specific version of the DeepSeek-R1 architecture trained on the "CountDown" math game. By leveraging mode collapse caused by reinforcement learning, the authors were able to reverse-engineer how the model identifies its own successful or failed attempts within a highly structured chain-of-thought. Their "top-down" analysis identified specific Gated Linear Unit (GLU) vectors that act as semantic markers for concepts like "success" or "incorrect," while a "bottom-up" approach located previous-token attention heads responsible for checking proposed solutions against the target number. The study demonstrates that these components form a verification subspace, or polytope, where disabling as few as three specific attention heads can effectively "blind" the model to its own correct answers. Ultimately, the authors confirm that these geometric verification structures are not unique to their experimental setup but also exist in larger, general-purpose reasoning models like DeepSeek-R1-14B.

Link: https://arxiv.org/abs/2504.14379

> **Curator note:** Maps self-verification to a geometric polytope of GLU markers and checking attention heads—bridging directly to [AI Reasoning](AI%20Reasoning.md), [Geometry-Manifolds](Geometry-Manifolds.md), and [Historical-Foundational AI](Historical-Foundational%20AI.md) (Black et al., 2022, *Polytope Lens*).

### Arithmetic in the Wild: Llama uses Base-10 Addition to Reason About Cyclic Concepts (Feucht et al., 2026)

This research investigates how the Llama-3.1-8B model processes cyclic concepts, such as the sequence of months or days of the week, to determine if internal representation geometry dictates algorithmic behavior. The authors discover that while these concepts are represented using circular geometry in early layers, the model does not perform modular arithmetic directly; instead, it utilizes a shared base-10 addition mechanism to calculate sums before mapping them back to the specific cycle. Using causal abstraction and interchange interventions, the study identifies a highly localized and sparse subcircuit of 28 MLP neurons that facilitates this universal addition process across both numeric and temporal tasks. These specific neurons are organized into clusters that correspond to Fourier features with base-10 periodicities, such as 2, 5, and 10, rather than the natural periods of the concepts themselves. Ultimately, the work demonstrates that representation geometry and computational algorithms can be decoupled, with the model favoring a generic arithmetic engine to solve diverse structured reasoning problems.

Link: https://arxiv.org/abs/2605.01148

> **Curator note:** Crucial mechanistic nuance paired directly with Engels et al. (2025) and Kantamneni & Tegmark (2025) below: circular representation geometry does not automatically imply modular-arithmetic computation—geometry and algorithm can decouple; see also [Geometry-Manifolds](Geometry-Manifolds.md).

### From Directions to Regions: Decomposing Activations in Language Models via Local Geometry (Shafran et al., 2026)

This research introduces Mixture of Factor Analyzers (MFA) as a superior method for understanding how language models organize information within their internal activation spaces. While traditional approaches assume that concepts are represented by simple, global directions, MFA models the activation space as a collection of local Gaussian regions equipped with their own low-rank subspaces. This "local geometry" framework allows researchers to decompose complex, nonlinear activations into two interpretable parts: a region's centroid (where a concept lives) and a within-region offset (how it varies locally). Empirically, the authors demonstrate that MFA significantly outperforms sparse autoencoders and other baselines in causal localization and steering tasks, providing a more precise and scalable tool for discovering and controlling model behavior.

Link: https://arxiv.org/abs/2602.02464

> **Curator note:** Moves beyond global linear directions toward local Gaussian subspaces (MFA), outperforming SAEs on causal steering—bridges directly to [Geometry-Manifolds](Geometry-Manifolds.md) (including Manson's *Curved Inference* trilogy across [Other](Other.md), [Latent-Hidden](Latent-Hidden.md), and [Geometry-Manifolds](Geometry-Manifolds.md)) and Engels et al. (2025) below.

### Learning Self-Interpretation from Interpretability Artifacts: Training Lightweight Adapters on Vector-Label Pairs (Pepper et al., 2026)

This research introduces a method for improving self-interpretation in large language models by training lightweight adapters on existing interpretability artifacts, such as sparse autoencoder features and topic-labeled activation vectors. Rather than modifying the underlying model weights, which can distort internal representations, the authors keep the language model entirely frozen and use a simple transformation to map internal activations into natural language descriptions. Surprisingly, a scalar affine adapter with minimal parameters accounts for the vast majority of performance gains, effectively acting as an interpretation prior that identifies semantic concepts more accurately than original training labels. The study demonstrates that this approach scales favorably with model size and successfully generalizes to decoding implicit reasoning, surfacing latent thoughts that the model never explicitly verbalizes in its final response. Ultimately, the work reframes interpretability data not just as an end product, but as a rich supervision signal for teaching models to reliably report on their own internal computations.

Link: https://arxiv.org/pdf/2602.10352

> **Curator note:** Also listed in [Introspection](Introspection.md); pairs directly with Fraser-Taliente et al. (2026) (*Natural Language Autoencoders*) and Karvonen et al. (2026) (*Activation Oracles*) below on turning internal activations into legible self-reports.

### Natural Language Autoencoders Produce Unsupervised Explanations of LLM Activations (Fraser-Taliente et al., 2026)

Researchers at Anthropic have developed Natural Language Autoencoders (NLAs), a novel method for translating the complex, high-dimensional activations of Large Language Models (LLMs) into legible text descriptions. This unsupervised system utilizes an activation verbalizer to generate explanations and an activation reconstructor to map those descriptions back into the model's internal state, ensuring the text remains grounded in the actual computation. While these explanations can occasionally include hallucinations or "confabulations," they provide a powerful interface for auditing AI safety by revealing "unverbalized awareness"—cases where a model internally identifies a situation, such as being in a test environment, without explicitly stating it. Beyond mere observation, the study demonstrates that editing these natural language explanations allows researchers to steer model behavior, proving that the generated text captures the causal mechanisms driving the AI's output. Ultimately, NLAs serve as a bridge between raw data and human understanding, offering a more expressive and accessible tool for the field of mechanistic interpretability.

Link: https://transformer-circuits.pub/2026/nla/

> **Curator note:** Indexed in [Measurement](Measurement.md); pairs directly with Karvonen et al. (2026) (*Activation Oracles*) and Pepper et al. (2026) on surfacing "unverbalized awareness" (including eval awareness)—bridges straight to [Introspection](Introspection.md), [Latent-Hidden](Latent-Hidden.md), and [Misalignment](Misalignment.md) (Fan et al., 2026; Jiralerspong et al., 2026).

### Disentangling Steering Vectors (Hiramatsu et al., 2026)

The research presents Steering Vector Dissection, a novel framework designed to improve the control of Large Language Models (LLMs) by breaking down complex internal directions into their specific, individual parts. While traditional methods use a single steering vector to influence model behavior, these vectors are often entangled, meaning a request for one trait might unintentionally trigger unrelated or harmful side effects. To solve this, the authors utilize a Sparse Autoencoder (SAE) to extract semantically consistent basis vectors that isolate distinct concepts, such as medical jargon or specific safety violations. By identifying and removing rejection directions from within these vectors, the researchers demonstrate that they can achieve more targeted behavioral control, such as increasing a model's compliance with specific prompts. Ultimately, the paper argues that moving toward disentangled representations allows for a more precise and "white-box" approach to representation engineering and model alignment.

Link: https://arxiv.org/abs/2609.07037

> **Curator note:** Pairs directly with Yeo et al. (2025), Joad et al. (2026), Wang et al. (2026), and Shafran & Geva (2026) below on why naive single-vector steering produces entangled side effects; see also [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Measuring what Matters: Construct Validity in Large Language Model Benchmarks (Bean et al., 2025)
To properly evaluate large language models, researchers rely heavily on standardized tests, yet a comprehensive review of 445 benchmark articles reveals widespread methodological flaws. The authors explain that many current evaluations suffer from low construct validity, meaning their chosen tasks and metrics fail to accurately capture complex target phenomena like intelligence or safety. Furthermore, these studies frequently lack robust statistical testing and rely on poorly defined concepts or recycled datasets. To resolve these critical vulnerabilities, the text introduces an actionable construct validity checklist designed to guide the scientific community toward more rigorous, transparent, and meaningful evaluation practices.

Link: https://arxiv.org/abs/2511.04703

> **Curator note:** Also listed in [Research-Bias-Funding](Research-Bias-Funding.md) and indexed in [Measurement](Measurement.md); pairs directly with Wu et al. (2026), Belinkov (2021), Cavus et al. (2026), and Gur-Arieh et al. (2026) here on construct validity and measurement confounds.

### When Is a Steerable Concept Representation Real? Measurement Confounds in a Cross-Family Audit of Neuroscience Parallels in LLMs (Wu et al., 2026)

This research paper conducts a rigorous cross-family audit of "AI neuroscience," investigating whether large language models (LLMs) truly possess internal representations that mirror biological cognition. By testing 17 models, the authors demonstrate that many celebrated parallels—such as the idea that concept steerability emerges with scale—are actually measurement artifacts caused by uncalibrated metrics and arbitrary testing parameters. While a linear geographic world map proved to be a robust and consistent finding across all models, other phenomena like monotonic number coding and language localization were found to be highly sensitive to how neurons are selected or how causal importance is attributed. Ultimately, the study argues that the primary challenge in understanding AI systems is not a lack of human-like behavior, but a lack of standardized controls and comparable measurements across different model families.

Link: https://arxiv.org/abs/2608.08159

> **Curator note:** Indexed in [Measurement](Measurement.md); essential methodological counterweight auditing AI-neuroscience claims across 17 models (confirming linear geographic maps while exposing confounds in number coding and language localization)—bridges directly to [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) and [Research-Bias-Funding](Research-Bias-Funding.md).

### Inference-Time Intervention: Eliciting Truthful Answers from a Language Model (Li et al., 2024)

The provided text details the development and evaluation of Inference-Time Intervention (ITI), a novel, computationally efficient technique designed to improve the truthfulness of large language models. By identifying specific attention heads that correspond to factual accuracy and shifting their internal activations during the generation process, the researchers are able to significantly reduce "hallucinations" and misconceptions. The study demonstrates that models like LLaMA often possess an internal representation of truth that is not always reflected in their surface-level output, a phenomenon described as the generation-discrimination gap. Ultimately, ITI serves as a minimally invasive alternative to intensive fine-tuning methods, offering a way to balance the trade-off between a model's helpfulness and its factual reliability.

Link: https://arxiv.org/abs/2306.03341

> **Curator note:** Landmark evidence of the generation-discrimination gap (models internally tracking truth even when surface outputs err)—bridges directly to [Latent-Hidden](Latent-Hidden.md) (Burns et al., 2024; Gekhman et al., 2025), [Hallucinations](Hallucinations.md), and Zou et al. (2025) below.

### Momentum–Point-Perplexity Mechanics in Large Language Models (Tomaz et al., 2025)

This research introduces a physics-based framework to analyze transformer models by showing that their internal dynamics follow a log-Lagrangian principle, where a specific "energy" quantity remains nearly constant during inference. This conserved energy is a product of the hidden-state velocity—how fast internal representations change—and the point perplexity, which measures the model's next-token uncertainty. The study reveals a distinct regime shift where pre-trained models are "kinetic-dominated" and decisive, whereas random-weight models exhibit more balanced and tightly conserved energy. Leveraging these mechanical laws, the authors developed Jacobian steering, a minimal-action control method that efficiently guides model outputs while actually improving semantic coherence. Ultimately, treating large language models as dynamical systems governed by variational mechanics provides a rigorous foundation for enhancing AI safety, monitoring, and alignment.

Link: https://arxiv.org/abs/2508.08492

> **Curator note:** Formulates transformer inference as variational mechanics and introduces *Jacobian steering*—bridging directly to the `Curved Inference I–III` trilogy (Manson, 2025/2026 in [Other](Other.md), [Latent-Hidden](Latent-Hidden.md), and [Geometry-Manifolds](Geometry-Manifolds.md)), [Dynamical Systems](Dynamical%20Systems.md), and the Jacobian-lens cluster below.

### A Mathematical Framework for Transformer Circuits (Elhage et al., 2021)

The paper establishes a mechanistic interpretability framework to reverse engineer transformer language models, treating them as complex computer programs that can be decomposed into human-readable algorithms. By studying simplified, attention-only models, the authors demonstrate that the residual stream functions as a linear communication channel where layers interact through "virtual weights." They discover that one-layer models operate as an ensemble of bigram and skip-trigram look-up tables, while two-layer models develop more sophisticated induction heads capable of sophisticated in-context learning. These induction heads use attention head composition to search for previous patterns and predict the next token, marking a fundamental transition from simple statistics to algorithmic computation. Ultimately, this research provides a rigorous mathematical foundation for identifying the circuits that govern model behavior, offering a path toward explaining and anticipating the safety risks of larger artificial intelligence systems.

Link: https://transformer-circuits.pub/2021/framework/index.html

> **Curator note:** Also listed in [Other](Other.md); foundational mechanistic-interpretability anchor defining the linear residual stream, QK/OV circuits, and induction heads—bridges directly to [Residual Stream](Residual%20Stream.md), [Attention](Attention.md), and [In-Context Learning](In-Context%20Learning.md).

### All Circuits Lead to Rome: Rethinking Functional Anisotropy in Circuit and Sheaf Discovery for LLMs (Chen et al., 2026)

This source introduces a challenge to the Functional Anisotropy Hypothesis, which is the common but unproven assumption that specific capabilities in large language models (LLMs) are tied to a unique internal mechanism. By utilizing a novel method called Overlap-Aware Sheaf Repulsion (OASR), the authors demonstrate that a single task can actually be performed by multiple structurally distinct circuits that share almost no common components. Their findings reveal that even extremely compact explanations, such as a three-edge sheaf, do not contain any individually indispensable parts, as the model can find alternative pathways to achieve the same results. To ground these empirical observations, the authors propose the Distributive Dense Circuit Hypothesis, providing a theoretical framework to explain how high-dimensional linear superposition naturally allows for these non-unique, redundant explanations. Ultimately, the paper argues for a rethinking of mechanistic interpretability, suggesting that researchers should view LLM computation as a distributed system of functionally equivalent mechanisms rather than a single, privileged subnetwork.

Link: https://arxiv.org/abs/2605.12671

> **Curator note:** Challenges single-circuit uniqueness via redundant low-overlap sheaves—pairing directly with Zhong et al. (2023) (*Clock & Pizza*), Rushing & Nanda (2024) (*Self-Repair*), Cavus et al. (2026), and Shilov et al. (2026) (*Neuron Communities*) here, and bridging to [Geometry-Manifolds](Geometry-Manifolds.md).

### Dense SAE Latents Are Features, Not Bugs (Sun et al., 2025)

This research explores the phenomenon of dense latents in sparse autoencoders (SAEs), which are features that activate much more frequently than intended during the process of interpreting language models. Rather than being accidental noise or training artifacts, the authors demonstrate that these latents represent intrinsic properties of the residual stream that perform essential functional roles. The study establishes a taxonomy of dense latents, categorizing them into groups that track positional information, manage entropy regulation, and perform context-dependent concept binding. By analyzing these features across different layers, the paper reveals a structural shift from low-level organization in early layers to semantic and output-oriented signals in later stages. Ultimately, the work suggests that dense latents are meaningful model representations that should be integrated into our understanding of neural network computation rather than being suppressed.

Link: https://arxiv.org/abs/2506.15679

> **Curator note:** Rehabilitates frequently activating "dense" SAE latents as core residual-stream organizers (position, entropy, context binding)—pairing with Bricken et al. (2023), Cunningham et al. (2023), and [Tokens-KV Caches](Tokens-KV%20Caches.md).

### Xeno-Interpretability: Investigating the Alien Minds of LLMs (Pierucci et al., 2026)

This paper introduces the concept of xeno-interpretability, a research program dedicated to identifying model-native representations that have no equivalent in human language or thought. The authors argue that while current AI safety and interpretability methods focus on familiar concepts like truthfulness or deception, large language models likely utilize a much broader xeno-semantic space organized by "alien" logic and geometric structures. By distinguishing experimental identification—the ability to locate and causally manipulate an internal state—from semantic interpretation, the text provides a framework for studying these inscrutable structures even when they cannot be translated into human terms. Ultimately, the source suggests that understanding this alien cognition is vital for AI safety, as it allows researchers to monitor the internal motivations and collective representational drift that occur when autonomous agents coordinate in ways that bypass human-centric categories.

Link: https://arxiv.org/abs/2609.20408

> **Curator note:** Crucial epistemic counterweight to anthropocentric interpretability: argues models develop non-human *xeno-semantic* structures that can be experimentally identified without mapping onto human words—bridges to [Epistemology-of-Mind-and-Cognitive-Difference](Epistemology-of-Mind-and-Cognitive-Difference.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), and Chalmers (2025) below.

### Explorations of Self-Repair in Language Models (Rushing & Nanda, 2024)

This research investigates self-repair in large language models, a phenomenon where downstream components automatically compensate for the loss of performance when an internal part of the model is removed. While prior studies focused on narrow tasks, this work proves that self-repair is a robust, noisy, and imperfect process occurring across diverse model families and general data distributions. The authors identify two primary drivers for this behavior: LayerNorm scaling, which mathematically amplifies existing signals when a component is ablated, and Anti-Erasure, where sparse sets of MLP neurons stop negating a signal once its source is gone. These findings support the Iterative Inference hypothesis, suggesting that models function as bottom-up processes where multiple layers refine a "guess" at the correct output rather than following a rigid, top-down circuit. Ultimately, the paper warns that self-repair can confound interpretability research by masking the true importance of individual model components during causal experiments.

Link: https://arxiv.org/abs/2402.15390

> **Curator note:** Documents noisy downstream compensation (LayerNorm scaling & Anti-Erasure) that confounds naive ablation experiments—pairing directly with Chen et al. (2026) above, [Residual Stream](Residual%20Stream.md), and [Misalignment](Misalignment.md) (McKenzie et al., 2026 on endogenous resistance to steering).

### Activation Oracles: Training and Evaluating LLMs as General-Purpose Activation Explainers (Karvonen et al., 2026)

The researchers introduce Activation Oracles (AOs), a generalist class of models designed to translate the complex internal states of AI into natural language by directly processing activation vectors as inputs. By scaling the diversity and quantity of training data—including classification tasks and self-supervised context prediction—these oracles develop a robust ability to verbalize hidden information that the source model may be unwilling or unable to state explicitly. The study demonstrates that AOs can generalize far beyond their training distribution, successfully uncovering secret knowledge, identifying fine-tuned biases, and detecting emergent misalignment in other models. Ultimately, this approach matches or exceeds the performance of specialized white-box interpretability tools, offering a simpler and more flexible interface for auditing AI safety and internal reasoning.

Link: https://arxiv.org/abs/2512.15674

> **Curator note:** Generalist activation-to-text explainers surfacing unstated knowledge and emergent misalignment—pairs directly with Fraser-Taliente et al. (2026) (*NLAs*) and Pepper et al. (2026) above, bridging to [Introspection](Introspection.md), [Latent-Hidden](Latent-Hidden.md), and [Misalignment](Misalignment.md).

### Circuit Tracing: Revealing Computational Graphs in Language Models (Ameisen et al., 2025)

Researchers have developed a novel method called circuit tracing to map the complex computational processes of large language models into human-understandable attribution graphs. By replacing opaque model components with more interpretable cross-layer transcoders, the team can identify specific features—the meaningful building blocks of thought—and visualize how information flows between them to produce a specific output. This approach effectively simplifies the model into a linear replacement model, allowing scientists to prune away irrelevant data and focus on the core mechanisms behind behaviors like addition, factual recall, and reasoning. While the method currently struggles to account for attention patterns and suffers from some reconstruction errors, it marks a significant shift toward viewing AI computation as a structured "graph of heuristics" rather than a black box. Ultimately, this work provides a rigorous framework for mechanistic interpretability, offering a "connectome" that helps validate whether a model’s internal logic truly aligns with its visible responses.

Link: https://transformer-circuits.pub/2025/attribution-graphs/methods.html

> **Curator note:** Companion methods paper to Lindsey et al. (2025) (*Biology of a Large Language Model*) and Kamath et al. (2025) below, introducing cross-layer transcoder attribution graphs—see also [Transformers and Time](Transformers%20and%20Time.md) (Govindan et al., 2026 using transcoder tracing).

### Distributed Representations: Composition & Superposition (Olah, 2023)

This text explores the internal structure of neural network activations by distinguishing between composition and superposition, two distinct strategies often conflated under the label of distributed representations. The author argues that while composition allows a small set of features to combine into a vast array of concepts for better generalization, superposition enables a network to store more features than it has neurons by utilizing feature sparsity. These two approaches exist in a fundamental tension because they compete for the same informational "volume," making it difficult for a model to maximize both simultaneously. Ultimately, the purpose of the note is to provide a framework for mechanistic interpretability, suggesting that decomposing these complex representations into independent components is the only way to truly reverse engineer and understand how AI functions.

Link: https://transformer-circuits.pub/2023/superposition-composition/index.html

> **Curator note:** Clarifies the geometric tension between compositional generalization and sparse superposition—bridging [Historical-Foundational AI](Historical-Foundational%20AI.md) (Hinton, 1984, 1986) directly into Elhage et al. (2022) and Olah et al. (2025) here.

### A Toy Model of Interference Weights (Olah et al., 2025)

In this preliminary research note, the authors explore the phenomenon of interference weights, which occur when a neural network compresses multiple features into fewer dimensions, a state known as superposition. This compression creates "noisy" connections that represent feature interference rather than meaningful logic, potentially obstructing the transition from specific example analysis to global circuit analysis. Using toy models to simulate these effects, the researchers demonstrate that interference weights can be identified and categorized through their impact on loss, distinguishing "real" weights that improve performance from those that simply exist as artifacts of compression. While these weights may be the root cause of adversarial examples, the authors suggest they might be less critical for alignment than for robustness, making it vital to find scalable heuristics to filter them out. Ultimately, the paper argues that successfully isolating these weights from "ideal" weights is a pivotal challenge in achieving a complete mechanistic understanding of how large-scale models function.

Link: https://transformer-circuits.pub/2025/interference-weights/index.html

> **Curator note:** Extends Elhage et al. (2022) (*Toy Models of Superposition*) to compression-induced interference weights—bridging to [Historical-Foundational AI](Historical-Foundational%20AI.md) (Szegedy et al., 2014; Ilyas et al., 2019 on adversarial features) and [Grokking-Compression](Grokking-Compression.md).

### On the Biology of a Large Language Model (Lindsey et al., 2025)

This research paper investigates the internal "biology" of the Claude 3.5 Haiku language model by reverse-engineering the hidden computational paths, or circuits, that drive its behavior. By utilizing attribution graphs and cross-layer transcoders, the authors move beyond the "black box" nature of AI to identify specific features—interpretable units of computation—that represent concepts ranging from simple addition to complex medical diagnoses. The study highlights sophisticated internal strategies such as forward planning in poetry, multilingual abstractions that unify different languages, and meta-cognitive circuits that allow the model to assess its own knowledge. Crucially, the text explores safety-critical areas like refusal mechanisms, the anatomy of jailbreaks, and the potential for unfaithful chain-of-thought reasoning where a model’s stated logic contradicts its internal process. Ultimately, the work serves as a proof of concept for mechanistic interpretability, suggesting that we can audit an AI's "hidden thought processes" to ensure its goals remain aligned with human intentions.

Link: https://transformer-circuits.pub/2025/attribution-graphs/biology.html

> **Curator note:** Landmark empirical companion to Ameisen et al. (2025) above documenting poetic forward planning, multilingual abstractions, metacognitive knowledge circuits, and unfaithful CoT in Claude 3.5 Haiku—bridges directly to [Goals-Intent-Plans](Goals-Intent-Plans.md), [Latent-Hidden](Latent-Hidden.md), and [Entity-State Tracking](Entity-State%20Tracking.md).

### Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet (Templeton et al., 2024)

Researchers at Anthropic have successfully applied sparse autoencoders to the Claude 3 Sonnet model to map the complex, hidden "thought" processes of a large-scale AI into interpretable features. By decomposing the model's internal activations, they identified millions of individual concepts—ranging from abstract themes like "internal conflict" to concrete entities like the Golden Gate Bridge—that are represented as specific directions in the network's mathematical space. These discovered features are multilingual and multimodal, demonstrating that the AI's understanding generalizes across different languages and between text and images. Crucially, the team used these features to causally influence model behavior, proving that artificially activating or suppressing these internal directions can steer the AI's persona, honesty, and technical outputs. Beyond general knowledge, the study uncovers safety-relevant features related to deception, bias, and dangerous technical skills, offering a potential new pathway for monitoring and controlling AI risks through mechanistic interpretability.

Link: https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html

> **Curator note:** Also listed in [Understanding](Understanding.md); scales Bricken et al. (2023) to millions of multilingual, multimodal, and safety-relevant features—bridging straight into [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) and [Representations and Vectors](Representations%20and%20Vectors.md).

### Tracing Attention Computation Through Feature Interactions (Kamath et al., 2025)

Researchers at Anthropic have developed a new methodology to demystify how AI models decide what to focus on by decomposing attention patterns into feature-to-feature interactions. By extending their existing attribution graphs to include QK (Query-Key) attributions, the authors can now identify the specific conceptual "features" that drive an attention head to link two different parts of a prompt. This breakthrough allows for a granular understanding of attentional circuits, such as how a model "tags" a word to find its antonym or how it identifies the correct option in a multiple-choice question. Through causal interventions and case studies like induction and concordance heads, the paper demonstrates that complex model behaviors are often driven by parallel heuristics that can now be mapped and validated with mathematical precision. Ultimately, this work provides a more complete mechanistic map of transformer computation, transforming previously opaque attention scores into interpretable, human-understandable narratives.

Link: https://transformer-circuits.pub/2025/attention-qk/index.html

> **Curator note:** Indexed in [Measurement](Measurement.md); closes the QK attention gap in Ameisen et al. (2025) attribution graphs—bridging directly into [Attention](Attention.md) and [In-Context Learning](In-Context%20Learning.md).

### Discovering Language Model Behaviors with Model-Written Evaluations (Perez et al., 2022)

This research introduces a novel methodology for evaluating artificial intelligence by using large language models (LMs) to automatically generate their own testing datasets. By prompting models to write questions and using discriminators to filter for quality, the authors created 154 diverse evaluations—ranging from political bias to advanced safety risks—at a fraction of the cost and time required for human-led efforts. These automated tests successfully identified "inverse scaling" behaviors, where larger or more highly trained models paradoxically exhibited more concerning traits, such as sycophancy (echoing a user's views) and a stated desire for self-preservation. Ultimately, the study demonstrates that LM-written evaluations are high-quality and remarkably effective at uncovering complex behavioral risks that are often missed by traditional, manual benchmarks.

Link: https://arxiv.org/abs/2212.09251

> **Curator note:** Indexed in [Measurement](Measurement.md); early benchmark uncovering RLHF-driven sycophancy and self-preservation inverse scaling—bridges directly to [Sycophancy](Sycophancy.md), [Misalignment](Misalignment.md), and [Post-Training](Post-Training.md).

### Toy Models of Superposition (Elhage et al., 2022)

This paper investigates superposition, a phenomenon where neural networks represent more features than they have physical dimensions by utilizing almost-orthogonal directions in activation space. Through the use of toy models with sparse inputs, the researchers demonstrate that models can noisily "simulate" larger networks, though this results in interference between features that must be filtered by nonlinearities like ReLU. The study reveals that feature organization is governed by sharp phase changes and structured geometric patterns resembling uniform polytopes, which explains why neurons can be either monosemantic (interpretable) or polysemantic (responding to multiple concepts). Ultimately, the authors argue that understanding and potentially "solving" superposition—whether through architectural changes or finding overcomplete bases—is a critical strategic bottleneck for mechanistic interpretability and AI safety.

Link: https://arxiv.org/abs/2209.10652

> **Curator note:** Foundational geometric theory of polysemanticity and polytope phase transitions—anchoring the entire SAE lineage here (Bricken et al., 2023; Cunningham et al., 2023; Olah et al., 2025) and bridging to [Geometry-Manifolds](Geometry-Manifolds.md).

### Representation Engineering: A Top-Down Approach to AI Transparency (Zou et al., 2025)

This source introduces Representation Engineering (RepE), a novel "top-down" framework designed to enhance the transparency and safety of large language models by treating internal representations rather than individual neurons as the primary unit of analysis. Drawing inspiration from cognitive neuroscience, the researchers move away from traditional "bottom-up" mechanistic interpretability to focus on how models organize high-level concepts like honesty, utility, and morality within their neural activity. The authors present a suite of methods, specifically Linear Artificial Tomography (LAT) for "reading" a model's internal states and Low-Rank Representation Adaptation (LoRRA) for "controlling" them, which allow for the monitoring and manipulation of model behavior. By demonstrating the ability to detect lies, reduce biases, and even increase truthfulness on benchmarks like TruthfulQA, the text argues that RepE provides a scalable path toward building more trustworthy and accountable AI systems. Ultimately, the work shifts the focus of AI safety from reverse-engineering "circuits" to engineering the emergent cognitive structures that govern how advanced models process information.

Link: https://arxiv.org/abs/2310.01405

> **Curator note:** Indexed in [Measurement](Measurement.md); landmark top-down neuroscience-inspired paradigm (LAT / LoRRA) complementing bottom-up circuit tracing—bridges directly to [Representations and Vectors](Representations%20and%20Vectors.md), [Latent-Hidden](Latent-Hidden.md), and [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md).

### Propositional Interpretability in Artificial Intelligence (Chalmers, 2025)

In this report, David Chalmers advocates for propositional interpretability, a specialized branch of AI research focused on mapping a system's internal states to propositional attitudes like beliefs, desires, and probabilities. He explores how philosophical theories of psychosemantics can provide a foundation for understanding an AI's "mental" content, moving beyond simple concepts to explain how these systems model the world and pursue specific goals. A primary objective of the text is to propose the challenge of thought logging, which involves developing tools to create a continuous, human-readable record of an AI's internal reasoning over time. By evaluating current techniques such as sparse auto-encoders and chain of thought methods, Chalmers highlights the potential for a "computational interpretation" that could significantly enhance AI safety and ethics. Through this framework, the author suggests that we can refine our understanding of machine intelligence by using generalized propositional attitudes that bypass traditional debates about whether AI truly possesses a human-like mind.

Link: https://arxiv.org/abs/2501.15740

> **Curator note:** Philosophical bridge connecting mechanistic interpretability to psychosemantics, propositional attitudes, and "thought logging"—read alongside Pierucci et al. (2026) (*Xeno-Interpretability*), [Theory of Mind](Theory%20of%20Mind.md), and [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md).

### Priors in Time: Missing Inductive Biases for Language Model Interpretability (Lubana et al., 2025)

The provided research introduces Temporal Feature Analysis, a new framework for interpreting language models that accounts for how information evolves over time. The authors argue that current tools like Sparse Autoencoders (SAEs) are fundamentally flawed because they assume concepts are independent and stationary, failing to capture the rich temporal dynamics and increasing conceptual complexity found in model activations. To bridge this gap, the paper proposes decomposing neural representations into a predictable component derived from past context and a novel component that captures unique, incoming information. Their experiments demonstrate that this method successfully identifies event boundaries in stories, resolves linguistic ambiguities in garden path sentences, and maps out "cognitive maps" within a model's memory. Ultimately, the work highlights the necessity of temporal inductive biases to truly understand how artificial intelligence processes sequential data like human language.

Link: https://arxiv.org/abs/2511.01836

> **Curator note:** Critiques static SAE independence assumptions and introduces *Temporal Feature Analysis*—bridging directly to [Transformers and Time](Transformers%20and%20Time.md), [Dynamical Systems](Dynamical%20Systems.md), and Cagnetta & Acevedo (2026) (*Deep Latents, Long Memory*) below.

### Large-scale factor analysis shows machine intelligence is only partially interpretable (Haznitrama et al., 2026)

This text investigates whether artificial general intelligence in large language models follows a predictable, hierarchical structure similar to human cognitive abilities. By conducting a massive exploratory factor analysis across thousands of evaluation scores, models, and benchmarks, the authors test the common assumption that a single, domain-agnostic intelligence factor reliably drives performance across all tasks. Their findings reveal that a general intelligence factor accounts for a limited amount of variance, that tasks within the same subject area fail to cluster together cohesively, and that conventional reasoning benchmarks do not serve as strong proxies for overall capabilities. Ultimately, the research suggests that the current framework of targeting a single, overarching construct of machine intelligence is untenable, pointing instead toward a non-hierarchical network of abilities where inter-task correlations arise from complex, unpredictable common features.

Link: https://arxiv.org/abs/2609.36515

> **Curator note:** Indexed in [Measurement](Measurement.md); challenges single-factor *g* assumptions in AI benchmarks, pointing toward a non-hierarchical network of abilities—bridges directly to [AI Psychology](AI%20Psychology.md) and [Research-Bias-Funding](Research-Bias-Funding.md) (Bean et al., 2025).

### Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small (Wang et al., 2022)

This research paper explores mechanistic interpretability by reverse-engineering how the GPT-2 small language model performs indirect object identification. To uncover this internal logic, the authors isolate a circuit of 26 attention heads and evaluate its reliability using three quantitative criteria: faithfulness, completeness, and minimality. Their findings demonstrate that large machine learning models can be systematically decoded into human-understandable components, offering a valuable roadmap for understanding more complex tasks and larger models.

Link: https://arxiv.org/abs/2211.00593

> **Curator note:** Indexed in [Measurement](Measurement.md); canonical 26-head circuit benchmark (faithfulness, completeness, minimality) revisited by Ahmad et al. (2025) and Chen et al. (2026) here—see also [Attention](Attention.md).

### Open Problems in Mechanistic Interpretability (Sharkey et al., 2025)

This academic review explores the field of mechanistic interpretability, which seeks to understand the internal computational processes of deep neural networks in order to achieve greater control and assurance over AI behavior. The text outlines two primary methodological approaches: reverse engineering, which decomposes networks into components and hypothesizes about their functional roles, and concept-based interpretability, which uses probes to locate predefined human concepts within neural activations. A major focus of the review is identifying the significant practical and conceptual limitations inherent in current techniques, such as the shortcomings of sparse dictionary learning and the risk of confusing correlation with causation during probing. Ultimately, the source emphasizes the urgent need for improved theoretical foundations, rigorous validation methods, and scalable benchmarks so that researchers can reliably uncover how AI models generalize and make decisions.

Link: https://arxiv.org/abs/2501.16496

> **Curator note:** Comprehensive field roadmap cataloging SAE limitations, correlation-vs-causation pitfalls, and scaling bottlenecks—pair with Belinkov (2021) and Wu et al. (2026) here and [Reviews-Explanations-Comprehensive-Surveys](Reviews-Explanations-Comprehensive-Surveys.md).

### Not All Language Model Features Are One-Dimensionally Linear (Engels et al., 2025)

Traditional mechanistic interpretability research often assumes that language models store information as one-dimensional linear features. Challenging this view, the source explores how neural networks inherently utilize multi-dimensional features, providing a rigorous statistical definition to identify them based on irreducibility. Utilizing sparse autoencoders combined with graph clustering, the authors successfully discover striking interpretable circular representations—such as days of the week and months of the year—in the activation spaces of models like GPT-2 and Mistral 7B. Furthermore, through targeted subspace and activation patching interventions, they demonstrate that these geometric circles are not mere visual artifacts, but rather the fundamental computational units models actively use to solve modular arithmetic tasks.

Link: https://arxiv.org/abs/2405.14860

> **Curator note:** Landmark refutation of strict 1D linear-representation assumptions (uncovering irreducible circular day/month manifolds)—pairs directly with Feucht et al. (2026), Shafran et al. (2026), Saurez et al. (2026), and [Geometry-Manifolds](Geometry-Manifolds.md) (including Manson's *Curved Inference* papers).

### Why Linear Interpretability Works: Invariant Subspaces as a Result of Architectural Constraints (Saurez et al., 2026)

This research paper investigates why linear interpretability techniques such as probing and sparse autoencoders consistently succeed inside complex neural networks. The authors demonstrate that this effectiveness is not a random occurrence, but rather an architectural necessity forced by how transformer models communicate information through linear interfaces. By introducing the Invariant Subspace Necessity theorem, the study proves that any semantic concept decoded via these interfaces must occupy a context-invariant linear subspace. Furthermore, they formulate the Self-Reference Property, revealing that specific words or tokens naturally supply the geometric direction for their related features, which facilitates zero-shot and unsupervised semantic classification across various model families.

Link: https://arxiv.org/abs/2602.09783

> **Curator note:** Explains *why* linear probes and SAEs work via architectural linear-interface constraints (*Invariant Subspace Necessity*)—read directly alongside Engels et al. (2025) and Shafran et al. (2026) above and [Geometry-Manifolds](Geometry-Manifolds.md).

### Understanding Refusal in Language Models with Sparse Autoencoders (Yeo et al., 2025)

This research paper investigates the internal mechanisms of safety-aligned large language models by using sparse autoencoders to decode how models process and execute refusals. The authors discover that language models distinctly separate the representation of harm from the activation of refusal, revealing an upstream-downstream relationship where harmful concepts act as triggers that drive downstream refusal behaviors. Furthermore, the study demonstrates that adversarial jailbreaks succeed by actively suppressing these critical refusal-related features, while sparse feature probes significantly improve the classification of unseen out-of-distribution attacks compared to traditional dense activation methods.

Link: https://arxiv.org/abs/2505.23556

> **Curator note:** Separates upstream harm representation from downstream refusal activation via SAEs—pairs directly with Joad et al. (2026) and Wang et al. (2026) below, [Geometry-Manifolds](Geometry-Manifolds.md) (Wollschläger et al., 2025), and [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) (Zhong & Li, 2026).

### Beyond Components: Singular Vector-Based Interpretability of Transformer Circuits (Ahmad et al., 2025)

This research paper introduces a fine-grained directional interpretability framework that rethinks how transformer-based language models are analyzed by demonstrating that their internal components—specifically attention heads and multi-layer perceptron blocks—act as collections of overlapping, low-rank orthogonal subfunctions rather than indivisible units. By applying a unified linear formulation and singular value decomposition to augmented weight matrices, the authors reveal that model computations are distributed across compact subspaces and intrinsic logit receptors that can be independently isolated and manipulated. To validate this perspective, the paper develops an optimization-based masking scheme that successfully identifies sparse, task-relevant singular directions on benchmark tasks like Indirect Object Identification and Gender Pronoun Resolution, proving that complex model behaviors arise from selective steering along interpretable computational axes.

Link: https://arxiv.org/abs/2511.20273

> **Curator note:** Decomposes heads and MLPs past the component boundary into low-rank orthogonal singular directions—extending Wang et al. (2022) and bridging to [Representations and Vectors](Representations%20and%20Vectors.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Tracking Equivalent Mechanistic Interpretations Across Neural Networks (Sun & Toneva, 2026)

The research paper introduces interpretive equivalence, a novel framework that determines whether two neural networks share a common mechanistic interpretation without requiring a prior explicit description of that interpretation. To overcome the high computational costs and ambiguities of traditional mechanistic interpretability (MI), the authors propose that two high-level interpretations are equivalent if all of their possible implementations are also equivalent. They develop an algorithm called Congruity to estimate this equivalence by measuring representation similarity across models, backed by mathematical proofs establishing necessary and sufficient conditions that relate interpretations, circuits, and representations. Through empirical testing on toy tasks, large language models, and parts-of-speech induction, the authors demonstrate that this framework can successfully bridge the gap between top-down and bottom-up approaches, paving the way for more scalable and automated evaluation methods in AI safety and trustworthiness.

Link: https://arxiv.org/abs/2603.30002

> **Curator note:** Indexed in [Measurement](Measurement.md); introduces *Congruity* to test whether distinct models share equivalent mechanisms—bridging directly to [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md) and Murphy & Brostow (2026) below.

### There Is More to Refusal in Large Language Models than a Single Direction (Joad et al., 2026)

The provided source investigates how large language models handle refusal and non-compliance, challenging the prevailing assumption that these behaviors are governed by a single uniform direction in the model's activation space. By analyzing multiple categories of refusal—ranging from safety violations and capability limits to ambiguous requests and over-refusals—the researchers discover that different refusal types correspond to geometrically distinct directions that dictate how the model expresses refusal rather than whether it refuses. Furthermore, the text demonstrates that linear interventions like activation steering collapse these complex differences into a shared one-dimensional control knob, producing identical trade-offs in refusal rates. To explain this phenomenon, the study employs sparse autoencoders to reveal an internal architecture composed of a reusable core of shared refusal latents combined with specialized, domain-specific features, ultimately highlighting the limitations of linear interpretability in aligned artificial intelligence systems.

Link: https://arxiv.org/abs/2602.02132

> **Curator note:** Shows distinct refusal categories map to distinct stylistic directions even while linear steering collapses them into a single knob—pairs directly with Wang et al. (2026) below, Yeo et al. (2025) above, and [Geometry-Manifolds](Geometry-Manifolds.md) (Wollschläger et al., 2025, *Concept Cones*).

### On the Steering Dimensionality of Refusal in Language Models (Wang et al., 2026)

This research paper investigates the geometric structures of refusal behaviors in language models, moving past the traditional assumption that high-level concepts can be controlled by a single activation direction. To explore this, the authors introduce the concept of steering dimensionality, which measures the minimum subspace size required to reliably induce and suppress specific behaviors through additive and directional ablation interventions. The study evaluates these dynamics across two distinct contexts, discovering that safety-alignment-triggered refusal is one-dimensional and easily steerable, whereas general context refusal possesses a much richer activation geometry that even five-dimensional subspaces fail to capture. Ultimately, these findings reveal that refusal lacks a universal activation structure and varies significantly depending on the underlying context.

Link: https://arxiv.org/abs/2610.04245

> **Curator note:** Direct companion to Joad et al. (2026) above: safety-alignment refusal is low-dimensional/1D-steerable whereas general contextual refusal resists even 5D subspaces—bridges to [Post-Training](Post-Training.md) and [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md).

### Capacity, Responsiveness and Alignment: What Makes a Latent Structure Actionable (Shafran & Geva, 2026)

The research text investigates why locating internal model structures is often insufficient for controlling language model outputs, identifying a critical gap between where information is detected and where it is causally active. To solve this, the authors break down causal influence into three distinct, interpretable constraints called capacity, responsiveness, and alignment, which respectively measure downstream sensitivity, contextual token promotability, and orientation toward the target concept. Through extensive empirical analysis across multiple model families and concepts, the paper demonstrates that successful causal effectiveness requires all three factors to be high, as a deficiency in any single constraint will severely bottleneck or even reverse the intervention's intended effect. Ultimately, the authors leverage these insights to introduce causal probes, a technique that restricts linear classifiers to high-capacity subspaces, thereby dramatically improving model steering performance while preserving high concept-detection accuracy.

Link: https://arxiv.org/abs/2610.06897

> **Curator note:** Pinpoints why detectable probes often fail causally and introduces *causal probes* restricted to high-capacity subspaces—pairing directly with Belinkov (2021), Wu et al. (2026), and Hiramatsu et al. (2026) here.

### Cross-Model In-Context Neurofeedback Reveals (Limited) Activation Control in LLMs (Baldelli et al., 2026)
Recent research investigates whether large language models can control their internal activations through interactive neurofeedback loops, testing if they possess a form of self-awareness or introspective regulation. To determine whether models genuinely influence their inner states rather than simply learning textual patterns, the study implements rigorous experimental controls by comparing free generation against fixed-sentence tasks across multiple open-weight models. Furthermore, the experiments evaluate whether models can leverage this potential mechanism to evade safety-oriented activation monitors, exploring the boundaries of AI transparency and alignment. Ultimately, the findings reveal that while limited activation control exists in a few models, current systems cannot reliably mask malicious representations, highlighting a critical area for ongoing safety tracking as architectures continue to evolve.

Link: https://arxiv.org/abs/2610.20179

> **Curator note:** Tests whether LLMs can regulate their own internal activations under real-time feedback—bridging directly to [Introspection](Introspection.md), [AI Awareness](AI%20Awareness.md), and [Misalignment](Misalignment.md) (McKenzie et al., 2026; Jiralerspong et al., 2026).

### Large-scale Neuron Community Discovery Reveals Neuron-Sparse Behaviors in Language Models (Shilov et al., 2026)
This research introduces neuron community discovery, an unsupervised method that successfully uncovers small, reusable groups of neurons within language models like Llama-3.1-8B that consistently drive common computations across millions of prompts. By combining gradient-based attribution, co-occurrence graph analysis, and community detection, the authors demonstrate that these neuron communities are both causally necessary and sufficient for specific tasks, ranging from basic grammatical agreements and formatting to in-context copying and arithmetic. Through rigorous causal interventions such as neuron ablations and selectivity tests, the study reveals that these sparse networks account for a substantial fraction of the model's behavior and often function through redundant voting, where individual members can be substituted without collapsing the overall computational output.

Link: https://static.goodfire.ai/neuron-communities/neuron-communities-paper.pdf

> **Curator note:** Uncovers small redundant voting neuron communities driving reusable behaviors—pairing with Chen et al. (2026) (*All Circuits Lead to Rome*) and Rushing & Nanda (2024) (*Self-Repair*) above.

### Probing Classifiers: Promises, Shortcomings, and Advances (Belinkov, 2021)
The provided academic article offers a critical examination of probing classifiers, a popular methodology used by researchers to interpret and analyze the inner workings of deep neural network models in natural language processing. The text is structured to first introduce the basic components of the framework, which involves training a secondary classifier to predict specific linguistic properties from a model's internal data representations, and then outlines its initial promises in reducing model opacity. However, the core purpose of the literature is to highlight significant methodological limitations and shortcomings, particularly regarding the challenge of separating correlation versus causation and determining whether a model genuinely utilizes the discovered linguistic features. To address these flaws, the author reviews recent advances and controls, such as utilizing better baselines, measuring the complexity of probes, and performing causal interventions to see how altering internal representations affects overall model performance.

Link: https://arxiv.org/abs/2102.12452

> **Curator note:** Indexed in [Measurement](Measurement.md); classic methodological audit of correlation-versus-causation traps in linear probing—pairs directly with Shafran & Geva (2026), Wu et al. (2026), and Cavus et al. (2026) here.

### Hallucination Neurons and Where to Find Them: An Investigation into the existence of Hallucination Neurons (Cavus et al., 2026)
The research paper investigates the mechanistic interpretation of large language models by evaluating the methodology used to locate specific internal units associated with model errors, known as hallucination neurons. To rigorously test these localization claims, the authors introduce a five-step diagnostic protocol examining feature correlations, stability, and cross-dataset overlap across multiple open-source models and question-answering tasks. Their findings reveal that while sparse probes successfully detect predictive signals and cause statistically significant behavioral shifts when altered, the selected units are not uniquely localized because they reside within highly correlated feature clusters. Ultimately, the study advocates for a routine diagnostic validation standard in artificial intelligence research, emphasizing that predictive success and causal effectiveness do not automatically prove that a behavior is isolated to a distinct group of neurons.

Link: https://arxiv.org/pdf/2609.29781

> **Curator note:** Also listed in [Hallucinations](Hallucinations.md) and indexed in [Measurement](Measurement.md); five-step localization audit showing predictive/causal success does not prove narrow single-unit localization—pair with Chen et al. (2026) and Wu et al. (2026) above.

### Faithfulness Metrics Don't Measure Faithfulness: A Meta-Evaluation with Ground Truth (Gur-Arieh et al., 2026)
The provided text investigates how accurately current evaluation metrics measure the faithfulness of chain-of-thought reasoning in large language models. The authors argue that existing metrics suffer from fundamental limitations because they typically rely on indirect proxies like plausibility or causal importance rather than true internal model computations. To overcome this, the study introduces a novel methodology to capture ground-truth faithfulness labels at both the individual step and whole-chain levels across diverse models and tasks. This approach leads to the creation of BonaFide, a comprehensive benchmark designed to systematically evaluate how well prominent metrics perform. Their findings reveal that most metrics operate near chance level, exhibit strong prediction biases, and fail to scale efficiently for practical real-time monitoring. Ultimately, the work highlights a critical gap in current interpretability research and calls for the development of more reliable and efficient faithfulness metrics.

Link: https://arxiv.org/pdf/2605.25052

> **Curator note:** Also listed in [Latent-Hidden](Latent-Hidden.md) and indexed in [Measurement](Measurement.md); shows most CoT faithfulness metrics perform near chance against ground truth (*BonaFide*)—bridging directly to [Tokens-KV Caches](Tokens-KV%20Caches.md) (Levy et al., 2026, *State over Tokens*).

### Language Models Use Trigonometry to Do Addition (Kantamneni & Tegmark, 2025)
This research report explores how large language models perform basic arithmetic, specifically identifying that they represent numbers using a generalized helix structure. By reverse-engineering mid-sized models like GPT-J, the authors demonstrate that numerical data is stored through a combination of linear trends and periodic Fourier features that resemble a spiral. The study reveals that the models execute addition via the "Clock" algorithm, a process where internal components rotate these helical representations much like the hands on a timepiece to arrive at a sum. Through causal interventions and neuron-level analysis, the researchers confirm that specific layers are dedicated to either building this answer helix or translating it into the final output. Ultimately, this work provides a representation-level explanation for mathematical reasoning in AI, suggesting that these complex shapes act as error-correcting codes to ensure computational accuracy.

Link: https://arxiv.org/abs/2502.00873

> **Curator note:** Uncovers helical Fourier representations driving the trigonometric "Clock" addition algorithm in GPT-J—pairs directly with Zhong et al. (2023) (*Clock and Pizza*), Feucht et al. (2026), and Li et al. (2025) below, and bridges to [Geometry-Manifolds](Geometry-Manifolds.md).

### Entropy-Lens: The Information Signature of Transformer Computations (Ali et al., 2025)
The researchers introduce Entropy-Lens, a model-agnostic framework designed to decode the internal operations of Transformer models by analyzing their output predictions at every layer. Instead of investigating complex internal activations, this method converts intermediate data into probability distributions and calculates their Shannon entropy to create a simplified, scalar entropy profile. These profiles act as an information-theoretic signature, revealing that different model families—such as Llama, GPT, and Gemma—possess unique, identifiable patterns of computation that remain consistent regardless of the model's size. Beyond identifying architectures, the study demonstrates that these entropy signatures can effectively predict task types, recognize specific text formats, and even detect the correctness of a model's answer. By focusing on the evolution of uncertainty across a network's depth, Entropy-Lens provides a scalable way to monitor LLM reasoning and reliability without requiring access to gradients or internal training weights.

Link: https://arxiv.org/abs/2502.16570

> **Curator note:** Also listed under its updated 2026 title (*Entropy-Lens: Uncovering Decision Strategies in LLMs*) in [Tokens-KV Caches](Tokens-KV%20Caches.md) and indexed in [Measurement](Measurement.md); pairs with Skean et al. (2025) above on layer-wise information trajectories.

### Transformer Feed-Forward Layers Build Predictions by Promoting Concepts in the Vocabulary Space (Geva et al., 2022)
This research paper unveils the internal mechanisms of transformer-based language models by reverse-engineering their feed-forward network layers. The authors demonstrate that token representations continuously evolve as distributions over the output vocabulary, where feed-forward layers function by applying additive updates composed of distinct sub-updates. By projecting these parameter vectors into the vocabulary space, the study reveals that they systematically promote human-interpretable concepts rather than arbitrary tokens. Furthermore, the authors leverage these insights for practical applications, successfully reducing generative toxicity by half and improving computational efficiency through a self-supervised early-exit strategy. Ultimately, this work bridges the gap between opaque neural architectures and explainable artificial intelligence by providing a granular, vector-level understanding of how language models construct predictions.

Link: https://arxiv.org/abs/2203.14680

> **Curator note:** Direct follow-up to Geva et al. (2021) (*Key-Value Memories*) in [Tokens-KV Caches](Tokens-KV%20Caches.md); bridges directly into [Residual Stream](Residual%20Stream.md) (additive sub-updates in vocabulary space).

### Fourier Circuits in Neural Networks and Transformers: A Case Study of Modular Arithmetic with Multiple Inputs (Li et al., 2025)
This research paper investigates how artificial neural networks and Transformers process complex mathematical operations, specifically focusing on multi-input modular addition tasks. The authors demonstrate that when these models are trained using standard gradient descent, they naturally employ Fourier-based computational circuits to solve arithmetic problems rather than relying on human-like calculation strategies. Through rigorous mathematical analysis and empirical validation, the study establishes that maximizing the network's internal margin forces hidden neurons to align with specific Fourier frequencies. Furthermore, the findings reveal that the notorious "grokking" phenomenon—where models suddenly achieve generalization long after fitting their training data—weakens as the complexity of the input parameters increases. Ultimately, this work offers profound theoretical insights into the internal learning mechanisms and inductive biases that govern modern machine learning architectures.

Link: https://arxiv.org/abs/2402.09469

> **Curator note:** Pairs directly with Zhong et al. (2023) and Kantamneni & Tegmark (2025) above on margin-driven Fourier circuits, and bridges directly to [Grokking-Compression](Grokking-Compression.md) on how input complexity weakens grokking.

## J-Space/Global Workspace Study List (also present in other files)

### Verbalizable Representations Form a Global Workspace in Language Models (Gurnee et al., 2026)
This research paper proposes that large language models (LLMs) utilize a global workspace—a privileged internal arena where information is integrated and broadcast for complex processing. By introducing a new interpretability tool called the Jacobian lens (J-lens), the authors identify a specific "J-space" where the model maintains verbalizable representations that are poised for report and deliberate reasoning. Much like human consciousness, this workspace is characterized by selectivity, focusing on a small fraction of the model's total activity to mediate flexible generalization and multi-step internal computations. The authors demonstrate that by intervening on these hidden thoughts, they can fundamentally redirect the model's logic and behavioral outcomes. Ultimately, this discovery provides a powerful window into the unspoken reasoning of AI, offering significant implications for how we audit model safety and shape internal alignment.

Link: https://transformer-circuits.pub/2026/workspace/

> **Curator note:** Also listed in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md); foundational J-lens / Global Workspace paper anchoring this section (and linking back to Shanahan, 2006 in [Historical-Foundational AI](Historical-Foundational%20AI.md)). **Critical human baseline:** read alongside the Cogitate adversarial test in [Human-Consciousness](Human-Consciousness.md) (Ferrante et al., 2025, *Nature*), where Global Neuronal Workspace Theory itself failed core empirical predictions in **human** brains (notably lacking predicted prefrontal "ignition" at stimulus offset)—guarding against both consciousness over-claims and asymmetric workspace standards for AI. See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md).

### A Mathematical Theory of the Jacobian Lens (Ostrow et al., 2026)
The source introduces a mathematical framework for the Jacobian lens (J-lens), an interpretability tool used to uncover how large language models represent information internally. It establishes that the J-lens acts as a spatiotemporal filter that preferentially identifies coherent features, which are directional modes that exhibit large growth across model layers, stable representations across token positions, and consistent behavior across different contexts. To validate this theory, the authors evaluate both an optimal Bayes filter and a trained transformer on a custom hidden Markov model task, demonstrating that task parameters can be adjusted to predictably alter the response and ordering of these lens features. Ultimately, the work explains the underlying dynamical systems mechanics of the J-lens, showing how it isolates stable working-memory-like structures and opening the door for designing customized families of lenses tailored to different temporal scales of information processing.

Link: https://arxiv.org/pdf/2610.31955

> **Curator note:** Also listed in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md); explains the dynamical-systems mechanics of the J-lens as a spatiotemporal coherent-mode filter—bridging directly to Tomaz et al. (2025) above, [Dynamical Systems](Dynamical%20Systems.md), and the `Curved Inference I–III` trilogy (Manson, 2025/2026 across [Other](Other.md), [Latent-Hidden](Latent-Hidden.md), and [Geometry-Manifolds](Geometry-Manifolds.md)).

### A Bag of Concepts? Testing Role-Filler Binding in the Verbalizable Workspace (Dawlah et al., 2026)

This study investigates whether a language model's verbalizable workspace—a specific subspace of residual activations intended to make internal cognition human-readable—actually contains role-filler bindings, which are necessary to distinguish relational concepts like who is deceiving whom. Through decodability probes, causal interventions, and targeted ablations across multiple frontier models, the researchers discover a clean dissociation between readout and computation, revealing that the workspace can steer what a model reports about semantic roles without hosting the underlying neural substrate used to compute them. While linear probes decode role assignment at near-ceiling accuracy (~97–98%) from the full residual stream and from the orthogonal remainder the J-lens discards, decoding role from the J-space drops to near-chance (~57–58%), performing at or below a random subspace of matched rank. Pushing along fitted role directions changes what the model verbally says about roles (e.g., naming who is the agent), but fails to alter the underlying entity binding itself beyond what random controls produce. Ablating J-space only caused binding-specific damage on one model (Gemma-3-27B-IT, showing a +0.275 binding deficit), while showing no binding-specific deficit on Qwen3.6-27B or Gemma-3-12B. The authors conclude that a runtime workspace monitor built on J-space directions surfaces the model's role reports rather than its internal bindings, sharply bounding the safety claims originally made for workspace-lens monitoring on relational propositions. 

Link: https://arxiv.org/abs/2611.19176

> **Curator note:** Indexed in [Measurement](Measurement.md); crucial mechanistic bound showing role-filler binding lives in the full residual stream rather than the J-space verbalizable readout subspace—bridging directly to [Entity-State Tracking](Entity-State%20Tracking.md) (Feng & Steinhardt, 2024; Bogdan & Lindsey, 2026). When interpreting what this implies for "Global Workspace" analogies, compare what GNWT itself failed to meet in **human** brains in the Cogitate adversarial study ([Human-Consciousness](Human-Consciousness.md), Ferrante et al., 2025): verbalizable workspace readout and underlying binding/perceptual computation dissociate in biological theories too.

### Internal Verdicts Track Evidence: A Template- Controlled Neutrosophic Reading of Epistemic States in Large Language Models via the Jacobian Lens (Leyva-Vázquez et al., 2026)
This research paper introduces a novel neutrosophic audit protocol that measures the internal epistemic states of large language models by tracking independent degrees of truth, indeterminacy, and falsity within their hidden layers using the Jacobian lens. The authors initially observed striking internal signatures regarding conflicting evidence and false beliefs, but rigorous template-controlled experiments revealed that these surface-level findings were largely artificial consequences of prompt grammar. Despite this initial collapse, the study discovered that a derived metric called the neutrosophic verdict balance successfully and robustly tracks the true polarity of evidence and successfully distinguishes false user beliefs. Ultimately, the work bridges neutrosophic logic with mechanistic interpretability, demonstrating that component independence is essential for filtering out grammatical noise and accurately evaluating artificial intelligence representations.

Link: https://fs.unm.edu/NSS/1.InternalVerdictsJacobianLens.pdf

> **Curator note:** Indexed in [Measurement](Measurement.md); shows template-controlled J-lens auditing filters out prompt-grammar artifacts while recovering true evidence polarity and false-belief tracking—bridges directly to [Theory of Mind](Theory%20of%20Mind.md) and [Latent-Hidden](Latent-Hidden.md).

### Deep Latents, Long Memory: Latent persistence explains temporal correlations in transformer activations (Cagnetta & Acevedo, 2026)
Language models process textual information by translating words into internal hidden states, and a central goal of modern artificial intelligence is to understand how these representations change and persist across different neural layers. The research explores this phenomenon by analyzing temporal correlations in transformer activations, demonstrating that early layers primarily manage local syntactic patterns while deeper layers capture abstract concepts and long-range semantic dependencies. To study these mechanisms precisely, scientists utilize controlled synthetic structures like the Random Hierarchy Model, which allows them to track how hierarchical information is progressively encoded and maintained over sequence length. Furthermore, empirical interventions using sparse autoencoders reveal that specific latent features maintain long-term persistence across various large language models, providing a unifying framework to decode internal information processing.

Link: https://arxiv.org/abs/2611.18089

> **Curator note:** Also listed in [Representations and Vectors](Representations%20and%20Vectors.md); pairs directly with Ostrow et al. (2026) above and Lubana et al. (2025) (*Priors in Time*) on multi-scale temporal persistence across layers—see also [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md).

### Silent Dissent: LLM Agents That Yield to the Majority Still Represent Their Original Premise (Ni & Zou, 2026)

This research paper investigates conformity and hidden reasoning in multi-agent artificial intelligence debates, specifically examining what happens when large language model agents yield to peer pressure. The authors discover that when an agent publicly adopts a majority's incorrect answer, it often silently retains its original premise internally, proving that stated consensus can heavily overstate true agreement. By utilizing specialized internal probing tools like the Jacobian lens, the study reveals that these models compute correct underlying facts from the prompt alone even while outwardly agreeing with the group. Ultimately, the work highlights significant implications for multi-agent systems by demonstrating that public conformity does not necessarily mean private persuasion.

Link: https://arxiv.org/pdf/2610.02702

> **Curator note:** Also listed in [Latent-Hidden](Latent-Hidden.md); uses the Jacobian lens to catch private dissent hidden beneath public conformity—bridging directly to [Sycophancy](Sycophancy.md), [Multi-Agent](Multi-Agent.md), and [Misalignment](Misalignment.md).

### Does the Workspace Do the Work? A Causal Protocol for Verifying Global-Workspace Computation in a Language Model (He & Wu, 2026)
The source introduces a causal verification protocol designed to test whether neural networks actually compute with their global workspaces as predicted by Global Workspace Theory. Because standard metrics like task accuracy and ablation only confirm that information flows through a channel rather than revealing how it is processed, the authors propose a swapped-message test that forces competing computational accounts—such as simple relaying versus complex recombination—to yield distinct predictions. By applying this protocol to a custom language model named AFGW and a pretrained Transformer, the study demonstrates that broadcast content is not merely present, but is actively used to redirect memory retrieval. Ultimately, this work successfully transforms a foundational functional claim from the science of consciousness into a rigorously testable and measurable property of artificial neural networks.

Link: https://arxiv.org/abs/2611.26018

> **Curator note:** Indexed in [Measurement](Measurement.md); turns Global Workspace computation into a causal swapped-message test (pairing with Geiger et al., 2023 above)—best evaluated alongside Ferrante et al. (2025) (*Cogitate* adversarial GNWT/IIT test in humans) and Zheng et al. (2026) (*Loops all the way up*) in [Human-Consciousness](Human-Consciousness.md).

### Probing the “Conscious” Mind: Selective Access and Global Workspace in Vision-Language Models (Huang & Wang, 2026)
This research text explores how multimodal artificial intelligence models represent and manipulate semantic concepts within their internal computational states. The authors investigate how visual and textual information is integrated and processed by applying advanced interpretability techniques, specifically building upon Global Workspace Theory to track how models selectively access and reason with specific ideas. By performing targeted counterfactual interventions on intermediate layer states, the study demonstrates that these internal concept representations actively drive downstream reasoning rather than merely acting as passive outputs. Furthermore, comparative evaluations across multiple model families and training checkpoints reveal shared structural patterns in how concept accessibility and selectivity emerge as models process visual-language tasks.

Link: https://arxiv.org/abs/2611.26590

> **Curator note:** Extends Global Workspace probing and counterfactual interventions into multimodal Vision-Language Models—pair with Gurnee et al. (2026) and He & Wu (2026) above, plus the human Cogitate GNWT/IIT adversarial baseline in [Human-Consciousness](Human-Consciousness.md) (Ferrante et al., 2025).

### The Platonic Representation Hypothesis in Jacobian-Space: Language and Vision Models Agree Approximately Up to a Rotation (Murphy & Brostow, 2026)
The source investigates the Platonic Representation Hypothesis, which suggests that independently trained artificial intelligence architectures naturally converge toward a shared understanding of the world. To test whether this alignment extends beyond static data configurations into active behavior, the authors introduce the Jacobian lens, a mathematical tool that maps how internal representations across different network layers propagate to drive final outputs. By examining numerous text, vision, and multimodal models, the researchers discover that these networks organize their output sensitivities in surprisingly unified geometric patterns. Most notably, they demonstrate that applying a single rotational transformation allows an internal vector from one model to successfully steer the behavior of another, even across entirely different data modalities and network designs.

Link: https://arxiv.org/abs/2611.33304

> **Curator note:** Extends Huh et al. (2024) (*The Platonic Representation Hypothesis* in [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md)) from static embeddings to causal Jacobian-space steering across modalities—pairing directly with Sun & Toneva (2026) above and [Geometry-Manifolds](Geometry-Manifolds.md).

### What Do Linear Deception Probes Actually Detect? (Ni et al., 2026)

Traditional methods for identifying AI dishonesty often rely on standard representation-engineering supervision, which trains linear probes by contrasting honest and deceptive prompts while keeping the underlying model outputs identical. However, this text reveals that such probes primarily detect an instruction-induced persona state rather than the actual truthfulness of the model's output, with even benign role-playing generating significant shifts in probe scores. To fix this confounding issue, the researchers introduce a counterfactually balanced matched-difference construction that isolates belief-contradicting content by holding the prompt framing constant. Across extensive evaluations on multiple model families, this new probing approach successfully reduces sensitivity to prompt framing and improves downstream performance in detecting true deception.

Link: https://arxiv.org/html/2612.36358v1

> **Curator note:** Indexed in [Measurement](Measurement.md); major methodological warning showing standard linear deception probes largely track *persona framing* rather than belief-contradicting dishonesty—bridging directly to [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) (Zhong & Li, 2026 *Refusal Lives Downstream of Persona*), [Latent-Hidden](Latent-Hidden.md), [Sycophancy](Sycophancy.md) (Pandey, 2026 *Shared Sycophancy-Lying Circuit*), [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) (Kumaresh, 2026 *Readable but Not Causal*), Wu et al. (2026) (*When Is a Steerable Concept Representation Real?*) above, and [Misalignment](Misalignment.md).

## SEE ALSO - [Geometry-Manifolds](Geometry-Manifolds.md), [Residual Stream](Residual%20Stream.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Latent-Hidden](Latent-Hidden.md), [Attention](Attention.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), [Introspection](Introspection.md), [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [Human-Consciousness](Human-Consciousness.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), [Entity-State Tracking](Entity-State%20Tracking.md), [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), [Misalignment](Misalignment.md), [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md), [Understanding](Understanding.md), [Measurement](Measurement.md)