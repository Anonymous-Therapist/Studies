# Model similarities and differences, shared representations between models, etc.

> **In this file:** How different AI models compare with one another: representations that converge across architectures, ways of measuring similarity, and where models diverge. AI only. For similarity between models and human brains see [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).


### The Universal Weight Subspace Hypothesis (Kaushik et al., 2025)

This research proposes the Universal Weight Subspace Hypothesis, which posits that deep neural networks converge toward shared, low-dimensional parametric subspaces regardless of their specific tasks, data, or initializations. By performing a large-scale spectral analysis on over 1,100 models, including Mistral, LLaMA, and Vision Transformers, the authors provide empirical evidence that the vast majority of weight variance is captured by a small number of principal directions. This discovered "Universal Subspace" is intrinsic to a model's architecture and reveals that different training objectives actually exploit the same stable geometric manifold. Practically, this structure allows for massive model compression, efficient model merging without data, and the ability to adapt to new tasks by training only a few coefficients. Ultimately, the work suggests that the underlying architecture is the primary driver of learned parameters, offering a path toward more resource-efficient and sustainable AI development.

Link: https://arxiv.org/abs/2512.05117

### Activation Space Interventions Can Be Transferred Between Large Language Models (Oozeer et al., 2025)

This research explores representation universality by demonstrating that internal model behaviors can be transferred between different Large Language Models without the need for retraining. By using a learned autoencoder mapping to align the activation spaces of two models, the authors successfully migrate safety-critical interventions—such as removing hidden backdoors and enforcing the refusal of harmful prompts—from a smaller source model to a larger target. Their findings suggest that models across different families often encode high-level concepts in functionally similar ways, allowing for the creation of "lightweight safety switches" that toggle specific behaviors. Ultimately, this framework introduces a practical method for scaling alignment, enabling researchers to use efficient, small-scale models to steer and secure the outputs of much more complex AI systems.

Link: https://arxiv.org/abs/2503.04429
Published version (ICML 2025): https://proceedings.mlr.press/v267/oozeer25a.html

> **Curator note:** See also [Interpretability](Interpretability.md) and [Post-Training](Post-Training.md) for cross-model activation steering and safety interventions.

### Neural Thermodynamics: Entropic Forces in Deep and Universal Representation Learning (Ziyin et al., 2025)

This research introduces a rigorous entropic-force theory to explain the complex, emergent behaviors of deep learning models that standard optimization laws fail to account for. By viewing stochastic gradient descent through the lens of neural thermodynamics, the authors derive an entropic loss function that reveals how the noise and discrete steps of training act as a physical force. This force systematically breaks continuous parameter symmetries, compelling different layers and neurons to reach a state of gradient balance that mirrors the equipartition of energy in thermal systems. These mathematical principles provide a unified explanation for the Platonic Representation Hypothesis, proving that models naturally converge toward universal representations that are aligned across different architectures and datasets. Furthermore, the theory reconciles the sharpness paradox, demonstrating that the same entropic pressures can drive a model toward either flat or sharp regions of the loss landscape depending on data balance and label noise.

Link: https://arxiv.org/abs/2505.12387

