# Attention Mechanisms/Self-Attention

> **In this file:** The attention mechanism inside transformer models: its mathematics, geometry, dynamics, positional encodings, and what attention weights do and do not explain. AI only. Human attention is in [Emotion-Valence-Attention](Emotion-Valence-Attention.md); attention sinks are in [Dynamical Systems](Dynamical%20Systems.md).


### Approximation of relation functions and attention mechanisms (Altabaa & Lafferty, 2024)

This paper investigates the computational capacity of neural networks to represent relation functions through the mathematical framework of inner products. The authors demonstrate that neural networks act as universal approximators for these functions, proving that a symmetric relation can be modeled by a single multi-layer perceptron (MLP) identifying with reproducing kernel Hilbert spaces, while asymmetric relations require two distinct MLPs corresponding to reproducing kernel Banach spaces. To quantify this representational power, the text provides specific bounds on the number of neurons required to achieve a desired accuracy based on the complexity and smoothness of the relation. Finally, these theoretical findings are applied to Transformer architectures, showing that the attention mechanism can effectively approximate any selection process defined by a preference relation or preorder.

Link: https://arxiv.org/abs/2402.08856

### Attention's forward pass and Frank-Wolfe (Alcalde et al., 2026)

This research analyzes the mathematical behavior of self-attention, the core engine of Transformer models, by examining its dynamics as the "temperature" parameter approaches zero. The authors demonstrate that in this hardmax limit, the process of updating token embeddings is equivalent to a Frank-Wolfe optimization step, a classic algorithm used to minimize functions over convex sets. By framing attention through this geometric lens, the paper proves that tokens effectively partition themselves into a Voronoi diagram, where each particle moves in a straight line toward the nearest "vertex" or extreme point of the data. The study further establishes the property of dynamic metastability, showing that even at normal operating temperatures, tokens quickly reach these vertex-near configurations and remain there for an exponentially long duration before eventually collapsing. Ultimately, this work suggests that the high computational cost of attention might be reduced by focusing only on the structural extremes of the token cloud rather than every pairwise interaction.

Link: https://arxiv.org/abs/2508.09628

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Putting Transformer Theories to the Test (Altabaa et al., 2026)
The provided text investigates how well seven different theoretical frameworks explain the actual capabilities and limitations of transformer neural networks. By mapping these theories against a common suite of computational tasks—such as arithmetic, graph navigation, and symbol retrieval—the authors evaluate their predictive power through both mathematical analysis and empirical testing using small transformers and large language models. The central finding is that no single theory fully captures transformer behavior, revealing that current models of computation often rely on overly restrictive assumptions, such as hard attention or unbounded local processing. Ultimately, the work demonstrates that true transformer success is governed by a complex interplay between soft and content-dependent attention, learnability, and positional inductive biases, providing a roadmap for developing a unified and accurate theory of neural network architecture.

Link: https://arxiv.org/abs/2610.32104

### Language Models Can Control Their Own Attention (Ho et al., 2026)

Language models spend most of their attention on a small fraction of context, yet they read the entire KV cache to find the few tokens that matter. If the user asks about a previous detail in a 1M-token conversation, global attention layers must scan the full context to generate each token of the reply. A prominent approach mitigates this cost by pre-selecting relevant tokens via lightweight proxy scores, but this extrinsic scoring still incurs O(N) per step. We take an intrinsic approach motivated by the simple question: wouldn't the model already know which parts of the context are relevant? To this end, we introduce Declarative Attention (DA), a protocol that elicits the model to declare where it needs to attend within its chain-of-thought, partitioning generation into three modes: `<global>` (full context), `<focus>` (a specific region), and `<local>` (recent output only). The inference engine parses these declarations like tool calls and skips most of the KV cache read. Under zero-shot evaluation across 15 long-context tasks, DA on off-the-shelf models (Gemma-4-31B, Qwen-3.6-27B) significantly reduces total attended tokens during decoding (52.0%, 31.1%) with modest accuracy drops (1.27pp, 2.75pp) that shrink with model scale. DA unlocks a new axis of sparse attention, with further potential under training-based methods that future work can explore.

Link: https://arxiv.org/abs/2609.02737

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md) and [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md) (intrinsic metacognitive control over attention allocation).

### Contribution Weights: A Geometrical Analysis of Self-Attention Transformers (Cunningham & Cirone, 2026)

