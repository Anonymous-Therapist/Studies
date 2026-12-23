# Entity/State Tracking Studies

> **In this file:** A small file on how language models keep track of who and what is in a text and how their states change: entity binding, variable binding and state tracking. AI only, focused on internal mechanisms.

### Entity Tracking in Language Models (Kim & Schuster, 2023)

This research investigates whether large language models possess the ability to perform discourse entity tracking, which involves monitoring how the states and locations of objects evolve throughout a narrative. The authors introduce a rigorous new evaluation task requiring models to identify the contents of various boxes after a long series of natural language operations, such as moving or removing specific items. Their findings reveal that while standard text-based models like GPT-3 and Flan-T5 fail at this task, GPT-3.5 models pretrained on code demonstrate a unique, non-trivial capacity to track these changes. The study also proves that smaller models can be successfully finetuned to acquire this skill, showing some ability to generalize to novel objects and longer instruction sequences. Ultimately, the paper suggests that exposure to programming code during pretraining may be a critical factor in helping artificial intelligence develop internal "world models" for understanding state-changing discourses.

Link: https://arxiv.org/abs/2305.02363

> **Curator note:** Foundational benchmark showing code pretraining unlocked early discourse state tracking—forms a direct chronological pair with Drożdż & Heilbron (2026) at the bottom of this file (where sub-billion models now exceed human baselines); see also [World-Models](World-Models.md) and [Understanding](Understanding.md).

### Do I Know This Entity? Knowledge Awareness and Hallucinations in Language Models (Ferrando et al., 2025)

This research utilizes sparse autoencoders to identify specific linear directions in a language model’s representation space that correspond to knowledge awareness. By analyzing the final token of an entity, the authors discovered internal features that signal whether a model actually recognizes a subject or is likely to hallucinate incorrect information. These "entity recognition" directions are causally relevant, meaning researchers can intentionally steer the model to either truthfully refuse a question or fabrication an answer by manipulating these hidden activations. Furthermore, the study identifies uncertainty directions that act as internal red flags, successfully predicting when a model is about to generate a factual error. Ultimately, the work suggests that large language models possess a form of self-knowledge regarding their own data limitations, which can be mechanistically isolated and controlled to improve reliability.

Link: https://arxiv.org/pdf/2411.14257

> **Curator note:** Also listed in [Hallucinations](Hallucinations.md); causally steerable entity-recognition and uncertainty directions bridge directly to [Introspection](Introspection.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), and [Interpretability](Interpretability.md).

### How do Language Models Bind Entities in Context? (Feng & Steinhardt, 2024)

This research explores the binding problem, which is the fundamental process by which large language models (LLMs) associate specific entities with their corresponding attributes in a given context. The authors identify a structured internal representation known as the binding ID mechanism, where models attach abstract, task-agnostic vector identifiers to related pieces of information to keep them paired correctly. Through causal mediation analysis, the study demonstrates that these identifiers are represented linearly within a continuous binding subspace and remain effective even when the physical positions of tokens are altered. Ultimately, the findings suggest that as models increase in scale, they develop more robust and interpretable strategies for organizing symbolic knowledge, potentially leading to a convergence in how different AI architectures reason.

Link: https://arxiv.org/abs/2310.17191

> **Curator note:** Landmark discovery of the continuous "binding ID" subspace—pairs directly with Wu et al. (2025), Gur-Arieh & Geva (2026), and Dai et al. (2026) below, Prakash et al. (2025) (*Lookbacks*) in [Theory of Mind](Theory%20of%20Mind.md), [Symbolic](Symbolic.md), and [Representations and Vectors](Representations%20and%20Vectors.md).

### How Do Transformers Learn Variable Binding in Symbolic Programs? (Wu et al., 2025)

This research explores how Transformer models acquire the symbolic ability of variable binding, which is the capacity to link abstract labels to specific values. By training a model to solve programming tasks involving referential chains and distracting information, the authors identified a developmental trajectory consisting of three distinct phases: initial random guessing, the adoption of shallow heuristics, and finally the emergence of a systematic mechanism. Through mechanistic interpretability and causal interventions, the study demonstrates that the model repurposes its residual stream as a form of addressable memory, using specialized attention heads to route information. Interestingly, the model does not discard its early, simple strategies but instead builds upon existing heuristics to create a more robust, general-purpose solution. These findings provide a vital bridge between connectionist neural networks and classical symbolic computation, proving that complex logical reasoning can emerge from continuous vector operations.

Link: https://arxiv.org/abs/2505.20896

