# “The Geometry or Shape of” Papers

> **In this file:** The "geometry of…" papers: the shapes that concepts, beliefs, refusal, prompts and languages take in a model's internal space, followed by a section on manifolds (the curved surfaces those representations lie on). Mostly AI, with a little neuroscience.


### The Geometry of Categorical and Hierarchical Concepts in Large Language Models (Park et al., 2025)

This research extends the linear representation hypothesis in large language models, the idea that semantic concepts exist as geometric structures within the models' high-dimensional representation spaces. While prior work focused on binary concepts with clear contrasts as linear directions, this paper shows how to represent categorical features, like "is_animal," as specific vectors with magnitude, allowing complex categorical concepts to be formalized as polytopes. Crucially, the authors prove a theoretical relationship where hierarchical structure between concepts, such as "animal" and "mammal," is encoded as orthogonality in the vector space, and they validate these geometric predictions empirically using concepts derived from WordNet and tested on the Gemma and LLaMA-3 models. This work provides a simple and foundational geometric understanding of how complex semantic meaning is organized within LLMs.

Link: https://arxiv.org/pdf/2406.01506

### The Geometry of Truth: Emergent Linear Structure in LLM Representations of True/False Datasets (Marks and Tegmark, 2024)

This research explores the inner workings of Large Language Models (LLMs) to understand how they represent factual information, particularly true and false statements, arguing for an emergent linear structure of truth within their internal representations. The authors investigate this structure using high-quality datasets of simple true/false statements, utilizing visualizations like Principal Component Analysis (PCA) to show clear linear separation between true and false data points in the latent space. Crucially, the study provides evidence through transfer experiments and causal interventions—surgically altering the model's forward pass—that the direction of truth is a highly causal factor in the model's output. The paper also introduces mass-mean probing as a robust, simple alternative to traditional probing techniques, demonstrating that it identifies directions that are more causally implicated in determining whether an LLM will output a true or false statement.

Link: https://arxiv.org/pdf/2310.06824

> **Curator note:** See also [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md), [Hallucinations](Hallucinations.md), and [Dynamical Systems](Dynamical%20Systems.md) (*Truth as Trajectory*).

### The Geometry of Refusal in Large Language Models: Concept Cones and Representational Independence (Wollschläger et al., 2025)

This research introduces a novel gradient-based representation engineering technique called Refusal Direction Optimization (RDO) to analyze the safety mechanisms in large language models (LLMs). The authors challenge the prior belief that LLM refusal behavior is controlled by a single direction, demonstrating instead that it is governed by multi-dimensional concept cones and multiple mechanistically independent refusal directions in the activation space. The framework, which includes the new notion of representational independence, allows for the identification of distinct refusal mechanisms with greater precision and fewer unintended side effects than previous methods. Ultimately, this work provides a deeper understanding of the complex internal geometry of LLM alignment, paving the way for more robust and reliable safety systems.

Link: https://arxiv.org/pdf/2502.17420

> **Curator note:** See also [Post-Training](Post-Training.md) and [Misalignment](Misalignment.md) on how refusal mechanisms are organized in activation space.

### The Geometry of Reasoning: Flowing Logics in Representation Space (Zhou et al., 2025)

This research proposes a novel geometric framework that models the reasoning process of large language models (LLMs) as continuous flows within their internal representation space. By analyzing how embeddings move along a concept manifold, the authors demonstrate that reasoning is not a random walk of tokens but a structured trajectory where logical rules act as controllers of velocity and curvature. To prove this, they designed a dataset that isolates formal logical structures from their "semantic carriers," such as specific topics or languages. Their experiments reveal that while raw positions in the vector space reflect surface-level meaning, higher-order geometric quantities like velocity similarity and Menger curvature remain consistent across identical logical skeletons. Ultimately, this work suggests that LLMs internalize universal logical invariants, providing a strong counter-argument to the "stochastic parrot" view by showing that models genuinely capture the underlying geometry of thought.

Link: https://arxiv.org/pdf/2510.09782

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md) and [Understanding](Understanding.md) on universal logical invariants as a counter-argument to "stochastic parrot" accounts.

### The Shape of Wisdom: Decision Trajectories in Language Models (Rana, 2026)

This paper argues that an AI’s answer is better understood as a dynamic trajectory through layers rather than a single final output, revealing that many correct responses are actually unstable and unsettled until the very end of the model's depth. By tracking the answer margin across 9,000 examples, the researcher identifies four distinct regimes—stable-correct, stable-wrong, unstable-correct, and unstable-wrong—showing that unstable-correct is surprisingly the most common category. Through mechanistic probes, the study finds that attention blocks provide the most consistent layer-by-layer push toward right answers, while MLP components exert a stronger late-stage influence on shifting the final decision. Ultimately, the work provides a practical framework to distinguish between firmly held knowledge and fragile guesses, helping us see exactly which internal forces and prompt sections drive a model toward its final conclusion.

Link: https://arxiv.org/html/2606.01202v1

### From Data Statistics to Feature Geometry: How Correlations Shape Superposition (Prieto et al., 2026)

This research challenges the traditional view of superposition, which assumes that neural networks treat overlapping features as harmful noise that must be filtered out by non-linear gates. By introducing a new framework called Bag-of-Words Superposition (BOWS), the authors demonstrate that when data features are naturally correlated, models actually leverage constructive interference to represent information more efficiently. This process, termed linear superposition, explains why real-world language models often develop organized semantic clusters and cyclical structures, such as the months of the year, which emerge directly from the low-rank statistical patterns of human language. Furthermore, the paper distinguishes these correlation-driven geometries from value-coding features, which are specialized linear representations used for specific tasks like coordinate mapping or modular arithmetic. Ultimately, the work provides a more nuanced understanding of feature geometry, showing that the structural arrangement of concepts in AI is a sophisticated byproduct of both data statistics and the functional requirements of computation.

Link: https://arxiv.org/pdf/2603.09972

### Routers Learn the Geometry of Their Experts: Geometric Coupling in Sparse Mixture-of-Experts (Ahrac et al., 2026)