This research paper introduces contribution weights, a new metric designed to measure how much a token actually influences a Large Language Model's output by looking beyond simple attention scores. The authors argue that traditional attention analysis is flawed because it ignores value geometry, which includes the size of vector representations and how they align or interfere with one another. By applying this geometric lens, the study reveals that attention sinks—early tokens that receive massive attention—actually act as active information suppressors rather than passive placeholders, helping to stabilize the model by cancelling out "noisy" data. Ultimately, the paper demonstrates that contribution weights are a more faithful measure of token importance than existing methods, providing a clearer and more accurate map of how information flows through a transformer.

Link: https://arxiv.org/abs/2606.07604

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) (attention sinks and massive activations) and [Interpretability](Interpretability.md).

### From Attention to Activation: Unravelling the Enigmas of Large Language Models (Kaul et al., 2024) 

This paper investigates two disruptive anomalies in auto-regressive Transformers: the dominance of the first token in attention heads and the emergence of large outlier activations in hidden states. The researchers demonstrate that these phenomena are technically unrelated, identifying the softmax function combined with causal masking as the root of attention bias, while adaptive optimizers like Adam generate the activation outliers. To solve these issues, the authors introduce softmax-1, a reformulated attention function, and OrthoAdam, a novel optimizer that utilizes orthogonal matrices to stabilize gradient updates. Implementing these methods significantly reduces activation kurtosis and attention imbalance without sacrificing model performance. Ultimately, these corrections allow large language models to undergo efficient quantization using basic algorithms, overcoming a major practical barrier in deploying powerful AI models on limited hardware.

Link: https://arxiv.org/abs/2410.17174

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) (attention sinks and massive activations) and [Interpretability](Interpretability.md).

### A phase transition between positional and semantic learning in a solvable model of dotproduct attention (Cui et al., 2025)

This paper introduces a solvable mathematical model to theoretically investigate how self-attention layers in language models choose between different learning strategies. The researchers identify a sharp phase transition in the model’s behavior, where the system abruptly shifts from a positional mechanism—attending to data based on its location—to a semantic mechanism based on the data's actual meaning. By analyzing the high-dimensional limit where data dimensions and sample sizes grow proportionally, the authors provide a closed-form characterization of the training landscape and test error. Their findings reveal that while positional learning dominates when data is scarce, the semantic mechanism emerges once a specific threshold of sample complexity is reached, allowing the attention architecture to finally outperform simpler linear baselines.

Link: https://doi.org/10.1088/1742-5468/ade137

### Clustered Attractor Manifolds and Dynamical Condensation in Self-Attention (Gao et al., 2026)

This research explores the feedback loop between token representations and the attention matrix in Transformer architectures, framing it as a dynamical system that naturally evolves toward clustered attractor manifolds. In the high-dimensional limit where model width scales with the number of tokens, the authors identify the overlap gap—the relative similarity between tokens—as the primary mechanism that suppresses noise and stabilizes specific geometric structures. These stable states range from macroscopic clusters, where large groups of tokens align to produce diffuse attention, to extensive fragmentation, where tokens split into many tiny, specialized groups characterized by attention condensation. A central finding is the dynamical condensation transition, where an initially random cloud of data points will spontaneously "nucleate" into clusters once the attention sharpness ($\beta$) exceeds a specific threshold. Below this threshold, the system tends toward rank collapse and uniformity, but above it, the nonlinear feedback of the softmax operation amplifies small fluctuations into permanent, self-reinforcing structures. The authors demonstrate that these clustered configurations are locally stable and resistant to perturbations, though they may undergo noise-induced fragmentation or slow, finite-size coarsening over time. Ultimately, the work provides a statistical-mechanical map of how transformers organize information, distinguishing between the growth of a global collective mode and the emergence of microscopic specialized routing.

Link: https://arxiv.org/pdf/2608.08922

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Dynamic metastability in the self-attention model (Geshkovski et al., 2024)