> **Curator note:** Shows transformers repurpose the residual stream as addressable memory across three developmental phases—back-bridges to [Symbolic](Symbolic.md) (which already cross-references this paper), [Theory of Mind](Theory%20of%20Mind.md) (Prakash et al., 2025), [Residual Stream](Residual%20Stream.md), and [Attention](Attention.md).

### Slot Machines: How LLMs Keep Track of Multiple Entities (Bogdan & Lindsey, 2026)

This research investigates how large language models maintain internal records of different entities, revealing that they use orthogonal "slots" to simultaneously store information about a current subject and the one preceding it on a single token. By employing a multi-slot probing approach, the authors demonstrate that while models can decode the traits of prior entities, they primarily use this "prior-entity" data for relational inferences—like detecting conflicts or determining sequence order—rather than for straightforward factual recall. The study highlights a significant functional gap between the information technically present in a model's activations and what it can actually utilize, as most non-frontier models struggle to process complex syntax requiring multiple simultaneous bindings. Ultimately, the authors suggest that this specialized slot architecture may be the mechanical foundation for sophisticated behaviors such as sycophancy, deception, and perspective-tracking in conversational AI.

Link: https://arxiv.org/abs/2604.21139

> **Curator note:** Indexed in [Measurement](Measurement.md) (multi-slot probing); reveals orthogonal current-entity vs. prior-entity slots on a single token and a striking gap between decodable information and usable retrieval—bridges to [Residual Stream](Residual%20Stream.md), [Theory of Mind](Theory%20of%20Mind.md), [Sycophancy](Sycophancy.md), and [Interpretability](Interpretability.md).

### (How) Do Language Models Track State? (Li et al., 2025)

This research investigates how transformer language models manage state tracking, which is the ability to maintain a mental map of a changing situation, by analyzing how they solve permutation composition problems. By using interpretability techniques like activation patching and probing, the authors discovered that models do not simulate changes step-by-step but instead gravitate toward one of two specific internal strategies: the associative algorithm (AA), which groups operations hierarchically, or the parity-associative algorithm (PAA), which first identifies a simple mathematical shortcut before refining the result. The study reveals that the associative algorithm typically leads to superior performance and better generalization on longer sequences than the shortcut-based method. Ultimately, the paper demonstrates that these internal mechanisms are not random but can be predicted and controlled through specific training tasks, offering a clearer window into how AI models internalize the logic of the worlds they describe.

Link: https://arxiv.org/abs/2503.02854

> **Curator note:** Contrasts associative-scan circuits against parity shortcuts and shows training tasks can steer which algorithm emerges—pairs with Zhang et al. (2025) below, [World-Models](World-Models.md), [Grokking-Compression](Grokking-Compression.md), and [Interpretability](Interpretability.md).

### Mixing Mechanisms: How Language Models Retrieve Bound Entities In-Context (Gur-Arieh & Geva, 2026)

This research investigates how large language models perform entity binding, the process of linking related pieces of information in-context for later retrieval. While prior theories suggested models rely primarily on a positional mechanism to find information, this study reveals that such a method becomes unreliable and diffuse as the number of entities increases, particularly for data located in the middle of a long list. To compensate for these failures, models employ a mixture of three mechanisms: the positional, a lexical mechanism that uses the query entity itself as a key, and a reflexive mechanism that utilizes direct, self-referential pointers. By analyzing various model families and sizes, the authors developed a causal model that accurately predicts how these different strategies are weighted based on the target entity’s location. Ultimately, the work provides a more nuanced understanding of how language models navigate complex reasoning tasks and offers a mechanistic explanation for why they often struggle with information buried in the middle of long contexts.

Link: https://arxiv.org/pdf/2510.06182

> **Curator note:** Also listed in [In-Context Learning](In-Context%20Learning.md); mechanistically explains "lost in the middle" via competing positional, lexical, and reflexive retrieval mechanisms—back-bridges to [Symbolic](Symbolic.md), [Theory of Mind](Theory%20of%20Mind.md), and [Attention](Attention.md).

### Cell-Based Representation of Relational Binding in Language Models (Dai et al., 2026)

Large Language Models process complex narratives by utilizing a Cell-based Binding Representation (CBR), which functions as a structured low-dimensional linear subspace within their internal activations. This mechanism organizes information into a grid-like geometry where specific "cells" represent unique entity-relation index pairs, allowing the model to accurately track and retrieve bound attributes across multiple sentences. By employing Partial Least Squares regression, the researchers demonstrated that these indices are linearly decodable and maintain a consistent layout even as the story details change. Causal evidence from activation patching further reveals that manipulating these specific spatial coordinates directly shifts the model's predictions, proving that the CBR is the fundamental architecture for discourse-level relational binding. Ultimately, this discovery suggests that LLMs manage sophisticated meaning not through chaos, but through an interpretable and systematic internal coordinate system.