This paper reveals a fundamental geometric coupling between the routers and experts in Sparse Mixture-of-Experts (SMoE) models, showing that both components co-evolve by accumulating the same input-directed gradients. Because the router and the selected expert are updated using the same token data, the router’s preference for an expert is physically mirrored by stronger internal activations within that expert. However, the researchers find that traditional auxiliary load-balancing losses disrupt this natural alignment by forcing experts to share gradients, which leads to a collapse of router geometry and reduced specialization. To prove the importance of this relationship, the authors developed a parameter-free K-Means router that assigns tokens based on centroid similarity rather than learned weights, achieving superior balance with minimal performance loss. Ultimately, the study suggests that effective "division of labor" in large language models depends on preserving the shared history between a router and its assigned experts.

Link: https://arxiv.org/pdf/2605.12476

### The Geometry of Concepts: Sparse Autoencoder Feature Structure (Li et al., 2025)

This research paper investigates how large language models organize information by analyzing the mathematical layout of "concepts" discovered through sparse autoencoders. The authors identify a hierarchical organization of these representations, ranging from atomic-scale crystals that reveal semantic relationships after filtering out noise to meso-scale functional lobes where related features, such as those for math or code, physically cluster together like regions of a biological brain. At the broadest level, the study explores the large-scale "galaxy" structure of these concept clouds, finding that they follow specific power laws and exhibit significant clustering entropy that fluctuates across different model layers. Ultimately, this work advances the field of mechanistic interpretability by providing a geometric map of the internal logic used by artificial intelligence, which is a crucial step toward ensuring AI safety and transparency.

Link: https://arxiv.org/pdf/2410.19750

### The Shape of Adversarial Influence: Characterizing LLM Latent Spaces with Persistent Homology (Fay et al., 2026)

This research introduces a novel framework for interpreting Large Language Models by applying persistent homology, a method from topological data analysis that characterizes the "shape" of high-dimensional data. By analyzing the activation patterns of several prominent models, the authors discover that adversarial attacks—such as prompt injection and backdoor fine-tuning—induce a consistent phenomenon they define as topological compression. While normal inputs produce complex, diverse, and small-scale geometric structures within the model's latent space, adversarial triggers cause these representations to collapse into fewer, larger, and more dominant features. This distinct topological signature is architecture-agnostic and emerges early in the network, providing a robust and coordinate-free way to distinguish between clean and malicious states that complements traditional linear interpretability methods.

Link: https://arxiv.org/pdf/2505.20435

### Concepts Whisper: Spectral Anti-Concentration and the Dual Geometry of Transformer Representations (Acharya et al., 2026)

This research uncovers a dual geometry in how transformers organize information, revealing that word-level semantic concepts are systematically pushed into the low-variance "spectral tail" of a model's representation space. While static vocabulary definitions occupy high-variance, "loud" directions to maximize their influence on word selection, the model rotates these concepts into "spectrally quiet" regions during active processing to avoid interfering with structural syntax, which dominates the high-variance subspace. The authors demonstrate that this spectral anti-concentration is a robust phenomenon across 17 different model families and remains consistent regardless of whether concepts are identified via manual probes or unsupervised features. Ultimately, the study suggests that concepts "whisper" from the background to preserve grammatical fluency, a finding that could help researchers steer model behavior more precisely by targeting these quiet, semantic-heavy dimensions.

Link: https://arxiv.org/pdf/2605.01609

### The Shape of Beliefs: Geometry, Dynamics, and Interventions along Representation Manifolds of Language Models' Posteriors (Sarfati et al., 2026)

This research investigates how large language models encode internal beliefs by analyzing how Llama-3.2 processes numerical distributions. The authors discover that these beliefs are represented as smooth but curved manifolds within the model's activation space, rather than simple linear directions. By tracking these geometric structures, the study reveals that models update their uncertainty over time through specific belief dynamics, often moving toward higher entropy when faced with conflicting data. A critical finding is that traditional linear steering—moving a representation in a straight line—often pushes the model "off-manifold," leading to unintended behaviors. To address this, the authors propose linear field probing as a superior method for intervening in a way that respects the model's intrinsic geometric architecture.

Link: https://arxiv.org/pdf/2602.02315

> **Curator note:** See also [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md) and [Hallucinations](Hallucinations.md) on belief updating and curved posterior manifolds.

### The geometry of hidden representations of large transformer models (Valeriani et al., 2023)

This research investigates the geometric and statistical evolution of data representations within large self-supervised transformer models used for proteins and images. The authors demonstrate that these models function like sophisticated autoencoders, processing information through a distinct three-phase cycle: an initial intrinsic dimension (ID) expansion that reorders neighbor structures, a compression phase into a low-dimensional manifold, and a final decoding stage for data reconstruction. Crucially, they discover that the most semantically rich representations—those encoding abstract concepts like protein homology or image categories—emerge spontaneously at the relative minimum of the ID profile in intermediate layers. By leveraging these geometric insights, the study proposes an unsupervised strategy to identify the optimal layers for downstream learning tasks without requiring labeled data.

Link: https://arxiv.org/pdf/2302.00294

### The Geometry of Tokens in Internal Representations of Large Language Models (Viswanathan et al., 2025)

This research investigates how the geometric structure of token embeddings within Large Language Models (LLMs) evolves across different layers and relates to the model's ability to predict text. By treating tokens as points in a high-dimensional cloud, the authors utilize metrics like intrinsic dimension, cosine similarity, and neighborhood overlap to measure how these representations cluster or expand during processing. A central finding is that intrinsic dimension peaks in early-to-middle layers, and this geometric complexity is significantly higher when the input text is shuffled, disrupting its natural syntax and meaning. Most importantly, the study establishes a strong correlation between higher intrinsic dimensionality and increased cross-entropy loss, suggesting that the mathematical manifold of the tokens effectively encodes the model’s predictive uncertainty. Ultimately, the work bridges the gap between geometric manifold theory and information-theoretic performance, offering a new lens for understanding the internal mechanics of transformer architectures.

Link: https://arxiv.org/html/2501.10573v1

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md) on token-level geometry and representation dynamics.

### The Shape of Addition: Geometric Structures of Arithmetic in Large Language Models (Wen et al., 2026)