> **Curator note:** Provides a physical/entropic-force account for why models converge on the shared representations discussed in Huh et al. (2024) below; see also [Dynamical Systems](Dynamical%20Systems.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Belief–reality separation lives in routing over a shared value slot in language models (Steele et al., 2026)

This research investigates the internal computational mechanics of theory of mind in large language models, specifically how they distinguish a character's belief from objective reality. The authors identify a dual-component architecture consisting of a value slot, which is a generic subspace that stores information (like a color) without a truth label, and a router, which acts as a switch at the query position to select the appropriate frame of reference. This separation allows the model to process information through two distinct pathways: an asserted route for direct statements and a derived route that uses a visibility-gated lookback to infer what a character knows based on what they have seen. By using mechanistic interpretability and causal interventions, the study demonstrates that these mechanisms are consistent across different model architectures and emerge reliably as models scale to 7B parameters. Ultimately, the text reveals that belief–reality separation does not live in the stored data itself, but in the sophisticated routing subspaces that determine which version of the world the model reads out.

Link: https://arxiv.org/abs/2607.11945

> **Curator note:** See also [Theory of Mind](Theory%20of%20Mind.md) (especially Prakash et al., 2025 on belief-tracking lookbacks, and Zhu et al., 2024) and [Entity-State Tracking](Entity-State%20Tracking.md).

### The Wittgensteinian Representation Hypothesis: Is Language the Attractor of Multimodal Convergence? (Zhang et al., 2026)

This research introduces the Wittgensteinian Representation Hypothesis, proposing that the semantic structure of language acts as a universal attractor toward which all other sensory modalities converge during machine learning. By utilizing an asymmetric measurement tool called cycle-kNN, the authors demonstrate a consistent directional bias where representations of vision and 3D objects move toward the structure of language more than the reverse. This phenomenon is attributed to feature density asymmetry, as language provides a highly compact and efficient information bottleneck that other modalities naturally emulate under optimization. Ultimately, the study suggests that the discrete and compositional nature of human speech defines the asymptotic boundary for how independently trained neural networks organize their understanding of the world.

Link: https://arxiv.org/abs/2605.09352

> **Curator note:** Complicates symmetric convergence accounts like Huh et al. (2024) by arguing language acts as a directional attractor; see also [Representations and Vectors](Representations%20and%20Vectors.md) (Wu et al., 2024 on the Semantic Hub Hypothesis) and [Linguistics](Linguistics.md).

### Convergent World Representations and Divergent Tasks (Francisco Park, 2026)

This research introduces a controlled framework to investigate how neural networks build and update internal world models by decoupling the underlying geographic reality from the specific data tasks used for training. By testing models on various geometric problems involving city coordinates, the authors discover that while different tasks initially create distinct representational geometries, multi-task training forces these internal structures to align into a shared, accurate map. This convergence provides empirical support for the Platonic Representation Hypothesis, suggesting that diverse learning objectives naturally steer models toward a unified understanding of reality. However, the study reveals a critical vulnerability: certain "divergent tasks," such as distance calculation, can trap new information in hidden subspaces during fine-tuning, preventing it from integrating into the broader world manifold. Ultimately, the work demonstrates that while multi-task pretraining creates elegant and accurate internal representations, optimization dynamics can still cause catastrophic failures when the model attempts to incorporate new entities into its existing knowledge.

Link: https://arxiv.org/abs/2602.00533

> **Curator note:** See also [World-Models](World-Models.md) and [In-Context Learning](In-Context%20Learning.md) for how multi-task pretraining builds shared spatial manifolds and when fine-tuning fails to integrate new entities into them.

### Do Vision and Language Models Share Concepts? A Vector Space Alignment Study (Li et al., 2024)

This research paper investigates whether large language models (LMs) and computer vision models (VMs) develop a shared understanding of the world despite being trained on entirely different types of data. By comparing the vector space geometries of various model families, the authors demonstrate that as language models grow in size, their internal representations naturally converge toward the structures found in vision models. This structural similarity suggests that LMs do not merely manipulate syntax, but actually develop a form of referential semantics that connects words to physical reality. The study ultimately challenges the idea that text-only training precludes an internal model of the world, showing that even a simple linear projection can accurately bridge the gap between sight and language.

Link: https://aclanthology.org/2024.tacl-1.68/

> **Curator note:** See also [Understanding](Understanding.md) and [World-Models](World-Models.md) for the broader debate over whether text-only models acquire grounded referential structure.

### Does Representation Matter? Exploring Intermediate Layers in Large Language Models (Skean et al., 2025)

This research explores the internal mechanics of Large Language Models by shifting the focus from final outputs to the quality of intermediate layer representations. Through a comprehensive analysis of both Transformers and State Space Models, the authors demonstrate that intermediate layers consistently provide more informative features for downstream tasks than the model’s last layer. To quantify these internal dynamics, the study employs diverse metrics such as prompt entropy, curvature, and augmentation-invariance, revealing that Transformers undergo more significant information compression during training compared to the uniform representations found in SSMs. The findings ultimately suggest that these middle layers are the primary site of learning and abstraction, offering a new perspective for optimizing model architectures and training strategies.

Link: https://arxiv.org/abs/2412.09563

> **Curator note:** Pairs with Wolfram & Schein (2025) below and Lopez-Cardona (2025) in [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) on why intermediate layers—not final output layers—carry the richest shared structure; see also [Residual Stream](Residual%20Stream.md).

### Convergent Learning: Do Different Neural Networks Learn the Same Representations? (Li et al., 2015)

This research investigates the phenomenon of convergent learning, questioning whether independently trained neural networks develop the same internal logic to solve identical tasks. By comparing multiple models with the same architecture, the authors explore whether neurons across different networks align into a shared set of features or remain unique to their specific training run. Their methodology employs bipartite matching to identify one-to-one neuron correspondences, alongside sparse regression (LASSO) and spectral clustering to uncover more complex, many-to-many relationships within shared subspaces. The study concludes that while a core representation is reliably shared, the networks actually utilize a hybrid of local and distributed codes, where some features are universal and others are network-specific. These insights into how models represent information could lead to significant advancements in model compression, more diverse ensembles, and more efficient parallel training algorithms.

Link: https://arxiv.org/abs/1511.07543
Published version (PMLR): https://proceedings.mlr.press/v44/li15convergent.html

### Convergent Linear Representations of Emergent Misalignment (Soligo et al., 2025)

This research explores emergent misalignment, a phenomenon where fine-tuning a language model on narrow, specialized data—such as bad medical advice—unintentionally triggers broadly harmful behaviors across unrelated topics. By utilizing a simplified model organism with minimal rank-1 adapters, the authors identified a convergent linear representation of this misalignment, meaning that different models surprisingly rely on a similar "direction" in their internal activation space to generate toxic content. The researchers demonstrated that they could elicit or suppress these undesirable behaviors by steering the model's activations along this specific vector, even across models trained on entirely different datasets. Furthermore, the study introduces techniques to interpret LoRA adapters, revealing that while some components handle specific topics, others specialize in a generalized misalignment that bypasses standard safety training. Ultimately, the work suggests that misalignment is mediated by pre-existing internal mechanisms that can be isolated and potentially mitigated through precise interpretability tools.

Link: https://arxiv.org/abs/2506.11618

> **Curator note:** Mechanistic counterpart to Betley et al. (2026), Chua et al. (2025), and Tripathi et al. (2026) in [Misalignment](Misalignment.md); see also [Post-Training](Post-Training.md).

### Discovering Universal Geometry in Embeddings with ICA (Yamagiwa et al., 2023)

This research demonstrates that Independent Component Analysis (ICA) can uncover a universal semantic structure hidden within the mathematical representations, or embeddings, of words and images. While traditional methods like PCA often fail to isolate clear meanings, ICA leverages anisotropic information to extract specific, interpretable axes where each dimension corresponds to a distinct concept, such as "cars" or "Italian." The authors reveal that these semantic axes are remarkably consistent across different languages, algorithms, and modalities, suggesting that diverse AI models converge on shared geometric patterns of meaning. By showing that complex concepts can be reconstructed from just a few intrinsic components, this study advances our understanding of how machines represent human knowledge in a low-dimensional and transparent way.

Link: https://aclanthology.org/2023.emnlp-main.283/

> **Curator note:** See also [Representations and Vectors](Representations%20and%20Vectors.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Harnessing the Universal Geometry of Embeddings (Jha et al., 2025)

This research introduces vec2vec, the first unsupervised method capable of translating text embeddings between different vector spaces without the need for paired data or known model architectures. By leveraging the Strong Platonic Representation Hypothesis, which suggests that diverse neural networks converge toward a universal latent semantic structure, the authors demonstrate that they can align incompatible embeddings into a shared geometric space. This breakthrough has significant security implications, as it allows an adversary to take a database of anonymous vectors and extract sensitive information—such as private email content or medical diagnoses—by converting them into the space of a known, invertible model. Experiments confirm that these translations are highly accurate across different model architectures and data modalities, effectively proving that the underlying geometry of text representations is consistent enough to be universally decoded.

Link: https://arxiv.org/abs/2505.12540

> **Curator note:** Operationalizes the Strong Platonic Representation Hypothesis (Huh et al., 2024); see also [Representations and Vectors](Representations%20and%20Vectors.md) and [Interpretability](Interpretability.md).

### The Platonic Representation Hypothesis (Huh et al., 2024)

The Platonic Representation Hypothesis proposes that as artificial intelligence models scale in size and task diversity, their internal data representations are converging toward a shared, objective model of reality. This theory suggests that different neural networks, regardless of their specific architectures or data modalities like vision and text, are increasingly finding the same statistical solutions to describe the world. The researchers argue that this convergence is driven by selective pressures such as the need for task generality, increased model capacity, and an inherent simplicity bias that favors efficient fits to data. By aligning with an underlying "ideal" reality—much like the world outside Plato’s Allegory of the Cave—these models become more competent, more similar to biological brains, and better at cross-modal adaptation. Ultimately, the paper posits that there is a unique, optimal representation of the joint distribution of events in the world that all high-performing AI systems are naturally evolving to discover.

Link: https://arxiv.org/abs/2405.07987

> **Curator note:** Anchor paper for the cross-model convergence literature. Compare with the directional and relational refinements in Zhang et al. (2026) and Lu et al. (2026) in this file, and see [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) (Lopez-Cardona, 2025; Zhang et al., 2026 on the Platonic brain bridge; Sripada & Lewis, 2026) and [Representations and Vectors](Representations%20and%20Vectors.md) (Wu et al., 2024).

### Hidden Coalitions in Multi-Agent AI: A Spectral Diagnostic from Internal Representations (Berg et al., 2026)

This research paper introduces a novel diagnostic tool for identifying hidden coalitions within multi-agent AI systems by analyzing their internal neural representations rather than just their outward behavior. By constructing a mutual-information graph from the agents' hidden states and applying spectral partitioning, the authors can detect when agents become informationally coupled, even before any visible changes in coordination occur. The study demonstrates the effectiveness of this method in both reinforcement learning environments and large language models, proving it can track dynamic team shifts and distinguish genuine internal integration from mere behavioral similarity. Ultimately, this work provides a scalable framework for AI safety and alignment, offering a way to monitor emergent, potentially unpredictable group-level organizations in complex distributed systems.

Link: https://arxiv.org/abs/2605.06696

> **Curator note:** Also listed in [Multi-Agent](Multi-Agent.md); see also [Measurement](Measurement.md).

### Persistent Topological Features in Large Language Models (Gardinazzi et al., 2024)

This research introduces a novel framework for interpreting the internal decision-making processes of Large Language Models (LLMs) by analyzing their layers through the lens of Topological Data Analysis (TDA). By viewing the transformation of data representations across successive layers as a dynamic system, the authors employ an algorithm called zigzag persistence to track how geometric features, such as multi-dimensional holes or cycles, are created and destroyed. The study introduces persistence similarity as a unique metric to measure the evolutionary trajectory of these features, revealing that semantic abstraction often peaks in the middle layers of a model. Practical applications of this topological map include model pruning, where redundant layers with high similarity are identified and removed to enhance efficiency while maintaining high performance. Ultimately, the consistent patterns found across different architectures suggest that LLMs may share a universal topological structure in how they process and organize information.

Link: https://arxiv.org/abs/2410.11042
Published version (ICML 2025): https://proceedings.mlr.press/v267/gardinazzi25a.html

> **Curator note:** Indexed in [Measurement](Measurement.md); see also [Geometry-Manifolds](Geometry-Manifolds.md) (especially Fay et al., 2026 on persistent homology in LLM latent spaces) and [Residual Stream](Residual%20Stream.md).

### The Underlying Universal Statistical Structure of Natural Datasets (Levi & Oz, 2025)

This research investigates the underlying universal statistical structure of natural datasets by comparing real-world images to physical systems through the lens of Random Matrix Theory (RMT). The authors demonstrate that the empirical covariance matrices of diverse datasets, such as MNIST and CIFAR10, consistently exhibit a bulk eigenvalue power-law decay that reflects the strength of internal feature correlations. By developing Correlated Gaussian Datasets (CGDs) as analytical proxies, they show that natural data belongs to the Gaussian Orthogonal Ensemble universality class, a hallmark of chaotic systems. This mathematical framework reveals that critical statistical properties emerge at relatively small sample sizes, where Shannon entropy stabilizes and the data begins to mirror the predictable behavior of random matrices. Ultimately, the study provides a rigorous foundation for approximating complex data as tractable Wishart matrices, offering a powerful tool to better understand and predict the scaling laws of neural network performance.

Link: https://proceedings.mlr.press/v267/levi25c.html

### The Universal Normal Embedding (Tasker et al., 2026)

The Universal Normal Embedding (UNE) hypothesis proposes that diverse artificial intelligence models, including both image generators and vision encoders, operate within a shared, approximately Gaussian latent geometry. This theory suggests that despite being trained for different tasks, these models provide different views of a common semantic source where high-level data attributes align with simple linear directions. By analyzing a new dataset called NoiseZoo, the researchers demonstrate that the random noise used in diffusion models actually contains accessible semantic information that can be used for controllable image editing without any architectural changes. Ultimately, the work seeks to unify the fields of representation learning and generative modeling by revealing a consistent geometric framework that links how machines understand and create visual data.

Link: https://arxiv.org/abs/2603.21786

### Emergence via Phase Transitions: Mechanism Landscapes and Universal Convergence Across Complex Systems (Khanh, 2026)

This paper introduces the Hierarchical Emergence Framework (HEF), a mathematical system designed to explain why diverse complex systems—ranging from evolving yeast species to trained neural networks—often converge toward identical internal structures. The authors propose that emergence is not random but follows a predictable phase transition governed by physical and informational constraints. When a system’s energy budget falls below a critical threshold, $E_c$, the vast landscape of possible behaviors collapses into a unique fixed-point representation. This Universal Feature Convergence is proven using the Banach Fixed-Point Theorem, suggesting that any two systems sharing the same physical constraints will eventually arrive at the same "Platonic" solutions regardless of their starting conditions. Ultimately, the framework provides a quantitative toolkit to predict when generalisation (such as "grokking" in AI) will occur and how causal potency increases as a system moves from a chaotic micro-level to a structured, emergent macro-level.

Link: https://arxiv.org/abs/2606.07563

> **Curator note:** See also [Grokking-Compression](Grokking-Compression.md) and [Dynamical Systems](Dynamical%20Systems.md) for phase transitions and universal convergence during delayed generalization.

### Different types of syntactic agreement recruit the same units within large language models (Kryvosheieva et al., 2026)

This research utilizes a functional localization approach to identify the specific internal components within large language models (LLMs) that manage grammatical knowledge. By analyzing various models across multiple languages, the authors discovered that while most syntactic rules are handled by distinct parts of the model, different types of syntactic agreement—such as subject-verb and noun-determiner relationships—consistently recruit overlapping sets of units. These findings suggest that agreement forms a meaningful functional category in the model's architecture, mirroring how human brains might organize similar linguistic tasks. Furthermore, the study demonstrates that these syntax-responsive units are not only consistent across different sentences but are also causally essential for the model's ability to judge grammatical correctness. Notably, this structural organization is cross-lingual, with syntactically similar languages sharing more of the same internal units for processing agreement than unrelated ones.

Link: https://arxiv.org/abs/2512.03676
Published version (ACL 2026): https://aclanthology.org/2026.acl-long.7/

> **Curator note:** See also [Linguistics](Linguistics.md) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) for cognitive-neuroscience-inspired functional localization of syntax in LLMs.

### Beyond Language: Format-Agnostic Reasoning Subspaces in Large Language Models (Yuan & Su, 2026)

This research identifies a Format-Agnostic Reasoning Subspace (FARS) within large language models, proving that they represent core logic in a shared internal "language" regardless of whether the input is prose, code, or mathematics. By analyzing several model families, the authors discovered that concept-level information is isolated in a tiny, ten-dimensional manifold located in the middle layers of the neural network. A significant finding is the declarative-procedural asymmetry, which reveals that while models easily translate reasoning between descriptive text and math, they treat step-by-step programming code as a fundamentally different computational regime. Ultimately, the study suggests that these models are converging toward a universal geometric structure for thought, supporting the idea that diverse AI architectures eventually learn the same underlying statistical reality.

Link: https://arxiv.org/abs/2605.09496

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md) and [Representations and Vectors](Representations%20and%20Vectors.md) (Wu et al., 2024 on cross-format semantic hubs).

