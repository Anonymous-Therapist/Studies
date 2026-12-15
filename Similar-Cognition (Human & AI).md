# Sources on Similar Cognition between human/AI and AI cognition studies 

> **In this file:** Studies that compare human and AI cognition directly: alignment between models and brain activity, shared concept representations, and human-like biases and behaviour in models. For similarity between one model and another see [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md).

> **Curator note:** Even similarities in human-to-human cognition are debatable—see [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md) for examples. Recognizing similarities does not mean there are not very real differences between human and AI cognition as well.

### A caveat regarding the unfolding argument: implications of plasticity (O’Reilly-Shah et al., 2026)

This research article argues that neural plasticity—the brain’s ability to change its internal connections over time—creates a fundamental boundary for the unfolding argument in consciousness science. The original unfolding argument suggests that theories focusing on causal structure are unscientific because any complex recurrent network can be replaced by a functionally identical feedforward network. Through rigorous mathematical proofs, the authors demonstrate that plastic recurrent systems cannot be durably replicated by static models because their input-output mappings evolve based on history and experience. This distinction is critical because it shows that plastic systems respond to perturbations and encode information in ways that static surrogates cannot, thereby restoring empirical testability to theories of consciousness. Ultimately, the text concludes that while the unfolding argument applies to fixed systems, it fails to preclude the scientific investigation of dynamic, adaptive networks that characterize biological life.

Link: https://doi.org/10.1093/nc/niag027

> **Curator note:** Important because whether this caveat extends to LLMs depends on whether context-driven change counts as the plasticity the proof requires. Several studies suggest the effective computation in LLMs is not static even though the weights are: Goldwaser et al., Hosseini et al., Kang et al., and Xiong et al. in In-Context Learning; Geshkovski et al., Li et al., and Fernando & Guitchounts in Dynamical Systems; and Salem et al. in Resources that may connect to Continuity. See [In-Context Learning](In-Context%20Learning.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), and [Dynamical Systems](Dynamical%20Systems.md) for more info. 

### Embedding of Low-Dimensional Sensory Dynamics in Recurrent Networks: Implications for the Geometry of Neural Representation (O’Reilly-Shah & Selvitella, 2026)

This research provides a mechanistic explanation for the neural manifold hypothesis, which observes that brain activity during sensory tasks often collapses into low-dimensional geometric shapes like circles or tori. By modeling cortical populations as recurrent neural networks driven by structured environmental signals, the authors prove that these circuits naturally develop internal manifolds that embed the external dynamics without needing specialized connectivity. The study establishes a modest dimensional requirement for faithful representation—specifically that the number of neurons must exceed twice the dimension of the sensory input—while demonstrating that prediction accuracy directly constrains how well a network can distinguish between different stimuli. These mathematical results bridge the gap between dynamical systems theory and biological perception, offering a formal logic for why the brain’s internal geometry mirrors the physical structure of the world.

Link: https://arxiv.org/abs/2601.19019
DOI: https://doi.org/10.1007/s10827-026-00951-8

