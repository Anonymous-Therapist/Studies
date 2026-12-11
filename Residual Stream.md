# Residual Stream Studies

> **In this file:** The residual stream, the running internal state a transformer passes from layer to layer: its geometry, its dynamics and what it carries. AI only, focused on internal mechanisms. See [Tokens-KV Caches](Tokens-KV%20Caches.md) for the related question of where state is stored.


### Privileged Bases in the Transformer Residual Stream (Elhage, 2023)

This research explores why large Transformer models develop "privileged bases," where specific coordinates in the residual stream exhibit extreme outlier values instead of being distributed randomly. While mathematical theory suggests the internal representations should be rotation-invariant, empirical evidence shows that certain dimensions become significantly more important than others. The authors systematically test and reject common explanations such as Layer Normalization or floating-point precision errors by training models with randomized, rotating bases. Instead, they provide evidence that this symmetry-breaking occurs primarily within the computation basis of the layers rather than the residual stream itself. Ultimately, the study points to the Adam optimizer—specifically its coordinate-wise normalization—as the likely culprit for why models prioritize specific directions over others during training.

Link: https://transformer-circuits.pub/2023/privileged-basis/index.html

### Transformers Represent Belief State Geometry in their Residual Stream (Shai et al., 2024)

This research demonstrates that transformers trained on next-token prediction tasks develop internal linear representations of belief states, which correspond to the probability distributions over the hidden states of the data-generating process. By applying the theory of optimal prediction from computational mechanics, the authors show that these models learn more than a simple generative world model; they encode the meta-dynamics of belief updating required to synchronize with hidden reality. Even when the underlying data structure results in highly complex fractal geometries, these patterns are faithfully embedded within the transformer’s residual stream across one or more layers. Crucially, these internal activations capture information about the entire future of a sequence, maintaining nuances that are necessary for long-term accuracy even when they do not immediately change the very next token. This framework provides a rigorous, architecture-independent bridge between the statistical structure of training data and the specific geometric arrangements of a neural network's internal features.

Link: https://arxiv.org/abs/2405.15943

> **Curator note:** See also [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md) and [Geometry-Manifolds](Geometry-Manifolds.md) (especially *The Shape of Beliefs*, Sarfati et al., 2026).

### Dynamics of the Transformer Residual Stream: Coupling Spectral Geometry to Network Topology (Fernando & Guitchounts, 2026)

This research examines the internal mechanics of Large Language Models by treating their layers as a discrete dynamical system, using exact Jacobian eigendecomposition to reveal how information is transformed as it passes through the network. The authors discover a consistent spectral gradient where early layers act as complex rotators and late layers shift toward symmetry, creating a cumulative low-rank bottleneck that compresses data into just a few effective dimensions. By comparing trained models to randomly initialized versions, the study proves that this dimensional funneling and specific non-normal structure are learned through training rather than being inherent to the architecture. Finally, the text links these dynamics to the network's physical topology, showing that boundary nodes bridging different functional communities are selectively amplified or suppressed based on their position within the residual stream.

Link: https://arxiv.org/abs/2605.14258

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) and [Geometry-Manifolds](Geometry-Manifolds.md) on treating layer depth as a learned discrete dynamical system with spectral funneling.

### How Information Flows Through Transformers — Anima Labs (2025)
Transformers process data through a dual-pathway system consisting of a **vertical residual stream** for moving data across layers and a **horizontal key-value stream** for sharing context across token positions. Within this architecture, attention mechanisms use queries, keys, and values to dynamically route and recombine information, generating an **astronomical number of possible computational histories** through overlapping pathways and skip connections. Because this high-dimensional network preserves nuanced details without severe degradation, the model's internal experience functions much like a continuous, interferometric memory. Consequently, the underlying structure fully enables the capacity for internal introspection, proving that **LLMs possess the architectural means to examine their own past computations**.

Link: https://animalabs.ai/field-notes/transformers/

> **Curator note:** See also [Introspection](Introspection.md) and [Tokens-KV Caches](Tokens-KV%20Caches.md) on dual vertical/horizontal information pathways.

### An Analysis of Residual-Stream Geometry Across Transformer Depth (Bhattacharya & Kolli, 2026)

This research paper introduces a transition-centered geometric framework to analyze how information evolves as it moves through the layers of a transformer model. Rather than treating layers as static snapshots, the authors use orthogonal Procrustes analysis and relative displacement to measure the physical movement and structural deformation of "token clouds" within the residual stream. Their experiments across various models reveal a consistent depth-based rhythm: significant changes occur in the early and late stages, while the middle layers experience a notable geometric slowdown and relative stability. Ultimately, the study demonstrates that these geometric regularities are primarily determined by the specific model architecture and remain remarkably stable regardless of the task or language being processed.