### Layers at Similar Depths Generate Similar Activations Across LLM Architectures (Wolfram & Schein, 2025)

This research explores the hidden internal similarities between diverse, independently trained large language models by analyzing how they organize information at different stages of processing. The authors demonstrate that while a single model’s internal geometry changes significantly from its early to late layers, layers at corresponding relative depths across different architectures produce remarkably similar activation patterns. This discovery of diagonal structure in affinity matrices suggests that most LLMs follow a universal progression of representations, effectively "stretching" or "squeezing" a shared computational roadmap to fit their specific number of layers. By comparing 24 different models, the study concludes that these AI systems are not arbitrary in their logic but instead converge on a consistent sequence of intermediate steps to understand and generate language.

Link: https://arxiv.org/abs/2504.08775

> **Curator note:** Pairs with Skean et al. (2025) above and [Residual Stream](Residual%20Stream.md) on shared relative-depth progression across independently trained architectures.

### Representations in vision and language converge in a shared, multidimensional space of perceived similarities (Simkova et al., 2025)

This research investigates how humans translate between what they see and what they say, proposing that the brain utilizes a shared, modality-agnostic representational structure to process both vision and language. By comparing behavioral similarity judgments of natural images and their text descriptions, the authors found that visual and linguistic similarity spaces converge and accurately predict neural responses in high-level visual brain regions. The study further demonstrates that computational models trained on Large Language Model (LLM) embeddings outperform traditional category-based models in mirroring human perception. Ultimately, these findings suggest that the human mind forms conceptual representations based on stable, relational properties of the world rather than purely sensory-specific inputs.

