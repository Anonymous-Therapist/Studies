# In Context Learning 

> **In this file:** How models learn from what is in the prompt without any change to their weights: the mechanisms involved, in-context reinforcement learning, and comparisons with human learning. AI only.


### In-Context Learning and Induction Heads (Olsson et al., 2022) 

This research explores induction heads, a specific type of neural circuit within transformer models that enables in-context learning by recognizing and completing complex patterns. Through a series of experiments on various model sizes, the authors identify a dramatic phase change early in training where these circuits emerge, directly coinciding with a sharp improvement in the model's ability to use provided context to lower prediction loss. The text argues that these heads are the primary mechanistic source for how AI models learn on the fly, moving beyond simple literal copying to perform sophisticated tasks like translation and abstract pattern matching. Ultimately, the study advocates for mechanistic interpretability as a vital tool for reverse-engineering the internal computations of large-scale models to ensure their future safety and predictability.

Link: https://arxiv.org/pdf/2209.11895

> **Curator note:** See also [Interpretability](Interpretability.md).

### In-Context Learning Creates Task Vectors (Hendel et al., 2023)

This research proposes that In-Context Learning (ICL) in Large Language Models functions by compressing multiple training demonstrations into a single, query-independent task vector. By isolating this vector within the transformer's intermediate layers, the authors demonstrate that the model effectively acts as a learning algorithm that maps examples to a specific mathematical parameter. This parameter, or theta, then modulates the model's behavior to apply the intended rule to new inputs, even when the original demonstrations are removed. Experiments across various models and tasks reveal that these task vectors are robust, carry semantic meaning about the task, and are the primary drivers of the model's output during the learning process. Ultimately, the study provides a mechanistic framework that explains ICL as the creation of a temporary "soft prompt" generated internally during a single forward pass.

Link: https://arxiv.org/pdf/2310.15916

> **Curator note:** See also [Representations and Vectors](Representations%20and%20Vectors.md) (pairs with Todd et al., 2024, *Function Vectors in Large Language Models*, and Dong et al., 2025, *Understanding Task Vectors in In-Context Learning*).

### LLMs Are In-Context Bandit Reinforcement Learners (Monea et al., 2024)
This research paper investigates whether Large Language Models (LLMs) can naturally execute in-context reinforcement learning (ICRL) within a contextual bandit framework, entirely without updating their underlying parameters. Instead of relying on pre-annotated supervised training data, the authors demonstrate that LLMs can continually improve online by interacting with environment rewards generated from their own predictions. To achieve this, the study introduces Stochastic ICRL, a robust technique that adds prompt diversity and filters out negative feedback to enhance exploration and stability during interactive tasks. Furthermore, the experiments reveal that while these emergent capabilities scale positively with model size, successfully learning from mistakes remains a fundamental challenge that points toward important avenues for future research.

Link: https://arxiv.org/pdf/2410.05362

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Belief Dynamics Reveal the Dual Nature of In-Context Learning and Activation Steering (Bigelow et al., 2025)

This research establishes a unified Bayesian framework to explain how large language models are controlled through both in-context learning (ICL) and activation steering. The authors propose that these two seemingly different methods are actually both forms of belief updating regarding latent concepts: ICL works by the accumulation of evidence through examples, while steering functions by altering the prior probability of a concept within the model's internal representations. By applying this "belief dynamics" model, the study accurately predicts sigmoidal learning curves and sudden behavioral shifts, where small changes in prompt length or steering magnitude can trigger dramatic transitions in model persona. Ultimately, the work bridges the gap between top-down behavioral observations and bottom-up mechanistic interventions, offering a predictive methodology for more precise and safe control of AI systems.

Link: https://arxiv.org/pdf/2511.00617

> **Curator note:** See also [Residual Stream](Residual%20Stream.md) (pairs with Shai et al., 2024, *Transformers Represent Belief State Geometry in their Residual Stream*), [Geometry-Manifolds](Geometry-Manifolds.md) (*The Shape of Beliefs*, Sarfati et al., 2026), and [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md).

### Transformers Learn In-Context by Gradient Descent (von Oswald et al., 2023)