This research investigates the internal geometric manifolds that large language models (LLMs) use to process multi-digit addition, revealing why they often fail at basic arithmetic despite high-level reasoning skills. By analyzing neural activations, the authors identify Iso-Raw-Sum Trajectories (IRSTs)—continuous, fiber-like structures that organize mathematical states into a hierarchy of digit-centered basins and carry-dependent threads. They propose a Noisy Quantization Model, which explains common "off-by-one" errors as geometric slippages where internal neural noise pushes a continuous "carry potential" across discrete decision boundaries. To prove these findings, the study introduces an inference-time self-correction method that validates how models often retain correct latent information even when their final outputs are hallucinated. This framework ultimately suggests that LLM reliability depends on stabilizing the mapping between continuous internal "thoughts" and discrete symbolic results.

Link: https://arxiv.org/pdf/2606.03645

### The Geometry of Inference in Transformer Residual Streams (Mudarisov et al., 2026)

This study investigates the geometric specificity of transformer inference, exploring how language models transition intermediate residual states into distinct predictions for final outcomes. The authors track the trajectory of internal representations across model depths by comparing intermediate states against an empirical population of final residual endpoints from other contexts. They discover that while models exhibit an early average preference for their final state from the earliest layers, this coexistence with numerous individual alternative competitors highlights a gradual refinement process. Furthermore, by modeling these dynamics, the research demonstrates that directional alignment and endpoint geometry can significantly reduce competition even when Euclidean distances remain constant.

Link: https://arxiv.org/pdf/2609.37824

### The Shape of Reasoning: Topological Analysis of Reasoning Traces in Large Language Models (Tan et al., 2025)

This research introduces a novel framework for assessing the quality of large language model (LLM) reasoning by analyzing the geometric "shape" of their thought processes. Rather than relying on simple correctness or basic graph structures, the authors utilize topological data analysis (TDA) to identify persistent structural patterns within intermediate reasoning steps. Their findings demonstrate that topological features, such as the connectivity and "cycles" of ideas, are significantly more effective at predicting reasoning quality than traditional metrics. Ultimately, the study suggests that high-quality reasoning follows a steady main line of thought with only brief, focused detours, providing a practical signal for improving models through automated evaluation and reinforcement learning.

Link: https://arxiv.org/pdf/2510.20665

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md) on topological diagnostics of reasoning traces.

### The Geometry of Prompting: Unveiling Distinct Mechanisms of Task Adaptation in Language Models (Kirsanov et al., 2025)

This research paper investigates how language models adapt to new tasks by analyzing the internal geometry of their hidden representations rather than just focusing on their final text outputs. The authors employ a statistical physics framework called manifold capacity to measure how effectively different prompting techniques—such as zero-shot instructions, few-shot demonstrations, and continuous soft-prompts—organize class categories within the model's embedding space. Through extensive experiments on synthetic and open-source datasets, the study reveals that while these various prompting methods can yield comparable task performance, they actually operate through fundamentally different internal mechanisms. Furthermore, the findings demonstrate that poor in-context learning performance is often caused by a misalignment in the model's readout layer rather than a failure of the internal representations to become properly structured. Ultimately, this work provides a rigorous geometric foundation for understanding in-context learning dynamics, multitasking trade-offs, and parameter-efficient prompt-tuning in large language models.

Link: https://arxiv.org/pdf/2502.08009

### The Representational Geometry of Number (Hu et al., 2026)

This research paper investigates how large language models structure number concepts to balance shared conceptual understanding with the need for task flexibility. By analyzing internal activation vectors across various numerical tasks, the authors reveal that while models project information into distinct task-specific subspaces to prevent interference, they simultaneously preserve a stable relational geometry resembling the human mental number line. Furthermore, low-level attributes like quantity and parity are encoded along nearly orthogonal linear directions, allowing the system to process multiple numerical properties independently. Ultimately, the study demonstrates that conceptual comprehension in artificial neural networks is achieved through linear transformations applied to a common underlying relational framework.

Link: https://arxiv.org/pdf/2602.06843

### The Geometry of Harmfulness in Multi-Turn Attacks (Husieva et al., 2026)

This research paper investigates how large language models internally represent harmfulness during multi-turn adversarial attacks, specifically explaining why traditional, single-turn safety defenses frequently fail in conversational contexts. The authors analyze internal hidden-state representations across multiple instruction-tuned models and attack frameworks, discovering that harmfulness representations become progressively more distinct and linearly separable as conversations unfold rather than remaining hidden. Furthermore, the findings reveal that harmfulness and refusal-related signals are largely separate mechanisms that evolve independently in representation space, meaning models can internally recognize a prompt as harmful long before they trigger a refusal response. Ultimately, the study concludes that robust future safeguards must move beyond static, prompt-level detection and instead account for the temporal dynamics of entire conversational trajectories.

Link: https://arxiv.org/pdf/2609.38389

> **Curator note:** See also [Post-Training](Post-Training.md) and [Misalignment](Misalignment.md) — the finding that harmfulness recognition and refusal are separate internal representations parallels trained-refusal vs. internal-state dissociations across alignment.

### The Shape of Learning: Anisotropy and Intrinsic Dimensions in Transformer-Based Models (Razzhigaev et al., 2024)

This research paper investigates the internal geometric properties of transformer models by analyzing how their hidden representations behave in terms of anisotropy and dimensionality. The authors discover a striking contrast between encoder and decoder architectures, noting that decoders display a distinct bell-shaped anisotropy profile across their middle layers while encoders distribute anisotropy more uniformly. Furthermore, the study uncovers a two-phase learning dynamic in decoder embeddings, where the intrinsic dimension initially expands into wider spatial ranges during early training before compressing into refined, compact concepts by the final stages. Ultimately, these findings offer valuable empirical insights into the black-box nature of neural networks and provide a foundation for optimizing future language model training strategies.

Link: https://arxiv.org/pdf/2311.05928

### The Geometry of Empowerment (Ji et al., 2026)

