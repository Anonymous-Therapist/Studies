# Grokking and Compression Studies

> **In this file:** Grokking (a network suddenly generalising long after it has memorised its training data) and compression as a principle of learning and intelligence. Covers both neural networks and human cognition.


### Grokked Transformers are Implicit Reasoners: A Mechanistic Journey to the Edge of Generalization (Wang et al., 2024) 

This research explores how transformer models acquire the ability to perform implicit reasoning over internal knowledge through a process called grokking. The authors demonstrate that while these models initially appear to overfit by memorizing data, they eventually develop efficient generalizing circuits only after extended training well beyond the point of perfect training accuracy. A critical finding is that the level of systematic generalization depends on the specific reasoning task; transformers succeed in comparison tasks by developing parallel circuits but struggle with compositional reasoning due to a lack of cross-layer memory sharing. Furthermore, the study highlights the unique power of parametric memory, showing that a fully grokked transformer can solve complex, large-scale reasoning problems that current state-of-the-art models like GPT-4 and Gemini fail to handle using retrieval-based methods. Ultimately, the paper provides a mechanistic journey into the model's internals to explain how data distribution and architectural constraints dictate the boundary between simple memorization and true logical induction.

Link: https://arxiv.org/pdf/2405.15071

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md).

### Grokking as Relational Abstraction Learning in Modular Arithmetic Transformers (Zhang et al., 2026)

Grokking in modular arithmetic has established itself as the quintessential fruit fly experiment, serving as a critical domain for investigating the mechanistic origins of model generalization. Despite its significance, existing research remains narrowly focused on specific local circuits or optimization tuning, largely overlooking the global structural evolution that fundamentally drives this phenomenon. We propose that grokking originates from a spontaneous simplification of internal model structures governed by the principle of parsimony. We integrate causal, spectral, and algorithmic complexity measures alongside Singular Learning Theory to reveal that the transition from memorization to generalization corresponds to the physical collapse of redundant manifolds and deep information compression, offering a novel perspective for understanding the mechanisms of model overfitting and generalization.

Link: https://arxiv.org/pdf/2603.29262v2

### Low-Dimensional and Transversely Curved Optimization Dynamics in Grokking (Xu, 2026)

This research investigates the geometric mechanics of grokking, the process where a neural network suddenly shifts from memorizing data to understanding general rules. The authors demonstrate that during training, the network’s weights evolve along a remarkably simple, rank-1 execution manifold, while a buildup of loss-landscape curvature accumulates in directions orthogonal to this path. This curvature, measured by the non-commutativity of gradient steps, acts as a precursor to generalization, consistently appearing as a predictive warning sign before the network "groks" the underlying logic. By using spectral analysis, the study reveals that the transition is triggered by a symmetry-breaking event in the attention weights, where an unstable representation finally locks into a single, dominant orientation. Ultimately, the paper provides both a physical and causal framework for understanding grokking as a metastable escape from a narrow memorization subspace into a stable, generalizing solution.

Link: https://arxiv.org/pdf/2602.16746

### Grokking as an entanglement transition in tensor network machine learning (Pomarico et al., 2025)

This research paper investigates grokking, a phenomenon where a machine learning model suddenly masters generalization after a long period of stagnation, by framing it as an entanglement dynamical transition within quantum-inspired tensor networks. By utilizing Matrix Product States (MPS) to classify complex data like Fashion MNIST images and genomic patterns in liver cancer, the authors demonstrate that this sudden leap in accuracy coincides with a physical shift in the model's internal quantum correlations. Specifically, the learning process triggers a transition from a volume-law entanglement—where information is spread globally across the network—to a more localized sub-volume law as the system extracts specific, meaningful features. Beyond theoretical insights, the study applies this framework to identify gene sub-communities and potential biomarkers, suggesting that the "lightbulb moment" of grokking is actually the observable result of a structural reorganization of information within the underlying quantum many-body system.

Link: https://arxiv.org/pdf/2503.10483

### Compressed Sensing using Generative Models (Bora et al., 2017)

