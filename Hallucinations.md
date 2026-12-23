# Hallucinations 

> **In this file:** Why language models produce false or unsupported output: internal mechanisms, detection methods and surveys. AI only. This file is about failures at the output; for knowledge a model holds internally but does not express, see [Latent-Hidden](Latent-Hidden.md).


### Do I Know This Entity? Knowledge Awareness and Hallucinations in Language Models (Ferrando et al., 2025)
Large language models frequently struggle with factual errors, but the internal mechanisms driving model hallucinations remain poorly understood. To address this gap, researchers utilize sparse autoencoders as an interpretability tool to uncover specific directions within a model's representation space that govern entity recognition and self-knowledge. These meaningful directions successfully dictate whether a model can accurately recall facts about a given subject or whether it will ultimately refuse to answer due to a lack of information. Furthermore, manipulating these internal representations causally influences downstream attention mechanisms, demonstrating that instruction-tuning successfully repurposes existing neural pathways to control knowledge refusal and mitigate hallucinations.

Link: https://arxiv.org/pdf/2411.14257

> **Curator note:** See also [Entity-State Tracking](Entity-State%20Tracking.md), [Interpretability](Interpretability.md), and [Post-Training](Post-Training.md) (instruction-tuning repurposes knowledge-awareness directions for refusal).

### Two Pathways to Truthfulness: On the Intrinsic Encoding of LLM Hallucinations (Luo et al., 2026)
Large language models frequently generate convincing yet false outputs, and researchers have discovered that internal representations contain rich signals of factual reliability. This study demonstrates that these truthfulness cues operate through two distinct information pathways: a Question-Anchored pathway that relies heavily on the flow of data from the input question to the final answer, and an Answer-Anchored pathway that independently derives self-contained evidence directly from the generated text. Furthermore, the research reveals that these mechanisms correlate closely with the model's knowledge boundaries, where well-established facts favor the question-based route while less familiar, long-tail information relies on the answer-based approach. By leveraging the model's intrinsic self-awareness to distinguish between these pathways, the paper introduces innovative pathway-aware detection strategies that significantly improve the accuracy of identifying generative errors.

Link: https://arxiv.org/pdf/2601.07422

> **Curator note:** See also [Latent-Hidden](Latent-Hidden.md) (*Inside-Out*, Gekhman et al., 2025; Azaria & Mitchell, 2023).

### The Detectability Gap: Hidden Heterogeneity in Hallucination Detection Across Language Models (Darshan et al., 2026)

This research investigates hidden differences in hallucination detection across language models by analyzing how consistently models generate incorrect answers when sampled multiple times. The text establishes that errors fall into two distinct behavioral categories: Ghost hallucinations, where models repeatedly output the exact same wrong answer, and Flickering hallucinations, where the incorrect responses vary widely across different sampling seeds. While standard detection methods easily spot the scattered errors, they suffer from a detectability gap that makes consistently repeated mistakes much harder to identify. Through lexical, semantic, and trajectory-based evaluations, the authors prove that this detectability asymmetry persists even when measurements are completely decoupled from the initial agreement metrics. Ultimately, the study highlights that regime prevalence depends heavily on the specific model being used, demonstrating that aggregate performance scores mask persistent failures and underscoring the need for specialized detection strategies in resource-constrained environments.

Link: https://arxiv.org/pdf/2609.35860

### LLMs Know More Than They Show: On the Intrinsic Representation of LLM Hallucinations (Orgad et al., 2025)

This research paper investigates large language model hallucinations by analyzing their internal representations rather than relying solely on external behavior. The authors discover that truthfulness information is heavily concentrated in exact answer tokens, enabling significantly more accurate error detection when these specific locations are targeted. However, these intrinsic error detectors fail to generalize broadly across different tasks, revealing that truthfulness encoding is multifaceted and task-specific rather than universal. Furthermore, the study demonstrates that internal representations can successfully predict nuanced error types and even expose a hidden discrepancy where models internally encode the correct answer while externally generating an incorrect one.

Link: https://arxiv.org/pdf/2410.02707

> **Curator note:** See also [Latent-Hidden](Latent-Hidden.md) (*Inside-Out*, Gekhman et al., 2025; Azaria & Mitchell, 2023) and [AI Reasoning](AI%20Reasoning.md) (*When Models Know More Than They Say*).

### Hallucination Basins: A Dynamic Framework for Understanding and Controlling LLM Hallucinations (Cherukuri & Varshney, 2026)