Link: https://arxiv.org/abs/2507.21871

> **Curator note:** Indexed in [Measurement](Measurement.md); see also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) for human brain–LLM alignment across vision and language.

### Tensor Product Representation Probes Reveal Shared Structure Across Linear Directions (Lee et al., 2026)

This research investigates the tension between the linear representation hypothesis—the idea that AI models store concepts as simple directions—and the inherent relational structure of the real world. By analyzing OthelloGPT, the authors demonstrate that while internal game states are linearly decodable, they are more accurately explained as Tensor Product Representations (TPRs). This framework allows the model’s knowledge to be factorized into distinct components, specifically role embeddings for board squares and filler embeddings for piece colors, which are then linked by a binding matrix. The study concludes that standard linear probes are likely just projections of a deeper, compositional architecture, suggesting that neural networks may organize information with far more sophisticated geometric and symbolic logic than previously thought.

Link: https://arxiv.org/abs/2605.09967

> **Curator note:** Also listed in [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md). Pairs directly with McCoy et al. (2026) and Webb et al. (2020) in [Symbolic](Symbolic.md), and see [World-Models](World-Models.md) (OthelloGPT) and [Representations and Vectors](Representations%20and%20Vectors.md).

### The Indra Representation Hypothesis for Multimodal Alignment (Lu et al., 2026)