The provided text explores the geometry of empowerment, a mathematical framework that measures how effectively an autonomous agent can control its environment. The authors formally link potential empowerment, which quantifies the maximum possible control an agent can command from a given state, to structural centrality and information geometry. By viewing state occupancies through a probability simplex, the research proves that highly empowered states act as central information hubs, equivalent to temporal bottlenecks where committing to specific actions drastically reduces the time required to reach future outcomes. Although this information-theoretic centrality effectively lower-bounds downstream task adaptation in discrete tabular settings, the authors reveal critical limitations when scaling to continuous state spaces or anisotropic reward priors, showing that information and reward geometries can fundamentally diverge. Ultimately, this work bridges a longstanding gap between unsupervised reinforcement learning, skill learning, and goal-directed adaptation, providing theoretical insights necessary for designing scalable, intrinsically motivated AI agents.

Link: https://arxiv.org/pdf/2610.07796

### The Geometry of Multilingual Language Model Representations (Chang et al., 2022)
Multilingual language models achieve remarkable cross-lingual performance by mapping inputs into **shared representation spaces**, yet the underlying geometry that allows them to balance language-specific traits with universal concepts remains poorly understood. Through an analysis of the model XLM-R, researchers discovered that different linguistic systems occupy **distinct affine subspaces** that become strikingly similar when **centered around their respective means**. Within these geometric structures, information is organized along **orthogonal axes** that cleanly separate into **language-sensitive dimensions** encoding vocabulary and language families, and **language-neutral dimensions** capturing universal features like word position and part-of-speech. These specific axes maintain remarkable **stability across intermediate layers**, demonstrating that models rely on structured, multidimensional geometries to process multiple types of linguistic information simultaneously.

Link: https://arxiv.org/pdf/2205.10964

### The Geometry of Conceptors in Neural-Activation Spaces (Triantafyllopoulos et al., 2026)
The source presents a comprehensive geometric analysis of conceptors, which are regularized linear filters that represent complex concepts as graded collections of directions in a neural model's activation space rather than as single vectors. The authors investigate how different fitting methods—specifically bipolar fitting, which contrasts opposing poles, and unipolar fitting, which contrasts feature presence with absence—fundamentally shape the resulting geometry and influence downstream tasks. Through an exact mathematical decomposition of the pooled conceptor into an average pole filter, a mean-separation update, and a covariance-shape update, the paper demonstrates that rich multi-directional representations preserve important variance that simpler mean-difference lines miss. Furthermore, the authors establish that conceptor strength, quantified by quota, positively correlates with layerwise probe performance, while cross-concept overlap effectively measures interference under subspace removal to illuminate Boolean composition. Across experiments involving multiple language models and diverse datasets spanning sentiment, political leaning, and depression expression, bipolar conceptors consistently outperform alternative methods by amplifying opposing poles more reliably in both frozen evaluations and generated text.

Link: https://arxiv.org/pdf/2611.19075



# More Geometry

### From Geometry to Behavior: How Instruction Exposure Unlocks Latent Rhetorical Directions in LLMs (Xu, 2026)
This academic research source investigates how large language models internalize and express analogical reasoning, specifically exploring whether rhetorical strategies like explanations through comparison are geometrically embedded prior to alignment and what makes them active. The authors extract a measurable "Analogy Vector" within a model's internal processing layers and evaluate its effectiveness across various model architectures and scales to test different forms of instruction training. Their core finding reveals a gradient of behavioral accessibility, proving that while the geometric concept for analogies exists even in raw base models, its causal efficacy scales continuously with instruction exposure rather than switching on overnight. Ultimately, the work repositions activation steering as a vital interpretability tool that uncovers how pretraining curricula organize rhetorical patterns, demonstrating that alignment primarily calibrates a model's ability to utilize pre-existing internal directions.

Link: https://arxiv.org/pdf/2610.37685

> **Curator note:** See also [Understanding](Understanding.md), [AI Reasoning](AI%20Reasoning.md), and [Post-Training](Post-Training.md).

### A Geometric Theory of Cognition for Machine Intelligence (Ale, 2026)

This research introduces a geometric theory of cognition that unifies perception, memory, and decision-making into a single mathematical framework using Riemannian manifolds. By modeling an agent's internal state as a point moving along a curved surface, the authors demonstrate that fast, intuitive responses and slow, deliberative reasoning emerge naturally from the local geometry rather than from separate software modules. The core of the system is a learned Riemannian metric that adaptively regulates the speed of learning and state updates, effectively solving the stability-plasticity dilemma by protecting important structural information while allowing for rapid adaptation. Experimental results in reinforcement learning and world-modeling show that this geometric approach achieves robustness to sensory blackouts and high predictive accuracy, rivaling complex recurrent neural networks despite lacking explicit memory units. Ultimately, the paper proposes that latent geometry can serve as the fundamental substrate for machine intelligence, providing a principled link between dynamical systems and cognitive science.

Link: https://arxiv.org/pdf/2512.12225

### A mathematical framework of intelligence and consciousness based on Riemannian Geometry (Lu, 2024)

This paper introduces a unified mathematical framework that utilizes Riemannian geometry to bridge the gap between the static structure and dynamic behavior of intelligence and consciousness. The author conceptualizes cognitive elements as tokens embedded in high-dimensional manifolds, where the path of a thought flow is modeled as a geodesic, or the natural trajectory determined by the manifold's curvature. Consciousness is defined as a self-referential cycle of perception, evaluation, and feedback that monitors this flow and adjusts it based on prediction errors. By integrating these geometric principles with insights from generative AI models, the theory provides a rigorous way to describe how learning, imagination, and problem-solving emerge from the interplay between geometric structure and cognitive dynamics.

Link: https://arxiv.org/pdf/2407.11024

> **Curator note:** See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) and [Introspection](Introspection.md) on formal geometric models of self-referential consciousness.

### Curved Inference III: Can Language Models Have Self-Models? Geometric Evidence for Computational Necessity (Manson, 2025) 

This research explores whether artificial intelligence possesses a genuine computational self-model or simply mimics human self-reference by examining the geometric structure of an LLM's internal processing. By applying mathematical constraints to flatten the residual stream curvature, the author discovered that the model stubbornly maintains a minimum-viable bend in its logic even when facing severe penalties to its performance and efficiency. These findings suggest that internal geometry is not a stylistic choice but a non-negotiable resource required for the model to sustain complex introspective behaviors. Ultimately, the paper argues that self-modeling capacity is mechanistically grounded in these "bends" in the data, providing a new framework to distinguish between authentic structural necessity and superficial linguistic imitation.