This paper introduces a novel framework for compressed sensing that replaces traditional sparsity-based assumptions with the structural power of deep generative models. By constraining the reconstruction process to the range of a pre-trained generator, such as a VAE or GAN, the authors demonstrate that an unknown signal can be accurately recovered from significantly fewer linear measurements than standard methods like Lasso require. The research establishes a new theoretical foundation called the Set-Restricted Eigenvalue Condition (S-REC), proving that random Gaussian measurements are sufficient for robust recovery when using these sophisticated models. Ultimately, the work shows that as generative models become more expressive, they can more efficiently capture the underlying distribution of natural data, leading to superior performance in practical tasks like image reconstruction and super-resolution.

Link: https://arxiv.org/pdf/1703.03208

### Semantic Compression via Multimodal Representation Learning (Grassucci et al., 2025)

This research paper explores how to improve the efficiency of artificial intelligence by using semantic compression to reduce the storage size of data representations without losing their meaning. The authors identify that modality alignment is the primary obstacle to efficiency; specifically, a "gap" often exists between how a model perceives different types of data, such as images and text, even when they describe the same thing. By training models with a higher temperature parameter, the researchers successfully minimize this modality gap, allowing diverse data types to merge into a single, unified centroid embedding. This innovative approach enables the system to store only one compact representation per concept rather than multiple large files, achieving significant memory savings while maintaining high performance on complex recognition tasks.

Link: https://arxiv.org/pdf/2509.24431

### Compression in Working Memory and Its Relationship With Fluid Intelligence (Chekaf et al., 2018)

This research explores how the ability to compress information in working memory serves as a primary driver of fluid intelligence. By using a SIMON-style memory task and algorithmic complexity metrics, the authors demonstrate that individuals who efficiently reorganize data into compact mental representations perform better on reasoning tests like Raven’s Matrices. The study suggests that storage and processing are most effectively linked to intelligence when they work together to optimize memory capacity through chunking. Ultimately, the findings propose a unified view where intelligence and data compression are essentially equivalent cognitive challenges.

Link: https://psycnet.apa.org/record/2018-10722-001

### Grokking as a First Order Phase Transition in Two Layer Networks (Rubin et al., 2024)

This research explores the phenomenon of grokking—the sudden, dramatic increase in a neural network's test accuracy after a long period of poor performance—by framing it as a first-order phase transition. Using advanced mean-field theory and an adaptive kernel approach, the authors demonstrate that the internal state of a deep neural network shifts between distinct learning phases analogous to the transition between water and vapor. Before grokking occurs, the network exists in a Gaussian Feature Learning (GFL) phase where it adapts smoothly but fails to capture complex patterns; however, during the transition, it enters a mixed phase where neurons develop entirely new, sharp representations of the target data. By analyzing two specific student-teacher models, the study provides analytically tractable predictions showing that this "assisted learning" of features allows finite networks to vastly outperform standard infinite-width models in terms of sample complexity. Ultimately, the text offers a unifying physical framework to classify how deep networks move from simple memorization to the discovery of high-dimensional useful internal representations.

Link: https://arxiv.org/pdf/2310.03789

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) on phase transitions and mean-field learning dynamics.

### Towards Understanding Grokking: An Effective Theory of Representation Learning (Liu et al., 2022)

Researchers from MIT apply tools from theoretical physics to investigate grokking, a phenomenon where artificial intelligence models suddenly achieve perfect generalization long after they have already overfitted their training data. By using an effective theory to model the movement of data points in high-dimensional space, the authors demonstrate that generalization is driven by the emergence of structured representations—essentially, the model discovers the underlying mathematical logic of the task rather than just memorizing answers. Their analysis identifies a "Goldilocks zone" for learning, where specific balances of hyperparameters like learning rates and weight decay allow a model to transition from simple memorization to true comprehension. Ultimately, the study provides a "phase diagram" for deep learning, suggesting that grokking is not a mysterious anomaly but a predictable state that can be controlled by managing the competition between the encoder and the decoder.

Link: https://arxiv.org/pdf/2205.10343