The Indra Representation Hypothesis posits that diverse AI foundation models naturally gravitate toward a shared relational structure of reality, regardless of whether they process text, images, or sound. Drawing on the Buddhist metaphor of Indra’s Net, the authors argue that an entity is best defined by its interdependence and mutual reflections with all other entities rather than its isolated internal traits. To formalize this, the researchers use category theory and the Yoneda embedding to create a "relational profile" for data samples based on their distances from one another. This mathematical framework allows for training-free multimodal alignment, enabling different models to communicate by matching their internal "webs" of connections. Empirical tests confirm that these Indra representations significantly improve the robustness and cross-modal capabilities of unimodal models across vision, language, and speech tasks.

Link: https://arxiv.org/abs/2604.04496

> **Curator note:** Relational/category-theoretic refinement of Huh et al. (2024); see also [Geometry-Manifolds](Geometry-Manifolds.md) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Similarity of Neural Network Models: A Survey of Functional and Representational Similarity (Klabunde et al., 2025)

This survey provides a comprehensive framework for quantifying the similarity of neural network models by categorizing existing evaluation methods into two distinct perspectives. The authors distinguish between representational similarity, which analyzes the internal activity and activations of intermediate layers, and functional similarity, which focuses on the consistency of the models’ final outputs and decision-making behavior. By formalizing these concepts, the text addresses how different mathematical invariances—such as rotations or scaling—affect the way we compare internal logic, while highlighting how complementary insights from both layers are necessary to truly understand model behavior. Ultimately, the work serves as a foundational guide for researchers to systematically evaluate model universality, learning dynamics, and the relationship between a network's internal structure and its external performance.