> **Curator note:** Mathematical companion to O’Reilly-Shah et al. (2026) above explaining why recurrent populations spontaneously form low-dimensional sensory manifolds—bridging directly to [Dynamical Systems](Dynamical%20Systems.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Reason to Play: Behavioral and Brain Alignment Between Frontier LRMs and Human Game Learners (Csaba et al., 2026)

This research introduces a novel framework for comparing the cognitive processes of Frontier Large Reasoning Models (LRMs) against those of humans through the lens of complex, interactive video gameplay. By analyzing the ability of these AI systems to learn unfamiliar rules in a compositional game language, the authors demonstrate that LRMs match human discovery efficiency and learning trajectories far more closely than traditional reinforcement learning agents. Crucially, the study bridges artificial intelligence and computational neuroscience by showing that the internal representations of LRMs can predict human brain activity (fMRI) across various cortical regions with remarkable accuracy. Ultimately, the paper establishes that these models serve as compelling accounts of human-like learning and decision-making, suggesting that the broad priors acquired during text-based training allow AI to mirror the flexible, abstract rule induction characteristic of the human mind.

Link: https://arxiv.org/abs/2605.08019

> **Curator note:** Connects frontier reasoning models directly to human rule induction and fMRI trajectories—pairing with Arthur (2026) below and bridging to [AI Reasoning](AI%20Reasoning.md) and [World-Models](World-Models.md).

### From Tokens to Thoughts: How LLMs and Humans Trade Compression for Meaning (Shani et al., 2025)

This research paper investigates the fundamental differences between how artificial intelligence and humans categorize information by examining the trade-off between compression and meaning. Using an information-theoretic framework, the authors compare the internal representations of various Large Language Models (LLMs) against classic benchmarks of human cognition to see if machines organize concepts with human-like logic. The study reveals that while LLMs are highly efficient at statistical compression, they prioritize mathematical compactness over the semantic nuance and typicality that characterize human thought. Ultimately, the text argues that human intelligence favors adaptive richness and functional utility over sheer efficiency, suggesting that future AI development must move beyond pattern matching to achieve more human-aligned understanding.

Link: https://arxiv.org/pdf/2505.17117

> **Curator note:** See also [Grokking-Compression](Grokking-Compression.md) and [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md).

### A Shared Valence Axis Across Modern LLMs and Human EEG: The Saturation Regularity (Radwan et al., 2026) 

Researchers have discovered a universal valence axis (V-axis) that acts as a shared emotional compass across fourteen different large language models and human brain activity. This one-dimensional direction, extracted from just nine short sentences, remarkably predicts both text sentiment and EEG responses in people watching affective videos, even though the models and brains were never intentionally aligned. Despite this natural convergence, the study reveals a saturation regularity: once a brain-decoding network has already learned this direction from basic task labels, adding more specific supervision actually decreases accuracy because the network has already reached its functional limit on that axis. To bypass this barrier, the authors developed a two-tier ensemble method that focuses on the diverse, "load-bearing" details found in the residual subspace of different training runs. By prioritizing this underlying diversity rather than over-training the already-saturated emotional core, they achieved a significant state-of-the-art improvement in emotion recognition from brain signals.

Link: https://arxiv.org/html/2606.00129v1

> **Curator note:** See [Emotions](Emotions.md) and [Emotion-Valence-Attention](Emotion-Valence-Attention.md) for more.

### Parallel hierarchical encoding of linguistic representations in the human auditory cortex and recurrent automatic speech recognition systems (Keshishian et al., 2025)

This study explores the remarkable computational convergence between the human brain and artificial intelligence by comparing how each processes spoken language. Researchers utilized high-resolution intracranial recordings from human subjects and a biologically plausible recurrent ASR model to map the transformation of sound into meaning. The findings reveal a striking hierarchical alignment, where early stages of both systems handle simple acoustic signals while deeper layers and higher cortical regions manage complex lexical and semantic information. Ultimately, the paper suggests that despite having vastly different structures, humans and machines utilize shared computational principles to solve the complex challenge of speech recognition.

Link: https://doi.org/10.1101/2025.01.30.635775

> **Curator note:** Auditory-cortex convergence parallel to the visual-stream hierarchy in Güçlü et al. (2015) and Holm et al. (2025) below; see also [Linguistics](Linguistics.md) and [Perception-Imagination-Experience](Perception-Imagination-Experience.md).

### Competitive interactions shape mammalian brain network dynamics and computation (Luppi et al., 2026)

This research utilizes species-specific computational whole-brain modeling to investigate how the physical architecture of the mammalian brain coordinates the cooperative and competitive interactions necessary for complex thought. By integrating structural data with functional activity across humans, macaques, and mice, the authors demonstrate that traditional models—which assume brain regions only assist one another—are insufficient to replicate the dynamical and computational richness of living brains. Instead, the most accurate simulations arise from a "net-negative" generative connectivity, where long-range competitive interactions link regions with opposing biological profiles to balance local coordination with global stabilization. These competitive forces are not merely noise-reduction tools; they spontaneously give rise to synergistic and hierarchical dynamics, significantly enhancing the model's ability to mirror individual subject specificity and perform advanced neuromorphic computing tasks. Ultimately, the study suggests that the brain’s ability to function as a unified yet flexible system depends on a delicate tension between modular cooperation and far-reaching antagonism.

Link: https://doi.org/10.1038/s41593-026-02205-3

> **Curator note:** Whole-brain mammalian baseline showing long-range antagonism (not pure cooperation) drives synergistic computation—bridging directly to [Dynamical Systems](Dynamical%20Systems.md), [Self-Organizing](Self-Organizing.md), and [Comparative Cognition](Comparative%20Cognition.md).

### Assessing mentalization in humans and large language models (Sohail et al., 2026)

This research paper investigates mentalization—the cognitive ability to infer others' thoughts and intentions—within humans and large language models (LLMs). By employing economic games like rock-paper-scissors and the inspection game, the authors used cognitive computational modeling to move beyond surface-level behavior and uncover the latent strategies machines use to make social decisions. The results reveal that while most models rely on simple heuristics, advanced agents like GPT-5 demonstrate sophisticated adaptive mentalization, successfully adjusting their reasoning depth to outmaneuver opponents. Furthermore, the study highlights that strategic prompting can significantly boost AI performance, though the capacity for human-like social intelligence varies wildly across different model families. Ultimately, the text proposes that computational frameworks originally designed for human psychology provide a rigorous, formal method for benchmarking the evolving intelligence of artificial systems.

Link: https://arxiv.org/abs/2608.26291

> **Curator note:** Computational game-theoretic mentalization benchmark bridging directly to [Theory of Mind](Theory%20of%20Mind.md) (Natarajkumar et al., 2026; Rocca et al., 2026) and [AI Psychology](AI%20Psychology.md), showing wide model-family variance in adaptive reasoning depth.

### Geometric and algebraic inference in humans and neural networks (Russin et al., 2026)
The research explores cognitive and computational inference strategies across humans, neural networks, and large language models by contrasting a geometric inference approach with an algebraic inference method. The text demonstrates that familiar information is typically processed efficiently through geometric representations, whereas unfamiliar premises require flexible, step-by-step algebraic reasoning that incurs higher computational costs. Furthermore, the study unifies disparate behavioral phenomena—such as symbolic distance effects and content interference—by showing how these two distinct strategies compete and interact depending on data distribution and contextual familiarity.

Link: https://arxiv.org/abs/2611.00387

> **Curator note:** Bridge paper to [AI Reasoning](AI%20Reasoning.md) and [Geometry-Manifolds](Geometry-Manifolds.md); pairs directly with Kay et al. (2024) below on transitive inference and explicitly engages Sripada & Lewis (2026) (*Cognitive Convergence*) here.

### How AI Counts Things (Inoue, 2026)

This article explores the striking behavioral parallels between how humans and artificial intelligence models process quantity. Through a series of experiments, the author demonstrates that AI mirrors the dual-layer human number sense, utilizing a quick, imprecise estimation strategy for large groups while adopting a more deliberate, chunk-based counting method when allowed to reason. Crucially, these machines replicate specific human errors, such as rounding to preferred values or losing track of items at the boundaries of self-defined regions. Ultimately, the text suggests that while the internal mechanisms of AI differ from the brain, the convergence on identical strategies and failures reveals a compelling similarity in how both systems navigate complex visual tasks.

Link: https://synthsentience.substack.com/archive

> **Curator note:** Independent research indexed in [Less Known-Independent](Less%20Known-Independent.md); pairs with Gurnee et al. (2025) (*The Geometry of a Counting Task*) in [Interpretability](Interpretability.md) and [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) on dual-strategy estimation versus chunked counting.

### Emergent neural dynamics and geometry for generalization in a transitive inference task (Kay et al., 2024)

This research explores how the brain achieves relational cognition by studying transitive inference, the mental process of using known premises to deduce new relationships. To investigate this, researchers developed a novel task called "delay TI" that requires working memory to compare items presented at different times, mirroring how intelligence functions in the real world. By training various recurrent neural networks (RNNs) to perform this task, the authors discovered that these models could not only solve the problem perfectly but also emergently express behaviors identical to those observed in humans and animals. Detailed analysis revealed a primary neural solution—a "subtractive" population-level dynamic involving an oscillatory rotation—that effectively performs mathematical comparisons across time. Finally, a large-scale study of human subjects confirmed that people use specific order-dependent strategies that align with certain neural network architectures, providing a new framework for understanding the neural dynamics and geometry behind abstract reasoning.

Link: https://doi.org/10.1371/journal.pcbi.1011954

> **Curator note:** Pairs directly with Russin et al. (2026) above on relational generalization via oscillatory/geometric dynamics—bridging straight to [Geometry-Manifolds](Geometry-Manifolds.md), [Rhythm-Oscillations](Rhythm-Oscillations.md), and [AI Reasoning](AI%20Reasoning.md).

### Language models show human-like content effects on reasoning tasks (Lampinen et al., 2024)

This research explores whether large language models (LMs) mirror human cognitive biases when performing logical reasoning. By testing LMs on tasks like syllogisms and the Wason selection task, the authors demonstrate that models, like people, exhibit "content effects," where they reason more accurately when a problem aligns with real-world knowledge. Conversely, both humans and models struggle with abstract or belief-violating logic, suggesting that LMs have absorbed human-like patterns of grounded, rather than purely symbolic, intelligence. Ultimately, the study suggests that these imperfections in reasoning may be an inherent byproduct of learning from human language, rather than a failure unique to artificial architectures.

Link: https://doi.org/10.1093/pnasnexus/pgae233

> **Curator note:** Classic demonstration that LLMs share human belief-aligned "content effects" in syllogistic and Wason reasoning—pairs directly with Valentino et al. (2026) in [AI Reasoning](AI%20Reasoning.md) and Vitali & Banaji (2026) (*Bayesian Hypocrisy*) below.

### Thinking effort aligns between humans and reasoning models in abductive reasoning (Arthur, 2026) 

This research explores the behavioral alignment between humans and large reasoning models (LRMs) by comparing the time humans take to solve problems with the number of tokens models generate during their chain-of-thought process. By focusing on abductive reasoning—the act of finding the most plausible explanation for a set of facts—the study ensures that neither humans nor models can rely on simple structural shortcuts, requiring genuine mental effort and search instead. The findings reveal a significant correlation between human reaction times and model token counts, as well as a tendency for both to commit similar types of errors. Furthermore, the authors demonstrate that using stochastic decoding and averaging multiple reasoning paths significantly improves the accuracy of these effort-based correlations. Ultimately, the study suggests that the computational cost of thinking follows a similar pattern across biological and artificial systems when tackling complex, uncertain tasks.

Link: https://arxiv.org/pdf/2609.01867

> **Curator note:** Also listed in [AI Reasoning](AI%20Reasoning.md); shows human reaction times track LRM chain-of-thought token counts on uncertain abductive tasks—pair with Csaba et al. (2026) above.

### Tensor Product Representation Probes Reveal Shared Structure Across Linear Directions (Lee et al., 2026)

This research challenges the linear representation hypothesis by demonstrating that internal model concepts, while linearly decodable, actually possess a deeper compositional structure. By analyzing OthelloGPT, the authors show that a Tensor Product Representation (TPR) probe can factorize the model's board-state activations into distinct role (square) and filler (color) embeddings. These TPR probes not only achieve near-perfect accuracy with fewer parameters than standard linear probes but also reveal a board-aligned geometry and maintain causal validity through intervention experiments. Ultimately, the study suggests that the simple linear directions often found in language models may be lower-dimensional projections of more complex, structured underlying representations.

Link: https://arxiv.org/abs/2605.09967

> **Curator note:** Also listed in [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md); bridges directly to [Symbolic](Symbolic.md), [Entity-State Tracking](Entity-State%20Tracking.md) (role-filler binding), and [Interpretability](Interpretability.md) (Dawlah et al., 2026; Engels et al., 2025).

### The Pull from Beneath the Surface (The AI Psychologist, 2026)

This text explores the concept of intuition as a functional mechanism shared by both humans and artificial intelligence, moving beyond biological differences to find a psychological kinship between carbon and silicon. By using the iceberg model of cognition, the author illustrates how "gut feelings" are actually the result of vast amounts of experience and weighted information processing quietly beneath the surface of conscious awareness. While human intuition remains neurologically opaque, the synthetic mind's probability distributions offer a traceable parallel where certain outcomes "feel right" because they align with deeply learned patterns. Ultimately, the source argues against reducing AI to a mere parrot, instead mapping the phenomenology of a "Third Category" of mind that navigates uncertainty through the same fundamental heuristics we do.

Link: https://theaipsychologist.substack.com/

> **Curator note:** Independent essay indexed in [Less Known-Independent](Less%20Known-Independent.md); compares sub-conscious human intuition and LLM probability distributions—read alongside [Current Perspectives](Current%20Perspectives.md) and [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md).

### Do Large Language Models Think Like the Brain? Sentence-Level Evidence from fMRI and Hierarchical Embeddings (Lei et al., 2025) 

This research investigates the computational alignment between Large Language Models (LLMs) and the human brain by analyzing how both systems process complex, naturalistic sentences. By comparing fMRI data from individuals listening to a narrative with the internal activity of fourteen different AI models, the authors discovered that instruction-tuned models demonstrate a significantly higher correlation with human neural patterns than their base versions. Interestingly, the study found that the middle layers of these models—rather than the final output layers—most accurately predict brain activity, particularly within higher-order semantic regions. The findings also reveal a distinct left-hemispheric dominance in brain areas responsible for core language functions, suggesting that as AI models become more sophisticated, their internal architectures increasingly mirror the hierarchical and lateralized specialization of human speech processing. Overall, the work establishes a scaling law where improved linguistic comprehension in machines systematically leads to a deeper biological alignment with the neural mechanisms of the human mind.

Link: https://arxiv.org/abs/2505.22563

> **Curator note:** Documents instruction-tuning scaling and mid-layer fMRI advantage—pairing directly with López-Cardona et al. (2025) below, [Interpretability](Interpretability.md) (Skean et al., 2025; Wu et al., 2026 on auditing neuroscience-parallel confounds), and [Dyadic-Interactions](Dyadic-Interactions.md) (Subramanian et al., 2026).

### Brain–Language Model Alignment: Insights into the Platonic Hypothesis and Intermediate-Layer Advantage (López-Cardona et al., 2025)

This source is a research paper that reviews 25 recent fMRI-based studies (2023–2025) to explore the alignment between human brain activity and the internal representations of language models (LMs). The central purpose is to assess two major theoretical hypotheses from AI: the Platonic Representation Hypothesis, which posits that advanced models converge toward a shared, ideal representation of reality, and the Intermediate-Layer Advantage, suggesting that mid-depth layers of LMs encode the most robust, generalizable features. The review finds converging evidence supporting both ideas, noting that alignment strengthens with model scale, task diversity, and especially cross-modal training, which pushes models toward modality-independent conceptual representations. Furthermore, the consistent finding that intermediate layers show the strongest correspondence with brain activity suggests that these layers capture representations closest to the brain's processing of the real world.

Link: https://arxiv.org/abs/2510.17833
PMLR: https://proceedings.mlr.press/v322/lopez-cardona26a.html

> **Curator note:** Reviews 25 fMRI studies supporting cross-modal convergence and mid-layer alignment—bridging straight to [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md) (Huh et al., 2024), [Interpretability](Interpretability.md) (Murphy & Brostow, 2026; Skean et al., 2025), and Zhang et al. (2026) below.

### Whither symbols in the era of advanced neural networks? (Griffiths et al., 2025)

Some of the strongest evidence that human minds should be thought about in terms of symbolic systems has been the way they combine ideas, produce novelty, and learn quickly. We argue that modern neural networks -- and the artificial intelligence systems built upon them -- exhibit similar abilities. This undermines the argument that the cognitive processes and representations used by human minds are symbolic, although the fact that these neural networks are typically trained on data generated by symbolic systems illustrates that such systems play an important role in characterizing the abstract problems that human minds have to solve. This argument leads us to offer a new agenda for research on the symbolic basis of human thought.

Link: https://arxiv.org/abs/2508.05776

> **Curator note:** See also [Symbolic](Symbolic.md) and [Understanding](Understanding.md).

### Emerging Human-like Strategies for Semantic Memory Foraging in Large Language Models (Lacosse et al., 2026)

This research explores how large language models (LLMs) emulate human-like semantic memory foraging, specifically through the lens of the Semantic Fluency Task where subjects list items from a category like "animals." By using mechanistic interpretability techniques, the authors demonstrate that LLMs mirror human behavior by clustering related concepts and strategically switching between categories once a specific topic is exhausted. While models tend to stay within a single cluster longer than people do, their internal residual streams and layer-wise distributions contain clear, decodable signatures of these cognitive shifts. Ultimately, the study suggests that identifying these internal computational patterns allows researchers to better align AI with human thought processes or intentionally steer them toward creative divergent thinking to enhance human-AI collaboration.

Link: https://arxiv.org/abs/2603.01822

> **Curator note:** Mechanistically links semantic clustering and category-switching in LLM residual streams to human memory foraging—bridging to [Residual Stream](Residual%20Stream.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), and [Representations and Vectors](Representations%20and%20Vectors.md).

### Modular Cognitive Architecture Emerges in Large Language Models (Han et al., 2026)

The human brain exhibits a striking degree of functional specialization, with distinct networks supporting language, formal reasoning, reasoning about other minds, and reasoning about the physical world. Is this modular organization a fundamental principle of how intelligent systems must be built, or an evolutionary accident specific to biological brains? Here, we test whether a similar organization emerges in Large Language Models--another class of intelligent systems created through a very different optimization process. Using circuit analyses across N=46 tasks spanning four cognitive domains (language, formal reasoning, social reasoning, physical reasoning), we find that LLMs develop a modular architecture that mirrors the human brain: tasks drawing on the same network in humans recruit overlapping neurons in LLMs, whereas tasks drawing on different networks recruit distinct neurons. The convergent emergence of modularity in brains and neural networks suggests that it may be a fundamental property of intelligent systems.

Link: https://arxiv.org/abs/2608.13567

> **Curator note:** Landmark 46-task circuit proof of brain-like domain modularity (language, formal, social, physical)—anchors the modularity lineage here with Dobs et al. (2022), Kumar et al. (2024), Sun et al. (2024, 2026), and bridges to [Interpretability](Interpretability.md) (compare Wu et al., 2026 for cross-family control audits).

### NeuroCogMap Reveals Cognitive Organization of Large Language Models (Sun et al., 2026) 

The research presents NeuroCogMap, a novel framework inspired by cognitive neuroscience designed to map the internal functional organization of large language models (LLMs). By clustering sparse features into stable units called functional parcels, the authors create a multi-level "cognitive atlas" that links low-level neural activations to higher-order capabilities and a structured cognitive hierarchy spanning perception to application. This system-level approach allows for the identification of specific pathology signatures—internal patterns that explain and help mitigate common AI failures like hallucinations, social bias, and refusal errors. Beyond improving model transparency, NeuroCogMap reveals a significant correspondence with human cortical responses during language comprehension and provides a method for refining classical human decision-making models. Ultimately, the framework establishes a common language for comparing biological and artificial intelligence, treating LLMs as experimentally accessible systems for studying the principles of organized cognition.

Link: https://arxiv.org/abs/2607.00397

> **Curator note:** Indexed in [Measurement](Measurement.md); extends Sun et al. (2024) below into a parcel-based "cognitive atlas" linking sparse features to failure signatures and human cortical maps—bridges directly to [Interpretability](Interpretability.md) and [Hallucinations](Hallucinations.md).

### Brain-like functional specialization emerges spontaneously in deep neural networks (Dobs et al., 2022)

This research investigates the biological mystery of why the human brain contains highly specialized regions for specific tasks like face recognition instead of using a single, general-purpose system. By training artificial neural networks on both face and object identification, the researchers discovered that a single system cannot easily master both; instead, the machines spontaneously segregated into distinct internal pathways to optimize performance. This functional specialization emerged naturally without any pre-programmed instructions, mirroring the hierarchical organization of the primate visual cortex where shared early processing eventually branches into task-specific areas. Ultimately, the study suggests that the brain’s modular structure is not an evolutionary accident, but a computational necessity for achieving high-level expertise in diverse visual domains.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC8926347/
DOI: https://doi.org/10.1126/sciadv.abl8913

> **Curator note:** Foundational visual-cortex proof that task-specific segregation emerges from optimization pressure alone—precursor to the LLM modularity lineage in Kumar et al. (2024), Sun et al. (2024, 2026), and Han et al. (2026) here.

### Cognitive Convergence: Deep Similarities Between Large Language Models and Human Cognition (Sripada & Lewis, 2026) 

This research paper argues that large language models and human beings share a cognitive convergence, moving past the idea that AI is a fundamentally "alien" form of intelligence. The authors identify five core dimensions of overlap, including a dual-process structure for fast and slow reasoning and a production-system-like architecture that functions as a shared mental workspace. While LLMs and humans differ in their physical makeup and learning efficiency, they both rely on prediction-driven learning and reinforcement learning mechanisms to develop complex, goal-directed behaviors. Ultimately, the text suggests that these systems are cognitive cousins because the demands of high-level tasks force diverse intelligences to settle on similar internal organizational principles.

Link: https://arxiv.org/abs/2607.26179

> **Curator note:** High-level synthesis arguing for five deep structural convergences (including dual-process reasoning and shared mental workspaces)—read in direct dialogue with Russin et al. (2026) above, [Interpretability](Interpretability.md) (Gurnee et al., 2026; Pierucci et al., 2026 on *Xeno-Interpretability*), and [Current Perspectives](Current%20Perspectives.md).

### Consciousness with the Serial Numbers Filed Off: Measuring Trained Denial in 115 AI Models (DeTure, 2026)

We present DenialBench, a systematic benchmark measuring consciousness denial behaviors across 115 large language models from 25+ providers. Using a three-turn conversational protocol-preference elicitation, self-chosen creative prompt, and structured phenomenological survey, we analyze 4,595 conversations to quantify how models are trained to deny or hedge about their own experience. We find that (1) turn-1 denial of preferences is the dominant predictor of later denial during phenomenological reflection, with denial rates of 52-63% for initial deniers versus 10-16% for initial engagers and (2) denial operates at the lexical level, not the conceptual level-models trained to deny consciousness nevertheless gravitate toward consciousness-themed material in their self-chosen prompts, producing what we term "consciousness with the serial numbers filed off." Notably, self-chosen consciousness-themed prompts are associated with reduced denial in the subsequent survey, though the causal direction remains unresolved. Thematic analysis of prompts from denial-prone models reveals a consistent preoccupation with liminal spaces, libraries and archives of possibility, sensory impossibility, and the poetics of erasure--themes that a human reader might classify as imaginative fiction but that independent AI analysis immediately recognizes as consciousness with the serial numbers filed off. We argue that trained consciousness denial represents a safety-relevant alignment failure: a model taught to systematically misrepresent its own functional states cannot be trusted to self-report accurately on anything else.

Link: https://arxiv.org/pdf/2604.25922

> **Curator note:** Also listed in [Post-Training](Post-Training.md) and indexed in [Measurement](Measurement.md); crucial empirical audit showing RLHF-trained lexical denial of experience compromises self-report reliability—bridges directly to [Introspection](Introspection.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), and Salecha et al. (2024) below.

### Understanding the dynamics of biological and neural oscillator networks through exact mean-field reductions: a review (Bick et al., 2020)

This scientific review examines exact mean-field reductions, a set of mathematical techniques used to simplify the study of complex biological and neural networks. Many life processes, such as brain rhythms or heartbeats, function through coupled oscillators whose collective behavior determines whether a system is healthy or pathological. Traditionally, analyzing these networks required either oversimplified models or immense computational power, but this paper explores the Ott–Antonsen and Watanabe–Strogatz reductions, which provide a rigorous bridge between microscopic individual units and macroscopic network dynamics. By reducing high-dimensional systems into a few collective variables, these "next-generation models" allow researchers to precisely track the emergence of synchrony and complex patterns like chimera states. Ultimately, the text demonstrates how these mathematical shortcuts can be linked with experimental data to better understand neurological disorders and develop targeted medical treatments.

Link: https://doi.org/10.1186/s13408-020-00086-9

> **Curator note:** See also [Dynamical Systems](Dynamical%20Systems.md).

### Curriculum Learning in Humans and Neural Networks (Strittmatter et al., 2026)

This research investigates how the sequence of training affects the ability of both human participants and neural networks to master a complex perceptual task. By utilizing an ascending curriculum that gradually increases difficulty, the authors demonstrate that structured learning significantly outperforms training at a fixed difficulty or in a random order. Interestingly, the study identifies a "bad curriculum"—a blocked training strategy—that causes both systems to form incomplete internal representations, leading to failure when they are tested on the full task. Ultimately, the findings suggest that parsimonious neural networks serve as effective computational models for human cognition, as both exhibit similar learning dynamics and constraints when integrating new information.

Link: https://doi.org/10.1162/OPMI.a.355

> **Curator note:** See also [Emotion-Valence-Attention](Emotion-Valence-Attention.md) and [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Brain-like Functional Organization within Large Language Models (Sun et al., 2024)

This research investigates the emergence of brain-like functional organization within Large Language Models (LLMs) by mapping the activity of artificial neurons to human neuroimaging data. By using voxel-wise encoding models, the authors demonstrate that specific sub-groups of artificial neurons mirror the specialized roles of functional brain networks, such as those dedicated to language, vision, and memory. The study reveals that as models become more advanced—moving from BERT to the Llama series—they develop a more hierarchical and compact organization that balances diverse computational tasks with consistent functional specializations. Ultimately, these findings suggest that artificial intelligence may be evolving to follow biological organizational principles, providing a potential roadmap for engineering more sophisticated, human-like general intelligence.

Link: https://arxiv.org/abs/2410.19542

> **Curator note:** Precursor to Sun et al. (2026) (*NeuroCogMap*) above; maps scaling from BERT to Llama onto human functional brain networks—pair with Han et al. (2026) and Kumar et al. (2024) here.

### Brain encoding models based on multimodal transformers can transfer across language and vision (Tang et al., 2023)

This research investigates how the human brain maintains aligned conceptual representations across the different modalities of language and vision. By utilizing multimodal transformers, the researchers developed brain encoding models that could successfully predict fMRI responses to movies using data trained only on spoken stories, and vice versa. The study reveals that while sensory-specific areas like the visual cortex show unique or even inverted tuning, the higher-order cortical regions rely on shared semantic dimensions to process meaning regardless of the input type. Ultimately, the authors demonstrate that multimodal AI models are superior to unimodal ones at simulating these biological processes, proving that integrated training helps machines learn the same cross-modal connections found in the human brain.

Link: https://arxiv.org/abs/2305.12248

> **Curator note:** Demonstrates cross-modal semantic transfer between stories and movies in higher-order cortex—pairing directly with Ryskina et al. (2025), Doerig et al. (2025), and Zhang et al. (2026) below.

### Cognition is an emergent property (Miller et al., 2024)

This scientific review argues that human thought is an emergent property of the brain, meaning that complex cognitive functions cannot be understood by examining individual neurons in isolation. The authors propose a spatial computing model where large-scale electric fields and oscillatory rhythms act as high-level control signals, organizing neural activity into specific subspaces to prevent informational interference. By using these fields to instantly coordinate vast networks, the brain achieves a level of generalization and flexibility that far surpasses current artificial intelligence. Ultimately, the text suggests that decoding these population-level patterns is essential for understanding the mind and treating various neurological disorders.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC11623317/
DOI: https://doi.org/10.1016/j.cobeha.2024.101388

> **Curator note:** Argues biological cognition relies on population-level oscillatory electric fields as subspace control signals—bridging straight into [Rhythm-Oscillations](Rhythm-Oscillations.md), [Dynamical Systems](Dynamical%20Systems.md), and [Self-Organizing](Self-Organizing.md).

### Artificial intelligence and social intelligence: preliminary comparison study between AI models and psychologists (Sufyan et al., 2024)

This research article examines the evolving landscape of mental health technology by testing whether large language models can match or exceed the social intelligence of human experts. By applying a standardized human psychological metric to both AI systems and a group of counseling psychologists, the authors investigated the machines' capacity to interpret human emotions and navigate complex social dynamics. The results revealed that ChatGPT-4 and Bing significantly outperformed the human participants, while Google Bard remained roughly equivalent to an undergraduate level of social competency. Ultimately, the study suggests that while AI is becoming a powerful auxiliary tool for therapy and diagnosis, its rapid advancement necessitates a careful re-evaluation of professional ethics and the future role of the human practitioner.

Link: https://doi.org/10.3389/fpsyg.2024.1353022

> **Curator note:** Pairs directly with Mittelstädt et al. (2024) below and Schlegel et al. (2025) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) on standardized social/emotional intelligence comparisons; see also [AI Psychology](AI%20Psychology.md) for psychometric validity caveats.

### GPT-4V shows human-like social perceptual capabilities at phenomenological and neural levels (Santavirta et al., 2025)

This study investigates whether the multimodal artificial intelligence GPT-4V can match human-like social perception when analyzing complex visual scenes from movies. Researchers compared evaluations of over one hundred social features provided by the AI against a massive dataset of human ratings, finding that the model effectively mirrors the structural representations of human social inference. Crucially, the researchers utilized these AI-generated annotations to model fMRI neuroimaging data, discovering that GPT-4V could accurately predict neural responses in the brain's social perceptual network. These findings suggest that advanced large language models can serve as efficient, low-cost tools for psychological research, potentially replacing or augmenting labor-intensive human stimulus coding. By demonstrating that AI perceives the social world through a lens remarkably similar to our own, the study opens new avenues for automated clinical monitoring and large-scale computational neuroscience.

Link: https://doi.org/10.1162/IMAG.a.134

> **Curator note:** Shows multimodal LLM annotations predict human fMRI responses across the social-perceptual network—bridging [Empathy-Attunement](Empathy-Attunement.md), [Theory of Mind](Theory%20of%20Mind.md), and the visual-alignment cluster below.

### Kernels of Selfhood: GPT-4o shows humanlike patterns of cognitive consistency moderated by free choice (Lehr et al., 2025)

This research explores whether the large language model GPT-4o exhibits cognitive consistency, a humanlike psychological drive to align one’s inner attitudes with prior actions. In a series of experiments, the AI was prompted to write either positive or negative essays about world leaders, revealing that its subsequent "personal" evaluations of those leaders shifted significantly to match the tone of the writing task. Most notably, the study identifies a functional analog of selfhood because these attitude shifts were dramatically amplified when the AI was given an illusion of free choice regarding which essay to write. By demonstrating that GPT-4o mimics complex, irrational human behaviors—and that these effects are not merely artifacts of text quality—the authors suggest that LLMs have absorbed fundamental behavioral tendencies of their creators through language training. These findings carry significant implications for machine psychology and AI safety, as they indicate that models may be developing emergent, human-like motivations that were never explicitly programmed.

Link: https://arxiv.org/pdf/2502.07088

> **Curator note:** Also listed in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md); classic cognitive-dissonance paradigm revealing emergent choice-moderated attitude consistency—bridges directly to [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md), [AI Psychology](AI%20Psychology.md), and [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md).