### Noise-Driven Escape from Metastable Phases explains Grokking in Deep Neural Networks (Tahla et al., 2026)

This paper proposes that the mysterious phenomenon of grokking—where a neural network suddenly masters a task long after appearing to overfit—is caused by the model getting temporarily stuck in metastable states. By analyzing deep linear networks through the lens of statistical physics, the authors demonstrate that L2 regularization creates energy barriers in the loss landscape, trapping the network in low-accuracy phases that correspond to incomplete feature learning. These models only achieve high generalization when stochastic gradient descent (SGD) noise provides enough "thermal" energy to drive them across these barriers, a process that follows predictable Arrhenius scaling. Ultimately, the research suggests that grokking is not a unique anomaly but a natural result of hysteresis and phase transitions, offering a mathematical framework to control learning delays by adjusting hyperparameters like learning rate and batch size.

Link: https://arxiv.org/pdf/2606.17120

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) on metastable states, hysteresis, and phase transitions.

### The Information-Theoretic Imperative: Compression and the Epistemic Foundations of Intelligence (Dittrich & Kinne, 2025)

The provided text introduces a comprehensive framework called the Information-Theoretic Imperative (ITI) and the Compression Efficiency Principle (CEP) to explain how survival pressure naturally forces the emergence of causal intelligence. It argues that any system persisting in a chaotic world must predict its environment to survive, which necessitates efficient compression of information due to limited physical and metabolic resources. This drive for efficiency acts as a mechanical filter, favoring generative models that capture true reality because superficial patterns eventually fail and accumulate costly "exceptions" that inflate a system's internal complexity. By synthesizing biology, artificial intelligence, and information theory, the authors propose a causal chain where the physical need to endure leads to epistemic alignment with the real world. Ultimately, the source provides testable predictions to validate these ideas, suggesting that intelligence is not a biological fluke but a physical necessity for any entity that remains organized over time.

Link: https://arxiv.org/pdf/2510.25883

### From Tokens to Thoughts: How LLMs and Humans Trade Compression for Meaning (Shani et al., 2025)

This research investigates the differences in how artificial intelligence and human minds organize knowledge, introducing a novel information-theoretic framework to evaluate whether Large Language Models grasp concepts like people do. By analyzing token embeddings from a diverse suite of models against classic human categorization data, the authors reveal that while AI models successfully establish broad conceptual categories, they struggle to capture fine-grained semantic nuances such as item typicality. Furthermore, the study demonstrates that models are aggressively optimized for statistical compression, whereas human cognition prioritizes adaptive richness and contextual flexibility over sheer mathematical efficiency. Ultimately, this work highlights critical conceptual divergences between artificial and natural intelligence, offering a valuable blueprint for developing future systems with more human-aligned semantic structures.

Link: https://arxiv.org/pdf/2505.17117

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Compression Represents Intelligence Linearly (Huang et al., 2024)
Extensive research demonstrates that lossless data compression and artificial intelligence are fundamentally connected, revealing that a large language model's capability to shrink raw text reliably mirrors its practical performance across diverse downstream tasks. By examining thirty-one different models over various domains like coding, mathematics, and general knowledge, the study establishes that compression efficiency correlates almost linearly with overall benchmark success. Furthermore, because this unsupervised compression metric remains resilient against data contamination and test overfitting, it serves as a robust and transparent alternative for evaluating machine intelligence.

Link: https://arxiv.org/pdf/2404.09937

### Dynamics as Code: On Model Compression via Dynamic System (Gao et al., 2026)
This research introduces a novel model compression paradigm that reimagines neural network weight reduction by utilizing dynamic systems to encode high-dimensional parameters into compact trajectory indices. To establish this approach as both mathematically sound and practical, the authors provide rigorous theoretical proofs linking state resolution to reconstruction error under Diophantine conditions, while broadening the methodology beyond traditional irrational winding to encompass four distinct dynamic system families. Furthermore, the framework incorporates efficient engineering techniques like KD-trees and error-control strategies to successfully scale the approach to massive architectures such as ResNet and billion-parameter language models. Extensive evaluations demonstrate that this dynamic system approach achieves competitive compression ratios and stable performance compared to classical pruning, quantization, and distillation methods without requiring costly post-hoc retraining.