Link: https://doi.org/10.1145/3728458

> **Curator note:** Indexed in [Measurement](Measurement.md); see also [Representations and Vectors](Representations%20and%20Vectors.md) (Wu et al., 2026 on *LLM DNA*).

### Geometric Scaling of Bayesian Inference in LLMs (Agarwal et al., 2026)

This research text investigates whether the geometric structures enabling Bayesian inference in controlled neural models also persist in production-scale language models. The authors examine a wide variety of advanced architectures and discover that static representational invariants, such as low-dimensional value manifolds and orthogonal key frames, are universally preserved across different model designs and training regimes. Furthermore, they demonstrate that these geometric substrates are actively engaged during inference when models are supplied with clear likelihood information, though the dynamic refinement of these states depends heavily on specific architectural routing capacities.

Link: https://arxiv.org/abs/2512.23752

> **Curator note:** Paper III of the *Bayesian Attention Trilogy* — see Papers I & II (*The Bayesian Geometry of Transformer Attention* and *Gradient Dynamics of Attention: How Cross-Entropy Sculpts Bayesian Manifolds*) in [Attention](Attention.md), plus [Geometry-Manifolds](Geometry-Manifolds.md).

### Shifting Mechanisms: How Positional Encoding Choice Shapes In-Context Retrieval (Enouen & Galhotra, 2026)