This paper investigates the dynamic metastability of the self-attention model, a mathematical framework that mimics the signal propagation within Transformer architectures. The authors prove that while particles (representing data tokens) eventually merge into a single cluster in infinite time, they remain trapped in a stable, multi-cluster configuration for an exponentially long duration. By interpreting these dynamics as a gradient flow, the study connects the observed slow motion of particles to an energetic landscape where the system reaches a plateau of stability before suddenly accelerating toward a global maximum. This behavior is formally described using a staircase energy profile, which mirrors the incremental learning and saddle-to-saddle dynamics often observed during the training of deep neural networks. Ultimately, the work provides a rigorous explanation for why Transformers can maintain diverse data representations despite an underlying mathematical tendency toward rank-collapse.

Link: https://arxiv.org/pdf/2410.06833

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Analysis of mean-field models arising from self-attention dynamics in transformer architectures with layer normalization (Burger et al., 2025)

This paper provides a rigorous mathematical analysis of transformer architectures by interpreting self-attention mechanisms as interacting particle systems. By applying a continuous-time limit and layer normalization, the authors describe the movement of data tokens as a gradient flow of an interaction energy on the unit sphere. This framework allows for a detailed study of stationary points and the conditions under which tokens either form distinct clusters or distribute themselves uniformly. The text characterizes energy optimizers based on the eigenvalues of the interaction matrix, proving that Dirac measures concentrated on specific eigenvectors often serve as the stable long-term states of the system.

Link: https://arxiv.org/abs/2501.03096

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Beyond Position: the emergence of wavelet-like properties in Transformers (Ruscio, 2025)

This research paper investigates how Transformer models using Rotary Position Embeddings (RoPE) spontaneously organize their attention heads to function like wavelet transforms. Despite theoretical limitations in RoPE that create a trade-off between positional precision and frequency resolution, the authors demonstrate that models naturally evolve into multi-resolution processors to efficiently package information. By analyzing various model scales and training stages, the study reveals that attention heads specialize into distinct frequency bands to handle both local syntax and global semantics, a behavior that adheres to the fundamental uncertainty principle. Ultimately, this emergent wavelet-like behavior explains the practical success of modern architectures and suggests new pathways for optimizing and interpreting neural networks through a signal processing lens.

Link: https://arxiv.org/pdf/2410.18067

> **Curator note:** See also [Rhythm-Oscillations](Rhythm-Oscillations.md) and [Tokens-KV Caches](Tokens-KV%20Caches.md) (RoPE frequency bands).

### Through the Bottleneck: How Multi-head Latent Attention Separates Content from Position in Language Models (Satasiya et al., 2026)

This research report provides a mechanistic interpretability study of Multi-head Latent Attention (MLA), a memory-efficient architecture used in modern large language models like DeepSeek-V2. By analyzing a 114M-parameter model, the authors demonstrate that the system’s low-rank bottleneck acts as a filter that preserves pure content and entity identity while almost entirely discarding positional data. The study further reveals that MLA's unique structure causes critical components, such as induction heads, to cluster within a single layer rather than spreading across the network as they do in traditional models. Ultimately, the paper identifies Layer 15 as a "semantic hub" where information processing is most intense, suggesting that future AI designs could be optimized through heterogeneous rank allocation to better match how different layers utilize compressed data.

Link: https://arxiv.org/abs/2607.23054

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md) and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Critical attention scaling in long-context transformers (Chen et al., 2026)

This scientific paper investigates the phenomenon of rank-collapse in long-context transformers, where attention scores tend to become uniform as the sequence length increases, causing token representations to lose their distinctiveness. The researchers identify a phase transition in attention dynamics governed by the scaling factor $\beta_n$, which is used to rescale attention scores to maintain model performance across varying context lengths. Their central finding provides a rigorous theoretical justification for critical attention scaling, proving that a factor of $\beta_n \asymp \log n$ effectively separates a subcritical regime of excessive clustering from a supercritical regime where tokens fail to interact. By establishing this logarithmic law, the authors explain why popular empirical methods like YaRN and Qwen succeed in maintaining content-adaptive, sparse attention even as contexts scale to extreme lengths. Furthermore, the study demonstrates that this scaling is essential not only for the forward pass but also for the stability of gradients during backpropagation, preventing the vanishing of information during training.

Link: https://arxiv.org/abs/2510.05554

### Attention is not Explanation (Jain & Wallace, 2019)