Link: https://arxiv.org/pdf/2610.11115

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Language Modeling Is Compression (Delétang et al., 2024)
This research paper demonstrates that language modeling is equivalent to data compression, illustrating a deep connection between information theory and machine learning. The authors show that predictive models can be transformed into lossless compressors using arithmetic coding, meaning that minimizing a model's log-loss is the same as optimizing its compression rate. Through extensive empirical evaluation, the study reveals that large language models function as powerful general-purpose compressors capable of outperforming domain-specific tools on unseen data modalities like images and audio. Furthermore, the text explores optimal model-dataset size tradeoffs, showing that incorporating model parameters into adjusted compression metrics reveals strict limits on model scaling. Finally, the research establishes that compressors can be used as generative models for sequence prediction, while also examining how auxiliary techniques like tokenization impact overall compression performance.

Link: https://arxiv.org/pdf/2309.10668

### Algorithmic Compression via Pretrained Neural Networks (Genewein et al., 2026)
The provided source explores the theoretical and empirical connection between modern deep learning and algorithmic information theory, arguing that sequence prediction in large neural networks fundamentally acts as amortized Bayesian inference. By minimizing next-token prediction loss over vast and diverse datasets, these models implicitly learn to perform algorithmic compression and approximate the theoretical ideal of Solomonoff induction. The text systematically builds upon this core premise by first reviewing the mathematical foundations of memory-based meta-learning, demonstrating how models rapidly adapt in-context without changing their weights. It then validates this hypothesis through empirical evidence, showing that appropriately trained neural networks can match exact Bayesian predictors, compress data across modalities more effectively than traditional codecs, and even amortize complex algorithmic planning like chess valuation. Finally, the source addresses the remaining limitations of this paradigm, particularly the gap to interactive agency where passive prediction fails to account for active interventions, ultimately offering a comprehensive bridge between abstract computational theory and practical machine learning capabilities.

Link: https://www.mdpi.com/1099-4300/28/6/596

### Information Compression as a Unifying Principle in Human Learning, Perception, and Cognition (Wolff, 2019)
The provided text argues that information compression via the matching and unification of patterns (ICMUP) serves as a unifying principle across human learning, perception, and cognition. The author demonstrates this by illustrating how everyday cognitive functions—such as natural language, hierarchical categorization, binocular vision, and pattern recognition—fundamentally rely on reducing informational redundancy and merging similar data. Furthermore, this review introduces the SP Theory of Intelligence and its computer model to show how a simplified framework based on structural compression can successfully explain complex mental processes, reasoning, and neuroscience without relying on overly abstract mathematics. Ultimately, the work aims to present a comprehensive "Big Picture" where data compression is recognized as a fundamental engine of intelligence shared by both biological minds and advanced computational systems.

Link: https://onlinelibrary.wiley.com/doi/10.1155/2019/1879746

### Semantic Compression With Large Language Models (Gilbert et al., 2023)
This research paper investigates the viability of approximate compression using large language models like GPT-3.5 and GPT-4 to bypass strict input token limits. The authors examine how well these models can reduce text and code into compact latent representations while using specialized meta-prompts to preserve the underlying semantic intent rather than achieving word-for-word accuracy. To rigorously evaluate these capabilities, the study introduces two novel metrics—Exact Reconstruction Effectiveness and Semantic Reconstruction Effectiveness—which balance the trade-offs between compression ratios and fidelity. Ultimately, the findings reveal that while LLMs fall short of traditional lossless algorithms in exact reconstruction, they can successfully maintain core semantic meaning and accurately regenerate complex source code from heavily compressed prompts, effectively expanding the processing capacity of AI systems.

Link: https://arxiv.org/pdf/2304.12512

### Driven by Compression Progress: A Simple Principle Explains Essential Aspects of Subjective Beauty, Novelty, Surprise, Interestingness, Attention, Curiosity, Creativity, Art, Science, Music, Jokes (Schmidhuber, 2009)