Link: https://aclanthology.org/2026.acl-long.2194.pdf

> **Curator note:** Maps discourse-level relational binding onto a grid-like linear coordinate system (`CBR`)—back-bridges to [Symbolic](Symbolic.md), [Theory of Mind](Theory%20of%20Mind.md) (Prakash et al., 2025), [Geometry-Manifolds](Geometry-Manifolds.md), and [Representations and Vectors](Representations%20and%20Vectors.md).

### Finite State Automata Inside Transformers with Chain-of-Thought: A Mechanistic Study on State Tracking (Zhang et al., 2025)

This research investigates how Transformers with Chain-of-Thought (CoT) develop a mechanistic understanding of sequential tasks through the lens of state tracking. By analyzing the model's internal behavior, the authors demonstrate that adding a "scratchpad" for intermediate reasoning allows the architecture to effectively recover an implicit Finite State Automaton (FSA). This process is primarily driven by late-layer MLP neurons, which form distinct groups to represent specific world states with nearly perfect precision. While these learned algorithms prove robust against noise and skipped steps, the study reveals a significant limitation in length generalization, where the model's performance degrades on sequences longer than those seen during training. Ultimately, the work bridges the gap between theoretical expressiveness and practical learnability, confirming that CoT helps models internalize structured world models rather than just relying on superficial shortcuts.

Link: https://arxiv.org/abs/2502.20129

> **Curator note:** Shows Chain-of-Thought scratchpads allow late-layer MLP neurons to recover robust implicit finite state automata—pairs with Li et al. (2025) above, [AI Reasoning](AI%20Reasoning.md), [World-Models](World-Models.md), and [Transformers and Time](Transformers%20and%20Time.md).

### Entity tracking emerges in sub-billion parameter language models and exceeds human performance in naturalistic narratives (Drożdż & Heilbron, 2026)

Recent research demonstrates that entity tracking, the essential cognitive ability to monitor and update the locations of objects as a story unfolds, emerge at model scales far smaller than previously thought while also exceeding human performance. By testing both human participants and various language models on naturalistic narratives of varying situational complexity, the study reveals that human accuracy declines as plots become more intricate, whereas contemporary models maintain near-ceiling performance across all difficulty levels. Furthermore, the findings indicate that even sub-billion parameter models possess this capability, relying on the structural framework of the discourse rather than mere lexical associations or surface-level memorization.

Link: https://arxiv.org/abs/2608.18083

> **Curator note:** Direct chronological bookend to Kim & Schuster (2023) at the top of this file—showing robust discourse entity tracking emerges by ~410M parameters and surpasses human accuracy as narrative complexity grows; pairs with [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) and [World-Models](World-Models.md).

### How Language Models Combine Multiple Binding Mechanisms (Wessel & Hönig, 2026)

Language models manage in-context reasoning by binding entities together using positional, lexical, and reflexive mechanisms, which researchers can isolate within specific low-rank subspaces of the residual stream. By decomposing the query-key interactions of primary retrieval heads, the study demonstrates that a single attention head simultaneously reads all three redundant subspaces, with each mechanism voting for its respective target before softmax selects the winning output. Furthermore, while the positional subspace maps fact order in a Gaussian-like distribution, the lexical and reflexive mechanisms share a semantic identity channel that encodes compressed conceptual representations, explaining why retrieval errors typically involve semantic neighbors. Ultimately, this research reveals how transformer models process competing hypotheses in parallel, utilizing independent neural pathways that persist until a final arbitration determines the model's response.

Link: https://arxiv.org/html/2612.33725v1

> **Curator note:** Pairs directly with Feng & Steinhardt (2023), Dai et al. (2025), and Bogdan & Lindsey (2026) (*Slot Machines*) above—showing single retrieval heads arbitrate in parallel across positional, lexical, and reflexive binding subspaces; bridges directly to [Attention](Attention.md), [Residual Stream](Residual%20Stream.md), [Interpretability](Interpretability.md), and [Symbolic](Symbolic.md).

## SEE ALSO - [Symbolic](Symbolic.md), [Theory of Mind](Theory%20of%20Mind.md), [World-Models](World-Models.md), [In-Context Learning](In-Context%20Learning.md), [Residual Stream](Residual%20Stream.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Interpretability](Interpretability.md), [Attention](Attention.md), [Hallucinations](Hallucinations.md), [AI Reasoning](AI%20Reasoning.md), [Transformers and Time](Transformers%20and%20Time.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Measurement](Measurement.md)