This research challenges the widespread assumption that attention weights in Natural Language Processing models provide a faithful explanation for why a specific prediction was made. Through extensive experiments, the authors demonstrate that attention distributions often correlate weakly and inconsistently with traditional feature importance metrics, such as gradient-based analysis or feature erasure. Crucially, the study reveals that one can frequently find adversarial attention distributions—entirely different heatmaps that highlight unrelated words—which nonetheless produce the same model output. These findings suggest that while attention improves performance, it does not offer true transparency, and researchers should be cautious about using it to justify a model's internal reasoning.

Link: https://aclanthology.org/N19-1357/

> **Curator note:** See also [Interpretability](Interpretability.md).

### The emergence of clusters in self-attention dynamics (Geshkovski et al., 2023)

By framing Transformers as interacting particle systems, this research provides a mathematical foundation for the geometric structure of learned representations through the lens of continuous-time dynamics. The authors demonstrate that as tokens evolve through layers, they naturally gravitate into clusters toward specific limiting objects, such as the vertices of a convex polytope or a set of parallel hyperplanes. This behavior is driven by the spectral properties of the value matrix, confirming that the self-attention mechanism inherently produces a low-rank structure where a few "leader" tokens capture the majority of the system's attention. Ultimately, the paper bridges the gap between empirical observations and rigorous theory, proving that the emergence of these context-aware clusters is a fundamental mathematical property of the Transformer architecture.

Link: https://arxiv.org/abs/2305.05465

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Gradient Dynamics of Attention: How Cross-Entropy Sculpts Bayesian Manifolds (Agarwal et al., 2025)

This research investigates how the training process of transformers naturally creates the internal structures required for probabilistic reasoning. By analyzing first-order gradients, the authors reveal an advantage-based routing law where attention shifts toward data that better reduces prediction error, coupled with responsibility-weighted updates that transform value vectors into specialized prototypes. These dual mechanisms create a positive feedback loop that mirrors the Expectation-Maximization (EM) algorithm, allowing the model to organize information into efficient geometric shapes. Ultimately, the paper demonstrates that simple cross-entropy training is the driving force that sculpts the Bayesian manifolds necessary for models to perform sophisticated in-context inference.

Link: https://arxiv.org/abs/2512.22473

> **Curator note:** Paper II of the *Bayesian Attention Trilogy* (pairs with *The Bayesian Geometry of Transformer Attention*, Agarwal et al., 2026 below). See also [Geometry-Manifolds](Geometry-Manifolds.md), [In-Context Learning](In-Context%20Learning.md), and [Residual Stream](Residual%20Stream.md).

### Exploring Attention Attractors in Large Language Models (Wang et al., 2026)

This research investigates attention attractors, which are specific tokens in large language models that command an unusually high amount of focus from the system. The authors demonstrate that these tokens function as information aggregators, efficiently collecting data from the surrounding context to serve as essential hubs for predicting future text. Their analysis reveals that these attractors are typically low-semantic words, such as common punctuation or stop words like "the," and are primarily concentrated in the early and middle layers of the model. Furthermore, the study identifies a significant link between these high-attention tokens and specific activation dimensions in the model’s internal representations, suggesting that the system pre-determines these focal points before performing explicit calculations. By applying these insights to context pruning, the researchers show that keeping only these attractor tokens can maintain model performance while significantly reducing computational overhead.

Link: https://aclanthology.org/2026.acl-long.51/

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) and [Interpretability](Interpretability.md).

### Perceptrons and localization of attention’s mean-field landscape (Álvarez-López et al., 2026)

This research paper explores the mathematical behavior of Transformers by modeling token embeddings as a system of interacting particles moving on a sphere. The authors specifically investigate how the perceptron block—a standard component of neural architectures—influences the mean-field landscape of these dynamics, which are typically analyzed through the lens of Wasserstein gradient flows. Their primary finding is that while pure self-attention can lead to continuous distributions, the inclusion of a perceptron generically forces the system toward atomic and localized critical points, meaning tokens naturally cluster into discrete sets. This atomicity persists even in repulsive regimes where particles would otherwise spread out, though the authors establish an anti-concentration bound to prove that these clusters cannot fully collapse into a single point. Ultimately, the work provides a rigorous framework for understanding how the interplay between attention and feed-forward layers creates the structured representations found in large language models.

Link: https://arxiv.org/pdf/2601.21366

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Round and Round We Go! What makes Rotary Positional Encodings useful? (Barbero et al., 2025)