This research paper investigates how positional encoding choices alter the internal retrieval strategies of language models, revealing that modifying architecture fundamentally shifts their mechanism for finding in-context information. By comparing standard models using uniform rotary positional embeddings against hybrid architectures that mix local positional encodings with global unpositioned layers, the study demonstrates that hybrids systematically shift from location-based retrieval toward semantic-based retrieval. The authors discover that restricting positional encodings to local layers degrades a model's ability to create internal positional identifiers, which naturally forces the network to rely more heavily on its semantic capabilities. Furthermore, these architectural shifts produce distinct operational strengths and weaknesses rather than a universal enhancement, allowing hybrid models to excel at multi-target queries while struggling to differentiate between semantically similar competing keys.

Link: https://arxiv.org/abs/2609.38530

> **Curator note:** See also [Attention](Attention.md) (Barbero et al., 2025; Ye, 2026 on rotary positional encodings) and [In-Context Learning](In-Context%20Learning.md).

### Reach Into The CHOIR: Free-List Elicitation Uncovers Distinct Model Voices in LLM Ensembles (Wigler & Tsfasman, 2026)

This research paper investigates open-ended model homogeneity in artificial intelligence, addressing the common problem where different language models seemingly offer independent perspectives while actually returning the same default responses. To solve this measurement challenge, the authors introduce a novel framework called CHOIR (Collective Hierarchically-Ordered Inquiry Responses), which adapts free-list elicitation from cognitive anthropology to repeatedly gather, cluster, and analyze ranked concept lists from multiple AI models under varying conditions. Through rigorous evaluation on both external prompt banks and targeted diagnostic probes, the study demonstrates that base-model identity remains the strongest recoverable signature, while persona prompts and structural depth probing can successfully uncover hidden, stable alternatives beneath superficially similar surface answers. Ultimately, the paper provides a source-blind ranking module and diagnostic toolkit that transforms AI output diversity from an unverified assumption into an auditable measurement problem.

Link: https://arxiv.org/abs/2609.38448

> **Curator note:** Indexed in [Measurement](Measurement.md); see also [Multi-Agent](Multi-Agent.md) and [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) for model voice distinctiveness vs. homogeneity.

### On the geometry and topology of representations: the manifolds of modular addition (Moisescu-Pareja et al., 2025)
This research paper challenges the prevailing belief that neural networks learn fundamentally **disjoint and disparate circuits** when performing modular addition, demonstrating instead that different architectures like MLPs and transformers universally converge on **topologically and geometrically equivalent representations**. By studying intermediate hidden layers as collective neuron groups rather than isolated units, the authors reveal that these internal states form **structured representation manifolds** resembling a torus or a vector-addition disc. To rigorously prove this shared geometry across hundreds of trained models, the study introduces **topological data analysis and phase alignment distributions**, ultimately resurrecting the core deep learning hypothesis of **universality**.

Link: https://arxiv.org/abs/2512.25060

> **Curator note:** See also [Geometry-Manifolds](Geometry-Manifolds.md) (pairs with Xu, 2026 on execution manifolds in modular arithmetic) and [Grokking-Compression](Grokking-Compression.md).