The provided text introduces a novel theoretical framework proposing that subjective beauty, curiosity, creativity, and various forms of art and science are all natural outcomes of a single fundamental principle: the drive for compression progress. Instead of relying on traditional information theory, the author argues that observers experience intrinsic rewards and interest when their adaptive internal models successfully discover previously unknown regularities, thereby reducing the amount of data required to encode their experiences. This ongoing process of learning and optimizing data compressibility essentially acts as the primary engine for attention, active exploration, and artistic or scientific discovery. Ultimately, the paper outlines how this elegant principle can be modeled computationally through reinforcement learning, explaining everything from human emotional responses to the development of artificial intelligence systems.

Link: https://arxiv.org/pdf/0812.4360

> **Curator note:** Direct precursor to Schmidhuber's 2010 papers on compression progress, curiosity, and intrinsic motivation in [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md).

### Interestingness as an Inductive Heuristic for Future Compression Progress (Herrmann & Schmidhuber, 2026)
This source explores interestingness as an inductive heuristic for future compression progress, offering a formal framework to predict whether an artificial intelligence or computational system will achieve future breakthroughs based on its past learning trajectory. The authors establish that true autonomous open-endedness relies heavily on a prospective evaluation of tasks rather than post-hoc performance metrics, enabling systems to distinguish between unlearnable noise and genuinely worthwhile structures. By translating this problem into Algorithmic Information Theory, the text analyzes complexity-runtime profiles and demonstrates that the likelihood of future discoveries drops exponentially as the stagnation length—the gap since the last observed breakthrough—increases. Furthermore, the paper contrasts the Length Prior, Algorithmic Prior, and Speed Prior, proving that the Algorithmic Prior is significantly more optimistic about yielding future discovery. These theoretical insights are empirically validated across three diverse universal computational paradigms—2-Tag systems, Rule 110 cellular automata, and Brainfuck—confirming that recency of progress serves as a robust indicator for navigating complex, open-ended environments.

Link: https://arxiv.org/pdf/2605.14831

> **Curator note:** See also [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md) on intrinsic curiosity, open-ended exploration, and Schmidhuber's compression-progress framework.

### Information Compression, Multiple Alignment, and the Representation and Processing of Knowledge in the Brain (Wolff, 2016)
The text introduces the SP theory of intelligence as a unifying framework that explains how the human brain represents and processes knowledge through information compression. Its abstract model demonstrates that diverse cognitive tasks—such as pattern recognition, reasoning, and grammar parsing—are achieved by matching and unifying patterns into multiple alignments. To bridge this abstract logic with human biology, the paper proposes SP-neural, a model mapping these concepts onto pattern assemblies and neural pathways in the brain. Ultimately, the publication aims to show how neural networks can efficiently process complex knowledge and execute rapid, unsupervised learning without relying on conventional Hebbian mechanisms.

Link: https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2016.01584/full

### Musical beauty and information compression: Complex to the ear but simple to the mind? (Hudson, 2011)
The provided text proposes an intriguing hypothesis that musical beauty stems from information compression, suggesting that great artistic masterpieces share the same cognitive foundation as deep scientific insights. The author argues that human brains naturally evolved to compress sensory data efficiently to save mental storage space, linking this successful cognitive processing directly to our physiological reward and pleasure centers. Building on this biological framework, the passage explains that enduring musical compositions possess a deceptively low Kolmogorov complexity, meaning they sound sophisticated and intricate to the ears while actually resolving into simple, highly organized patterns within the mind. Ultimately, the mismatch between perceptual complexity and cognitive simplicity generates a rewarding intellectual thrill, explaining why timeless classical pieces captivate listeners by balancing challenging structures with ultimately satisfying resolutions.

Link: https://link.springer.com/article/10.1186/1756-0500-4-9

## See also - [AI Reasoning](AI%20Reasoning.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), [Dynamical Systems](Dynamical%20Systems.md), [Emotion-Valence-Attention](Emotion-Valence-Attention.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Understanding](Understanding.md) 