The research paper investigates the internal mechanisms of large language models and introduces a geometric framework called hallucination basins to explain why these systems generate fluent yet factually incorrect outputs. The authors demonstrate that hallucinations are driven by a task-dependent geometric collapse, where token trajectories become trapped in specific attractor regions of the latent space depending on the answer cardinality of the task. Furthermore, the study establishes that factoid tasks exhibit clear single-basin collapse and high separability, whereas complex generation and misconception tasks form multi-basin partitioning with overlapping structures. Ultimately, this dynamical systems perspective enables the development of a lightweight, geometry-aware steering method that successfully mitigates hallucinations without requiring any model retraining.

Link: https://arxiv.org/abs/2604.04743

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Hallucination Detection in LLMs Using Spectral Features of Attention Maps (Binkowski et al., 2025)

Large Language Models frequently suffer from hallucinations, generating unfaithful or nonsensical outputs, which necessitates reliable internal hallucination detection methods for safety-critical applications. To address this limitation, researchers propose treating attention maps as directed graph adjacency matrices and leveraging their spectral features rather than relying solely on traditional attention scores. This novel approach introduces the LapEigvals method, which computes the top-k eigenvalues of the graph Laplacian matrix across all model layers and tokens to effectively capture disruptions in information flow. Extensive empirical evaluations demonstrate that this supervised technique achieves state-of-the-art performance and superior robustness across diverse datasets and model architectures compared to existing baselines.

Link: https://arxiv.org/pdf/2502.17598

> **Curator note:** See also [Attention](Attention.md), [Geometry-Manifolds](Geometry-Manifolds.md), and [Measurement](Measurement.md).

### Why Language Models Hallucinate (Tauman Kalai et al., 2025)

This academic paper explores the statistical and systemic reasons why large language models (LLMs) hallucinate, or produce plausible but incorrect statements. The authors argue that hallucinations are not mysterious, but rather originate as errors in binary classification during the model's pretraining phase, where the difficulty of distinguishing incorrect statements from facts under natural statistical pressures makes errors inevitable. Crucially, the persistence of these overconfident falsehoods is a socio-technical problem because current evaluation procedures—which rely heavily on binary metrics that reward guessing and penalize acknowledging uncertainty—incentivize models to be "good test-takers." The authors propose a solution that involves modifying existing, widely-used benchmarks to incorporate explicit confidence targets that reward abstention when a model is unsure, thereby steering the field toward more trustworthy AI systems.

Link: https://arxiv.org/pdf/2509.04664

> **Curator note:** Key socio-technical framing of how binary evaluation benchmarks incentivize guessing over abstention; see also [Post-Training](Post-Training.md), [Sycophancy](Sycophancy.md), and [Research-Bias-Funding](Research-Bias-Funding.md).

### External Observers May See More Clearly: Cross-Model Span-Level Hallucination Detection in Large Language Models via Hidden State Probing (Gupta & Buscaldi, 2026)

The provided text introduces an innovative white-box methodology for fine-grained, token-level hallucination span detection within large language models, moving past traditional sentence-level binary classification to track exact boundaries of semantic drift. By analyzing layer-wise activation patterns and neuron activation scores, the authors locate critical network layers where factual deviations originate and feed these continuous features into progressive sequence-labeling architectures. Furthermore, the research pioneers a cross-model supervision framework in which an external observer examines the internal states of a generating model to identify flaws. Remarkably, experimental results demonstrate that external models—even smaller ones—can match or exceed self-detection capabilities, proving that self-analysis is not the ultimate performance limit for localizing model errors.

Link: https://arxiv.org/pdf/2610.02066

> **Curator note:** See also [Latent-Hidden](Latent-Hidden.md) and [Interpretability](Interpretability.md).

### Evaluating the Effects of Prompt Perturbation on Bias and Hallucination in Large Language Models (Yousefi et al., 2026)

This research paper investigates how minor adjustments to input inquiries influence the reliability and stability of large language models when deployed for critical decision-making tasks. By utilizing a systematic evaluation framework that subjects advanced AI models to various semantic prompt perturbations across challenging benchmark datasets, the authors analyze both predictive correctness and systematic prejudice. The findings reveal that certain models, like Claude 3, demonstrate remarkable robustness and minimal hallucination under linguistic variations, whereas others exhibit significant performance drops and elevated error rates. Ultimately, this study emphasizes the critical need for rigorous model auditing and validation to ensure that artificially intelligent assistants operate safely and effectively in real-world applications.

Link: https://arxiv.org/pdf/2609.35804

### Faithful Activation Verbalization: Reducing Hallucinations in LLM Representation Interpretation (Zhao et al., 2026)