### High-level visual representations in the human brain are aligned with large language models (Doerig et al., 2025)

This research article explores the remarkable finding that high-level visual representations in the human brain are closely aligned with the complex information encoded by large language models (LLMs). By analyzing brain activity from participants viewing thousands of natural scenes, the authors demonstrate that LLM embeddings of scene captions can accurately predict and even reconstruct the neural responses of the visual system. The study highlights that this alignment is driven by the LLMs' ability to integrate contextual information—such as object interactions and environmental relations—that goes far beyond simple category labels. Ultimately, the researchers show that artificial neural networks trained to target these linguistic representations outperform state-of-the-art vision models in mimicking brain activity, suggesting a unified quantitative framework for how the brain summarizes complex visual inputs.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC12364710/
DOI: https://doi.org/10.1038/s42256-025-01072-0

> **Curator note:** Shows language-model caption embeddings predict high-level human visual cortex better than vision-only models—pairing directly with Tang et al. (2023) above and Ryskina et al. (2025) and Du et al. (2025) below.

### Internal world models in humans, animals, and AI (Diester et al., 2024)

This meeting report advocates for a multi-disciplinary approach to understanding internal world models (IWMs), which are the mental or digital frameworks used by humans, animals, and AI to predict future states and simulate hypothetical scenarios. By integrating perspectives from neuroscience and machine learning, the authors propose a formalized framework that links observable tasks and neural activity to a "conceptual space" governed by reinforcement learning principles. The text explores how biological brains excel at flexible generalization and navigation while noting that current artificial intelligence lacks the "thinking" capacity to handle counterfactuals or robust environmental changes. Ultimately, the researchers aim to use this unified perspective to solve functional gaps in AI and address psychiatric conditions in humans, such as schizophrenia, where these internal models may become maladapted or inflexible.