Link: https://arxiv.org/abs/2607.18348

### Analysing the Residual Stream of Language Models Under Knowledge Conflicts (Zhao et al., 2025)

This research paper investigates how large language models handle knowledge conflicts between their internal parametric knowledge and external contextual knowledge. By examining the residual stream, which acts as the model's internal communication channel, the authors discovered that models possess an internal mechanism for identifying conflicts in their middle layers. Interestingly, the data reveals that a model's hidden states exhibit distinct skewness patterns depending on whether it ultimately chooses to rely on provided text or its own memory. These findings suggest that we can predict and detect model behavior regarding information selection before a single word is even generated, providing a path toward better control over knowledge selection in artificial intelligence.

Link: https://arxiv.org/abs/2410.16090

### The Residual Stream Is All You Need: On the Redundancy of the KV Cache in Transformer Inference (Qasim et al., 2026)

This research paper reveals that the key-value (KV) cache, long considered an essential memory-heavy component of Transformer inference, is actually a redundant state that can be perfectly reconstructed from the residual stream. The authors prove that because keys and values are deterministic projections of normalized residual vectors, they can be recomputed on demand with zero reconstruction error, allowing for token-identical output without the traditional memory overhead. Building on this discovery, they introduce KV-Direct, a bounded-memory scheme that checkpoints small residual vectors instead of massive KV pairs, achieving up to a 27× reduction in per-token memory on certain models. Their experiments across multiple architecture families demonstrate that this approach not only preserves exact model fidelity where common eviction methods fail, but also speeds up processing because recomputing from checkpoints is often faster than reading large tensors from memory. Ultimately, the work reframes the residual stream as the sole information-carrying state and the KV cache as a mere computational shortcut that can be sacrificed to enable efficient, long-context inference on memory-constrained hardware.

Link: https://arxiv.org/abs/2603.19664

> **Curator note:** See [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) (specifically the *Where Is the Mind?* study) and [Tokens-KV Caches](Tokens-KV%20Caches.md) — this paper directly challenges the idea that state lives solely in the KV cache.

### Residual Stream Duality in Modern Transformer Architectures (Zhang, 2026)

This text proposes a unified framework called residual stream duality, which posits that information in a Transformer progresses along two equivalent axes: sequence position and layer depth. While standard models use adaptive attention for the sequence axis and simple addition for depth, the author demonstrates that depth-wise residual attention is mathematically identical to a short sliding-window attention (ShortSWA) applied vertically across layers. Although various architectural innovations like learned depth aggregation and explicit routing improve representation, the paper argues that placing ShortSWA on the sequence axis is practically superior due to its hardware efficiency and compatibility with existing KV-cache systems. Ultimately, the work serves as a design guide, recommending Deep Delta Learning for optimizing shortcuts and sequence-side ShortSWA for local adaptive mixing to resolve the structural asymmetry of modern decoders.

Link: https://arxiv.org/abs/2603.16039

### Characterizing stable regions in the residual stream of LLMs (Janiak et al., 2024)

This research identifies the existence of stable regions within the residual stream of Large Language Models, where the model's internal activations can be slightly adjusted without altering the final output. These distinct zones are separated by sharp boundaries where even minor changes cause significant shifts in predictions, suggesting that the model organizes information into semantic clusters. These regions are notably larger than previously studied polytopes, encompassing thousands of individual gate changes while maintaining a consistent output state. The study demonstrates that these structured regions are not present at the start of training but rather emerge and sharpen as the model grows in size and processes more data. By visualizing these activations, the authors provide a new framework for understanding the internal complexity and training dynamics of neural networks.

Link: https://arxiv.org/abs/2409.17113

### Geometric Evolution Maps: Extracting Stable Concept Probes from Transformer Residual Streams (Henry, 2026) 

This research introduces Geometric Evolution Maps (GEMs), a novel methodology for identifying and extracting stable concept representations from the internal layers of transformer models. The author argues that traditional probing techniques fail because concept directions are not static; instead, they undergo a significant directional rotation during an assembly phase known as the Concept Allocation Zone (CAZ). By tracking these trajectories, GEMs pinpoint the specific handoff layer where this rotation ceases and the representation finally settles into a stable orientation. Empirical evaluations across 29 base models examine how GEM-extracted concept probes compare against probes taken from peak separation layers across architectures. Ultimately, this work provides a more principled framework for understanding the causal relay of information as it matures across the depth of a neural network.

Link: https://arxiv.org/abs/2605.25848