The source introduces AVPO, a novel two-stage framework designed to reduce hallucinations when interpreting the hidden representations of large language models. By first converting hidden activations into an explicit textual readout and subsequently evaluating that text using a frozen question-answering model, the approach successfully separates information retrieval from reasoning. To optimize this process, the authors employ direct preference optimization paired with specific rewards for semantic recoverability and lexical fidelity, enabling compact decoders to outperform traditional question-conditioned verbalizers. Furthermore, extensive experiments across diverse datasets demonstrate that this method consistently improves gist- and detail-level information recovery while fabricating significantly fewer details.

Link: https://arxiv.org/pdf/2609.34033

> **Curator note:** See also [Interpretability](Interpretability.md) and [Latent-Hidden](Latent-Hidden.md) (pairs with *Patchscopes*, Ghandeharioun et al., 2024).

### The Commit-Abstain Circuit: Why Language Models Hallucinate Instead of Abstaining (Nguyen et al., 2026)

This research investigates why language models frequently hallucinate by providing confident answers rather than gracefully admitting they do not know. By examining internal model dynamics, the authors discover that unanswerability signals are present within the model, but commitment-promoting components act earlier to build momentum while abstention-promoting components arrive too late as insufficient corrections. To isolate this mechanism, the study introduces the Commit-Abstain Circuit (CAC), which is a localized, sparse subset of attention heads and MLP sublayers responsible for this behavioral failure. Building upon these internal insights, the researchers develop a lightweight policy trained on CAC activations that significantly improves decision accuracy, reduces false abstentions, and generalizes successfully to out-of-distribution datasets and larger language models.

Link: https://arxiv.org/pdf/2609.32964

> **Curator note:** See also [Post-Training](Post-Training.md), [Interpretability](Interpretability.md), and [Latent-Hidden](Latent-Hidden.md).

### The Alignment Paradox: How Post-Training Amplifies Confident Hallucinations in Language Models (Huang et al., 2026)

This report introduces and examines the Alignment Paradox, a critical phenomenon where post-training alignment drives language models to produce incorrect factual answers with extreme confidence. Through comprehensive evaluations across multiple model families and benchmarks, the authors demonstrate that unaligned base models correctly express uncertainty over unfamiliar knowledge, whereas instruction-tuned and preference-optimized checkpoints dramatically multiply high-confidence errors. Mechanistic probing using the Logit Lens reveals that this overconfidence does not stem from early reasoning, but rather emerges sharply in late transformer layers through unconstrained logit margin expansion. Because conventional inference-time heuristics fail to resolve this issue, the study proposes a principled training-time remedy called Bounded Dynamic Margin (BDM) optimization, which successfully suppresses confident hallucinations while preserving general reasoning capabilities.

Link: https://arxiv.org/pdf/2609.32617

> **Curator note:** See also [Post-Training](Post-Training.md) and [Sycophancy](Sycophancy.md).

### Hallucination Neurons and Where to Find Them: An Investigation into the existence of Hallucination Neurons (Cavus et al., 2026)

This research paper investigates mechanistic interpretability in large language models by introducing a rigorous five-step diagnostic protocol to evaluate claims about specialized internal units like hallucination-associated neurons. The study successfully replicates high detection performance and significant causal effects through targeted interventions, proving that sparse internal probes can reliably capture meaningful behavioral signals. However, the evaluation uncovers critical methodological vulnerabilities, demonstrating that identified neuron sets suffer from high feature correlation, limited stability, and ranking disagreement that challenge strong localization claims. Ultimately, the work emphasizes that predictive accuracy and causal influence do not guarantee unique structural mapping, urging the field to adopt routine diagnostic validation to distinguish true localization from generalizable feature detection.

Link: https://arxiv.org/pdf/2609.29781

> **Curator note:** See also [Interpretability](Interpretability.md) and [Measurement](Measurement.md).

### Detecting Hallucination in LLMs: Tracing the Topological Signatures of Impaired Context Sharing (Jalilfard et al., 2026)

This research study introduces an innovative, single-pass technique for detecting hallucination in large language models by examining the structural properties of their attention mechanisms. The authors discover that unfaithful or incorrect responses consistently stem from impaired context sharing, which manifests as information bottlenecks and over-squashing within the model's attention graphs. To quantify these hidden structural flaws efficiently, the paper proposes utilizing Forman-Ricci curvature penalties, mutual outgoingness scores, and joint attention entropy as a robust set of response-length-independent features. Through extensive experiments across multiple established benchmarks and diverse model architectures, the authors demonstrate that training a simple linear probe on these topological features outperforms traditional multi-response and attention-based baselines. Ultimately, this work provides valuable insights into the internal mechanics of language generation while offering a computationally lightweight and reliable tool to spot factual errors in real-time.