This research challenges common assumptions about Rotary Positional Encodings (RoPE), a standard method used in models like Llama 3 to give Transformers a sense of token order. While many believe RoPE works by naturally decaying attention as token distance increases, the authors prove that this decay is not guaranteed and that models like Gemma 7B actually exploit RoPE's mechanics to build robust, distance-independent attention patterns. By analyzing the model’s internal behavior, the study reveals that high-frequency rotations are used to create precise positional attention heads, while low-frequency rotations are preferred for carrying semantic information. However, the authors demonstrate that these semantic channels become unreliable over very long sequences, leading them to propose p-RoPE, a modified version that truncates the lowest frequencies. Ultimately, their experiments show that removing these unstable frequencies can actually improve model performance, providing a more nuanced strategy for scaling LLMs to massive context lengths.

Link: https://arxiv.org/abs/2410.06205

> **Curator note:** See also [Rhythm-Oscillations](Rhythm-Oscillations.md) and [Tokens-KV Caches](Tokens-KV%20Caches.md) (RoPE frequency bands).

### Self-Attention as a Covariance Readout: A Unified View of In-Context Learning and Repetition (Xu & Fang, 2026)

This report introduces the covariance-readout principle as a unified theoretical framework to explain why large language models exhibit both in-context learning and repetitive generation. The authors prove that as the input context grows, the self-attention mechanism naturally converges into a linear readout of second-order statistics, effectively "summarizing" the history into a population-level covariance while "forgetting" specific token identities. This mathematical convergence demonstrates that a single attention head can implement one step of gradient descent, while a residual stack of layers iterates this process to approximate a Bayes-optimal predictor. Furthermore, the text reveals that this same mechanism causes the model's output to collapse into a first-order Markov chain, where the attractors of the resulting dynamical system provide a structural explanation for mode collapse and looping behaviors. Ultimately, the research elegantly bridges two seemingly unrelated phenomena by showing they are both emergent consequences of how transformers process stationary ergodic input streams.

Link: https://arxiv.org/abs/2605.10466

> **Curator note:** See also [In-Context Learning](In-Context%20Learning.md) and [Residual Stream](Residual%20Stream.md) (pairs with Zhang et al., 2026, *Uncovering Uncontrolled Repetition through Residual Stream Dynamics*).

### Self-Attention Dynamics with Rotary Position Embeddings: Twisted States and Explicit Consensus Rates on the Sphere (Ye, 2026)

This research examines the continuous mathematical dynamics of Rotary Position Embeddings (RoPE) within spherical self-attention, treating token interactions as a system of particles moving on a multidimensional sphere. The authors demonstrate that while RoPE disrupts the standard energy laws found in simpler attention models, it still permits a provable convergence toward consensus within specific geometric regions, such as hemispheres. Central to the paper is the derivation of the consensus spectral gap, which provides an exact rate for how quickly tokens synchronize based on their relative positions and rotation frequencies. Furthermore, the study identifies unique "twisted states" and antipodal equilibria—complex stable or unstable patterns that emerge only when rotary positions are introduced. Ultimately, the work proves that RoPE makes synchronization more complex and potentially slower than vanilla attention, as the local rate of convergence can vary non-monotonically depending on how energy is distributed across different frequency planes.

Link: https://arxiv.org/pdf/2607.24502

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Gradient Flow Structure and Quantitative Dynamics of Multi-Head Self-Attention (Pendharkar, 2026)

This research provides a rigorous mathematical framework for understanding multi-head self-attention as a gradient flow system, extending previous theories that were limited to single-head models. The author proves that the total energy of the system is monotonically non-decreasing, identifying a Lyapunov structure that explains why tokens inevitably collapse into clusters. A critical discovery is the radial shadow obstruction, a geometric interference where heads couple with one another on the unit sphere even when their subspaces are perfectly orthogonal. To address this, the study derives a critical temperature threshold and a "radial dominance" condition required to maintain the stability of individual heads. Furthermore, the text establishes that head diversity is beneficial for learning speed, proving a super-additivity result where heterogeneous head strengths accelerate clustering compared to uniform configurations. Finally, the work connects these dynamics to information theory by deriving an exact entropy production identity, showing that attention entropy actually increases as tokens synchronize and their scores equalize.