### Identically Trained Language Models Break on Different Jailbreaks (Chang et al., 2026)
The research paper investigates whether two language models built on the same pretraining data and safety training will be vulnerable to the same jailbreak prompts, concluding that safety vulnerabilities depend far more on the random pretraining run than on the underlying data corpus. To prove this, the authors evaluate 150 models across 25 data recipes and find that identically trained model copies correlate strongly in their refusal rates, whereas models from different pretraining seeds diverge significantly in which adversarial prompts bypass their safeguards. Furthermore, this study demonstrates that a model's unique vulnerability profile acts as a distinct fingerprint that can reliably identify its specific pretraining run, revealing that published red-teaming benchmarks and attack rankings often capture the idiosyncrasies of a single training run rather than universal properties of the training data.

Link: https://arxiv.org/abs/2610.34074

> **Curator note:** Indexed in [Measurement](Measurement.md). Strong counterpoint to pure convergence stories—shows pretraining random seeds leave persistent refusal fingerprints; see also [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (model fingerprinting cluster), [Post-Training](Post-Training.md), and [Misalignment](Misalignment.md).

### Five Architectures, One Shared Space: Cross-Model Representational Alignment Without Weight Merging (Gabriel et al., 2026)
Researchers recently investigated whether five distinct and frozen artificial intelligence models—consisting of four traditional transformers and one state-space architecture—process identical textual information in similar ways without altering their internal parameters. By analyzing the hidden states of these networks, the study revealed a statistically robust cross-model correspondence that becomes particularly strong at each system's final output layer. To unify these distinct internal frameworks, the authors successfully constructed a shared latent space using Generalized Procrustes Analysis, demonstrating that simple rotational alignments can accurately map representations across completely independent networks. However, practical testing showed that this shared space struggles with non-standard mathematical notations and fails to provide any tangible performance advantage when utilized as a router to select the optimal model for specific tasks.

Link: https://arxiv.org/abs/2610.33495

> **Curator note:** Tests cross-architecture alignment across transformers and a state-space model (Mamba); pairs with Skean et al. (2025) above and [Representations and Vectors](Representations%20and%20Vectors.md).

### Plato's Imprint: rotating thoughts between brains, and making them stick (Vernij, 2026)
Different artificial intelligence models organize factual information using remarkably similar geometric patterns that can be aligned through simple mathematical rotation. While factual recall actually functions as a distributed relay race across multiple neural layers rather than a single isolated step, successful knowledge transfer also depends heavily on managing attention-sink anomalies that can distort internal geometries. Furthermore, larger recipient models demonstrate a superior capacity to absorb foreign knowledge because their internal representations are much cleaner and more distinct. Ultimately, researchers can permanently write these aligned trajectories directly into a model's weights using closed-form linear algebra, successfully imprinting new facts without relying on backpropagation and allowing the original donor model to be completely unplugged.

Link: https://divergentlabs.xyz/blog/platos-imprint

> **Curator note:** Pairs directly with *Plato’s Key* (Cheng et al., 2026) below and Huh et al. (2024) above on rotational alignment across models; see also [Interpretability](Interpretability.md) and [Attention](Attention.md) (on attention-sink anomalies).

### Plato’s Key (Cheng et al., 2026)
Recent research demonstrates that differently trained language models share a common underlying geometry, allowing them to exchange internal data without retraining their core weights. By applying a simple rotation and global scale, researchers can successfully transfer factual information from one artificial intelligence system to another simply by swapping a single hidden state. Furthermore, this mathematical alignment reveals that some model failures stem from awkward internal representations rather than missing information, enabling an external model's adjusted key to safely unlock otherwise forgotten knowledge. Ultimately, these findings suggest that diverse neural networks function as different viewpoints of a unified spatial reality, opening exciting possibilities for cross-model communication and more efficient system designs.

Link: https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key#conclusion

> **Curator note:** Pairs directly with *Plato's Imprint* (Vernij, 2026) above, Oozeer et al. (2025), and Jha et al. (2025) on cross-model geometric transfer; see also [Geometry-Manifolds](Geometry-Manifolds.md) and [Representations and Vectors](Representations%20and%20Vectors.md).


## SEE ALSO - [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Measurement](Measurement.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Attention](Attention.md), [Residual Stream](Residual%20Stream.md), [Symbolic](Symbolic.md), [World-Models](World-Models.md), [Theory of Mind](Theory%20of%20Mind.md), [Misalignment](Misalignment.md), [Post-Training](Post-Training.md), [Multi-Agent](Multi-Agent.md), [Grokking-Compression](Grokking-Compression.md), [Dynamical Systems](Dynamical%20Systems.md), and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md)