This research paper investigates the underlying mechanisms of in-context learning, proposing that Transformers function as mesa-optimizers by executing gradient descent within their forward pass. The authors provide a mathematical weight construction showing that a single linear self-attention layer can be equivalent to a step of gradient-based optimization on a regression loss. Empirically, the study demonstrates that trained Transformers naturally converge to this construction, effectively meta-learning a learning algorithm to solve linear and non-linear tasks. The findings further suggest that advanced features like multi-layer perceptrons and induction heads allow the model to handle complex data representations and merge information across tokens. Ultimately, the work bridges the gap between traditional optimization and the flexible, emergent predictive abilities seen in modern large language models.

Link: https://arxiv.org/pdf/2212.07677

### Schema-learning and rebinding as mechanisms of in-context learning and emergence (Swaminathan et al., 2023) 

This research investigates the mechanisms behind in-context learning (ICL), a phenomenon where large language models (LLMs) solve new tasks from a few examples without weight updates. The authors utilize clone-structured causal graphs (CSCGs)—a more interpretable, graph-based alternative to Transformers—to demonstrate that this capability arises from a process of schema-learning and rebinding. In this framework, the model learns template circuits that represent general structures or algorithms, which are then dynamically anchored to novel tokens through a fast rebinding algorithm. The study suggests that overparameterization is essential for these complex circuits to emerge, as evidenced by performance gains in both algorithmic tasks and linguistic "dax" tests. Ultimately, the paper provides a mechanistic explanation for ICL, proposing that similar principles of template retrieval and content gating likely underpin the behavior of advanced artificial intelligence.

Link: https://arxiv.org/pdf/2307.01201

### Can Large Language Models Explore In-Context? (Krishnamurthy et al., 2024)
This research evaluates how well standard Large Language Models perform in-context reinforcement learning without requiring explicit training interventions. The study specifically tests models like GPT-3.5, GPT-4, and Llama2 as decision-making agents inside simple multi-armed bandit environments where prompts specify the entire problem description and interaction history. The primary finding reveals that contemporary LLMs fail to robustly explore options on their own, often getting stuck in long-term exploration failures or uniform-like behavior. However, the authors discover a single successful exception, demonstrating that GPT-4 can achieve reliable exploratory performance when paired with specific prompt designs incorporating external history summarization and chain-of-thought reasoning. Ultimately, the paper concludes that while careful prompt engineering can unlock basic decision-making capabilities, more complex settings will necessitate advanced algorithmic interventions such as fine-tuning and dataset curation to empower LLM agents.

Link: https://arxiv.org/pdf/2403.15371

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md) and [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md).

### In-Context Learning Operates as Concept Subspace Learning (Tang et al., 2026) 

This research explores the mechanistic inner workings of In-Context Learning (ICL), proposing that large language models process structured demonstrations by inferring a low-dimensional concept subspace. By viewing complex tasks as simple coordinates within a high-dimensional activation space, the authors demonstrate that the model’s ability to learn from examples is concentrated in a remarkably small number of task-aligned directions. Through a series of causal interventions on models like Llama-3, they prove that patching just a tiny fraction of the residual stream—roughly 1.8%—is sufficient to restore or even redirect the model's logical behavior. The study concludes that while the entire neural circuit is vast, the recoverable task information collapses into a compact geometric bottleneck in the network's later layers. Ultimately, this work bridges the gap between statistical learning theory and the physical geometry of model activations, suggesting that ICL operates as a form of implicit Bayesian inference over latent concepts.

Link: https://arxiv.org/pdf/2605.18830

> **Curator note:** See also [Representations and Vectors](Representations%20and%20Vectors.md) and [Residual Stream](Residual%20Stream.md).

### ICLR: In-Context Learning of Representations (Francisco Park et al., 2025)

This research introduces ICLR: In-Context Learning of Representations, a framework demonstrating that large language models (LLMs) can dynamically reorganize their internal concepts based on provided examples. By using a graph tracing task, researchers found that as the number of in-context exemplars increases, the model’s internal activations undergo a sudden re-organization to mirror the geometry of the task, such as a grid or a ring. This transformation is driven by an implicit energy minimization process, where the model optimizes its representations to reflect the connectivity of the new environment. Notably, this ability to override pretrained semantic priors in favor of context-specified logic emerges as a scaling property of the context window. Ultimately, the study suggests that scaling context size is a distinct axis for unlocking novel capabilities, allowing models to infer and adopt entirely new conceptual roles on the fly.