Link: https://arxiv.org/abs/2605.04279

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### How Does Reasoning Flow? Tracing Attention-Induced Information Flow for Targeted RL in LLMs (Dong et al., 2026)

The provided text introduces FlowTracer, a novel reinforcement learning framework designed to solve the token-level credit assignment problem in large language models. Rather than treating every word in a sequence as equally important, the researchers model reasoning as a directed flow network where tokens act as nodes and attention weights define the capacity for information transfer. By applying a Doob-h-like reweighting, the system isolates a reasoning backbone that filters out irrelevant fillers and highlights the specific "transit hubs" that drive a model toward a correct answer. These high-flow tokens—often structural anchors or logical operators—are then given greater weight during training to ensure that rewards precisely target the most decisive reasoning steps. Experimental results across various mathematical and logical benchmarks demonstrate that this graph-theoretic approach significantly improves learning efficiency and model performance, particularly in complex, long-context scenarios.

Link: https://arxiv.org/abs/2606.10646

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md) and [AI Reasoning](AI%20Reasoning.md).

### Beyond Linear Attention: Softmax Transformers Implement In-Context Reinforcement Learning (Xie et al., 2026)

This research paper provides the first theoretical framework for understanding how Softmax Transformers—the standard architecture used in modern AI—can naturally perform in-context reinforcement learning without any internal parameter changes. The authors demonstrate that the model's layer-by-layer processing is mathematically equivalent to a novel algorithm they call weighted softmax temporal difference (TD) learning, which allows the agent to refine its value estimates as it observes more context. To simplify the analysis, they reparameterize the transformer's dual-head attention as a single head combined with a Temporal Shift Module, effectively showing how the network uses its internal memory to calculate prediction errors. The study proves that these specific reinforcement learning capabilities are not hard-coded but are a global minimizer of the pretraining loss, meaning they naturally emerge during the training process as the model learns to solve complex tasks. Ultimately, the paper provides a rigorous guarantee that as the transformer grows deeper and receives more data, its internal predictions converge to the true value function, explaining why fixed-parameter models can adapt so effectively to new environments.

Link: https://arxiv.org/abs/2605.07333

> **Curator note:** See also [In-Context Learning](In-Context%20Learning.md) and [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Anisotropy Is Inherent to Self-Attention in Transformers (Godey et al., 2024)

This research paper explores anisotropy, a phenomenon where the internal representations of Transformer models become abnormally clustered together rather than spreading out evenly. While previous theories blamed this "degeneration" on specific linguistic patterns or training losses, the authors demonstrate that it occurs across multiple modalities, including vision and speech, as well as in character-based models that avoid traditional tokenization issues. The study reveals that anisotropy is actually inherent to the self-attention mechanism, emerging during training because it facilitates the creation of sharp attention patterns by aligning the directional "drift" of queries and keys. Consequently, the paper suggests that this geometric distortion is a functional byproduct of how Transformers learn to focus on specific information, potentially paving the way for new architectures that achieve high performance without sacrificing representational diversity.

Link: https://aclanthology.org/2024.eacl-long.3/

> **Curator note:** See also [Geometry-Manifolds](Geometry-Manifolds.md) (*The Shape of Learning: Anisotropy and Intrinsic Dimensions*, Razzhigaev et al., 2024).

### Attention heads of large language models (Zheng et al., 2024)

This comprehensive review examines the internal mechanisms of large language models (LLMs) by focusing on the pivotal role of attention heads in the reasoning process. To demystify these "black-box" systems, the authors propose an innovative four-stage framework—consisting of knowledge recalling (KR), in-context identification (ICI), latent reasoning (LR), and expression preparation (EP)—which mirrors human cognitive paradigms. The text systematically categorizes specific attention heads, such as induction heads and mover heads, according to their functional roles within this framework while also analyzing the experimental methodologies used to discover them. Ultimately, the source aims to provide a theoretical foundation for interpretability, helping researchers understand how these internal components collaborate to achieve human-like problem-solving and linguistic alignment.

Link: https://doi.org/10.1016/j.patter.2025.101176

> **Curator note:** See also [Interpretability](Interpretability.md).

### Clustering in Causal Attention Masking (Karagodin et al., 2024)

This research explores the mathematical foundations of generative AI by modeling causal attention mechanisms as a system of interacting particles moving on a sphere. Unlike previous studies that examined "full attention" where every token interacts with every other, this work focuses on the hierarchical structure of decoder architectures, where each token only attends to those preceding it in a sequence. The authors rigorously prove that under certain conditions, these particles eventually collapse into a single cluster, while also identifying the existence of meta-stable states where tokens remain in multiple distinct groups for long periods. By drawing an elegant parallel to the Rényi parking problem from combinatorial geometry, the text provides a theoretical framework to explain how transformers organize information into efficient, low-dimensional representations during the generative process.

Link: https://arxiv.org/abs/2411.04990

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) and Nguyen et al. (2026) below, which extends Conjecture 1 of this paper.