Link: https://robman.fyi/files/FRESH-Curved-Inference-in-LLMs-III-PIR-latest.pdf

> **Curator note:** See also [Introspection](Introspection.md) and [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) on mechanistic self-models and structural curvature.

### Traveling Words: A Geometric Interpretation of Transformers (Molina, 2023)

This research paper introduces a geometric interpretation of Transformers, proposing that the model's internal operations function like a physics process where word particles travel across a hyper-sphere. The author demonstrates that layer normalization acts as a foundational constraint, projecting latent features onto this spherical surface so that the attention mechanism can then mold and refine their semantic trajectories. By analyzing a pre-trained GPT-2 model, the study shows how these geometric transformations enable iterative refinement, shifting a word's representation from its original meaning toward the context of the next predicted token. Ultimately, the work clarifies the "black box" of AI by mapping complex mathematical matrices to intuitive key-value stores and visible spatial paths.

Link: https://arxiv.org/pdf/2309.07315

### Invariant Atoms: Sparse Coordinates of Local Semantic Geometry in Language Model Representations (Ahtesham & Zhong, 2026)

Researchers introduce invariant atoms as a novel framework to decode how large language models organize local semantic geometry within their hidden representations. The core idea is that while minor textual variations preserve meaning, actual shifts in content follow structured pathways that can be captured by a preferred sparse coordinate system. To operationalize this, the authors propose a two-stage global-to-local optimization procedure that simultaneously reconstructs semantic changes and suppresses nuisance surface-form variations. Extensive empirical testing across multiple model architectures reveals that these learned atoms exhibit strong semantic-nuisance separation, stable directional reproducibility, and direct causal control over model predictions. Ultimately, this approach successfully demonstrates that semantic variation in language models is governed by reusable invariant directions rather than arbitrary geometric configurations.

Link: https://arxiv.org/pdf/2609.36451

### Causal and Interpretable Structures in LLM Compositional Tasks (Arora et al., 2026)

This research paper investigates how large language models process relational and compositional information across their transformer layers by examining tasks that require inferring a cyclic relationship between multiple input tokens. Using the functional ANOVA decomposition, the authors separate model activations into additive terms and interaction terms, allowing them to isolate and track the geometric organization and causal roles of pairwise and three-way token dependencies. The findings reveal a consistent layerwise progression in which intermediate layers utilize a pairwise relational representation, while later layers transition to a joint three-way representation that aligns with the final answer. Furthermore, the study demonstrates that these causally relevant joint representations can be used to predictably steer model behavior, improve prediction accuracy, and successfully transfer across different cyclic domains.

Link: https://arxiv.org/pdf/2609.35970

### Geometric Representations of African Languages: A Regional Semantic Hub and Cultural Steering (Said & Shock, 2026)

This research paper investigates how artificial intelligence models process African languages and how internal representations can be manipulated to influence cultural context. The authors conduct two primary studies utilizing the Gemma and Aya language models to evaluate internal language similarities, family groupings, and the effectiveness of targeted text generation adjustments. Specifically, the first study analyzes cross-lingual semantic representations by examining sentence features, entity classification, and regional directional alignments between Western and African languages. The second study explores cultural steering interventions by injecting country-specific vectors into English text generation to measure shifts in national attribution, coherence, and specificity. Ultimately, the findings demonstrate that African language directions exhibit distinct regional and family patterns at specific network layers, while vector additions can reliably alter the geographic focus of a model's outputs.

Link: https://arxiv.org/pdf/2609.36205

### A Geometric Perspective on Next-Token Prediction in Large Language Models: Three Emerging Phases (Lombardo et al., 2026)

This research paper investigates the geometric evolution of predictive information across the internal layers of large language models during next-token prediction. By tracking how predictive readout subspaces shift along the Grassmann manifold, the authors discover that transformer networks process information through three distinct developmental phases: seeding candidate tokens in superposition, hoisting and overriding choices without changing rank, and ultimately converging on a final focal prediction. Ultimately, the study reveals that deeper language models utilize their extra capacity primarily for candidate disambiguation rather than initial generation or final output alignment.

Link: https://arxiv.org/pdf/2605.09011

### Beyond Scalars: Evaluating and Understanding LLM Reasoning via Geometric Progress and Stability (Jiang et al., 2026)
This text introduces TRACED, a novel framework designed to evaluate the reasoning quality of Large Language Models (LLMs) by analyzing their internal operations through a geometric lens rather than relying on traditional, less reliable scalar probabilities. The authors demonstrate that correct reasoning follows a high-progress, stable trajectory characterized by significant semantic displacement and minimal curvature, whereas hallucinations and errors manifest as low-progress, unstable patterns defined by stagnation and erratic oscillations. To operationalize this, the framework first transforms hidden states into a discriminative quality space to eliminate noise, then mathematically computes Displacement and Curvature as fundamental kinematic signatures of thought. Ultimately, by feeding these geometric features into a Bayesian probabilistic model, TRACED successfully distinguishes valid deductions from faulty fabrications while bridging geometry and cognition by interpreting sharp curvature as Hesitation Loops and high displacement as Certainty Accumulation.

Link: https://arxiv.org/pdf/2603.10384

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md) and [Hallucinations](Hallucinations.md) on distinguishing valid deduction from hallucination via hidden-state trajectories.

### Neural Geometry as a Learning Signal (Todd et al., 2026)
Abstract: We investigate whether the geometric structure of neural representations can provide a sufficient learning signal for improving model behavior without any supervision on model outputs. First, we fine-tune Llama-3.1-8B to answer questions such as “What month is four months after June?” by supervising internal representations of the input month (June = 6) and offset (4), which are encoded with Fourier harmonics. Second, we fine-tune the model to predict line breaks in text wrapped to a fixed width by supervising an internal representation of the number of characters since the preceding newline, which is represented by a lowdimensional helical structure. In both tasks, we supervise a low-dimensional subspace of the residual stream using an idealized target structure, and find that internal geometric supervision achieves similar performance to standard fine-tuning (despite no supervision on outputs). Moreover, we find that simply patching in an ideal geometry is not sufficient to recover fine-tuning performance, and thus demonstrate geometric supervision provides beneficial effects beyond the representations it targets. Together, these findings show how mechanistic understanding of neural geometry can be leveraged to shape the behavior of neural networks.