Link: https://arxiv.org/pdf/2609.21096

> **Curator note:** See also [Attention](Attention.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Cognitive Mirage: A Review of Hallucinations in Large Language Models (Ye et al., 2023)

This research paper provides a comprehensive review of hallucinations in large language models, exploring why these artificial intelligence systems invent false information and how to fix the problem. The authors examine the underlying mechanisms and a detailed taxonomy of how these errors manifest across various text generation tasks, ranging from machine translation to visual question answering. Additionally, the study categorizes practical detection methods and correction strategies, such as evidence retrieval and multi-agent debate, to help developers evaluate and improve model reliability. Ultimately, the work aims to outline future research directions that will bridge the gap between artificial intelligence outputs and real-world facts, ensuring these systems become trustworthy tools for society.

Link: https://arxiv.org/pdf/2309.06794

### A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models (Tonmoy et al., 2024)

This academic survey comprehensively examines the major challenge of hallucination in large language models, which occurs when systems produce plausible yet factually incorrect text that undermines their reliability in sensitive applications. To address this widespread issue, the paper establishes a systematic taxonomy that organizes over thirty different mitigation strategies into distinct categories, including advanced prompt engineering, specialized model development, knowledge graph integration, and supervised fine-tuning. Ultimately, the authors synthesize these cutting-edge techniques to provide researchers and developers with a structured foundation for evaluating model accuracy, comparing mitigation frameworks, and guiding future advancements toward safer artificial intelligence.

Link: https://arxiv.org/pdf/2401.01313

### Detecting hallucinations in large language models using semantic entropy (Farquhar et al., 2024)

Large language models frequently generate unreliable and fabricated claims, known as confabulations, which hinders their safe adoption across critical domains. To solve this issue, the research introduces a novel statistical approach called semantic entropy, which measures model uncertainty at the level of meaning rather than focusing on exact word choices. By sampling multiple answers and clustering them by bidirectional entailment, the method successfully distinguishes between harmless stylistic variations and actual errors. Ultimately, this technique provides a robust, unsupervised way to detect LLM hallucinations and significantly improves question-answering accuracy without requiring task-specific training data.

Link: https://www.nature.com/articles/s41586-024-07421-0

### A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions (Huang et al., 2025)

This comprehensive academic survey provides a thorough analysis of hallucinations in large language models (LLMs), investigating why these systems generate plausible yet nonfactual content. The text establishes an innovative taxonomy of hallucinations, dividing them into factuality hallucinations regarding real-world errors and faithfulness hallucinations concerning inconsistencies with user instructions or context. Furthermore, the source systematically explores the root causes of hallucinations across the data, training, and inference stages of model development. Finally, it outlines various detection methods and evaluation benchmarks while reviewing representative mitigation strategies to enhance the reliability of AI and information retrieval systems.

Link: https://arxiv.org/pdf/2311.05232

### Do Internal Representations Reveal Hallucinations? Predictive, Geometric, and Intervention Evidence Across LLMs (Aredla et al., 2026)
The research investigates whether factuality-related signals are embedded within the internal states of large language models, exploring how these hidden patterns can be leveraged to catch unsupported or fabricated text. To test this hypothesis, the authors utilize a shared LLaMA-2-7B backbone across three complementary methodologies: predictive hidden-state probing, targeted neuron intervention, and representational geometry analysis. Their findings reveal that compact classifiers trained on final-layer activations can successfully predict model inaccuracies without relying on external retrieval or repeated sampling. Furthermore, causal interventions and directional evaluations offer supplementary evidence regarding depth-nonuniform sensitivity and linear geometric structure within transformer representations. Ultimately, this multi-faceted approach demonstrates that internal neural activations serve as a practical, low-latency substrate for automated hallucination detection.

Link: https://openreview.net/pdf?id=lX84mXrd2M

> **Curator note:** See also [Latent-Hidden](Latent-Hidden.md) and [Geometry-Manifolds](Geometry-Manifolds.md).


## SEE ALSO - [AI Reasoning](AI%20Reasoning.md), [Attention](Attention.md), [Dynamical Systems](Dynamical%20Systems.md), [Entity-State Tracking](Entity-State%20Tracking.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Interpretability](Interpretability.md), [Latent-Hidden](Latent-Hidden.md), [Measurement](Measurement.md), [Post-Training](Post-Training.md), [Research-Bias-Funding](Research-Bias-Funding.md), and [Sycophancy](Sycophancy.md)