Link: https://arxiv.org/pdf/2501.00070

> **Curator note:** See also [Representations and Vectors](Representations%20and%20Vectors.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Learning without training: The implicit dynamics of in-context learning (Dherin et al., 2025)

This research identifies a mathematical bridge between the static weight structure of Large Language Models and their dynamic ability to perform in-context learning (ICL) during inference. The authors demonstrate that a transformer's forward pass over a prompt is functionally equivalent to a model where the context is removed but the internal weights are updated by a minimal low-rank matrix. This "minimal token-patch" allows the model to effectively self-adapt or fine-tune its own parameters on the fly without an explicit training step. By formalizing this relationship, the study shows that ICL operates through an implicit gradient descent dynamics, where each token in a prompt acts as a data point that subtly reshapes the model’s internal logic. Ultimately, this framework provides a unified theory that connects the mystery of in-context adaptation to established techniques like model editing and steering vectors, while offering a new diagnostic tool for evaluating how different neural architectures process information.

Link: https://arxiv.org/pdf/2507.16003

> **Curator note:** See also [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (context acts mathematically like an implicit rank-1 weight update during inference, directly bridging to the "stateless yet not forgetful" literature).

### Everything Everywhere All at Once: LLMs can In-Context Learn Multiple Tasks in Superposition (Xiong et al., 2025)

This research explores task superposition, a surprising phenomenon where Large Language Models (LLMs) simultaneously perform multiple distinct functions within a single inference call. By providing a mixture of examples in a prompt, researchers found that models like Llama-3 and GPT-3.5 distribute their output probabilities across the correct answers for all included tasks, effectively acting as a weighted sum of simulators. The study demonstrates that this parallel processing capability is inherent to the expressive power of transformers and emerges even when models are trained on only one task at a time. Furthermore, the authors show that LLMs internally manage this by combining task vectors, and that larger models are significantly better at calibrating their outputs to match the distribution of tasks provided in the context. This discovery provides deep insights into the latent mechanics of in-context learning, suggesting that models can navigate a multi-task landscape rather than being limited to a single operation.

Link: https://arxiv.org/pdf/2410.05603

> **Curator note:** See also [Interpretability](Interpretability.md) and [Representations and Vectors](Representations%20and%20Vectors.md).

### Context Structure Reshapes the Representational Geometry of Language Models (Hosseini et al., 2026)

This research investigates how large language models (LLMs) reshape their internal representational geometry to adapt to new information during in-context learning. The authors discover a dichotomy in model behavior: while tasks involving continual prediction, like natural language and grid navigation, cause neural trajectories to undergo representational straightening for better predictability, this effect is notably absent or inconsistent in structured prediction tasks like few-shot reasoning. Consequently, the paper argues that LLMs do not rely on a single universal mechanism but instead function like a Swiss Army knife, dynamically selecting from a toolkit of strategies based on the specific requirements of the task structure.

Link: https://arxiv.org/pdf/2601.22364

> **Curator note:** See also [Geometry-Manifolds](Geometry-Manifolds.md) and [Dynamical Systems](Dynamical%20Systems.md).

### In-Context Learning can Perform Continual Learning Like Humans (Kang et al., 2025)

This research introduces In-Context Continual Learning (ICCL), an inference-only framework that allows large language models to accumulate knowledge across sequential tasks without updating their underlying parameters. By arranging demonstrations into a distributed practice schedule, the authors found that models exhibit a spacing sweet spot for memory retention that closely mirrors human cognitive patterns. To evaluate this phenomenon, the study utilizes Markov-chain benchmarks and a new metric called Human Retention Similarity, which compares model performance against established psychological models of memory decay. The results demonstrate that while Transformer-based models achieve high accuracy, linear-attention architectures like Mamba and RWKV display the most human-like retention dynamics. Ultimately, the paper suggests that ICCL offers a biologically plausible alternative to traditional gradient-based learning, effectively mitigating the stability–plasticity dilemma and catastrophic forgetting.

Link: https://arxiv.org/pdf/2509.22764

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md).

### Beyond Induction Heads: In-Context Meta Learning Induces Multi-Phase Circuit Emergence (Minegishi et al., 2025)

This study investigates how Transformer-based models move beyond simple copy tasks to acquire a true meta-learning ability, allowing them to infer underlying tasks from context. By analyzing a simplified transformer through the lens of mechanistic interpretability, the authors identify a three-phase learning process where unique internal circuits emerge at distinct intervals. These stages transition from a Non-Context Circuit that relies on memorized weights, to a Semi-Context Circuit that focuses on labels, and finally to a Full-Context Circuit that abstracts example pairs to solve novel queries. While single-head models show these transitions through abrupt jumps in accuracy, multi-head models exhibit a smoother performance curve even as the same hidden circuits develop in parallel. Ultimately, the research bridges the gap between toy experiments and large-scale language models by demonstrating that these emergent circuit patterns are also present in real-world architectures like GPT-2.

Link: https://arxiv.org/pdf/2505.16694

> **Curator note:** See also [Interpretability](Interpretability.md).

### Equivalence of Context and Parameter Updates in Modern Transformer Blocks (Goldwaser et al., 2026)

This research paper establishes a formal mathematical bridge between in-context learning and parameter updates, proving that a transformer’s ability to learn from prompts is equivalent to making specific rank-1 patches to its own weights. While previous theories focused on simplified models, this work extends the proof to modern LLM architectures like Gemma, Llama, and Falcon by accounting for complex components such as RMSNorm, gated MLPs, and bias-free layers. The authors introduce a unifying framework based on input and output controllability, which identifies the necessary architectural conditions required for a model to "absorb" its context into its parameters. Through a multi-layer induction algorithm, they demonstrate that these implicit updates can perfectly replicate a model's behavior with context, even when the context is physically removed during inference. Experimental validation on models like Gemma 3 confirms that these calculated weight modifications achieve near-perfect logit matching and identical token generation across both text and image modalities.

Link: https://arxiv.org/pdf/2511.17864

> **Curator note:** See also [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (extends Dherin et al., 2025 to modern LLM architectures, showing context absorption is equivalent to rank-1 parameter patches).

### Density estimation with LLMs: a geometric investigation of in-context learning trajectories (Liu et al., 2025)

This research investigates how large language models (LLMs) perform in-context density estimation, which is the ability to infer underlying probability distributions from a sequence of numerical data. By using Intensive Principal Component Analysis (InPCA) to visualize learning dynamics, the authors demonstrate that diverse models like LLaMA-2, Gemma, and Mistral follow similar low-dimensional trajectories that are distinct from traditional statistical methods. The study reveals that LLMs effectively operate as adaptive kernel density estimators, utilizing a flexible internal mechanism that adjusts both kernel shape and width more dynamically than classical algorithms. This behavior suggests the existence of dispersive induction heads, an emergent neural circuit that allows transformers to model continuous numerical patterns by broadening their focus beyond exact token matches. Ultimately, the work provides a geometric framework for understanding how foundation models achieve sophisticated probabilistic reasoning without explicit task-specific training.

Link: https://arxiv.org/pdf/2410.05218

> **Curator note:** See also [Geometry-Manifolds](Geometry-Manifolds.md) and [Dynamical Systems](Dynamical%20Systems.md).

### Meta-in-context learning in large language models (Coda-Forno et al., 2023)

This research paper introduces the concept of meta-in-context learning, demonstrating that large language models can recursively sharpen their own reasoning abilities simply by processing a sequence of related tasks. By testing GPT-3 on mathematical regression and decision-making scenarios, the authors reveal that the model adaptively reshapes its internal priors and improves its learning strategies without any permanent changes to its underlying code or weights. The study shows that providing a history of previous learning experiences allows the model to align its expectations with the true statistics of a new environment, achieving performance comparable to traditional algorithms. Ultimately, the text suggests a future where AI can be specialized for specific domains purely through contextual examples rather than through the expensive process of traditional fine-tuning.

Link: https://arxiv.org/pdf/2305.12907

### Mixing Mechanisms: How Language Models Retrieve Bound Entities In-Context (Gur-Arieh et al., 2026)

This research investigates the internal mechanisms language models use to link related pieces of information, a process known as entity binding. While conventional wisdom suggests models primarily use a positional mechanism to retrieve data based on its location in a sequence, this study reveals that such a strategy becomes unreliable and diffuse as the amount of information in the context increases. To compensate for this failure in complex settings, models supplement their logic with a lexical mechanism, which links entities through their bound counterparts, and a reflexive mechanism, which utilizes direct, self-referential pointers. By performing interchange interventions across various model families and sizes, the authors demonstrate that these three strategies form a complex, additive interplay that changes depending on the entity's position. Ultimately, the study provides a more accurate causal model for how artificial intelligence manages memory and reasoning during long-form, in-context tasks.

Link: https://arxiv.org/pdf/2510.06182

> **Curator note:** See also [Entity-State Tracking](Entity-State%20Tracking.md).

### In-Context Reorganization in Large Language Models (Bruyn, 2026)

This research explores whether Large Language Models (LLMs) can perform in-context reorganization, a human-like cognitive process where new information fundamentally changes the meaning of a previously encountered event. By employing a behavioral forced-choice paradigm across eighteen different models, the study moves beyond traditional benchmarks to investigate if AI can "re-read" a narrative pivot once a later "reveal" alters the story's context. The results provide an unambiguous demonstration of functional reorganization, showing that models significantly shift their interpretation of ambiguous phrases toward the reveal-consistent meaning. Interestingly, the data also identified a dissociation between reasoning and choice, where some models logically articulated the correct narrative shift while simultaneously selecting an incorrect word. Ultimately, the paper establishes that behavioral measurement is a reliable tool for assessing a model's internal consistency and meaning-making capabilities without relying on unreliable self-reports.

Link: https://theaipsychologyproject.com/papers/bruyn-2026-in-context-reorganization.pdf

> **Curator note:** See also [Understanding](Understanding.md) and [AI Psychology](AI%20Psychology.md).

### Emergent Structured Representations Support Flexible In-Context Inference in Large Language Models (Xu et al., 2026)

This research explores how large language models (LLMs) perform reasoning by identifying an emergent conceptual subspace that forms within their internal layers during in-context learning. By analyzing the models’ internal activity, the authors found that specific attention heads in early layers integrate contextual cues to build this structured representation, which then persists as a stable relational framework used by later layers to generate predictions. Through causal mediation analyses, the study proves that these latent structures are not just side effects of processing but are functionally central to how models make inferences. Ultimately, the paper provides a mechanistic account of LLM behavior, suggesting that these models move beyond simple pattern matching to construct abstract, human-like representations that allow for flexible adaptation to new information.

Link: https://arxiv.org/pdf/2602.07794

> **Curator note:** See also [AI Reasoning](AI%20Reasoning.md).

### A Theory of Emergent In-Context Learning as Implicit Structure Induction (Hahn & Goyal, 2023)

This research explores how large language models develop emergent in-context learning (ICL), the ability to solve novel tasks from a few demonstrations without parameter updates. The authors argue that this skill arises from implicit structure induction, where models learn to recombine compositional operations found in natural language rather than simply memorizing patterns. Through an information-theoretic lens, the study demonstrates that next-token prediction leads to ICL when the training data contains sufficient compositional structure, a property formalized by the authors as Iteration Complexity. By training transformers on a controlled "Compositional" dataset, they show that ICL performance improves with scaling parameters, increased prompt length, and the use of chain-of-thought prompting to break down complex tasks. Ultimately, the paper provides a theoretical foundation for why LLMs can generalize to unseen tasks by identifying the most parsimonious structural explanation for the provided examples.

Link: https://arxiv.org/pdf/2303.07971

### In-Context Learning Amplifies a Latent Symbolic Circuit (Wessel, 2026)

This study investigates how large language models acquire abstract rules during in-context learning by examining the internal mechanics of their neural pathways. The author discovers that rather than constructing completely new computational networks on the fly, models rely on a pre-existing three-stage reasoning circuit embedded directly within their neural weights. As users provide additional prompt examples, the model simply amplifies the operational signals passing through this latent infrastructure rather than recruiting novel components. Furthermore, introducing transferable function vectors can successfully substitute for specific intermediate reasoning stages, provided that downstream retrieval mechanisms remain intact to decode the final output.

Link: https://arxiv.org/pdf/2609.36265

> **Curator note:** See also [Symbolic](Symbolic.md) and [Representations and Vectors](Representations%20and%20Vectors.md).

### In-context superposition: human-like working memory interference in large language models (Xiong et al., 2026)

This research investigates why large language models struggle with working memory tasks like the N-back test despite having full access to prior context, revealing that performance is constrained by representational interference rather than a lack of capacity. To demonstrate this, the authors evaluate ten language models and discover that their accuracy declines with increasing memory load while showing human-like interference biases, such as being distracted by recent items, stimulus lures, and vocabulary sizes. Mechanistically, the text explains that models store multiple memories simultaneously in in-context superposition, where overlapping representations require progressive suppression of irrelevant content and proper target alignment across network layers to achieve successful recall. Ultimately, the study connects these working memory limits to broader cognitive capabilities, showing that better interference control significantly correlates with stronger reasoning and instruction-following benchmarks across diverse AI systems.

Link: https://arxiv.org/pdf/2604.09670

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Linear Transformers Implicitly Discover Unified Numerical Algorithms (Lutz et al., 2025)

When trained solely to predict missing entries in low-rank matrices through in-context learning, linear transformers implicitly discover a resource-adaptive iterative solver known as EAGLE. This emergent algorithm universally appears across three distinct computational architectures: unconstrained, distributed, and compute-limited settings. Rather than performing traditional gradient descent, the transformer implements a mechanism resembling the Newton-Schulz method for matrix inversion, achieving rapid second-order convergence with iteration counts that scale only logarithmically with the condition number. Ultimately, this demonstrates that transformers can autonomously invent efficient numerical algorithms directly in data space without requiring explicit parameter supervision or hand-crafted iterations.

Link: https://arxiv.org/pdf/2509.19702

### Uncovering Emergent Physics Representations Learned In-Context by Large Language Models (Song et al., 2025)

Researchers recently utilized sparse autoencoders to investigate how large language models (LLMs) process physical dynamics through in-context learning. By prompting models to forecast the trajectories of systems like mass-spring oscillators and pendulums, the study demonstrates that prediction accuracy improves significantly as the provided context length increases. Most importantly, the authors identified specific internal representations within the model's residual streams that correlate strongly with fundamental physical quantities such as kinetic and potential energy. These energy-related features are not merely coincidental patterns; intervention experiments proved they are mechanistically functional, meaning the model actively relies on these emergent concepts to successfully navigate the laws of motion. Ultimately, the work suggests that LLMs can spontaneously develop human-understandable physics knowledge to solve complex, real-world reasoning tasks.

Link: https://arxiv.org/pdf/2508.12448

> **Curator note:** See also [World-Models](World-Models.md) and [Understanding](Understanding.md).

### A Survey of In-Context Reinforcement Learning (Moeini et al., 2025)
This academic paper provides a comprehensive overview of in-context reinforcement learning, an innovative paradigm where pretrained agents successfully solve entirely new tasks simply by processing contextual data like past observations and actions, all without modifying their internal network parameters. The authors outline the primary pretraining methodologies utilized to build these adaptable models, comparing traditional supervised learning approaches with direct reinforcement training techniques. Furthermore, the survey examines how these agents perform at test time, highlights recent theoretical advancements that explain their underlying mechanisms, and discusses the structural network designs necessary for handling lengthy historical sequences. Ultimately, the text highlights current open research problems in the field, pointing toward exciting future opportunities in multi-agent environments and robotics.

Link: https://arxiv.org/pdf/2502.07978

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Reward Is Enough: LLMs Are In-Context Reinforcement Learners (Song et al., 2026)
This research paper introduces in-context reinforcement learning, a surprising capability where large language models naturally improve their performance during inference without requiring any underlying parameter updates. To harness this ability, the authors propose a minimal multi-round prompting framework that provides the model with only simple meta-instructions and numerical scalar feedback representing past rewards, bypassing the need for complex external code or traditional textual self-revision. Through extensive evaluations on tasks ranging from the Game of 24 and creative writing to ScienceWorld and Olympiad-level mathematics, the authors demonstrate that response quality consistently improves as the context grows, outperforming conventional baseline methods. Furthermore, mechanistic analyses reveal that the model actively processes these reward signals through reward-sensitive attention heads, pointing toward a promising new paradigm for test-time scaling and autonomous agent self-improvement.

Link: https://arxiv.org/pdf/2506.06303

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Transformers Can Learn Temporal Difference Methods for In-Context Reinforcement Learning (Wang et al., 2025)
This paper investigates how pretrained transformer models can solve unseen reinforcement learning (RL) tasks through in-context reinforcement learning (ICRL) without requiring any weight updates during inference. The authors demonstrate both theoretically and empirically that a transformer's forward pass can implement classic temporal difference (TD) learning algorithms for policy evaluation simply by processing the trajectory context. Furthermore, the study proves that these effective in-context TD methods emerge naturally during multi-task reinforcement pretraining because the corresponding parameters form an invariant set under expected updates.

Link: https://arxiv.org/pdf/2405.13861

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Sparse Autoencoders Reveal Temporal Difference Learning in Large Language Models (Demircan et al., 2024)
Recent research demonstrates that large language models, despite being trained exclusively on next-token prediction, implicitly perform temporal difference learning to master complex decision-making and graph-structured tasks in-context. By utilizing sparse autoencoders to examine the internal residual streams of models like Llama, scientists successfully disentangled hidden representations that closely mirror traditional reinforcement learning variables such as Q-values and prediction errors. Furthermore, the study proves the causal importance of these internal mechanisms by showing that artificially disabling or clamping specific latent features directly impairs the model's behavioral performance and predictive accuracy. Ultimately, this methodology bridges the gap between artificial intelligence and biological systems, offering a powerful framework for uncovering the mechanistic foundations of in-context learning.

Link: https://arxiv.org/pdf/2410.01280

> **Curator note:** See also [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md) and [Interpretability](Interpretability.md).

### A Circuit for In-Context Learning (Gao & Gao, 2026)
This paper investigates the internal mechanisms of in-context learning within pretrained language models, revealing how they perform few-shot classification during a single forward pass without altering their parameters. The authors map out a complete computational circuit across several transformer models, demonstrating that these systems operate through a gated associative lookup rather than implicit gradient descent. Specifically, the network functions as a key-value memory where middle-layer writer heads store the class of each sentence at the corresponding label token, while upper-layer reader heads match the query against these stored keys to retrieve the correct label. This retrieval process is strictly regulated by an early-layer repeat signal that acts as a gate by lowering the model's baseline attention to an empty sink token. Furthermore, a distinct set of brake heads suppresses recency bias to maintain balance across demonstration orders, while population-level dynamics explain why the network distributes these functions across numerous heads rather than relying on isolated components.

Link: https://arxiv.org/pdf/2611.05344

> **Curator note:** See also [Interpretability](Interpretability.md).

### Large Language Models Develop Belief State Geometry In-Context (Balcells et al., 2026)
Researchers evaluate large language models to determine how well they perform complex sequence prediction compared to traditional statistical methods like hidden Markov models. By analyzing internal model activations, the study uncovers that these networks dynamically build internal representations corresponding to latent belief states. Furthermore, experiments involving activation steering demonstrate that these internal geometric structures play a causal role in guiding subsequent generation tasks. Ultimately, the work sheds light on the internal mechanisms that allow modern language models to capture sophisticated stochastic processes without explicit training on those specific tasks.

Link: https://arxiv.org/pdf/2609.17376

> **Curator note:** See also [Residual Stream](Residual%20Stream.md) (pairs with Shai et al., 2024, *Transformers Represent Belief State Geometry in their Residual Stream*), [Geometry-Manifolds](Geometry-Manifolds.md) (*The Shape of Beliefs*, Sarfati et al., 2026), and [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md).

## See also [AI Psychology](AI%20Psychology.md), [AI Reasoning](AI%20Reasoning.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), [Dynamical Systems](Dynamical%20Systems.md), [Entity-State Tracking](Entity-State%20Tracking.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Interpretability](Interpretability.md), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Residual Stream](Residual%20Stream.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Symbolic](Symbolic.md), [Understanding](Understanding.md), [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md), and [World-Models](World-Models.md)