Link: https://arxiv.org/pdf/2611.26832



# Manifolds Studies

### Latent Semantic Manifolds in Large Language Models (Mabrok, 2026)

This paper introduces the latent semantic manifold, a theoretical framework that models the internal continuous representations of Large Language Models as smooth, low-dimensional surfaces within a high-dimensional vector space. By applying Riemannian geometry and the Fisher information metric, the author demonstrates that discrete tokens act as a Voronoi tessellation that partitions this manifold, revealing a fundamental "expressibility gap" where finite vocabularies fail to precisely capture continuous meaning. The research proves a linear volume scaling law and a rate-distortion bound, providing mathematical evidence that natural language provides only a coarse quantization of a much richer semantic structure. Empirical validation across various transformer architectures confirms that intrinsic dimension follows a universal hourglass pattern and that model scaling improves performance by sharpening the boundaries between these semantic regions. Ultimately, this work bridges the gap between abstract mathematical theory and engineering practice, offering a rigorous foundation for future architecture design, model compression, and the refinement of scaling laws.

Link: https://arxiv.org/pdf/2603.22301

### Manifold Steering Reveals the Shared Geometry of Neural Network Representation and Behavior (Wurgaft et al., 2025) - Goodfire AI

This research introduces manifold steering as a superior method for controlling neural networks by aligning interventions with the internal geometric structure of their representations. The authors demonstrate that a model's internal activations and its external behaviors share a common geometry, meaning that the "map" a model uses to organize concepts like time or space is directly reflected in its output patterns. While traditional linear steering often causes erratic or "unnatural" behavior by cutting across these curved conceptual paths, steering along the fitted manifold ensures smooth and coherent transitions. By validating this relationship across language and vision tasks, the study suggests that the core challenge of AI interpretability is not merely finding the right direction for intervention, but identifying the underlying geometry that governs how a model reasons.

Link: https://arxiv.org/pdf/2605.05115

### Structuring Sparsity: Block-Sparse Featurizers Capture Visual Concept Manifolds (Fel et al., 2026)

This research introduces block-sparse featurizers (BSFs) as a superior method for interpreting the internal representations of neural networks by treating concepts as low-dimensional manifolds rather than isolated directions. By grouping neurons into blocks, these featurizers align with a generative model where visual features are realized through coordinated group activity, allowing for a more compact and faithful description of data according to minimum description length principles. The authors demonstrate that these structures effectively capture the internal geometry of complex concepts—such as the continuous orientation of curves or the physical nuances of lighting and shadow—which are typically fragmented by traditional sparse autoencoders. Ultimately, this framework provides a more accurate coordinate system for understanding and steering model behavior, revealing that most visual concepts naturally occupy a space of two to four dimensions.

Link: https://arxiv.org/pdf/2606.25234

### Neural Manifold Geometry Encodes Feature Fields (Yocum et al., 2025)

This paper introduces the concept of feature fields, a mathematical framework suggesting that neural networks represent complex information not just as individual data points, but as continuous functions over topological spaces. While traditional models treat features as isolated scalars, the authors demonstrate that networks like transformers can encode entire world models by embedding the geometric structure of a domain—such as a circle or a line—directly into their activation space. Through a method called linear field probing, the researchers prove that the geometry of these embeddings fully dictates the range of functions a network can represent, effectively linking a model's internal physical shape to its logical capacity. Ultimately, the work provides empirical evidence that these sophisticated, function-valued representations naturally emerge during training, offering a more principled way to decode how AI understands the structural relationships of the world.

Link: https://camallen.net/files/feature_fields.pdf

### Neural population geometry: An approach for understanding biological and artificial neural networks (Chung & Abbott, 2021)

This text explores the concept of neural population geometry, a framework that treats the collective activity of neurons as physical shapes, such as manifolds, within a high-dimensional space. By analyzing these geometric structures, researchers can identify how both biological brains and artificial neural networks organize information to perform complex tasks like invariant object recognition and motor control. The authors argue that "untangling" these representations into linearly separable forms is a fundamental mechanism of computation, allowing systems to categorize data and generalize across different contexts. Ultimately, this approach serves as a unifying bridge that connects the microscopic behavior of individual units to the macroscopic output of behavior and intelligence.

Link: https://doi.org/10.1016/j.conb.2021.10.010

### Low-Dimensional and Transversely Curved Optimization Dynamics in Grokking (Xu, 2026)

This research investigates the geometric mechanics of grokking, the process where a neural network suddenly shifts from memorizing data to understanding general rules. The authors demonstrate that during training, the network’s weights evolve along a remarkably simple, rank-1 execution manifold, while a buildup of loss-landscape curvature accumulates in directions orthogonal to this path. This curvature, measured by the non-commutativity of gradient steps, acts as a precursor to generalization, consistently appearing as a predictive warning sign before the network "groks" the underlying logic. By using spectral analysis, the study reveals that the transition is triggered by a symmetry-breaking event in the attention weights, where an unstable representation finally locks into a single, dominant orientation. Ultimately, the paper provides both a physical and causal framework for understanding grokking as a metastable escape from a narrow memorization subspace into a stable, generalizing solution.

Link: https://arxiv.org/pdf/2602.16746

> **Curator note:** See also [Grokking-Compression](Grokking-Compression.md).

### Low-Dimensional Execution Manifolds in Transformer Learning Dynamics: Evidence from Modular Arithmetic Tasks (Xu, 2026)

This research paper investigates how transformers learn by tracking their physical paths through parameter space during modular arithmetic tasks. The authors discover that despite having thousands of available dimensions, the model's learning process rapidly stabilizes onto low-dimensional execution manifolds only 3 to 4 dimensions wide. These narrow geometric paths serve as a hub for core computation, while the remaining vast overparameterization acts as a buffer to absorb optimization noise and interference. By visualizing these trajectories, the study provides a unifying explanation for why models develop sharp attention bubbles and how they manage the chaotic dynamics of stochastic gradient descent. Ultimately, the work suggests that understanding the geometry of learning trajectories, rather than just static final models, is key to making artificial intelligence more interpretable and reliable.