### Late Attention Layers Alone Can Copy Entity Tokens, but Not Without Attending to Their Context (He et al., 2026)

This research paper investigates how large language models perform entity copying, specifically examining which internal components drive the ability to reproduce exact prompt tokens and how surrounding text influences this process. The authors introduce two novel interpretability frameworks named genie-in-the-bottle and attention lobotomy to isolate the functional roles of specific layer spans and contextual attention pathways. Through their experiments, they discover that two distinct groups of layers in the second half of the model are both necessary and sufficient for extracting entity information, while early layers provide vital foundational attention without directly processing the entities. Furthermore, the findings reveal that context tokens guide the model's copying mechanism by directing joint attention toward the target entity, even though these surrounding tokens do not actually store the underlying entity data unless they share a precise factual and semantic association.

Link: https://arxiv.org/abs/2609.35663

> **Curator note:** See also [Entity-State Tracking](Entity-State%20Tracking.md).

### The Bayesian Geometry of Transformer Attention (Agarwal et al., 2026)

To investigate whether sequence models perform genuine probabilistic reasoning rather than superficial pattern-matching, researchers introduce Bayesian wind tunnels as controlled evaluation environments where analytic posteriors are precisely known and rote memorization is impossible. Within these experimental settings, small transformers successfully reproduce exact Bayesian inference across tasks like hypothesis elimination and sequential state tracking, whereas capacity-matched architectures fail to achieve comparable calibration. To understand the underlying mechanics of these capabilities, the paper decomposes probabilistic calculation into three core inference primitives consisting of belief accumulation, belief transport, and random-access binding. Different neural network designs realize distinct subsets of these fundamental operations, explaining why attention-based transformers uniquely achieve primitive completeness by mapping computations onto a structured internal geometry characterized by orthogonal hypothesis axes and smooth value manifolds.

Link: https://arxiv.org/abs/2512.22471

> **Curator note:** Paper I of the *Bayesian Attention Trilogy* (pairs with *Gradient Dynamics of Attention*, Agarwal et al., 2025 above). See also [Geometry-Manifolds](Geometry-Manifolds.md), [In-Context Learning](In-Context%20Learning.md), and [Residual Stream](Residual%20Stream.md).

### Dimensional Collapse in Transformer Attention Outputs: A Challenge for Sparse Dictionary Learning (Wang et al., 2026)

The research paper investigates the low-rank structure of transformer attention outputs and demonstrates that these representations are confined to a surprisingly narrow subspace compared to the much higher-rank residual streams and multilayer perceptron outputs. The authors discover that this dimensional collapse is largely driven by the anisotropy of the attention output projection matrix, which creates a geometric mismatch when traditional sparse dictionary learning methods are applied. To overcome the widespread dead feature problem caused by this mismatch, the study introduces active subspace initialization, a technique that successfully aligns sparse autoencoder features with the intrinsic active subspace of the data. Through extensive scaling experiments, the authors prove that this initialization strategy significantly reduces dead features, enhances reconstruction quality, and generalizes effectively to sparse replacement models across various large language models.

Link: https://arxiv.org/abs/2508.16929

> **Curator note:** See also [Interpretability](Interpretability.md) (sparse autoencoders / dead features) and [Geometry-Manifolds](Geometry-Manifolds.md).

### The Evolution of Attention in Large Language Models: Mechanisms, Trade-offs, and Emerging Trends (Tan et al., 2026)

The provided text examines the evolution of attention mechanisms in large language models by viewing them through a unified memory-centric lens defined by five core dimensions: memory representation, memory update, access, readout, and integration. It highlights how the computational demands of standard dense attention have driven the development of alternative strategies, such as softmax attention variants, sparse attention, linear attention, and state space models, each offering unique trade-offs in efficiency and capability. Furthermore, the source explores how these mechanisms are combined within hybrid architectures and implemented in contemporary open-weight models to better manage contextual memory across sequence length and network depth.