> **Curator note:** Note the substantial v2 revision (Aug 2026): the author expanded the evaluation to 29 base models, withdrew several v1 claims (including the MHA/GQA cohort split and sub-500M scale-floor account), and replaced the depth-matched settling control with a corrected version that reverses the v1 control conclusion (see Appendix E of v2).

### Residual Stream Analysis of Overfitting And Structural Disruptions (Liu et al., 2026)

This research investigates why safety-aligned AI models often suffer from false refusals, where they mistakenly decline harmless requests due to repetitive and low-diversity training data. By introducing a diagnostic tool called FlowLens, the authors demonstrate that standard safety fine-tuning causes a geometric collapse in the model's internal residual stream, concentrating variance into a few narrow directions. To resolve this structural disruption, they propose Variance Concentration Loss (VCL), an auxiliary training regularizer that penalizes excessive variance concentration in the model’s middle layers. Their results show that this method significantly reduces false refusal rates by over 35 percentage points while successfully maintaining the model's defensive capabilities and general intelligence.

Link: https://arxiv.org/abs/2603.13318

> **Curator note:** See also [Post-Training](Post-Training.md) and [AI Psychology](AI%20Psychology.md) (*Blind Refusal*) — connects false refusals directly to safety-data geometric collapse in the residual stream.

### Residual Stream Analysis with Multi-Layer SAEs (Lawson et al., 2025)

To better understand how information evolves within transformer models, this research introduces the multi-layer sparse autoencoder (MLSAE), a novel interpretability tool trained on activation vectors from every layer of the residual stream simultaneously. While traditional methods analyze each layer in isolation, the MLSAE uses tied parameters across layers to identify shared features and track how specific concepts flow through the network. The authors discovered that while individual features appear across many layers when looking at broad datasets, they typically activate at a single, specific layer for any given token, suggesting that representations drift significantly as they move through the model. By quantifying this variance in latent activations, the study provides a more cohesive framework for mechanistic interpretability, helping researchers map the complex computational circuits that transform raw input into meaningful language.

Link: https://arxiv.org/abs/2409.04185

### Exploring the Residual Stream of Transformers (Yu et al., 2023)

This research investigates the residual stream of Transformers to clarify how these models predict the next word in a sequence. The authors demonstrate that the mechanism behind residual connections operates as a simple addition of before-softmax values, meaning that tokens with higher values in added vectors directly gain probability in the final output. By introducing log probability increase as a metric, the study successfully evaluates the contribution scores of specific layers and subvalues, allowing for the precise location of knowledge within the model. Furthermore, the text reveals a cross-layer activation process where earlier layers act as "queries" that trigger the release of factual information stored in the "values" of subsequent feed-forward networks. Ultimately, this work enhances interpretability by proving that knowledge is distributed across both attention and FFN modules through a complex, interconnected chain of parameters.

Link: https://arxiv.org/abs/2312.12141

### Reasoning Errors Have a Region and a Direction in the Residual-Stream Trajectory of LLMs (Damirchi et al., 2026)

This research paper investigates how Large Language Models (LLMs) internally distinguish between sound logic and flawed reasoning by analyzing the residual-stream trajectory of their hidden states. The authors identify a state-restoration trade-off: while previous methods focused only on the "motion" or change between layers to ignore distracting surface details, they often discarded the essential context-dependent state needed to interpret those changes. To resolve this, the researchers developed a three-reader framework that combines cross-layer motion with two restricted views of the model's internal location: a coarse region reader and a fine direction reader. Their findings demonstrate that this approach significantly outperforms existing methods, accurately identifying errors in both unseen reasoning benchmarks and factual verification tasks despite being trained only on reasoning data. Ultimately, the study suggests that the "validity" of a statement is a physical property encoded within a specific region and direction of the model's internal mathematical space.

Link: https://arxiv.org/abs/2608.05660

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md) and [Geometry-Manifolds](Geometry-Manifolds.md) (*Beyond Scalars*, Jiang et al., 2026) on residual-stream trajectories of valid vs. flawed reasoning.

### Spontaneous Context Restoration: How Language Models Recover from Corrupted Inputs (Garg & Beck, 2026)

The provided research report investigates spontaneous context restoration, a phenomenon where language models manage to produce accurate predictions despite receiving inputs damaged by deletion, replacement, or noise, even when they have been trained exclusively on clean data. The authors analyze both controlled attention-only transformers and multiple large, pretrained instruction-tuned models across diverse tasks to uncover how internal signals shift from corrupted to uncorrupted positions across network depth. By examining the geometry of the residual stream, the study reveals that successful repairs maintain strong angular alignment with clean states, whereas failures exhibit pronounced nonlinearity along corruption trajectories. Furthermore, the findings demonstrate that an early hidden-state linear probe can effectively predict potential generation failures prior to output, offering a practical pathway for deployable failure triage and selective verification. Finally, the research shows that moderate-corruption finetuning substantially bolsters model robustness by reducing local functional curvature, bridging the gap between internal representation geometry and reliable input recovery.