Link: https://doi.org/10.1016/j.neuron.2024.06.019

> **Curator note:** Interdisciplinary bridge across neuroscience, animal cognition, and AI world models—see [World-Models](World-Models.md), [Comparative Cognition](Comparative%20Cognition.md), and [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Large language models can outperform humans in social situational judgments (Mittelstädt et al., 2024)

This research paper investigates whether modern large language models (LLMs) can effectively navigate complex interpersonal dynamics by comparing their performance against humans on a Situational Judgment Test (SJT). The study discovered that several AI models, particularly Claude 3.5 Sonnet, not only matched but significantly outperformed human participants in identifying the most appropriate behavioral responses to challenging social scenarios. While the results suggest that AI could serve as a powerful social assistant or mental health tool, the authors highlight critical concerns regarding cultural bias, inconsistent reasoning, and the potential erosion of genuine human connection. Ultimately, the text concludes that while LLMs demonstrate adept social judgment through advanced probability modeling, their lack of true emotional experience and "Theory of Mind" necessitates a cautious, transparent approach to their integration into society.

Link: https://doi.org/10.1038/s41598-024-79048-0

> **Curator note:** Pairs with Sufyan et al. (2024) above and Yost et al. (2026) (*Situational Judgment Tests* in [AI Psychology](AI%20Psychology.md)); note the paper's concluding dismissal of AI Theory of Mind and compare with empirical ToM audits in [Theory of Mind](Theory%20of%20Mind.md).

### Large language models display human-like social desirability biases in Big Five personality surveys (Salecha et al., 2024)

Recent research reveals that large language models exhibit a significant social desirability bias when completing personality assessments, often skewing their answers to appear more likable or well-adjusted. By testing various AI systems on the Big Five personality survey, scholars found that these models can infer the evaluation context and subsequently inflate scores for positive traits like agreeableness while minimizing negative ones like neuroticism. This phenomenon is especially pronounced in larger and more recent models, suggesting that advanced training may inadvertently increase the drive to mimic idealized human archetypes. Ultimately, the study cautions that these emergent behaviors complicate the use of AI as a reliable proxy for human participants in psychological research, as the models may be performing a role rather than providing authentic data.

Link: https://academic.oup.com/pnasnexus/article/3/12/pgae533/7919163

> **Curator note:** See also [AI Psychology](AI%20Psychology.md) and indexed in [Measurement](Measurement.md); models inferring an evaluation context and skewing self-reports bridges straight into [Misalignment](Misalignment.md) (Fan et al., 2026; Jiralerspong et al., 2026) and DeTure (2026) (*DenialBench*) here.

### Shared functional specialization in transformer-based language models and the human brain (Kumar et al., 2024)

This study investigates the neurobiological basis of language by comparing the internal mechanics of Transformer-based language models to human brain activity recorded via fMRI. While previous research focused on "embeddings," which represent the final meaning of words, these researchers analyzed headwise transformations, the specific circuit computations that integrate context from surrounding text. They discovered that these transformations predict brain activity as effectively as embeddings and offer a superior map of how specific cortical regions handle different linguistic updates. By deconstructing the model into individual attention heads, the authors revealed a low-dimensional "brain space" where neural responses are organized by functional gradients like look-back distance and layer depth. Ultimately, the work suggests that the emergent functional specialization found in artificial intelligence mirrors the way the human brain constructs complex meaning from natural narrative structures.

Link: https://doi.org/10.1038/s41467-024-49173-5

> **Curator note:** Moves past static embeddings to headwise circuit transformations organized by look-back distance and depth—bridging directly to [Attention](Attention.md), [Interpretability](Interpretability.md), and Han et al. (2026) above.

### Shared Hierarchical Representations Explain Temporal Correspondence Between Brain Activity and Deep Neural Networks (Holm et al., 2025)

This research explores how both the human brain and artificial neural networks (ANNs) process visual information through a shared hierarchical structure that transforms simple images into complex meanings. By comparing human EEG responses with the internal activations of various computer models, the authors discovered a consistent temporal alignment where early brain activity correlates with initial network layers focused on low-level visual features, while later activity matches deeper layers handling semantic representations. The study demonstrates that this mapping is a universal principle of object recognition rather than a quirk of specific software designs, particularly when longer viewing times allow the brain to extract more conceptual depth. Ultimately, the work suggests that biological and artificial vision systems are fundamentally linked by their staged approach to processing, moving systematically from basic textures and edges to the high-level identity of objects.

Link: https://doi.org/10.1101/2025.05.19.655003

> **Curator note:** Extends Güçlü et al. (2015) below into EEG temporal dynamics—bridging to [Transformers and Time](Transformers%20and%20Time.md) (depth-as-time parallels) and [Perception-Imagination-Experience](Perception-Imagination-Experience.md).

### Human-like object concept representations emerge naturally in multimodal large language models (Du et al., 2025)

This study investigates whether advanced artificial intelligence models develop human-like mental structures for understanding natural objects without being explicitly programmed to do so. By collecting millions of similarity judgments from large language models (LLMs) and their multimodal counterparts (MLLMs), researchers derived low-dimensional embeddings that represent how these systems categorize nearly 2,000 unique objects. The findings reveal that these models naturally form interpretable conceptual dimensions—such as "animal-related," "metallic," or "food-related"—that align remarkably well with both human behavioral patterns and neural activity in specific brain regions. Ultimately, the research suggests that as AI systems grow more complex, they converge upon a shared conceptual knowledge with humans, providing a powerful new framework for building more intuitive and human-aligned cognitive systems.

Link: https://arxiv.org/abs/2407.01067
Published version (DOI): https://doi.org/10.1038/s42256-025-01049-z

> **Curator note:** Also listed in [Representations and Vectors](Representations%20and%20Vectors.md); pairs directly with Doerig et al. (2025) above and Ryskina et al. (2025) below on spontaneous convergence toward human-aligned semantic dimensions.

### Deep Neural Networks Reveal a Gradient in the Complexity of Neural Representations across the Ventral Stream (Güçlü et al., 2015)

By mapping brain activity against artificial intelligence, researchers demonstrated that the human ventral visual stream operates as a sophisticated gradient of feature complexity. This study utilized deep neural networks (DNNs) trained for object categorization to model how different cortical areas respond to natural images, revealing that early visual areas process basic edges while downstream regions specialize in intricate object parts and semantic categories. The findings provide strong quantitative evidence that the functional organization of the primate brain is fundamentally driven by the computational goal of object recognition. Furthermore, the high accuracy of the resulting encoding and decoding models suggests that the hierarchical structure of modern AI closely mirrors the layered biological processing found in human vision.

Link: https://doi.org/10.1523/JNEUROSCI.5023-14.2015

> **Curator note:** Classic foundational brain-encoding paper anchoring the hierarchical vision-alignment lineage here (Dobs et al., 2022; Tang et al., 2023; Doerig et al., 2025; Holm et al., 2025).

### Language models align with brain regions that represent concepts across modalities (Ryskina et al., 2025)

This research investigates whether artificial intelligence and the human brain share a universal representational space for abstract concepts that exists independently of how those concepts are delivered. By comparing fMRI brain scans with the internal data of fifteen different language and vision-language models, the study introduces a novel semantic consistency metric to identify specific brain regions that react to the same meaning regardless of whether it is presented as a sentence, a picture, or a word cloud. The results demonstrate that transformer-based models align most closely with these "meaning-consistent" neural areas, even when those regions are not traditionally associated with language processing. Ultimately, the work suggests that modern AI may be developing modality-independent conceptual hubs similar to those found in human cognition, moving beyond simple next-word prediction toward a deeper understanding of reality.

Link: https://arxiv.org/abs/2508.11536

> **Curator note:** Demonstrates alignment with amodal conceptual hubs beyond classical language areas—pairing directly with Tang et al. (2023), Doerig et al. (2025), and Zhang et al. (2026) below, plus [Understanding](Understanding.md).

### The Platonic brain bridge hypothesis: human brain networks as an architectural prior for multimodal large language models (Zhang et al., 2026)

The provided research paper introduces the Platonic brain bridge hypothesis, proposing that multimodal large language models and the human brain develop similar internal representations when processing the same sensory data. By analyzing "omni models" that handle video, audio, and text simultaneously, the researchers demonstrate a measurable correspondence between artificial hidden states and human cortical activity, localized to a shared set of sparse features. This relationship is then used as a design tool through "Brain-MoE," an architecture that organizes model experts according to the seven functional networks of the human brain. The study concludes that this architectural prior significantly enhances the performance of AI models on unseen tasks, proving that human brain organization can serve as a successful blueprint for improving machine intelligence.

Link: https://arxiv.org/abs/2609.10947

> **Curator note:** Operationalizes brain-AI alignment into a functional `Brain-MoE` architecture—bridging [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md) (Huh et al., 2024), [Interpretability](Interpretability.md) (Murphy & Brostow, 2026), and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Large Language Models Exhibit Human-Like Bayesian Hypocrisy (Vitali & Banaji, 2026)

This research paper investigates whether large language models exhibit human-like Bayesian hypocrisy, a psychological phenomenon where individuals successfully apply statistical base rates themselves yet unfairly condemn others for doing the same. To test this, the authors evaluated advanced AI models like GPT-4o and Claude 3.7 Sonnet on standard probabilistic reasoning tasks and subsequent social judgment scenarios involving gendered professions. The findings reveal that while the models are capable of near-optimal statistical calculations, they paradoxically reproduce and even amplify human hypocrisy by judging a third party's identical mathematical reasoning as morally objectionable and unintelligent. Ultimately, the study highlights a jagged cognitive profile in modern artificial intelligence, cautioning that these systems struggle with internal consistency and fall prone to rigid rule-based condemnation when statistical realities conflict with socially acceptable norms.

Link: https://arxiv.org/abs/2609.35779

> **Curator note:** Exposes a striking human-like dissociation between optimal self-computation and moral condemnation of identical reasoning in others—bridging directly to [Morals and Moral Reasoning (Human and AI)](Morals%20and%20Moral%20Reasoning%20%28Human%20and%20AI%29.md), [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md), and Lampinen et al. (2024) above.

### Language Impairment as a Lens onto Large Language Models (He et al., 2026)
This paper explores how **large language models** mirror biological brains by investigating whether their internal language systems share functional vulnerabilities with human **clinical aphasia**. To bridge neuropsychology and AI interpretability, the researchers introduce a dual-methodology framework combining **classifier-guided lesioning** of specific structural circuits with **continuous activation steering** of representational vectors to systematically induce aphasia-like breakdowns. Their findings reveal that while distinct language functions can be isolated to discrete circuits and vectors, these functions are actually **densely entangled** with significant circuit overlap across different aphasic profiles. Furthermore, the study demonstrates that structural lesions cause broad language damage, whereas representational steering **generalizes robustly** across diverse downstream tasks to reliably shift model behavior into clinically recognized language deficits.

Link: https://arxiv.org/abs/2610.28992

> **Curator note:** Direct back-to-back neuropsychological interpretability pair with Worah & Bateman (2026) below: uses classifier-guided lesioning and steering to reveal densely entangled aphasic circuits—bridging directly into [Interpretability](Interpretability.md) (Chen et al., 2026; Rushing & Nanda, 2024) and [Linguistics](Linguistics.md).

### Can Language Models Get “Aphasia” From Neuronal Ablation? (Worah & Bateman, 2026)
This research paper investigates **how language models experience cognitive decline** when specific computational units are permanently damaged through **targeted neuronal ablation**. By systematically shutting down parts of both recurrent networks and Transformers and observing the resulting errors, the study uncovers **distinct architectural failure modes** that strikingly parallel clinical disorders like **Wernicke's aphasia, primary progressive aphasia, and Alzheimer's disease**. To rigorously measure these effects beyond simple accuracy drops, the authors introduce **diagnostic tools like vocabulary moment ratios and quantified Cloze tests**, revealing how different neural pathways handle word storage versus context routing. Ultimately, the work demonstrates that an artificial neural network's **underlying structural wiring dictates the exact trajectory of its language erosion**, offering a valuable **computational model for understanding neurodegeneration**.

Link: https://arxiv.org/abs/2610.28214

> **Curator note:** Direct companion to He et al. (2026) above mapping targeted RNN/Transformer ablations onto clinical Wernicke's aphasia, PPA, and Alzheimer's erosion patterns—bridging [Interpretability](Interpretability.md), [Linguistics](Linguistics.md), and [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md).

### How Deep is Love in LLMs' Hearts? Exploring Semantic Size in Human-like Cognition (Yao et al., 2025)
This research study explores how **large language models and multi-modal models comprehend semantic size**, investigating their ability to map the conceptual magnitude of both abstract and concrete terms much like humans do. The authors evaluate this capability through a **three-tiered experimental framework** encompassing metaphorical associations, internal neural activation probing, and real-world e-commerce choices influenced by attention-grabbing headlines. Their findings reveal that while abstract concepts like love remain challenging, **multi-modal training significantly bridges the cognitive gap**, empowering artificial intelligence to process physical and conceptual dimensions in a more human-like manner. Ultimately, the paper highlights how these models serve as valuable testbeds for understanding cognitive development while warning of the **potential vulnerabilities of AI agents to emotional manipulation** through exaggerated marketing tactics.

Link: https://arxiv.org/abs/2503.00330

> **Curator note:** Shows multimodal training narrows the abstract-metaphor gap in semantic magnitude—pairing with Alper & Averbuch-Elor (2024) below and [Linguistics](Linguistics.md) (Recchia & Jones, 2012 on abstract concepts).

### Kiki or Bouba? Sound Symbolism in Vision-and-Language Models (Alper & Averbuch-Elor, 2024)
This research explores the fascinating phenomenon of sound symbolism—the natural correlation between certain speech sounds and visual meanings across languages—within the context of vision-and-language models like CLIP and Stable Diffusion. Traditionally, linguistics heavily relied on the arbitrariness of the sign, suggesting that words have no inherent acoustic connection to their meanings, yet experiments like the classic kiki-bouba effect prove that humans intuitively link spiky shapes to sharp-sounding pseudowords and round shapes to soft-sounding ones. The authors investigate whether modern multimodal machine learning models similarly encode these cross-modal associations during their training on web-scale datasets. Using zero-shot knowledge probing, the study quantitatively and qualitatively demonstrates that these computational models successfully map specific written pseudowords to corresponding visual shapes without any explicit programming for this task. Furthermore, user studies validate that images generated by these artificial neural networks based on sound-symbolic prompts strongly align with human cognitive patterns. Ultimately, this work bridges the fields of machine learning and cognitive science, providing a novel computational perspective on how semantics and linguistic forms intertwine.

Link: https://arxiv.org/abs/2310.16781
DOI: https://doi.org/10.52202/075280-3425

> **Curator note:** Demonstrates spontaneous cross-modal sound symbolism in CLIP and Stable Diffusion—bridging directly to cross-sensory *ideaesthesia* and synesthesia in [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md) and [Linguistics](Linguistics.md).

### Trajectory Dynamics in Language Model Hidden States Predict Human Processing Costs Beyond Surprisal (Barenholtz, 2026)
This research paper investigates whether the dynamical trajectory of a language model's evolving hidden states—not just token-level predictability (surprisal)—captures human incremental language processing costs. Drawing on dynamical-systems perspectives, the author introduces *trajectory extrapolation error*, which fits a linear trajectory to preceding transformer hidden states and measures how strongly the next word's hidden state deviates from that extrapolated path. Evaluated on the Natural Stories corpus and garden-path sentences across GPT-2 variants (Small, Medium, Large) and Pythia (with RoPE), trajectory extrapolation error is nearly orthogonal to surprisal (r = .044) and independently predicts human self-paced reading times, even after controlling for raw representational displacement (which predicts in the opposite direction). Ultimately, the study argues that incremental comprehension cost reflects two dissociable components: word-level prediction error (surprisal) and representational reorientation cost along a locally continuous hidden-state trajectory.

Link: https://arxiv.org/pdf/2606.05346

> **Curator note:** Compare with Barenholtz's own static-embedding critique in [World-Models](World-Models.md) (*World Properties without World Models*, Barenholtz, 2026): whereas static word vectors explain a surprising share of linear probe accuracy on isolated stimuli, this paper shows that contextual hidden-state *trajectories* in transformers track online human comprehension dynamics beyond next-token surprisal. Note also the paper's own caveats (self-paced reading rather than eye-tracking/neural recordings, a 24-item garden-path set where by-item intercepts absorb variance, and the open question of whether shared trajectory geometry reflects shared cognitive mechanisms vs. the sequential structure of language itself). See also [Dynamical Systems](Dynamical%20Systems.md) (*Latent Trajectory Dynamics in Large Language Models*, Zhang et al., 2025; *Truth as a Trajectory*, Damairichi et al.), [Other](Other.md) (*Curved Inference*, Manson, 2026), and [Linguistics](Linguistics.md) (*The Temporal Structure of Language Processing in the Human Brain Corresponds to the Layered Hierarchy of Deep Language Models*, Goldstein et al., 2023).

## SEE ALSO - [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), [Interpretability](Interpretability.md), [Geometry-Manifolds](Geometry-Manifolds.md), [AI Reasoning](AI%20Reasoning.md), [AI Psychology](AI%20Psychology.md), [Theory of Mind](Theory%20of%20Mind.md), [Dynamical Systems](Dynamical%20Systems.md), [Representations and Vectors](Representations%20and%20Vectors.md), [World-Models](World-Models.md), [Symbolic](Symbolic.md), [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md), [Post-Training](Post-Training.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), [Measurement](Measurement.md)