Link: https://arxiv.org/abs/2609.39661

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md) and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Attention Function as an Intrinsic Inductive Bias: How Models' Behavior Diverges in Novel Contexts (Kang et al., 2026)

Inspired by developmental psychology principles regarding innate cognitive priors, this study introduces the **Mixture of Function Attention (MoFA)** framework to investigate whether **pre-assigned activation ratios** across a Transformer's attention heads act as an **intrinsic inductive bias**. While standard models uniformly apply a single activation function, MoFA combines **softmax and sigmoid heads** at fixed proportions without adding extra parameters or altering standard in-domain performance. Through comprehensive evaluations across **fifteen out-of-distribution (OOD) domains**, the authors reveal that while these built-in architectural preferences are largely **masked under well-constrained training conditions**, they **re-emerge sharply when models encounter novel contexts**. Furthermore, this OOD performance variation aligns predictably along a **single axis of domain structure**—distinguishing between short, informal texts that favor competitive softmax allocation and complex, long-form technical contents that benefit from independent sigmoid gating—ultimately demonstrating that **attention function configurations critically dictate how language models generalize** to unfamiliar environments.

Link: https://arxiv.org/abs/2609.39188

### Emergent Structure in the Marginal Attention Space of Language Models (Maiorca et al., 2026)
This research paper investigates marginal attention in language models by analyzing how attention weights behave when averaged across query positions, revealing distinct text-intrinsic and model-private signals. The authors demonstrate that per-token marginal attention acts as a shared property of the text because it closely approximates the input-output Jacobian, theoretically proving that models with similar next-token distributions must share similar Jacobian statistics. Conversely, per-head marginal attention remains stable across documents, serving as a reliable model-specific signature that can be leveraged offline. By utilizing this invariant per-head profile to compute a static key-value cache eviction budget, the approach successfully decouples resource allocation from document scoring to achieve competitive inference efficiency without requiring costly online recomputations.

Link: https://arxiv.org/abs/2610.03109

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md), [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (model-private head signatures).

### Two-Clustering Regime of Token Dynamics in Causal Attention (Nguyen et al., 2026)
This research text investigates the mathematical behavior of token dynamics in causal attention mechanisms, formally proving and expanding upon the long-standing conjecture that sequence representations in Transformers ultimately collapse into a two-cluster configuration. The authors demonstrate that despite operating in high-dimensional spaces, token trajectories undergo a profound dimensional reduction, driven by a newly uncovered hierarchical suppression mechanism where weaker components are systematically eliminated in favor of dominant directions. To rigorously analyze how these systems evolve under time-dependent parameters, the work introduces an intuitive physical analogy of instability within the flow, comparing token movement to a small ball rolling on a hill with a moving summit that dictates whether states converge to extremal boundaries or become trapped in metastable configurations. Ultimately, the paper bridges theoretical physics and deep learning mathematics to offer a rigorous framework explaining directional biases, clustering regimes, and representation compression in modern sequence models.

Link: https://arxiv.org/abs/2611.18088

> **Curator note:** Directly extends Conjecture 1 of Karagodin et al. (2024) above; see also [Dynamical Systems](Dynamical%20Systems.md).



### Related topic: Massive Activations
See [Dynamical Systems](Dynamical%20Systems.md) for the Massive Activations studies. These are closely related to attention sinks, but their primary home is under dynamical systems because the phenomenon concerns persistent hidden-state activations across layers.

## SEE ALSO - [AI Reasoning](AI%20Reasoning.md), [Building-Harness-Architecture](Building-Harness-Architecture.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), [Dynamical Systems](Dynamical%20Systems.md), [Emotion-Valence-Attention](Emotion-Valence-Attention.md), [Entity-State Tracking](Entity-State%20Tracking.md), [Geometry-Manifolds](Geometry-Manifolds.md), [In-Context Learning](In-Context%20Learning.md), [Interpretability](Interpretability.md), [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Residual Stream](Residual%20Stream.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Rhythm-Oscillations](Rhythm-Oscillations.md), and [Tokens-KV Caches](Tokens-KV%20Caches.md)