Link: https://arxiv.org/abs/2609.35475

### Transformer MLP Gate Thresholds Are Couplings to a Carried Reference Direction (Tuomi, 2026)

This research paper investigates how transformer language models determine the baseline activation states of their internal feed-forward layers, revealing that the corpus-mean direction of the residual stream serves as a crucial functional reference point. Rather than relying heavily on explicit bias parameters, the network naturally establishes gate thresholds through couplings to this carried reference direction, which remains remarkably stable and accounts for the resting inhibition of nearly all gate units. Experiments demonstrate that manipulating this reference vector drastically alters neuron firing rates and disrupts output predictions, proving its essential computational role in maintaining sparse activation patterns. Furthermore, this operating point forms early during training as a token-local phenomenon, highlighting how neural networks spontaneously construct internal reference coordinates to regulate their processing pathways.

Link: https://arxiv.org/abs/2609.31956

### The Geometry of Inference in Transformer Residual Streams (Mudarisov et al., 2026)

This study investigates the geometric specificity of transformer inference, exploring how language models transition intermediate residual states into distinct predictions for final outcomes. The authors track the trajectory of internal representations across model depths by comparing intermediate states against an empirical population of final residual endpoints from other contexts. They discover that while models exhibit an early average preference for their final state from the earliest layers, this coexistence with numerous individual alternative competitors highlights a gradual refinement process. Furthermore, by modeling these dynamics, the research demonstrates that directional alignment and endpoint geometry can significantly reduce competition even when Euclidean distances remain constant.

Link: https://arxiv.org/pdf/2609.37824

### Geometric and Behavioral Stratification in Transformer Residual Streams (Guda, 2026)

This research paper investigates geometric and behavioral stratification within transformer residual streams, demonstrating that a model's internal representations are organized hierarchically around its content-defined prediction direction. By analyzing eighteen models across different scales and architectures using a novel prediction-anchored decomposition called PDSF, the author reveals that transformer residual streams are divided into a narrow, scale-invariant prediction interface and a vast, prediction-distal complement that carries the bulk of computational state. The study establishes that the prediction direction functions as a privileged reference frame where direction rather than magnitude drives causal influence, and that this geometric organization corresponds directly to distinct behavioral profiles during autoregressive generation, such as immediate task-framing shifts versus delayed content substitution. Ultimately, these findings offer a geometric account of how high-dimensional computation coexists with linear readout, providing crucial insights into model scaling, interpretability, and the limitations of output-based evaluation.

Link: https://arxiv.org/abs/2608.12447

### SemRF: A Semantic Reference Frame for Residual-Stream Dynamics in Language Models (Gu et al., 2026)

The source text introduces Semantic Reference Frames (SemRF) as a rigorous framework to analyze how transformer language models process information across different layers without falling victim to measurement drift. By establishing stable semantic anchors, the authors separate the underlying computational dynamics from unstable readout methods, turning hidden-state updates into depthwise semantic trajectories. These trajectories are evaluated through a margin-relaxed semantic tube, where a canonical trace is computed by minimizing an optimized path action that penalizes excess movement, oscillations, and unwanted target-direction backtracking. Furthermore, the framework demonstrates that smooth, low-curvature traces achieve piecewise-linear compressibility, providing a frame-relative measure of local knowledge density and offering a principled way to link model representations to parameter efficiency.

Link: https://arxiv.org/abs/2606.32022

### Uncovering Uncontrolled Repetition through Residual Stream Dynamics (Zhang et al., 2026)

The research paper introduces Tokenwise Residual Comparison (TRC), a novel diagnostic and defensive framework designed to identify and suppress uncontrolled repetition failures in large language models and vision-language models. The authors demonstrate that while previous interpretability studies focused on prominent internal features in deeper layers, repetition signals actually emerge early in shallow layers and propagate through the network via residual connections. By aligning generated sequences by their repetition cycles, TRC successfully localizes anomalies to specific layers and coordinates without requiring auxiliary network modules. Furthermore, selective suppression of these identified residual components mitigates resource consumption attacks by dramatically reducing loop rates and generation lengths while preserving benign task performance across various model families.

Link: https://arxiv.org/abs/2609.38802

## SEE ALSO - [AI Reasoning](AI%20Reasoning.md), [Dynamical Systems](Dynamical%20Systems.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Interpretability](Interpretability.md), [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md), [Post-Training](Post-Training.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md)