Link: https://arxiv.org/pdf/2602.10496

### Reasoning emerges from constrained inference manifolds in large language models (Ma et al., 2026)

This scientific paper investigates the internal mechanics of how large language models (LLMs) think, moving away from standard performance benchmarks to study reasoning as a dynamic geometric process. The researchers discovered that as a model processes information, its complex, high-dimensional data spontaneously collapses onto low-dimensional manifolds, suggesting that true reasoning is a highly focused and organized activity within the model's internal layers. However, the study proves that this physical compression is not enough on its own; healthy reasoning requires a delicate balance of geometric constraint, high information volume, and representational expressivity. To evaluate this, the authors created a unified, label-free diagnostic that can predict a model’s reasoning quality simply by analyzing its internal mathematical trajectories rather than its final answers. Ultimately, the work redefines AI reasoning as a constrained dynamical system, offering a new way to identify robust models versus those with "pathological" or unstable internal logic.

Link: https://arxiv.org/pdf/2605.08142

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md) and [Dynamical Systems](Dynamical%20Systems.md) on reasoning as constrained dynamical trajectories.

### When Models Don't Manipulate Manifolds: The Geometry of A Comparison Task (Hindupur et al., 2026)

This research paper investigates how neural networks perform magnitude comparison tasks, specifically examining the open-weight language model Qwen2.5-7B-Instruct. While previous studies have shown that abstract concepts like numbers often form curved, low-dimensional manifolds within a model's geometry, this study reveals that the model actually relies on simpler linear representations when executing specific comparison computations. To solve a number comparison task, the model first represents individual values along linear vectors, combines them via attention mechanisms and residual connections into a shared two-dimensional space, and then utilizes multilayer perceptron (MLP) neurons to evaluate local numeric intervals before merging them into a global comparison outcome. Furthermore, the authors demonstrate that this elegant mechanism extends smoothly to multiple comparisons, showing that the model dynamically computes binary flags for longer sequences of numbers to efficiently identify the maximum value. Ultimately, the work bridges the gap between the manifold hypothesis and the linear representation hypothesis, proving that intricate geometric structures in neural networks can coexist with simpler, functionally linear computation pathways.

Link: https://arxiv.org/pdf/2609.37680

> **Curator note:** Methodological caution on manifold vs. linear computation: see also [World-Models](World-Models.md) (pairs with Barenholtz, 2026, *World Properties without World Models*) and [Interpretability](Interpretability.md) on verifying whether decoded geometry is actually causally used.

### Estimation of Local Geometric Structure on Manifolds from Noisy Data (Aizenbud, 2025)

This research paper introduces an advanced algorithm designed to accurately estimate points and tangent spaces on a d-dimensional compact manifold from a finite set of noisy, high-dimensional samples. The authors propose a two-step framework that first computes a rough initial coordinate system using a constrained minimization scheme and then refines this estimate iteratively through local polynomial regression to eliminate sample bias. By proving that these iterations converge with high probability, the study establishes rigorous optimal convergence rates for both manifold projection and tangent estimation. Ultimately, this meshless approach provides a powerful mathematical foundation for geometric data processing, with practical applications ranging from data denoising to geodesic trajectory tracking.

Link: https://arxiv.org/pdf/2503.07220

### Emergence of Separable Manifolds in Deep Language Representations (Mamou et al., 2020)

This research explores how deep language models like BERT organize linguistic information into linearly separable manifolds, effectively "untangling" complex data as it moves through the network's layers. By applying mean-field theoretic manifold analysis, a technique originally used in neuroscience, the authors demonstrate that properties like part-of-speech tags and semantic categories become more distinct in the higher layers of these models. This process of emergence is characterized by a simultaneous reduction in manifold radius, dimensionality, and inter-manifold correlations, mirroring the computational principles found in the biological brain and visual neural networks. The study specifically highlights that while word-level information tends to get more entangled due to contextualization in unmasked data, the underlying linguistic structures—especially for ambiguous words—become more geometrically accessible. Ultimately, this work provides a rigorous geometric framework to explain how transformer architectures transform raw text into sophisticated, structured representations of human language.

Link: https://arxiv.org/pdf/2006.01095

### The structure of the token space for large language models (Robinson et al., 2024)

This research paper investigates the topological and geometric organization of vocabulary representations within large language models. By analyzing how word segments map into a high-dimensional space, the authors reveal that these internal token locations actually form a stratified manifold rather than a smooth, continuous surface. Furthermore, the study measures important geometric attributes like local dimension and Ricci scalar curvature, discovering that negative curvature is widespread across the tested architectures. Ultimately, these structural traits directly influence generative performance and training stability, explaining why models often struggle with tasks like mathematical reasoning or exhibit unpredictable behaviors during fine-tuning.

Link: https://arxiv.org/pdf/2410.08993

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md) on token embedding space topology and curvature.

### The Geometric Price of Discrete Logic: Context-driven Manifold Dynamics of Number Representations (Zhang et al., 2026)

Large language models bridge continuous semantic spaces and strict logical computations by executing non-isometric manifold deformations rather than simple linear transformations. When processing contextual instructions, the network employs a dual-modulation mechanism that simultaneously anchors global concepts to prevent structural collapse while introducing class-specific divergence to forcefully carve out discrete decision boundaries. Ultimately, this geometric distortion represents the unavoidable algebraic price models must pay to successfully execute logic, with failures to generate this necessary divergence directly causing manifold entanglement, sycophancy, and hallucinations.

Link: https://arxiv.org/pdf/2603.23577

> **Curator note:** See also [Sycophancy](Sycophancy.md) and [Hallucinations](Hallucinations.md) on how failed manifold divergence links directly to entanglement, sycophancy, and hallucinations.

### Token Embeddings Violate the Manifold Hypothesis (Robinson et al., 2025)

This research paper investigates the geometric properties of token embeddings in large language models by challenging the common assumption that these vector spaces form a smooth manifold. The authors introduce a novel statistical technique called the fiber bundle hypothesis, which tests whether token neighborhoods maintain a regular, low-curvature structure across different spatial scales. By applying this methodology to several prominent language models, the study reveals frequent hypothesis rejections caused by non-constant local dimensions and structural irregularities like singularities. Furthermore, the authors establish theoretical proof that these topological defects persist into model outputs, demonstrating why subtle changes in prompt wording or token selection can trigger unpredictable behavior and instability.

Link: https://arxiv.org/pdf/2504.01002

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md) on topological singularities in token embeddings and output instability.

### Riemannian-Manifold Steering: Geometry-Aware Generative Autoencoders for Label-Free Steering (Oozeer et al., 2026)
The provided source introduces a **Riemannian geometric framework for neural network activation steering** that unifies existing linear and nonlinear methods by treating **steering paths as geodesics**. While previous geometric approaches relied heavily on **manually labeled class centroids and rigid boundary conditions**, the authors propose **Geometry-Aware Generative Autoencoders (GAGA)** to learn the activation metric from data without prompt-level labels. By pulling back the **output-space Hellinger distance** into the model's residual stream, this method constructs a **schema-supervised, label-free surrogate metric** that more naturally guides the model toward a target behavior. Extensive experiments across various arithmetic tasks demonstrate that this approach **decisively lands the target class with high legibility**, though its behavioral naturalness depends heavily on the output space's dimensionality. Ultimately, this work offers a **principled, data-driven alternative to manual manifold construction**, successfully separating metric design from curve-solving algorithms to improve how internal model states are manipulated.

Link: https://arxiv.org/pdf/2605.24942

### Linear Probes to Bayesian Manifolds: Geometry of Arithmetic in Large Language Models (Kumar et al., 2026)
This research paper introduces a rigorous four-stage Bayesian pipeline to evaluate whether large language models truly compute arithmetic using specific geometric structures, rather than merely encoding them in a way that linear probes can detect. The authors demonstrate that while decodability is nearly universal across models and tasks, standard probe accuracy is misleading because it conflates four distinct criteria: decodability, shape, ownership, and causal use. By applying their methodology to addition and multiplication across several language models, the study reveals that most geometric shapes are inherited rather than owned by the concepts being probed, and that only a small fraction of cells successfully satisfy all four conditions simultaneously. Ultimately, the authors argue that the field of mechanistic interpretability must abandon single-accuracy probe metrics in favor of comprehensive multi-claim verdicts to accurately understand how neural networks represent and process information.

Link: https://arxiv.org/pdf/2611.12998

> **Curator note:** Methodological caution on probing claims: see also [World-Models](World-Models.md) (pairs directly with Barenholtz, 2026, *World Properties without World Models* on why linear decodability ≠ causal ownership) and [Interpretability](Interpretability.md).

### What does it take to find a feature manifold? (Michaud et al., 2026)
This text investigates how neural networks internally represent numerical and positional features, focusing primarily on the character count manifold used by language models to track line lengths and predict line breaks. By examining model representations across layers, the study demonstrates that sparse autoencoders (SAEs) tile feature manifolds in complex ways shaped by sparsity rather than dictionary size, often producing unintuitive bimodal tuning curves that reflect underlying geometric structure rather than simple semantic meanings. Furthermore, the research uncovers a novel periodic representation of character count modulo 8, 4, and 2 when models process hexadecimal or digit strings, showing that these periodic structures play a causal role in precise token prediction such as formatting newlines. Finally, by analyzing higher-dimensional joint representations (like character count combined with document width or line number), the text bridges empirical observations with theoretical predictive state analysis, revealing how early network layers act as coordinate embeddings while deeper layers reorganize into forecast embeddings optimized for future task execution.

Link: https://simplex.pub/character-counts/

### Large Language Models Encode Semantics and Alignment in Linearly Separable Representations (Saglam et al., 2025)
This research paper explores how Large Language Models (LLMs) internally organize information, proposing that high-level concepts and behavioral traits are stored in a geometrically structured way. By analyzing the hidden representations of eleven different models, the authors discovered that complex topics like physics or computer science are linearly separable, meaning they form distinct, organized clusters within the model’s internal "latent space." This mathematical organization is not limited to subject matter; it also emerges when models follow alignment-driven behaviors, such as using chain-of-thought reasoning or adhering to safety guidelines. These findings suggest that a model’s "thoughts" become more refined and geometrically clear in its deeper layers, moving away from surface-level word matching toward abstract conceptual understanding. Finally, the study demonstrates a practical application for this discovery by creating a latent-space guardrail, a lightweight tool that detects and blocks malicious prompts more effectively than traditional filters by reading the model’s internal state directly.

Link: https://arxiv.org/pdf/2507.09709

### Deep reinforcement learning agents represent and use task-dependent belief geometry (Vardakostas et al., 2026)

This research paper explores how deep reinforcement learning agents internally represent and utilize task-dependent belief geometry, specifically investigating transformer agents trained through policy gradients in partially observable environments. The authors demonstrate that while full Bayesian belief models contain comprehensive environmental data, resource-constrained agents learn and refine only the specific belief coordinates necessary to maximize their rewards. Through linear probing of internal residual streams, the study reveals that these encoded beliefs directly correspond to task demands, dynamically adapting to environmental rules and reward structures. Furthermore, the paper proves the causal relevance of these learned representations, showing that targeted interventions and belief steering can successfully redirect agent behavior without altering other learned competencies. Ultimately, this work offers a valuable framework for auditing, diagnosing, and safely controlling complex neural network policies by manipulating their internal belief geometry.

Link: https://arxiv.org/html/2612.32546

> **Curator note:** Direct reinforcement-learning counterpart to transformer belief-state geometry studies here (Shai et al., 2024)—showing resource-bounded RL agents carve only reward-relevant belief coordinates in the residual stream; bridges directly to [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Residual Stream](Residual%20Stream.md), [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), and [Interpretability](Interpretability.md).

## SEE ALSO - [AI Reasoning](AI%20Reasoning.md), [Dynamical Systems](Dynamical%20Systems.md), [Grokking-Compression](Grokking-Compression.md), [Interpretability](Interpretability.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Residual Stream](Residual%20Stream.md), [Tokens-KV Caches](Tokens-KV%20Caches.md)
