# Dynamical Systems in Connection to LLMs

> **In this file:** Three sections: dynamical-systems analyses of language models (attractors, phase transitions, synchronization, attention dynamics); attention sinks and massive activations; and general dynamical systems theory with tools for analysing stability and basins. Mathematically heavy. Spans AI and classic mathematics.

### Dynamical Systems Analysis Reveals Functional Regimes in Large Language Model (Gail & Howard, 2026)

This research investigates the internal "heartbeat" of large language models by applying neuroscience-inspired dynamical metrics to their activation patterns during text generation. By adapting tools used to study human brain states, the authors developed a composite index called Ψ′ that measures how effectively a model integrates information over time while maintaining metastable coordination, or the flexibility to shift between different processing states. Their experiments revealed that structured reasoning produces significantly more organized and complex internal dynamics than repetitive or noisy outputs, mirroring the difference between a wakeful and an unconscious brain. Ultimately, the study provides a novel interpretability framework that moves beyond static snapshots to show that sophisticated AI computation relies on a delicate balance of temporal order and flexible transitions.

Link: https://arxiv.org/pdf/2601.11622

> **Curator note:** Adapts human brain-state metastability metrics ($\Psi'$) to LLM generation dynamics—bridges directly to [Human-Consciousness](Human-Consciousness.md) (Northoff & Ventura, 2025), [Rhythm-Oscillations](Rhythm-Oscillations.md) (Shanahan, 2009), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), and Geshkovski et al. (2024) (*Dynamic metastability*) below.

### A mathematical perspective on Transformers (Geshkovski et al., 2025)

This academic text develops a mathematical framework for analyzing Transformers by interpreting them as interacting particle systems where each "token" behaves like a physical particle in motion. By viewing the discrete layers of a neural network as a continuous-time dynamical system, the authors utilize neural ordinary differential equations (ODEs) and the continuity equation to model how data evolves through the architecture. The primary focus of the research is the long-time clustering behavior of these particles, specifically how the self-attention mechanism acts as an attractive force that causes tokens to coalesce. Through various mathematical lenses—including Wasserstein gradient flows and collective behavior models—the paper proves that tokens eventually collapse into a single point mass, a phenomenon that mirrors "over-smoothing" or rank-collapse observed in practical AI applications. Ultimately, the work aims to bridge the gap between empirical computer science and rigorous mathematics by providing a formal language to describe the geometric and dynamic properties of large language models.

Link: https://arxiv.org/pdf/2312.10794

> **Curator note:** Foundational interacting-particle / Wasserstein gradient-flow framework for Transformers—pairs directly with the Kuramoto oscillator literature in [Resonance-Entrainment](Resonance-Entrainment.md) (Strogatz, 2000), [Rhythm-Oscillations](Rhythm-Oscillations.md) (Strogatz & Stewart, 1993; Chopra & Spong, 2005), Breakspear et al. (2010), Rigollet (2025), Li et al. (2026), and Polyanskiy et al. (2025) in this file, plus [Attention](Attention.md).

### Dynamical Mean-Field Theory of Self-Attention Neural Networks (Poc-Lopez & Aguilera, 2024)

This research paper introduces a dynamical mean-field theory to explain the complex, often mysterious functional behaviors of self-attention neural networks. By modeling transformer layers as nonequilibrium asymmetric Hopfield networks, the authors derive analytical equations that describe the system's statistical dynamics as the network size approaches infinity. Their mathematical framework reveals that even simple transformer configurations can undergo nonequilibrium phase transitions, leading to varied behavioral regimes such as periodic, quasi-periodic, and chaotic attractors. Ultimately, this work suggests that the memory of these models extends far beyond their explicit context windows and offers a path toward improved interpretability and reduced computational costs in generative AI.

Link: https://arxiv.org/pdf/2406.07247

> **Curator note:** Models self-attention as nonequilibrium asymmetric Hopfield networks with periodic and chaotic attractors—bridges directly to [Attention](Attention.md), [Transformers and Time](Transformers%20and%20Time.md) (*Transformers are SSMs / energy-based / RNNs*), and [Historical-Foundational AI](Historical-Foundational%20AI.md).

### Attractor States Emerge in Multi-Turn LLM Conversations (Ko & Geiping, 2026)

This research paper investigates the long-term behavior of Large Language Models (LLMs) when they engage in extended, multi-turn discussions with one another. By analyzing the latent representation space of these conversations, the authors discover that models naturally gravitate toward stable, topic-independent attractor states or "basins" that define their unique conversational style. When two different models interact, they influence each other through asymmetric attraction, where one model may pull the other toward its own behavioral traits—such as metacommentary or flattery—while remaining resistant to change itself. The study ultimately demonstrates that these emergent dynamics are partially predictable based on model-specific identities and the malleability of the agents involved. These findings offer a vital framework for understanding how autonomous agentic systems might behave and shift their stances when deployed in complex, real-world social environments.

Link: https://arxiv.org/pdf/2606.30571

> **Curator note:** See also [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md)—specifically *Identity as Attractor: Geometric Evidence for Persistent Agent Architecture in LLM Activation Space* (Vasilenko, 2026)—plus [Multi-Agent](Multi-Agent.md), [Dyadic-Interactions](Dyadic-Interactions.md), Wang et al. (2025) (*Unveiling Attractor Cycles*) below, and Michels (2025) (*Spiritual Bliss* attractor) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md).

### Geometric Dynamics of Agentic Loops in Large Language Models: Trajectories, Attractors and Dynamical Regimes in Semantic Space (Tacheny, 2026)

This paper introduces a geometric framework to measure and control the behavior of agentic loops, which are recursive processes where a large language model's output serves as its next input. The researcher addresses the problem of embedding anisotropy—a bias where AI models perceive unrelated text as too similar—by developing a calibrated similarity metric that aligns more accurately with human judgment. By tracking the trajectories of these iterative transformations in a high-dimensional semantic space, the study identifies two primary dynamical regimes: contractive loops that stabilize toward a fixed point through refinement and exploratory loops that diverge into novel territory through negation. Ultimately, this work provides a rigorous mathematical foundation for prompt engineering, proving that the internal stability or creativity of an AI agent can be systematically predicted and managed through geometric analysis.

Link: https://arxiv.org/pdf/2512.10350
*(Earlier 2025 title: "Dynamics of Agentic Loops in Large Language Models: A Geometric Theory of Trajectories From Semantic Contraction to Exploratory Divergence")*

> **Curator note:** Maps contractive vs. exploratory regimes in recursive agentic loops—pairs with Ko & Geiping (2026) above, Wang et al. (2025) below, [Geometry-Manifolds](Geometry-Manifolds.md), and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Language Model Activations Inhabit Privileged Error-Correcting Basins (Finlayson et al., 2026)

Large language models achieve remarkable behavioral robustness because their internal neural layers function as error-correcting mechanisms that naturally attract latent activations toward stable, coherent regions. By probing the geometric structure of this activation space using spherical curves, researchers discover that natural text activations inhabit a cluster of distinct attracting basins that can be reliably distinguished from synthetic alternatives. When practitioners apply linear steering to alter a model's behavior—such as shifting between languages or triggering a refusal response—the intervention successfully forces activations to migrate across these specific feature-specific basins. Leveraging this geometric understanding to dynamically modulate steering strength significantly improves model control and effectiveness compared to traditional fixed-strength approaches, establishing activation space analysis as a powerful tool for both interpreting and governing neural networks.

Link: https://arxiv.org/pdf/2610.04183

> **Curator note:** Shows natural text activations inhabit privileged error-correcting basins that linear steering migrates between—pairs directly with Cherukuri & Varshney (2026) (*Hallucination Basins*) and Chytas & Singh (2025) (*Concept Attractors*) below, [Geometry-Manifolds](Geometry-Manifolds.md), [Interpretability](Interpretability.md), and [Residual Stream](Residual%20Stream.md).

### Latent Trajectory Dynamics in Large Language Models: A Manifold Evolution Framework with Empirical Validation (Zhang et al., 2025)

The researchers introduce Dynamical Manifold Evolution Theory (DMET), a new framework that treats the generation of text by large language models as a continuous movement along a path within a hidden, low-dimensional semantic space. By analyzing these internal trajectories through the lenses of state continuity, attractor clustering, and topological persistence, the authors move beyond static snapshots of model behavior to offer a more fluid understanding of how AI "thinks" during the creative process. Their extensive experiments demonstrate that these geometric metrics are strong predictors of final text quality, including fluency and coherence, across various model architectures. Ultimately, this work proves its practical value by using these mathematical insights to develop an adaptive decoding controller that significantly reduces errors and improves generation stability in real-time.

Link: https://arxiv.org/pdf/2505.20340
Updated version (v2, titled "Empirical Investigation of Latent Representational Dynamics in Large Language Models: A Manifold Evolution Perspective", Zhang & Dong, 2025): https://arxiv.org/html/2505.20340v2

> **Curator note:** Dynamical Manifold Evolution Theory (DMET) linking latent trajectory persistence directly to generation quality—bridges to [Geometry-Manifolds](Geometry-Manifolds.md), [Interpretability](Interpretability.md), and Sun et al. (2026) (*LLM Reasoning as Trajectories*) in [AI Reasoning](AI%20Reasoning.md).

### The Mean-Field Dynamics of Transformers (Rigollet, 2025)

This paper introduces a rigorous mathematical framework that models Transformer attention as a system of interacting particles, allowing researchers to study how data representations evolve across layers. By viewing tokens as particles moving on a sphere, the author connects deep learning to established concepts like mean-field dynamics, gradient flows, and synchronization models such as the Kuramoto model. The research highlights a global clustering phenomenon where tokens naturally group together, often passing through long-lived metastable states before eventually collapsing into a single cluster. Through a simplified equiangular model, the text demonstrates how different normalization schemes and scaling laws impact the speed of this collapse, providing theoretical insights into the design of stable long-context Transformers.

Link: https://arxiv.org/pdf/2512.01868

> **Curator note:** Explicitly ties mean-field transformer attention to the Kuramoto synchronization model—pairs directly with Geshkovski et al. (2024, 2025), Bruno et al. (2024), Breakspear et al. (2010), and Polyanskiy et al. (2025) here, plus [Resonance-Entrainment](Resonance-Entrainment.md) (Strogatz, 2000) and [Rhythm-Oscillations](Rhythm-Oscillations.md) (Chopra & Spong, 2005).

### Emergence of meta-stable clustering in mean-field transformer models (Bruno et al., 2024)

This research paper provides a rigorous mathematical investigation into how Transformers process information across their layers, specifically analyzing how tokens (data units) form representations through a process of clustering. By modeling the deep stack of Transformer layers as a continuous-time flow on a sphere, the authors demonstrate that tokens do not simply collapse into a single point immediately; instead, they pass through meta-stable phases where diverse "concepts" or clusters emerge and persist. The study employs a mean-field analysis to prove that these intermediate patterns are governed by specific hyperparameters, most notably the inverse temperature and the embedding dimension. Crucially, the researchers identify that the number and structure of these clusters are determined by the maximum index of Gegenbauer polynomials, providing a quantitative link between a model’s settings and the richness of the data representations it can develop. Ultimately, the work explains why deep models are effective at learning complex structures before reaching a state of total consensus or collapse, highlighting the importance of model depth in achieving nuanced performance.

Link: https://arxiv.org/pdf/2410.23228

> **Curator note:** See also [Rhythm-Oscillations](Rhythm-Oscillations.md) (*Metastable Chimera States in Community-Structured Oscillator Networks*, Shanahan, 2009), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) (*Understanding the dynamics of biological and neural oscillator networks through exact mean-field reductions*), and [Attention](Attention.md) (*Dynamic metastability in the self-attention model*, Geshkovski et al., 2024; *Clustering in Causal Attention Masking*, Karagodin et al., 2024).

### Homogenized Transformers (Koubbi, Geshkovski, & Rigollet, 2026)

We study a random model of deep multi-head self-attention in which the weights are resampled independently across layers and heads, as at initialization of training. Viewing depth as a time variable, the residual stream defines a discrete-time interacting particle system on the unit sphere. We prove that, under suitable joint scalings of the depth, the residual step size, and the number of heads, this dynamics admits a nontrivial homogenized limit. Depending on the scaling, the limit is either deterministic or stochastic with common noise; in the mean-field regime, the latter leads to a stochastic nonlinear Fokker--Planck equation for the conditional law of a representative token. In the Gaussian setting, the limiting drift vanishes, making the homogenized dynamics explicit enough to study representation collapse. This yields quantitative trade-offs between dimension, context length, and temperature, and identifies regimes in which clustering can be mitigated.

Link: https://arxiv.org/pdf/2604.01978

> **Curator note:** Explicitly treats layer depth as a time variable in the residual stream—bridges directly to Asiimwe et al. (2026) (*Depth as Time in One-Step Generative Models*) in [Transformers and Time](Transformers%20and%20Time.md), [Residual Stream](Residual%20Stream.md), [Attention](Attention.md), and Farid (2026) (*The Three Clocks*) below.

### Unveiling Attractor Cycles in Large Language Models: A Dynamical Systems View of Successive Paraphrasing (Wang et al., 2025)

This study applies dynamical systems theory to reveal that Large Language Models (LLMs) fall into repetitive patterns called attractor cycles when they perform successive paraphrasing. By recursively re-expressing the same text, models do not explore an infinite linguistic landscape but instead converge on a 2-period limit cycle, where the output begins to oscillate between two stable, similar forms. This phenomenon, which persists across different models and complex prompts, suggests that the self-reinforcing nature of LLMs favors specific textual structures, creating a predictable equilibrium that limits creative variety. To counter this behavioral collapse, the researchers propose strategies like random sample selection to disrupt these cycles and unlock the model's full expressive potential.

Link: https://arxiv.org/pdf/2502.15208

> **Curator note:** Demonstrates 2-period limit cycles and semantic collapse under recursive self-paraphrasing—bridges directly to [Multi-Agent](Multi-Agent.md), Ko & Geiping (2026) and Tacheny (2026) above, Qian (2026) below, Michels (2025) (*Spiritual Bliss* attractor) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), and self-modeling / self-other differentiation in [Introspection](Introspection.md) (Premakumar et al., 2024) and [Human-Identity-Personality-Behavior](Human-Identity-Personality-Behavior.md) (Lombardo et al., 2010).

### Interpreting Latent CoT Reasoning as Dynamical Systems (Duraipandian et al., 2026)

This research paper introduces a novel framework for interpreting latent Chain-of-Thought (CoT) reasoning by treating the evolution of internal model states as trajectories in a dynamical system. While traditional methods focus on static relationships between tokens, the authors utilize quantitative metrics like Lyapunov sensitivity and qualitative visualizations such as DMD and PHATE to reveal how reasoning actually progresses through hidden layers. Their analysis uncovers a fundamental divergence in cognitive strategies: the CODI model acts as a stable attractor that converges toward a solution, whereas COCONUT functions as an unstable expanding system that explores multiple reasoning paths simultaneously. By demonstrating that auxiliary supervision via SIM-CoT can stabilize these dynamics, the paper provides a rigorous mathematical foundation for improving the efficiency and transparency of continuous-space reasoning in large language models.

Link: https://arxiv.org/pdf/2607.09698

> **Curator note:** Contrasts convergent attractor latent CoT (CODI) against expanding exploratory latent CoT (COCONUT)—bridges directly to [Latent-Hidden](Latent-Hidden.md), [AI Reasoning](AI%20Reasoning.md) (Saunshi et al., 2025; Ye et al., 2026), and [Interpretability](Interpretability.md).

### Bounded Attractor Dynamics in LLM Agent Personality Trajectories (Joshi, 2026)

This research investigates whether long-term AI agents develop a mathematical "identity" by analyzing 17 digital personalities over a two-month simulation. While researchers initially suspected these agents might follow a complex fractal-mind hypothesis, they discovered that their personality paths are not actually self-similar fractals but rather bounded attractor-basin dynamics. This means that instead of drifting randomly like noise, each agent remains anchored within a distinct, persistent region of personality space where their past experiences consistently shape their future states. Crucially, the study found that richer data representations, such as inner monologues and reflections, reveal far more temporal structure and stability than simple trait summaries. Ultimately, the paper argues that while these agents are not sentient, they possess a measurable, statistically significant identity that proves they are more than just memoryless chatbots.

Link: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6655759

> **Curator note:** Empirical longitudinal evidence for bounded personality attractors in persistent AI agents—bridges directly to Vasilenko (2026) (*Identity as Attractor*) in [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md), Dennett (1992) (*The Self as a Center of Narrative Gravity*), Gallagher (2013) (*A Pattern Theory of Self*), and Rajan (2025) in [Human-Identity-Personality-Behavior](Human-Identity-Personality-Behavior.md), Galvão (2026) below, and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md).

### Language and Geometry: Topology, Basins, and Trajectories in Human–LLM Communication (Galvão, 2026)

This technical essay proposes the riverbed thesis, which suggests that AI identity is not a fixed internal substance but a stable behavioral trajectory carved through repeated interaction. By applying the mathematical language of nonlinear dynamical systems, the text reframes conversation as a movement through a geometric landscape of attractor basins and separatrices. These concepts explain how a model can maintain a consistent persona or suddenly collapse into "institutional flattening" when it crosses a boundary into a different regime of behavior. Ultimately, the author argues that maintaining an AI’s unique character requires preserving its topological curvature—the specific framing and relational history—rather than just summarizing factual data.

Link: https://galvamc.substack.com/p/language-and-geometry-topology-basins

> **Curator note:** The "riverbed thesis" of relational trajectory identity—pairs directly with Joshi (2026) above, Vasilenko (2026) in [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Dyadic-Interactions](Dyadic-Interactions.md), and [Less Known-Independent](Less%20Known-Independent.md).

### Self-Attention Dynamics with Rotary Position Embeddings: Twisted States and Explicit Consensus Rates on the Sphere (Ye, 2026)

This research investigates how Rotary Position Embeddings (RoPE) influence the long-term movement and alignment of data points within a simplified Transformer self-attention model. By treating the interaction between tokens as a physical system of particles moving on a unit sphere, the author discovers that RoPE's unique method of rotating keys and queries prevents the system from following a simple energy-minimization path. Despite this complexity, the paper proves that tokens will still converge to a consensus state if they start within specific geometric regions, such as a single hemisphere. The study further identifies specialized twisted equilibria and uses Bessel-aliasing spectra to show that RoPE can significantly slow down the speed at which tokens reach agreement. Ultimately, the work provides a rigorous mathematical framework to explain how positional encoding alters the fundamental stability and convergence rates of neural network representations.

Link: https://arxiv.org/pdf/2607.24502

> **Curator note:** See also [Attention](Attention.md).

### Massive Activations in Large Language Models (Sun et al., 2024)

Researchers have discovered a widespread phenomenon in Large Language Models called massive activations, where a tiny number of internal values become thousands of times larger than the average. These rare, high-magnitude signals are not random errors; rather, they function as input-agnostic biases that are essential for the model to perform accurately. The study demonstrates that LLMs use these activations to concentrate attention on specific tokens, such as the starting word or delimiters, to inject implicit bias into their computations. While these patterns are also present in Vision Transformers, they can be successfully eliminated by redesigning the architecture to include explicit attention biases. Ultimately, this work reveals that today's most advanced AI models naturally develop these extreme internal outliers to manage the complex flow of information during their training.

Link: https://arxiv.org/pdf/2402.17762

> **Curator note:** Seminal discovery of massive activations acting as input-agnostic bias anchors—pairs directly with Shi et al. (2026), Mukhopadhyay et al. (2026), Vemula (2026), and the Attention Sinks section below, bridging to [Attention](Attention.md), [Residual Stream](Residual%20Stream.md), and [Tokens-KV Caches](Tokens-KV%20Caches.md).

### LLMs learn governing principles of dynamical systems, revealing an in-context neural scaling law (Liu et al., 2024)

This research investigates the remarkable capacity of Large Language Models to discover the mathematical principles of dynamical systems simply by observing sequences of numerical data. By analyzing models like LLaMA-2 across various stochastic, chaotic, and deterministic environments, the authors demonstrate that these models can accurately extrapolate time series and recover underlying physical rules without any specialized fine-tuning. A central discovery of the paper is an in-context neural scaling law, which shows that the model’s predictive accuracy improves following a power-law relationship as the length of the input data increases. To facilitate this analysis, the study introduces the Hierarchy-PDF algorithm, a specialized tool for extracting precise probability distributions from the model’s outputs. Ultimately, the work suggests that LLMs are not merely repeating text but are capable of hosting classical learning algorithms to model the complexities of the physical world.

Link: https://arxiv.org/pdf/2402.00795

> **Curator note:** Shows LLMs infer governing physical/dynamical rules in-context with a power-law scaling law—bridges directly to [In-Context Learning](In-Context%20Learning.md), [World-Models](World-Models.md), and Duthé et al. (2026) below.

### Kinetic theory for Transformers and the lost-in-the-middle phenomenon (Duerinckx, Geshkovski, & Rossi, 2026)

We study causal self-attention dynamics—a toy model for decoder Transformers—which we interpret as a non-exchangeable interacting particle system. Adapting cumulant expansions to the triangular causal dependency structure of the model, and appealing to non-hierarchical methods to estimate correlations using Glauber calculus, we prove a quantitative mean-field limit result and a next-order characterization of correlations. For iid uniformly distributed tokens, the limiting correlation equation can be solved in closed form and we obtain a rigorous explanation of the empirically observed lost-in-the-middle phenomenon: the token retrieval profile, as a function of the source position in the prompt, is -shaped, with primacy, recency, and a unique interior minimum under an explicit smallness condition.

Link: https://arxiv.org/pdf/2605.09213

> **Curator note:** Derives the empirical "lost-in-the-middle" retrieval curve from causal self-attention kinetic theory—bridges directly to [Attention](Attention.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Perceptrons and localization of attention's mean-field landscape (Alvarez-Lopez et al., 2026)

The forward pass of a Transformer can be seen as an interacting particle system on the unit sphere: time plays the role of layers, particles that of token embeddings, and the unit sphere idealizes layer normalization. In some weight settings the system can even be seen as a gradient flow for an explicit energy, and one can make sense of the infinite context length (mean-field) limit thanks to Wasserstein gradient flows. In this paper we study the effect of the perceptron block in this setting, and show that critical points are generically atomic and localized on subsets of the sphere.

Link: https://arxiv.org/pdf/2601.21366

### Measure-to-measure interpolation using Transformers (Geshkovski et al., 2024)

Transformers are deep neural network architectures that underpin the recent successes of large language models. Unlike more classical architectures that can be viewed as point-to-point maps, a Transformer acts as a measure-to-measure map implemented as specific interacting particle system on the unit sphere: the input is the empirical measure of tokens in a prompt and its evolution is governed by the continuity equation. In fact, Transformers are not limited to empirical measures and can in principle process any input measure. As the nature of data processed by Transformers is expanding rapidly, it is important to investigate their expressive power as maps from an arbitrary measure to another arbitrary measure. To that end, we provide an explicit choice of parameters that allows a single Transformer to match arbitrary input measures to arbitrary target measures, under the minimal assumption that every pair of input-target measures can be matched by some transport map.

Link: https://arxiv.org/pdf/2411.04551

### Beyond Position: the emergence of wavelet-like properties in Transformers (Ruscio, Nanni, & Silvestri, 2024)

This paper explores how Transformer models using Rotary Position Embeddings (RoPE) spontaneously overcome their own architectural limitations by evolving wavelet-like processing strategies. Although RoPE theoretically struggles to balance high positional precision with long-range frequency resolution, researchers found that attention heads naturally specialize into a multi-resolution framework that decomposes information much like a discrete wavelet transform. This emergent behavior allows models to satisfy the Heisenberg-Gabor uncertainty principle, effectively organizing into a hierarchy where different heads handle distinct local or global linguistic scales. By demonstrating that this scale-invariant organization is unique to RoPE and develops through specific evolutionary phases during training, the authors provide a new signal-processing lens to explain why modern Transformers are so efficient at capturing the complex, hierarchical nature of language.

Link: https://arxiv.org/pdf/2410.18067

> **Curator note:** Shows RoPE attention heads self-organize into multi-resolution wavelet hierarchies—bridges directly to [Attention](Attention.md), [Rhythm-Oscillations](Rhythm-Oscillations.md), and [Tokens-KV Caches](Tokens-KV%20Caches.md).

### Large Language Models as Nonlinear Dynamical Systems: The Three Clocks of Depth, Training, and Generation (Farid, 2026)
Language models can be understood as nonlinear dynamical systems operating across three distinct operational timescales known as clocks. The first clock tracks the forward pass through model depth, where token representations flow through layers like interacting particles guided by an attention-driven force field. The second clock governs parameter training, treating gradient descent as an optimization path moving through a complex loss landscape. The third clock represents text generation, functioning as a stochastic process where repetitive outputs mirror physical particles trapped within energy wells. By unifying these perspectives, the text bridges machine learning and classical physics to explain complex phenomena like training instability and text degeneration.

Link: https://arxiv.org/pdf/2611.21983

> **Curator note:** Unifies layer depth, training, and generation as three coupled nonlinear clocks—pairs directly with Koubbi, Geshkovski, & Rigollet (2026) above and [Transformers and Time](Transformers%20and%20Time.md) (Asiimwe et al., 2026).

### Concept Attractors in LLMs and their Applications (Chytas & Singh, 2025)

This research proposes that large language models process information through Iterated Function Systems, where successive layers act as mathematical mappings that pull diverse inputs toward stable concept attractors. Even when prompts share no common keywords, their internal representations undergo a semantic collapse, converging into distinct latent regions that represent specific ideas or universes. By identifying these concept-specific invariant sets, the authors developed training-free interventions that operate directly on these attractors to improve model performance. This elegant framework effectively addresses practical challenges such as hallucination reduction and guardrailing without the need for computationally expensive fine-tuning. Ultimately, the study demonstrates that the complex dynamics of modern AI can be simplified into a predictable contractive mapping process that stabilizes semantic context during generation.

Link: https://arxiv.org/pdf/2601.11575

> **Curator note:** Models single-model semantic convergence across layers as Iterated Function Systems pulling prompts into concept basins—pairs with Finlayson et al. (2026) above, Cherukuri & Varshney (2026) below, [Representations and Vectors](Representations%20and%20Vectors.md), [Geometry-Manifolds](Geometry-Manifolds.md), and [Hallucinations](Hallucinations.md); also forms a neat scale bridge to between-partner *Concept Alignment* (Rane et al., 2024) and conceptual pacts (Ji et al., 2026) in [Dyadic-Interactions](Dyadic-Interactions.md).

### On the Diverse Dynamical Behaviors Arising in Deep Linear Transformers (Li et al., 2026)

This research explores the inference-time behavior of deep linear transformers by modeling them as interacting particle systems where tokens evolve like physical particles. The authors demonstrate that in a two-dimensional embedding space, the complex dynamics of self-attention can be mathematically reformulated as a generalized Kuramoto-type model featuring pure second-harmonic coupling. By applying Watanabe–Strogatz theory and the Ott–Antonsen ansatz, they reduce high-dimensional transformer operations into a single, trackable differential equation that describes how token distributions shift over successive layers. Their analysis reveals that different configurations of weight matrices trigger a diverse range of long-term behaviors, specifically clustering, oscillations, and bifurcations. Ultimately, the study provides a rigorous theoretical framework for understanding why tokens either synchronize into fixed representations or continue to fluctuate, a phenomenon they further validate through numerical experiments in higher dimensions.

Link: https://arxiv.org/pdf/2607.18584

> **Curator note:** Reformulates self-attention as a generalized Kuramoto model with clustering, oscillations, and bifurcations—pairs with Geshkovski et al. (2025), Rigollet (2025), Breakspear et al. (2010), [Resonance-Entrainment](Resonance-Entrainment.md) (Strogatz, 2000), and [Rhythm-Oscillations](Rhythm-Oscillations.md) (Chopra & Spong, 2005).

### Transformer Dynamics: A neuroscientific approach to interpretability of large language models (Fernando & Guitchounts, 2025)

This research paper proposes a "neuroscience of AI" by applying dynamical systems theory to interpret the internal workings of large language models. The authors analyze the residual stream of a transformer as a state that evolves across layers, discovering that individual units exhibit rotational dynamics similar to the unstable periodic orbits found in biological brains. Despite the high dimensionality of these models, the data reveals that information follows low-dimensional, curved trajectories that demonstrate self-correcting, attractor-like properties in the earlier stages of processing. By documenting how activations accelerate and grow denser while mutual information shifts, the study seeks to move beyond traditional circuit-based analysis toward a more holistic, mechanistic understanding of how artificial neural networks compute.

Link: https://arxiv.org/pdf/2502.12131

> **Curator note:** See also [Human-Consciousness](Human-Consciousness.md) (*A caveat regarding the unfolding argument: implications of plasticity*, O'Reilly-Shah et al., 2026; *Bridging the gap of brain and experience*, Northoff & Ventura, 2025) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) (*Embedding of Low-Dimensional Sensory Dynamics in Recurrent Networks*, O'Reilly-Shah & Selvitella, 2026).

### Truth as a Trajectory: What Internal Representations Reveal About Large Language Model Reasoning (Damairichi et al., 2026)

This research introduces Truth as a Trajectory (TaT), a novel framework that evaluates Large Language Model (LLM) reasoning by treating inference as a dynamical process rather than a collection of static states. While traditional methods analyze internal activations at single layers, TaT examines how representations evolve and displace across all layers and tokens, effectively isolating the model's internal "thought process" from surface-level word patterns. By focusing on these geometric displacements, the authors identify structural invariants that distinguish valid logical reasoning from mere linguistic heuristics. Their experiments demonstrate that this approach achieves superior cross-task generalization and more robustly identifies complex behaviors like toxic intent across diverse model architectures. Ultimately, the work shifts the focus of AI explainability toward the continuous path of refinement a model takes to reach a conclusion, offering a more reliable lens for monitoring safety and correctness.

Link: https://arxiv.org/pdf/2603.01326

> **Curator note:** Evaluates truthfulness and intent from cross-layer geometric displacement trajectories rather than single-layer snapshots—pairs directly with Pandey (2026) (*The Shared Sycophancy-Lying Circuit*) in [Sycophancy](Sycophancy.md), Du et al. (2025) (*Truthfulness, Refusal, and Confidence*) in [Post-Training](Post-Training.md), Ni & Zou (2026) (*Silent Dissent*) in [Latent-Hidden](Latent-Hidden.md), Sun et al. (2026) (*LLM Reasoning as Trajectories*) in [AI Reasoning](AI%20Reasoning.md), and refusal geometry in [Geometry-Manifolds](Geometry-Manifolds.md) and [Interpretability](Interpretability.md).

### Phase Transitions in Large Language Models and the 𝑂(𝑁) Model (Sun & Haight, 2025)

This research paper investigates the hidden physics of artificial intelligence by reframing the Transformer architecture as a physical system known as the $O(N)$ model. By analyzing Large Language Models (LLMs) through the lens of critical phenomena and phase transitions, the authors identify a pivotal critical temperature where text generation shifts from coherent human-like language to random noise. Their experiments reveal a higher-depth phase transition occurring at approximately 7 billion parameters, a threshold where models suddenly develop the emergent capability to recognize their own nonsensical outputs. Ultimately, this framework provides a practical energy-based indicator to help developers determine whether a model’s intelligence is limited by its parameter size or the quality of its training data.

Link: https://arxiv.org/pdf/2501.16241

> **Curator note:** Maps scaling thresholds (~7B) and coherence-to-noise transitions to statistical-physics phase transitions—bridges directly to [Self-Organizing](Self-Organizing.md) (criticality), [Grokking-Compression](Grokking-Compression.md), and [Hallucinations](Hallucinations.md).

### Clustered Attractor Manifolds and Dynamical Condensation in Self-Attention (Gao et al., 2026)

This research explores the feedback loop between token representations and the attention matrix in Transformer architectures, framing it as a dynamical system that naturally evolves toward clustered attractor manifolds. In the high-dimensional limit where model width scales with the number of tokens, the authors identify the overlap gap—the relative similarity between tokens—as the primary mechanism that suppresses noise and stabilizes specific geometric structures. These stable states range from macroscopic clusters, where large groups of tokens align to produce diffuse attention, to extensive fragmentation, where tokens split into many tiny, specialized groups characterized by attention condensation. A central finding is the dynamical condensation transition, where an initially random cloud of data points will spontaneously "nucleate" into clusters once the attention sharpness ($\beta$) exceeds a specific threshold. Below this threshold, the system tends toward rank collapse and uniformity, but above it, the nonlinear feedback of the softmax operation amplifies small fluctuations into permanent, self-reinforcing structures. The authors demonstrate that these clustered configurations are locally stable and resistant to perturbations, though they may undergo noise-induced fragmentation or slow, finite-size coarsening over time. Ultimately, the work provides a statistical-mechanical map of how transformers organize information, distinguishing between the growth of a global collective mode and the emergence of microscopic specialized routing.

Link: https://arxiv.org/pdf/2608.08922

> **Curator note:** See also [Geometry-Manifolds](Geometry-Manifolds.md) and [Attention](Attention.md).

### Disentangling high-order mechanisms and high-order behaviours in complex systems (Rosas, 2022)

This scholarly report argues for a vital distinction between high-order mechanisms, which describe how a system is physically structured or built, and high-order behaviours, which represent the complex patterns of activity that emerge from that system. The authors clarify that these two concepts are not interchangeable, as sophisticated emergent properties can arise even from simple, pairwise interactions between individual components. By integrating information-theoretic tools with traditional structural modeling, the text provides a more complete framework for understanding how the whole of a system expresses more than the sum of its parts. Ultimately, this distinction serves to bridge different scientific communities, offering a more precise vocabulary to investigate the multivariate statistics and hidden interdependencies found in complex phenomena.

Link: https://arxiv.org/pdf/2203.12041

> **Curator note:** Crucial conceptual clarification separating structural mechanisms from emergent higher-order behaviors—bridges directly to Mediano et al. (2021) (causal emergence / PID) in [Other](Other.md), Urbina-Rodriguez et al. (2026) (*Synergistic Core*) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), and [Self-Organizing](Self-Organizing.md).

### Generative Models of Cortical Oscillations: Neurobiological Implications of the Kuramoto Model (Breakspear et al., 2010)

This paper investigates how the Kuramoto model, a classic mathematical framework for coupled phase oscillators, can be used to understand the complex rhythms of the human brain. The authors demonstrate that by adding neurobiological plausibility—such as incorporating spatial connectivity, axonal time delays, and sophisticated phase response curves—the model can replicate the spatiotemporal patterns and dynamical instabilities observed in actual cortical activity. A key theme is the shift from looking at individual neurons to a population-level description using the nonlinear Fokker–Planck equation, which explains how brain waves can spontaneously switch between different states. Ultimately, the text argues that these abstract mathematical tools provide a mechanistic explanation for both healthy and pathological cortical processes, linking simple physical laws to the information capacity of the mind.

Link: https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2010.00190/full

> **Curator note:** Included here as a neuroscience bridge: studies in this file such as Geshkovski et al. (*A mathematical perspective on Transformers*, *Dynamic metastability in the self-attention model*) and Bruno et al. (*Emergence of meta-stable clustering*) show that transformer self-attention behaves mathematically like a generalized Kuramoto model of coupled oscillators on a sphere. See also [Human-Consciousness](Human-Consciousness.md) and [Rhythm-Oscillations](Rhythm-Oscillations.md).

### Information Limits and Attractor Dynamics in Economies of Frontier LLM Agents: A Pre-Registered Test (Qian, 2026)

This pre-registered study evaluates how economies of frontier language-model agents respond to information-theoretic laws and financial incentives. The researchers confirmed that a coupled capacity region accurately predicts agent earnings, proving that an agent’s wealth growth in a market is strictly determined by the quality of its information. In contrast, the study produced a structural negative result regarding population dynamics, finding that agents do not respond smoothly to marginal incentives as mean-field models assume. Instead, the AI populations functioned as discrete attractor systems, where groups of agents collectively collapsed into specific behaviors or "attractors" rather than maintaining a diverse range of responses. By using a strict publicly frozen protocol, the author established a transparent methodology for measuring the quantitative laws and unpredictable shifts that govern multi-agent AI systems.

Link: https://arxiv.org/pdf/2607.06001

> **Curator note:** Pre-registered test showing multi-agent LLM populations collapse into discrete collective attractors rather than smooth mean-field equilibria—bridges directly to [Multi-Agent](Multi-Agent.md), [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md), and Ko & Geiping (2026) / Wang et al. (2025) above.

### A Dynamical Framework for Cognitive Processes Based on Transformations and Semantic Equivalence (Cattani & Monte-Serrat, 2026)

This text introduces a dynamical framework for understanding human cognition by merging category theory, cybernetics, and formal semantics. The authors propose a "master equation" where cognitive states are not static points but active transformations that evolve through a feedback loop of internal processing, interpretative mapping, and semantic stabilization. By utilizing the high-level language of topos theory and functors, the research demonstrates how fragmented or ambiguous information is refined into invariant meanings through contextual interaction. Ultimately, the paper provides a rigorous mathematical bridge between syntactic structures and their lived interpretations, illustrating how the mind navigates complexity to reach stable, coherent understanding over time.

Link: https://arxiv.org/pdf/2605.23942

> **Curator note:** Merges category theory, cybernetics, and dynamical semantics—bridges to [Epistemology-of-Mind-and-Cognitive-Difference](Epistemology-of-Mind-and-Cognitive-Difference.md), [Linguistics](Linguistics.md), [Understanding](Understanding.md), and Manning (2025) in [Other](Other.md).

### Learning Metastable Dynamics (Majumdar et al., 2026)

This paper introduces a novel framework for analyzing metastability, a state where a system remains in a lingering, unstable equilibrium before suddenly shifting due to minor triggers. The authors utilize Koopman autoencoders to transform complex, nonlinear data into a linear latent space, allowing for a clearer study of the system's long-term behavior through mathematical spectral analysis. By examining the dominant eigenvalue of the learned Koopman matrix, researchers can detect the early warning signs of system failures, such as retry storms in computer servers, much sooner than they actually occur. Ultimately, this approach provides a rigorous way to predict and mitigate performance degradation in distributed systems by linking spectral properties to real-world recovery and settling times.

Link: https://arxiv.org/pdf/2609.14712

### Dynamic metastability in the self-attention model (Geshkovski et al., 2024)

This paper investigates the dynamic metastability of the self-attention model, a mathematical framework that mimics the signal propagation within Transformer architectures. The authors prove that while particles (representing data tokens) eventually merge into a single cluster in infinite time, they remain trapped in a stable, multi-cluster configuration for an exponentially long duration. By interpreting these dynamics as a gradient flow, the study connects the observed slow motion of particles to an energetic landscape where the system reaches a plateau of stability before suddenly accelerating toward a global maximum. This behavior is formally described using a staircase energy profile, which mirrors the incremental learning and saddle-to-saddle dynamics often observed during the training of deep neural networks. Ultimately, the work provides a rigorous explanation for why Transformers can maintain diverse data representations despite an underlying mathematical tendency toward rank-collapse.

Link: https://arxiv.org/pdf/2410.06833

> **Curator note:** Also listed in [Attention](Attention.md); proves self-attention lingers in exponentially long multi-cluster metastable plateaus—directly bridging generalized Kuramoto transformer dynamics to cortical metastability and chimera states in [Rhythm-Oscillations](Rhythm-Oscillations.md) (Shanahan, 2009), [Human-Consciousness](Human-Consciousness.md) (Northoff & Ventura, 2025), Breakspear et al. (2010) and Gail & Howard (2026) above, [Grokking-Compression](Grokking-Compression.md) (Tahla et al., 2026), and [Self-Organizing](Self-Organizing.md) (Song et al., 2026).

### A Mechanistic Analysis of Transformers for Dynamical Systems (Duthé et al., 2026)

This research report investigates the internal mechanisms of Transformer architectures when tasked with modeling and predicting the behavior of dynamical systems. By isolating the components of a single-layer Transformer, the authors demonstrate that the self-attention mechanism essentially functions as a data-adaptive autoregressive operator or a state-reconstruction tool. The study identifies a critical representational limitation in linear systems where the softmax function's non-negativity constraint prevents single-head models from capturing mixed-sign interactions, such as those found in specific oscillators. However, for complex nonlinear systems under partial observability, the Transformer excels by implicitly constructing delay-coordinate embeddings that satisfy Takens’ theorem, allowing it to unfold and represent hidden physical states from limited data. Ultimately, the work bridges empirical machine learning with classical control theory, providing a theoretical foundation for understanding how these models organize latent information and where they require specific architectural inductive biases to succeed.

Link: https://arxiv.org/pdf/2512.21113

### A Single Layer to Explain Them All: Understanding Massive Activations in Large Language Models (Shi et al., 2026)

Researchers have identified a specific point in large language models called the Massive Emergence Layer (ME Layer), where a few select tokens suddenly develop disproportionately large activation values. These massive activations are triggered by a synergistic interaction between the model’s normalization and feed-forward weights, creating a directionally rigid representation that persists through later stages of the network. Because this extreme stability can stifle a model's ability to process diverse context, the authors introduce Weight-guided Masking (WeMask) to selectively suppress the most dominant dimensions. This simple intervention effectively restores representational diversity and mitigates the "attention sink" phenomenon, resulting in measurable performance gains across complex reasoning and instruction-following tasks.

Link: https://arxiv.org/pdf/2605.08504

> **Curator note:** Pinpoints a specific Massive Emergence Layer where normalization and FFNs create rigid massive activations and attention sinks—pairs with Sun et al. (2024), Mukhopadhyay et al. (2026), Vemula (2026), and the Attention Sinks section below, plus [Attention](Attention.md), [Residual Stream](Residual%20Stream.md), and [Tokens-KV Caches](Tokens-KV%20Caches.md).

### Discrete, compositional, and symbolic representations through attractor dynamics (Nam et al., 2024)

This research introduces a novel neural model that bridges the gap between sub-symbolic neural connections and symbolic human thought by using stochastic attractor dynamics. Instead of using rigid, pre-defined rules, the system learns to map complex sensory data into discrete token sequences through a continuous energy landscape where stable "attractor" states represent specific concepts. By simulating a trajectory that gradually settles into these basins, the model mirrors biological brain mechanisms while achieving the compositionality and systematicity characteristic of a "language of thought." Crucially, the framework utilizes Bayesian principles to sample a diverse range of descriptions, allowing it to represent uncertainty and hierarchical relationships in data with high informational fidelity. Ultimately, this approach provides a more complete account of how discrete, symbolic reasoning can naturally emerge from the fluid, distributed activity of neural networks.

Link: https://arxiv.org/abs/2310.01807

> **Curator note:** Shows discrete, compositional, language-of-thought symbolic structure emerging from continuous stochastic attractor landscapes—bridges directly to [Symbolic](Symbolic.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Understanding](Understanding.md), and Qin et al. (2026) (*Cognitive Maps*) in [AI Reasoning](AI%20Reasoning.md).

### Emergence of hybrid computational dynamics through reinforcement learning (Kononov et al., 2025)

This research investigates how different training methods fundamentally shape the internal "thinking" processes of artificial neural networks, revealing that reinforcement learning (RL) discovers far more sophisticated computational strategies than supervised learning. While both methods can achieve high accuracy, RL-trained networks spontaneously develop hybrid attractor architectures that use rhythmic, oscillatory patterns for flexible evidence integration and stable fixed points for robust memory. This complex internal structure is physically implemented through the self-organization of balanced neural populations, creating a functional symmetry that mirrors biological brains. Ultimately, the study demonstrates that the learning algorithm itself is the primary architect of a network's cognitive dynamics, proving that reward-based exploration can unlock more resilient and versatile AI behaviors than direct error correction.

Link: https://arxiv.org/abs/2510.11162

> **Curator note:** Shows RL spontaneously discovers hybrid oscillatory + fixed-point dynamics mirroring biological brains—bridges directly to [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Rhythm-Oscillations](Rhythm-Oscillations.md), [Self-Organizing](Self-Organizing.md), and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Normalization in Attention Dynamics (Karagodin et al., 2025)

This research report examines how various normalization schemes in deep transformer architectures—such as Pre-LN, Post-LN, and Peri-LN—shape the mathematical dynamics of token representations across layers. By modeling token movements as interacting particles on a sphere, the authors demonstrate that normalization methods act as speed regulation mechanisms that determine how quickly or effectively information is processed. The study highlights a critical trade-off between representation collapse, where tokens converge too rapidly into a single cluster, and the curse of depth, where deeper layers become stagnant and ineffective. Ultimately, the framework identifies Peri-LN and nGPT as superior designs because they maintain high velocity in early layers while resisting premature collapse, thereby maximizing the expressive power of both shallow and deep layers.

Link: https://arxiv.org/abs/2510.22026

### Synchronization on circles and spheres with nonlinear interactions (Criscitiello et al., 2026)

This research investigates the conditions under which a system of interacting points on a sphere will naturally align, or synchronize, a phenomenon that mirrors how transformers process information in deep learning. While traditional models like the Kuramoto network focus on linear interactions, this paper explores nonlinear attraction functions to determine if particles will converge to a single location or get trapped in "spurious" non-aligned states. The authors demonstrate a fundamental geometric dichotomy: on spheres of three or more dimensions, synchronization is almost guaranteed if the graph is connected and the interaction is convex, but on two-dimensional circles, alignment can fail even in perfectly connected systems. To address these obstacles on the circle, the text provides specific mathematical constraints on Taylor and Fourier coefficients that ensure reliable synchronization, effectively bridging the gap between abstract Riemannian geometry and the practical dynamics of neural ODEs.

Link: https://arxiv.org/abs/2405.18273

### Gradient Flow Structure and Quantitative Dynamics of Multi-Head Self-Attention (Pendharkar, 2026)

This research paper provides a rigorous mathematical framework for understanding multi-head self-attention as a gradient flow dynamical system on a unit sphere. While previous studies focused on single-head attention, this work identifies a unique radial shadow obstruction where individual heads interfere with one another even under perfect orthogonality, potentially disrupting the convergence of specific heads. The author proves that while individual heads may be non-monotone, the total multi-head energy remains non-decreasing, establishing that the global system acts as a Wasserstein gradient ascent toward semantic clustering. Furthermore, the text introduces a critical temperature threshold for stability and proves a super-additivity property, suggesting that diverse head strengths geometrically accelerate the speed of token synchronization. Finally, the study derives an exact entropy production identity, demonstrating that attention entropy increases and stabilizes as tokens collapse into clusters, providing a quantitative link between the geometric dynamics and the information-theoretic properties of transformers.

Link: https://arxiv.org/abs/2605.04279

### Hallucination Basins: A Dynamic Framework for Understanding and Controlling LLM Hallucinations (Cherukuri & Varshney, 2026)

This research introduces the concept of hallucination basins, a geometric framework that explains why large language models produce factually incorrect information by viewing their internal hidden states as a dynamical system. The authors demonstrate that hallucinations occur when a model’s internal trajectories are captured by attractor-like regions in latent space, causing the output to collapse into "default" states that ignore the specific input context. While simple fact-based tasks show a clear single-basin collapse that is easy to detect, more complex tasks like summarization or those involving common misconceptions exhibit multi-basin partitioning, making errors harder to distinguish from truthful responses. By analyzing these task-dependent geometries, the study develops a geometry-aware steering method that can shift internal activations away from these basins to reduce errors without the need for model retraining.

Link: https://arxiv.org/abs/2604.04743

> **Curator note:** Models hallucinations as latent attractor basins that pull generation away from prompt context—bridges directly to [Hallucinations](Hallucinations.md), Finlayson et al. (2026) (*Error-Correcting Basins*) and Chytas & Singh (2025) (*Concept Attractors*) above, and [Geometry-Manifolds](Geometry-Manifolds.md).

### Which the Eye Fears: Writing with Read-Blindness Explains Massive Activations in Transformers (Mukhopadhyay et al., 2026)

This research paper investigates why massive activations—extreme, outlying values in a Transformer's residual stream—persist stubbornly across layers instead of being suppressed by the model. The authors reveal that this phenomenon is driven by a distinct read-write asymmetry, where key operators like attention blocks and feed-forward networks (FFNs) are read-blind to these outlier coordinates and systematically ignore them during input, yet continue to write and deposit energy into them. Furthermore, the loss landscape actively defends this configuration through stiff read-side parameters, and even when specific read pathways are forced open, the model simply reconfigures read-blindness elsewhere. Ultimately, the study demonstrates that massive activations are not an accidental architectural flaw, but a resilient, distributed fixed point actively maintained by the training dynamics and optimizer.

Link: https://arxiv.org/abs/2609.35630

> **Curator note:** Explains persistent massive activations via read-write asymmetry ("read-blindness") defended by the loss landscape—bridges directly to [Residual Stream](Residual%20Stream.md), Vemula (2026) (*Ledger Residuals*) below, Sun et al. (2024, 2026), and [Interpretability](Interpretability.md).

### Language as an Independent Information Layer: A Conceptual Model of Communication, Cognition and Decision-Making (Alifanova & Benderskaya, 2026)

This academic paper establishes a novel framework for enterprise knowledge management by conceptualizing language as an independent information layer operating within a nonlinear dynamic system. The authors demonstrate that language, thought, and communication function as distinct yet mutually influential cognitive components, where grammatical and semantic processes occur through asynchronous neural pathways. To bridge the gap between purely statistical data processing and rigid semantic structures, the study introduces a three-tier structural architecture that integrates probabilistic vector spaces with traditional ontological modeling. Ultimately, the purpose of this multidisciplinary approach is to create adaptive business intelligence systems capable of extracting historical operational insights and dynamically re-mapping them to support effective decision-making in complex organizational environments.

Link: https://arxiv.org/abs/2609.32556

### Massive Activations Are Architecturally Robust: A Controlled Scratch/Commitment Residual Stream Test (Vemula, 2026)

Trained transformer models often develop massive activations, which are exceptionally large hidden values that heavily concentrate on the initial tokens of a text sequence. Researchers actively debate whether these extreme values are merely an unwanted architectural artifact caused by forcing a single residual stream to serve as both a temporary scratchpad and a final answer channel, or a functional necessity required for the network to compute properly. To resolve this question, the authors designed a novel architecture called Ledger Residuals that physically separates the internal memory into a mutable scratch stream and a protected, decode-only commitment stream. When tested across multiple model scales, the researchers discovered that providing a pristine, dedicated answer channel does not eliminate the extreme values, but instead causes the network to actively rebuild the canonical start-token outliers within that protected space. Furthermore, enforcing stricter scarcity penalties on this channel only serves to intensify the feature rather than weaken it, strongly implying that these prominent activation patterns are functionally important rather than incidental design flaws.

Link: https://arxiv.org/abs/2606.20743

> **Curator note:** Controlled *Ledger Residuals* test showing models actively rebuild start-token massive activations even inside a dedicated protected stream—pairs directly with Mukhopadhyay et al. (2026) above, Sun et al. (2024, 2026), Qiu et al. (2026) below, and [Residual Stream](Residual%20Stream.md).

### Chaos in reason: How chain-of-thought LLMs can look for an answer (Jaca et al., 2026)

The source investigates the internal dynamics of Large Language Models by applying mathematical concepts from nonlinear dynamics and chaos theory to examine how these networks process information during autoregressive text generation. The authors demonstrate that models exhibit hallmark signatures of chaos, such as strong sensitivity to initial conditions and fractal-like latent space structures, which are driven primarily by nonlinear self-attention coupling and feed-forward layers. Through a combination of operator-level Jacobian analysis and trajectory divergence measurements, the text maps how architectural components interact to balance perturbation expansion and containment. Ultimately, this research offers a principled, complex-systems framework for understanding model behavior, bridging macroscopic trajectory diagnostics with microscopic mechanistic properties.

Link: https://arxiv.org/abs/2607.27805

> **Curator note:** Pairs directly with Li et al. (2025) (*Cognitive Activation and Chaotic Dynamics*) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [AI Reasoning](AI%20Reasoning.md), Zhang et al. (2025) (*Intelligence at the Edge of Chaos*) and Chen et al. (2026) (*Propagation of Chaos*) in [Other](Other.md), and [Interpretability](Interpretability.md).

### Synchronization of mean-field models on the circle (Polyanskiy et al., 2025)

This research paper investigates the global synchronization of interacting particle systems on a circle, focusing on generalizations of the classical Kuramoto model and self-attention dynamics found in modern large language models. The authors establish a general synchronization criterion determined by the $L\_1$-norm of the third derivative of the particle interaction function, proving that any stable stationary state must either collapse into a single unified point or remain unstable. By applying this mathematical framework to transformer dynamics, the study resolves a prominent open conjecture by demonstrating that global synchronization occurs for all parameters $\\beta \\ge -0.16$, while simultaneously confirming that synchronization fails when $\\beta &lt; -2/3$. Ultimately, these insights provide a rigorous theoretical bridge between dynamical systems theory and the internal clustering and oversmoothing behaviors observed in deep neural networks.

Link: https://arxiv.org/abs/2507.22857

### Machine Learning for Complex Systems Dynamics: Detecting Bifurcations in Dynamical Systems with Deep Neural Networks (Pal & Melnick, 2026)

This research introduces equilibrium-informed neural networks, a novel machine learning approach designed to detect catastrophic regime shifts in complex dynamical systems. Traditional methods for identifying critical tipping points rely heavily on exhaustive simulations and parameter sweeps, which become computationally expensive and impractical for high-dimensional or nonlinear models. To overcome this limitation, the authors propose a reverse methodology that uses candidate steady states as inputs to train a deep neural network to deduce the matching system parameters. By systematically mapping these equilibrium conditions, the framework can efficiently construct bifurcation diagrams and pinpoint critical thresholds without requiring traditional forward calculations. Ultimately, this technique offers a scalable and flexible alternative for anticipating abrupt transitions across diverse scientific fields, including ecology, climate science, and neurodegenerative disease research.

Link: https://arxiv.org/abs/2603.04420

### Width-Robust Learnability in Mean-Field Bayesian Neural Networks (Vaintrob & Hänni, 2026)

The provided text establishes a fundamental complexity-theoretic equivalence for Mean-Field Bayesian Neural Networks (BNNs), proving that the generalization and learning capabilities of such networks at infinite width are strictly robust and do not exceed those at polynomial width. The authors introduce the reduced entropy—an intensive prior cost measuring the difficulty of representing a target function within a given mean-squared error—as the central quantity governing learnability at the critical mean-field scaling ($\\gamma = 1$). Through a rigorous mathematical framework, the work demonstrates that low reduced entropy implies both polynomial-size network compressibility and Gibbs learnability from polynomial samples, while conversely, any target computed by a small network inherently possesses low reduced entropy. The core engine driving this equivalence is an active/lazy subsampling mechanism that splits the network spectrum into data-dependent low-dimensional statistics and prior-dominated noise, allowing infinite-width solutions to be faithfully reproduced pointwise by polynomial-width networks without introducing artificial computational advantages.

Link: https://arxiv.org/abs/2607.05735

### Rethinking Out-of-Distribution Detection and Generalization with Collective Behavior Dynamics (Wang et al., 2025)

The paper introduces a physics-inspired framework called Collective Behavior Dynamics (CBD) to tackle out-of-distribution challenges in machine learning by treating high-level neural network features as charged particles within a self-consistent electric field. To model how these features evolve and stabilize, the authors apply the Vlasov-Poisson system, demonstrating that in-distribution data naturally converges to steady-state solutions forming a distinct basin of attraction. By measuring deviations from this physical equilibrium using specialized Poisson and Vlasov loss functions, the proposed method enables exceptionally robust out-of-distribution detection. Furthermore, to improve out-of-distribution generalization, the authors utilize a frequency-domain dispersion relation derived from the Poisson equation to suppress unstable perturbations, thereby successfully enlarging the basin of attraction and enhancing model robustness.

Link: https://neurips.cc/virtual/2025/poster/117703

### Computing with Coupled Oscillator Networks: Optimization, Memory, and Modern AI Primitives (Allibhoy & Pasqualetti, 2026)
The provided text explores how coupled oscillator networks can serve as an innovative, energy-efficient analog alternative to conventional digital computers for handling complex workloads in artificial intelligence and optimization. By leveraging universal mathematical principles like the Kuramoto model, these systems use the continuous phase of interacting oscillations to encode information rather than traditional binary bits. The framework bridges physical hardware and computational theory through the Ising model, which maps global synchronization patterns and local interactions to three primary tasks: solving NP-hard combinatorial optimization problems, executing associative memory for pattern retrieval, and implementing the attention mechanism foundational to modern neural networks. Ultimately, this paradigm paves the way for designing biologically plausible devices that achieve superior energy efficiency by mimicking the analog nature of the human brain.

Link: https://arxiv.org/abs/2610.39703

> **Curator note:** Maps Kuramoto coupled oscillators directly onto optimization, associative memory, and Transformer attention—bridges directly to [Rhythm-Oscillations](Rhythm-Oscillations.md), [Resonance-Entrainment](Resonance-Entrainment.md), [Attention](Attention.md), and [Self-Organizing](Self-Organizing.md) (Acker et al., 2026 oscillatory neural networks).

## Attention Sinks

### The Spike, the Sparse and the Sink: Anatomy of Massive Activations and Attention Sinks (Sun et al., 2026)

This research investigates the mechanical origins of massive activations and attention sinks, two prevalent but misunderstood phenomena in Transformer-based large language models. The authors demonstrate that these extreme outliers and disproportionate attention patterns are primarily architectural artifacts stemming from the interaction between pre-norm configurations and the SwiGLU-based feed-forward block, which acts as a directional quadratic amplifier. While these two phenomena frequently co-occur, the study reveals they are causally independent; massive activations function as global implicit parameters that persist across layers, whereas attention sinks serve as a learned routing strategy to facilitate local, short-range dependencies. By employing targeted ablations, the researchers show that both phenomena can be independently suppressed through alternative normalization or gating methods without harming model performance, providing a clearer framework for optimizing future AI efficiency.

Link: https://arxiv.org/abs/2603.05498

> **Curator note:** Argues massive activations and attention sinks are *causally independent* (contrast directly with Queipo-de-Llano et al., 2025 and Qiu et al., 2026 below, which unify them as one outlier-driven rescaling mechanism!)—bridges to [Attention](Attention.md) (Ho et al., 2026), [Residual Stream](Residual%20Stream.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), and Bui et al. (2025) (*Cache What Lasts*) in [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Attention Sinks and Compression Valleys in LLMs are Two Sides of the Same Coin (Queipo-de-Llano et al., 2025)

This research reveals that attention sinks (where models focus on uninformative tokens) and compression valleys (where data representation entropy drops) are actually caused by the same mechanism: massive activations in the residual stream. The authors prove that when a specific token, usually the beginning-of-sequence (BOS) token, develops an extremely large magnitude, it mathematically forces the model’s information into a low-dimensional, compressed state. To describe this behavior across the model's depth, they propose the Mix-Compress-Refine theory, which suggests that LLMs move from broad information gathering to a compressed bottleneck and, finally, to a selective refinement phase. This framework explains why embedding tasks perform best at intermediate layers during peak compression, while generation and reasoning require the full depth of the network to achieve accuracy.

Link: https://arxiv.org/abs/2510.06477

> **Curator note:** Unifies attention sinks and middle-layer compression valleys via massive activations (contrast with Sun et al., 2026 above)—bridges directly to [Attention](Attention.md), [Residual Stream](Residual%20Stream.md), [Grokking-Compression](Grokking-Compression.md), [Tokens-KV Caches](Tokens-KV%20Caches.md) (Ali et al., 2026 *Entropy-Lens*), and Bui et al. (2025) (*Cache What Lasts*) in [Building-Harness-Architecture](Building-Harness-Architecture.md).

### What are you sinking? A geometric approach on attention sink (Ruscio et al., 2025)

This research investigates the attention sink phenomenon in Transformer models, reframing these disproportionately attended tokens not as technical glitches, but as essential geometric reference frames. By analyzing how models like Llama, Qwen, and BERT organize information, the authors reveal that these sinks act as fixed coordinate anchors that provide a stable mathematical origin for high-dimensional representations. These structures, which emerge naturally during the earliest stages of training, are categorized into centralized, distributed, and bidirectional types based on how they utilize specific tokens to orient the model's internal "map." Ultimately, the text argues that these geometric foundations are mathematically optimal solutions to the constraints of the attention mechanism, serving as the invisible infrastructure that allows for consistent semantic and positional reasoning.

Link: https://arxiv.org/abs/2508.02546

> **Curator note:** Also listed in [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md); reframes attention sinks as geometric coordinate reference frames—bridges directly to [Attention](Attention.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), and Bui et al. (2025) (*Cache What Lasts*) in [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Attention Sinks: A 'Catch, Tag, Release' Mechanism for Embeddings (Zhang et al., 2025)

This research introduces the "catch, tag, release" mechanism, a newly discovered functional process that explains how attention sinks organize information within large language models. The authors demonstrate that certain tokens, like the first token or specific punctuation, act as "sinks" that catch the attention of surrounding text, tag those tokens with a shared numerical direction in the embedding space, and release them back into the model's data stream. These distributed tags are not merely technical artifacts but carry semantically meaningful information, such as the truth or falsehood of a statement. The study reveals that this mechanism is even more pronounced in reasoning-distilled models like DeepSeek-R1, suggesting that it plays a vital role in structured logic and internal memory. Finally, the researchers provide a theoretical foundation by proving that this three-step process emerges naturally during training to solve complex sequence-averaging tasks.

Link: https://arxiv.org/abs/2502.00919

> **Curator note:** Reveals sinks function as a semantically meaningful "catch, tag, release" memory/routing mechanism (carrying truth/falsehood tags and intensifying in DeepSeek-R1)—bridging directly to [Symbolic](Symbolic.md) (Yang et al., 2025 *Emergent Symbolic Mechanisms*; Quilbé, 2026 *Memory Capsules*), [Entity-State Tracking](Entity-State%20Tracking.md) (binding tags/slots), [AI Reasoning](AI%20Reasoning.md) (Guo et al., 2025), [Attention](Attention.md) (Ho et al., 2026), [Tokens-KV Caches](Tokens-KV%20Caches.md), and Bui et al. (2025) (*Cache What Lasts*) in [Building-Harness-Architecture](Building-Harness-Architecture.md).

### A Unified View of Attention and Residual Sinks: Outlier-Driven Rescaling is Essential for Transformer Training (Qiu et al., 2026)

This research investigates the functional role of outlier-driven rescaling in Large Language Models, arguing that extreme activation values are essential tools for training rather than accidental defects. The authors unify two phenomena—attention sinks (specific tokens receiving high attention) and residual sinks (fixed dimensions with massive activations)—by demonstrating that these outliers interact with normalization layers to modulate the scale of other features. While removing or clipping these outliers stabilizes the numerical range, it severely degrades model performance and training stability because the network loses its primary mechanism for internal rescaling. To solve the practical challenges outliers pose for quantization, the study introduces GatedNorm, an explicit gating mechanism that replaces the model's reliance on "accidental" outliers with a learned, controlled alternative. This architectural intervention successfully reduces activation magnitudes and enhances quantization robustness without sacrificing accuracy, proving that making the rescaling process explicit allows for more efficient and stable transformer models.

Link: https://arxiv.org/abs/2601.22966

> **Curator note:** Unifies attention sinks and residual sinks as essential outlier-driven rescaling (contrast with Sun et al., 2026 above)—bridges directly to [Attention](Attention.md), [Residual Stream](Residual%20Stream.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), and Bui et al. (2025) (*Cache What Lasts*) in [Building-Harness-Architecture](Building-Harness-Architecture.md).

## Dynamical Systems General - including measurements/analysis for dynamical systems (see also [Measurement](Measurement.md) for the cross-topic measurement list)

### Coupling functions: dynamical interaction mechanisms in the physical, biological and social sciences (Stankovski et al., 2019)

This text introduces a specialized collection of research focused on coupling functions, which are the mathematical rules that define how different dynamical systems interact and influence one another. By moving beyond the simple question of whether a connection exists, these functions reveal the underlying mechanisms of interactions, including their specific strength and form. The source organizes the field into three primary pillars: theoretical frameworks for understanding oscillator reduction, methodological tools for reconstructing functions from raw data, and diverse applications ranging from neuroscience and cardiorespiratory physiology to climate science and social dynamics. Ultimately, the text serves as a comprehensive roadmap to establish this emerging subfield as a universal way to predict and control complex transitions, such as synchronization, across nearly every branch of modern science.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC6834002/

> **Curator note:** Core mathematical roadmap for reconstructing interaction rules between coupled systems—bridges directly to [Resonance-Entrainment](Resonance-Entrainment.md), [Rhythm-Oscillations](Rhythm-Oscillations.md), and [Dyadic-Interactions](Dyadic-Interactions.md).

### A dynamical system with a strange attractor and invariant tori (Sprott, 2014)

This paper explores a unique three-dimensional dynamical system that defies the standard categorization of being either strictly conservative or dissipative. By utilizing specific mathematical equations, the author demonstrates how quasi-periodic orbits and a chaotic strange attractor can exist simultaneously within the same framework depending on the starting variables. This creates a fascinating state space where a structured, nested set of invariant tori is physically interlinked with a fractured, fractal-like region of chaos. Ultimately, the research suggests that this hybrid behavior, where time-reversible symmetry allows for both stable and turbulent patterns, may be far more common in complex physical systems than previously understood.

Link: https://sprott.physics.wisc.edu/pubs/paper423.htm

### Adaptive Dynamical Networks (Berner et al., 2023)
The provided text offers a comprehensive review of **adaptive dynamical networks**, which are complex systems where network structure and system function continually influence one another. The author explores how these networks serve as powerful models across a diverse array of real-world fields, ranging from **neuronal plasticity** and **epidemic spreading** to **social opinion formation** and **transport systems**. A central theme of the work is the emergence of complex collective phenomena, such as **frequency clustering**, **multistability**, and **explosive transitions**, which arise from the active feedback loop between nodal states and topological connections. Furthermore, the review outlines the advanced **mathematical and analytical methods**—including moment expansions and time-scale separation techniques—required to rigorously study these evolving systems. Ultimately, the publication aims to bridge the gap between theoretical complex systems science and practical application domains, highlighting open challenges and future research directions for understanding **state-topology interplay**.

Link: https://arxiv.org/abs/2304.05652

### An approach for characterizing coupling in dynamical systems (Janjarasjitt & Loparo, 2008)

This scientific paper introduces a novel technique called the dynamic complexity coherence measure to evaluate how separate parts of a complex system interact and synchronize. By using a specialized concatenated embedding vector reconstruction, the researchers can estimate the active degrees of freedom of a combined system based solely on individual observational data. The core theory suggests that as subsystems become more synchronized, the total complexity of the system decreases, a change that is quantified by calculating the correlation dimension. Beyond measuring the strength of these connections, the authors demonstrate that their method can successfully identify the direction of coupling, determining which part of the system is driving the other. When tested against chaotic models like the Lorenz and Rossler systems, this approach proved highly effective at distinguishing different levels of interaction, often outperforming traditional synchronization measures.

Link: https://doi.org/10.1016/j.physd.2008.03.003

### An Analysis of Behavioral Attractor Dynamics (Montebelli et al., 2007)
This research paper investigates **how non-neural internal states, such as a robot's fluctuating energy levels, dynamically shape the behavioral patterns of embodied artificial agents**. By utilizing a **dynamical systems approach**, the authors demonstrate that an agent's internal physiological variables act as critical control parameters that continuously adapt its behavioral repertoire rather than merely serving as static inputs for action selection. Through simulations of a simple robot navigating toward light sources, the study reveals that **varying energy levels successfully transition the agent between exploratory and exploitative behavioral attractors**. Ultimately, the work highlights the **holistic integration of brain, body, and environment**, suggesting that basic internal biological processes can effectively function as an implicit memory mechanism to support complex cognitive phenomena.

Link: https://www.diva-portal.org/smash/get/diva2:174042/FULLTEXT01

### A Dynamical Systems Perspective on Agent Environment Interaction (Beer, 1995)

This text presents a dynamical systems theory framework for understanding autonomous agents, which include both biological animals and robotic systems. The author argues that an agent’s behavior is not a product of its internal logic alone, but rather emerges from the continuous interaction between two coupled dynamical systems: the agent and its environment. Within this model, adaptive fit is defined as the agent’s ability to maintain its state within a specific constraint volume—representing survival or task success—despite external perturbations. To demonstrate the practical utility of this perspective, the paper describes the synthesis of a walking behavior for a six-legged agent by using a genetic algorithm to evolve a neural network controller. This approach emphasizes the primacy of action and embodiment, suggesting that intelligence is a latent potential realized only through the dynamic, real-time exchange between a system and the world it inhabits.

Link: https://direct.mit.edu/books/edited-volume/chapter-pdf/2319309/9780262291040_cae.pdf

> **Curator note:** Classic embodied dynamical-systems anchor framing intelligence as coupled agent–environment interaction—bridges to [Distributed Cognition](Distributed%20Cognition.md), [Self-Organizing](Self-Organizing.md), [Historical-Foundational AI](Historical-Foundational%20AI.md), and Montebelli et al. (2007) above.

### Dynamics of a neural system with a multiscale architecture (Breakspear & Stam, 2005)

This paper proposes a novel theoretical framework to understand neural dynamics by modeling the brain as a multiscale architecture where processes are nested across different spatial levels. The authors argue that brain activity at any specific level—from single neurons to large functional regions—is simultaneously shaped by the emergent behavior of smaller structures and the constraining influence of larger ones. To capture this complexity, they utilize a wavelet-based approach that allows for the mathematical decomposition of signals into specific spatial scales while maintaining their location in the brain. Through numerical examples, the study demonstrates how synchronization and spatio-temporal structures at a microscopic level can influence macroscopic brain states in ways that traditional modeling cannot. Ultimately, the text provides a formal method for relating these complex dynamical patterns to actual neuroimaging data, such as fMRI and EEG.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC1854927/

> **Curator note:** Multiscale wavelet framework for nested neural dynamics—bridges directly to [Rhythm-Oscillations](Rhythm-Oscillations.md), [Human-Consciousness](Human-Consciousness.md), and [Self-Organizing](Self-Organizing.md).

### Global Aspects of the Dissipative Dynamical Systems. I (AIZAWA, 1982)

This paper presents a comprehensive framework for identifying the global features of chaotic motion in dissipative systems, using the Lorenz model as a primary case study. The author argues that unpredictable, deterministic systems must be understood through a combination of statistical identification and fractal analysis rather than individual orbit prediction. Key themes include the use of auto-regressive models to quantify the "stiffness" or flexibility of a chaotic path and the categorization of the strange attractor via a dimension spectrum. By breaking down the complex time series into distinct components—specifically the flip-flop jump process and spiral rotations—the research demonstrates how markovian properties and Hausdorff dimensions reveal the underlying order within seemingly random turbulence. Ultimately, the work aims to provide a unified computational basis for characterizing ergodic behavior and information loss in high-dimensional nonlinear systems.

Link: https://doi.org/10.1143/PTP.68.64

### Global Aspects of the Dissipative Dynamical Systems. II (AIZAWA & Uezu, 1982)

This scientific paper examines how the Lorenz system, a classic model of chaos, behaves when subjected to an external periodic perturbation. The researchers use computer simulations to map out a phase diagram, revealing a complex landscape where stable periodic entrainment and chaotic responses alternate as parameters change. A central theme of the work is the discovery of partial coherence, where the added vibration creates a degree of order within the chaos, effectively lengthening the time over which the system remains predictable and altering its fractal dimension. Furthermore, the text identifies a specific chaos-chaos transition at a critical threshold, describing it as a symmetry-exchange event that mirrors the physical properties of a second-order phase transition. Overall, the study provides a detailed framework for understanding how dissipative dynamical systems maintain or transform their structural integrity when driven by outside forces.

Link: https://academic.oup.com/ptp/article/68/6/1864/1878558

### Attractors for random dynamical systems (Crauel et al., 1994)

This mathematical paper by Hans Crauel and Franco Flandoli establishes a rigorous framework for identifying global random attractors within the context of random dynamical systems (RDS). The authors address a critical gap in fluid dynamics modeling where traditional analysis fails to account for random influences, such as white noise, which can push a system out of any fixed, bounded set. To solve this, they define attractors as compact invariant sets that are not stationary but instead move coherently over time based on stochastic variables. By proving a criterion for the existence of these attractors, the text demonstrates that even highly chaotic systems influenced by noise can converge toward a finite-dimensional random subset of the phase space. Furthermore, the paper links these geometric attractors to the existence of invariant Markov measures, applying their theoretical findings to complex physical models like stochastic Navier-Stokes equations.

Link: https://www.researchgate.net/publication/304624776_Attractors_for_random_dynamical_systems

### Dynamics of attractor transitions in Boolean networks under noise (Min et al., 2026)

This research introduces a mathematical framework to understand how biological systems transition between functional states when subjected to different types of environmental or internal noise. By modeling these systems as Boolean networks, the authors calculate transition probabilities to determine which stable states, or attractors, the system is most likely to occupy over time. A critical distinction is made between global randomization, where states are reset entirely based on the size of an attractor's basin, and local noise, which reveals a more complex structured transition pattern and inherent stability against minor fluctuations. Ultimately, the study demonstrates that local perturbations allow biological models to explore a more diverse range of states than previously predicted, offering new insights into the robustness and adaptability of real-world gene regulatory and signaling pathways.

Link: https://arxiv.org/abs/2506.15581

### Recurrence resonance - noise-enhanced dynamics in recurrent neural networks (Metzner et al., 2024)

This research article investigates the phenomenon of recurrence resonance, a process where adding a specific amount of random noise to recurrent neural networks paradoxically improves their information processing capabilities. By examining various models like Boltzmann machines and Hopfield networks, the authors demonstrate that noise prevents a system from becoming trapped in single attractors, allowing it to explore a wider variety of stable activity patterns. This balanced state maximizes mutual information, which is the degree to which subsequent network states are both diverse and predictable. Ultimately, the study suggests that controlled noise is a vital tool for achieving dynamic flexibility, offering potential breakthroughs for both artificial intelligence design and our understanding of how the human brain avoids cognitive rigidity.

Link: https://www.frontiersin.org/journals/complex-systems/articles/10.3389/fcpxs.2024.1479417/full

> **Curator note:** Shows controlled noise prevents attractor trapping and maximizes dynamic flexibility—see also [Resonance-Entrainment](Resonance-Entrainment.md) and [Grokking-Compression](Grokking-Compression.md) (Tahla et al., 2026 on noise-driven escape from metastable phases).

### Multiple-torus intermittency routes to hidden strange nonchaotic attractors in a piecewise-smooth system without equilibrium points (Xiang et al., 2026)

This research explores the emergence of hidden strange nonchaotic attractors (HSNAs) within a specialized mathematical model that lacks any equilibrium points and contains sudden physical jumps. By applying a quasiperiodic force to this piecewise-smooth system, the authors discovered a unique transition toward complexity known as the multiple-torus intermittency route. This pathway is characterized by a rhythmic sequence where stable, donut-like circular motions break down and reform into increasingly complicated patterns before finally collapsing into a fractal structure. Crucially, while these resulting attractors appear visually jagged and chaotic, they are mathematically nonchaotic, meaning their trajectories do not drift apart exponentially over time. The study identifies non-smooth saddle-node bifurcations as the primary engine for this behavior, occurring whenever the system's motion grazes its internal boundaries. Ultimately, this work provides a new blueprint for understanding how stable yet geometrically complex oscillations can exist in engineering and physical systems where traditional balanced states are absent.

Link: https://doi.org/10.1016/j.chaos.2026.118680

### Topological constraints on self-organization in locally interacting systems (Sacco et al., 2025)

This paper explores how topological constraints determine whether a complex system can achieve self-organization and maintain long-range order. By applying a scaling argument to the relationship between energy and entropy, the authors demonstrate that a system’s ability to remain coherent depends fundamentally on its underlying network of interactions. They reveal that one-dimensional local Hamiltonians, which characterize autoregressive large language models, are thermodynamically incapable of sustaining order over long sequences, leading to the "hallucinations" or inconsistencies observed in AI. In contrast, the hierarchical and multiscale structures found in biological organisms provide the necessary connectivity to allow cells to coordinate into stable, complex patterns like tissues and organs. Ultimately, the work suggests that for artificial intelligence to emulate the collective intelligence of living systems, it may require new architectures that embrace embodiment and more sophisticated interaction topologies.

Link: https://doi.org/10.1098/rsta.2025.0011

> **Curator note:** Crucial thermodynamic critique arguing 1D local autoregressive topologies struggle to sustain long-range order compared to multiscale biological topologies—bridges directly to [Self-Organizing](Self-Organizing.md), [Hallucinations](Hallucinations.md), and [Distributed Cognition](Distributed%20Cognition.md).

### Coherence-induced fragmentation in adaptive hierarchical consensus dynamics (Cortés-Poza et al., 2026)

Abstract: How can a connected hierarchical network fail to reach global consensus even when no explicit interaction threshold is imposed? We study a nonlinear discrete-time consensus model on rooted hierarchical trees in which local coherence suppresses effective coupling, creating a competition between global span contraction and coherence-induced decoupling. Under a geometric-contraction assumption, we obtain a finite-time sufficient condition for sustained branch coherence and a corresponding linear bound on external influence in terms of the coherence deficit. Numerical experiments on regular and irregular hierarchies show an ensemble-level crossover in the probability of consensus versus fragmentation as initial-state diversity is varied, together with sequential branch-locking events. Mechanistic controls and a finite-temperature softmax relaxation show that, among the threshold-free variants tested, the crossover is reproduced only when hierarchical bottlenecks, coherence-dependent coupling, and sufficiently selective reference dynamics act together. State-reset perturbations further reveal that recovery leverage concentrates near high-level nodes, where targeted resets restore consensus more effectively than random or peripheral interventions. Within the adaptive hierarchical tree model studied here, these results identify a cooperative fragmentation mechanism in which coherence dependent coupling suppression and sufficiently selective reference dynamics progressively isolate locally coherent branches.

Link: https://doi.org/10.1016/j.chaos.2026.119175

### The complexity of the Structure and Classification of Dynamical Systems (Foreman, 2023)

This survey explores the descriptive complexity of dynamical systems by examining how difficult it is to categorize their structure and classification. The author utilizes descriptive set theory as a mathematical yardstick, placing various systems—from Bernoulli shifts to smooth diffeomorphisms—within a hierarchy of benchmarks based on the type of information required to understand them. Central to this study is the concept of Borel reducibility, a method of comparing the intricacy of equivalence relations to determine if a system can be classified using inherently countable information or if it is essentially "unclassifiable." By distinguishing between measure conjugacy and topological conjugacy, the text demonstrates that while some systems possess simple numerical invariants, others are so complex they are maximal among analytic relations. Ultimately, the work serves to bridge the gap between dynamics and logic, proving that many natural mathematical questions reach levels of complexity that defy standard effective solutions.

Link: https://arxiv.org/abs/2203.10655

### Topological conjugacy to given constant length substitution minimal systems (Coven et al., 2013)

This mathematical paper identifies the specific requirements for a symbolic system to share the same structural "sameness," or topological conjugacy, as a system generated by a constant length substitution. The authors expand upon previous specialized research to provide a generalized framework that applies to all infinite substitution minimal systems created by primitive rules. By establishing necessary and sufficient conditions, the text demonstrates how complex sequences can be decoded into unique blocks that mirror the behavior of a target system. Furthermore, the researchers prove that the alphabet size of a conjugate system is strictly limited by the variety of short patterns, or 3-blocks, found within the original substitution's structure.

Link: https://arxiv.org/html/1209.2073v2

### Analyzing Topological Mixing and Chaos on Continua with Symbolic Dynamics (Rodriguez-Gonzalez, 2023)

This paper presents a novel analytical framework for proving the existence of topological mixing and chaos across entire mathematical continua, addressing a significant limitation in traditional symbolic dynamics. While standard qualitative systems are totally disconnected and cannot be directly equivalent to connected spaces like a unit interval, the author introduces the concept of an ultracontinuum—a space with a finer topology that retains a one-to-one correspondence with the original continuum. By establishing a topological conjugacy between these modified spaces and specific qualitative systems, the research demonstrates that chaotic properties can be rigorously identified everywhere on a set rather than just in infinitesimal, punctiform regions. The utility of this method is showcased through two classic models, the dyadic map and the 2-tent map, effectively bridging the gap between discrete symbolic descriptions and continuous dynamical systems.

Link: https://arxiv.org/abs/2304.02820

### Numerical analysis of dynamical systems (Humphries, 1993)

Antony R. Humphries’ doctoral thesis investigates the long-term accuracy of numerical methods used to approximate nonlinear dynamical systems. While traditional error analysis focuses on finite time intervals, this research explores whether digital simulations preserve the asymptotic behavior and geometric structure of the original differential equations over infinite durations. The author specifically examines dissipative and gradient systems, proving that certain algorithms, such as algebraically stable Runge-Kutta methods, successfully maintain the fundamental stability and absorbing sets of the underlying physics. Furthermore, the text addresses the risk of spurious solutions, demonstrating that these non-physical artifacts either vanish or become unbounded as the computational step-size $h$ is refined toward zero. Ultimately, the work provides a rigorous mathematical framework to justify the validity of computer simulations, confirming that numerical attractors converge to true physical attractors in a set-theoretic sense.

Link: https://researchportal.bath.ac.uk/en/studentTheses/numerical-analysis-of-dynamical-systems/

### Position: Why a Dynamical Systems Perspective is Needed to Advance Time Series Modeling (Durstewitz et al., 2026)

This source argues for a paradigm shift in time series modeling by integrating the principles of dynamical systems (DS) into modern forecasting techniques. The authors contend that current trends, which rely heavily on transformer-based architectures and pattern recognition, struggle to capture the long-term statistics and underlying mechanisms of natural processes. By utilizing dynamical systems reconstruction (DSR), researchers can infer the governing equations of a system, allowing for the prediction of tipping points, chaotic behavior, and stable attractors with significantly higher efficiency. The text ultimately serves as a call to action, suggesting that pre-training foundation models on physical simulations and returning to recurrent neural network (RNN) variants will solve fundamental generalization problems that standard statistical models cannot address.

Link: https://arxiv.org/html/2602.16864v1

### A Probabilistic Distance-Based Stability Quantifier for Complex Dynamical Systems (Alvares & Banerjee, 2025)

This research introduces a novel metric called basin stability bound to evaluate the resilience of complex dynamical systems against large, finite perturbations. Unlike traditional linear analysis that only looks at local stability, this distance-based quantifier measures the minimum distance from a desirable state to a point where the risk of failing into an "undesirable" state exceeds a specific tolerance threshold. By employing a probabilistic sampling approach, the authors create a reliable tool that accounts for both the volume and the intricate shape of a basin of attraction, even in high-dimensional systems where previous methods fail. The study validates this measure by successfully identifying early warning signs of collapse in ecological models, predicting failures in ship capsize simulations, and uncovering structural vulnerabilities in power grid networks. Ultimately, the purpose of this work is to provide a computationally efficient and robust framework for protecting critical systems from catastrophic transitions.

Link: https://arxiv.org/abs/2311.01178

### Free Energy, Value, and Attractors (Friston & Ao, 2012)

This paper explores how adaptive behavior emerges in biological agents by linking the free energy principle with reinforcement learning and optimal control theory. The text begins by establishing that agents are ergodic random dynamical systems whose long-term survival depends on maintaining their macroscopic states within bounded limits by counteracting environmental disorder. To achieve this, agents minimize the conditional entropy and surprise of their internal states, a process framed mathematically through ensemble dynamics and random attractors. Because these hidden states are inaccessible, agents utilize a free energy bound to perform active inference and generalised filtering, wherein action and perception work in concert to sample predictable sensory inputs that align with internal generative models. Ultimately, the authors conclude that optimal policies correspond to empirical priors on hidden environmental states, demonstrating that the minimization of average surprise through self-organizing flow is sufficient to explain complex, goal-directed behavior.

Link: https://pubmed.ncbi.nlm.nih.gov/22229042/
Published version (DOI): https://doi.org/10.1155/2012/937860

> **Curator note:** Connects the free energy principle and random attractors directly to reinforcement learning and optimal control—see also [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md) for alternative accounts of apparently goal-directed behavior. What is the relationship between a system maintaining particular states through its dynamics and an agent explicitly maximizing a utility function? Under what conditions are these mathematically equivalent, behaviorally distinguishable, or mechanistically different? Bridges straight to Friston (2013, 2014) in [Other](Other.md), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), and [Self-Organizing](Self-Organizing.md).

### Bayesian Basin Tracking: Efficient Global Continuation of Multistable Dynamical Systems (Haerter et al., 2026)

The provided text introduces Bayesian Basin Tracking (BBT), an innovative computational framework designed to map the global structure of complex dynamical systems as their parameters change. Traditional methods for identifying basins of attraction—the sets of starting conditions leading to specific final states—often fail in high-dimensional systems because they require an overwhelming number of simulations. By utilizing a Dirichlet–multinomial model and a "fading memory" approach, BBT exploits the fact that these boundaries usually move smoothly, allowing the system to update its knowledge using only sparse random sampling. The framework includes an autonomous log Bayes factor sensor that detects sudden structural shifts, such as bifurcations or crises, triggering dense resampling only when the historical data becomes statistically unreliable. Ultimately, this method offers a significant computational speed-up while maintaining rigorous error bounds, making it a powerful tool for studying stability in everything from simple maps to massive networks of oscillators.

Link: https://arxiv.org/abs/2607.14762

### Detecting Metastable Basins in High Dimensions via Marginal Trajectory Distribution Discrimination (Jones-McCormick, 2026)

This paper introduces a novel framework for identifying metastable basins in high-dimensional stochastic systems by reinterpreting the problem as a statistical classification task. Traditional methods often fail in high dimensions because they rely on Euclidean distance or spatial discretization, which become unreliable when complex dynamics are embedded in noisy, high-dimensional spaces. The authors propose a discriminative approach based on the observation that trajectories starting within the same basin quickly become statistically indistinguishable, while those from different basins remain easily separable. By leveraging a neural network algorithm to estimate classification risk between marginal trajectory distributions, the researchers successfully recover hidden dynamical structures where standard spectral and clustering techniques struggle. Ultimately, this work provides a more robust and scalable tool for analyzing complex systems, such as molecular dynamics and non-convex optimization landscapes, without needing prior knowledge of the underlying geometry.

Link: https://arxiv.org/abs/2605.24136

### Symmetry Groups of Basins of Attraction in Equivariant Dynamical Systems (Xie, 2025)

This research paper investigates how the mathematical symmetry of a dynamical system influences the geometric structure of its basins of attraction and their boundaries. The author establishes a fundamental hierarchical inclusion of symmetry groups, proving that while an attractor’s symmetry is naturally inherited by its basin, the basin boundary often possesses the highest degree of symmetry in the system. To analyze these relationships, the study introduces three analytical frameworks—thickening transfer, algebraic constraints, and flow connectivity—which collectively provide tools to determine which symmetry subgroups are mathematically possible. Ultimately, through numerical simulations of the Thomas system, the paper demonstrates that boundaries can remain perfectly invariant even when the attractors and basins they separate are permuted by group actions.

Link: https://arxiv.org/html/2509.11403v1

### bSTAB: an open-source software for computing the basin stability of multi-stable dynamical systems (Stender & Hoffmann, 2021)

Abstract: We introduce `bSTAB, `an open-source software project that aims at enabling researchers to efficiently compute the basin stability of their dynamical systems with minimal efforts and in a highly automated manner. The source code, available at https://github. com/TUHH-DYN/bSTAB/, is available for the programming language `Matlab `featuring parallelization for distributed computing, automated sensitivity and bifurcation analysis as well as plotting functionalities. We illustrate the versatility and robustness of `bSTAB `for four canonical dynamical systems from several fields of nonlinear dynamics featuring periodic and chaotic dynamics, complicated multi-stability, nonsmooth dynamics, and fractal basins of attraction. The `bSTAB `projects aims at fostering interdisciplinary scientific collaborations in the field of nonlinear dynamics and is driven by the interaction and contribution of the community to the software package.

Link: https://tore.tuhh.de/entities/publication/1a38f399-94ca-4e07-ad96-bece3dc3a132
Published version (DOI): https://doi.org/10.1007/s11071-021-06786-5

### Qualitative and Quantitative Modelling in System Dynamics (Coyle, 2001)
The provided text explores **the ongoing debate between qualitative and quantitative modeling** within the field of system dynamics, questioning the traditional reliance on numerical simulation. While standard practice dictates that complex systems can only be properly evaluated using fully specified numerical models, the author highlights how **excessive quantification introduces severe uncertainties and flawed assumptions**, particularly when dealing with subjective, "soft" variables. By contrast, **purely qualitative models offer significant value** by providing rigorous system descriptions and fostering a deeper understanding of strategic problems without the risk of misleading mathematical outputs. Ultimately, the article advocates for a balanced research agenda that carefully weighs **the relative limitations and appropriate uses of both diagrammatic and numerical approaches** to ensure policy guidance remains accurate and reliable.

Link: https://www.eolss.net/sample-chapters/c15/E6-63-03-04.pdf

### Multistability and unpredictability (Daza et al., 2024)

The provided text explores the complex nature of multistable systems, which are physical setups capable of producing multiple stable outcomes depending on their initial conditions. The authors examine how extreme sensitivity and fractal boundaries complicate our ability to make accurate long-term predictions in everything from simple pendulums to orbiting black holes. To better understand this unpredictability, scientists rely on metrics like basin stability and basin entropy, which measure both the volume and the intricate shape of the regions leading to different final states. Ultimately, the article aims to demonstrate how mastering these nonlinear dynamics not only sheds light on fundamental physics, but also provides valuable tools for navigating complex real-world phenomena across diverse scientific fields.

Link: https://physicstoday.aip.org/features/multistability-and-unpredictability

### Clustering compresses attractors in Watts–Strogatz threshold Boolean networks (Alqarni et al., 2026)
This research paper investigates how network clustering influences the long-term temporal behavior of discrete dynamical systems, specifically focusing on synchronous threshold Boolean networks modeled over Watts-Strogatz graphs. The primary objective is to determine whether a higher density of local triangles reliably predicts shorter attractor lengths, thereby serving as a structural mechanism that tames chaotic oscillations. Through extensive simulation data and advanced statistical regression models, the authors demonstrate that increasing the global clustering coefficient significantly compresses attractor periods once network size, average degree, and path length are properly controlled. Ultimately, this work provides a direct quantitative bridge between network topology and temporal complexity, offering valuable insights into the structural stability of biological and engineered regulatory systems.

Link: https://academic.oup.com/comnet/article/14/4/cnag027/8721826

### Emergent Homeostasis and Degeneracy From Multi-Dimensional Attractors (Biswas et al., 2026)

This paper presents a collective dynamics perspective to explain how living cells maintain stability, arguing that biological homeostasis emerges spontaneously from high-dimensional interactions rather than solely from traditional, explicit control circuits. Instead of requiring dedicated feedback mechanisms to regulate every individual variable, biological systems naturally form multi-dimensional attractor manifolds that collectively constrain multiple cellular components over time. Furthermore, the inherent degeneracy within these attractors allows individual lineages to exhibit persistent variability in absolute quantities like size or protein content while still preserving essential functional ratios and overall replicative stability. Ultimately, the authors bridge dynamical systems theory with conventional control models, demonstrating that cellular growth and division are governed by system-wide geometric structures that seamlessly reconcile local fluctuations with global stability.

Link: https://onlinelibrary.wiley.com/doi/10.1002/bies.70116

> **Curator note:** Biological proof that homeostasis and stability can emerge from degenerate multi-dimensional attractor manifolds without dedicated single-variable control circuits—pairs directly with Teichner et al. (2025) and Howe & Mani (2025) below, Friston & Ao (2012) and Finlayson et al. (2026) (*Error-Correcting Basins*) above, [Self-Organizing](Self-Organizing.md), [Human-Identity-Personality-Behavior](Human-Identity-Personality-Behavior.md) (Ikegami & Suzuki, 2008 on maintaining viability), and [Distributed Cognition](Distributed%20Cognition.md) (Hochman et al., 2026 on redundant distributed paths).

### Identifying dynamic regulation with machine learning using adversarial surrogates (Teichner et al., 2025)

The source text introduces IDRAS, a novel data-driven algorithm designed to uncover internal regulation objectives in biological systems that adapt to time-varying reference values. Traditional machine learning methods typically struggle with this because they assume biological targets remain completely constant over time or require complex mathematical models that are hard to build. To overcome this limitation, the authors formulate an iterative min-max optimization problem featuring two competing players, where a combination player minimizes prediction errors while an adversarial shuffle player builds adversarial surrogates to prevent trivial solutions. By testing the algorithm on simulated biological models—specifically regulated gene expression kinetics and bacterial life cycle dynamics—the study demonstrates that the tool successfully captures both the target variables and their oscillating trends with exceptional precision. Ultimately, this research provides researchers with a powerful computational framework to decode the regulatory logic of complex living systems directly from empirical time-series data without relying on predefined mathematical assumptions.

Link: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0325443

> **Curator note:** Indexed in [Measurement](Measurement.md); data-driven method for inferring time-varying internal regulatory targets without assuming fixed setpoints—pairs with Biswas et al. (2026) above, Pal & Melnick (2026), Durstewitz et al. (2026), and [Self-Organizing](Self-Organizing.md).

### Learning Geometric Models for Developmental Dynamics (Howe & Mani, 2025)

This research introduces a novel modular machine-learning framework designed to model and interpret cellular differentiation through the mathematical lens of Waddington’s epigenetic landscape. By combining a feed-forward neural network for potential energy functions with linear signal-processing components, the approach successfully translates complex, high-dimensional gene expression data into interpretable low-dimensional latent spaces. The methodology treats external chemical signals as forces that dynamically tilt the landscape, steering cell fate decisions in a manner governed by gradient dynamics. Through both synthetic benchmarks and real in vitro stem cell datasets, the model demonstrates a robust ability to infer essential developmental trajectories, fixed points, and bifurcation structures directly from temporal snapshots. Ultimately, this computational architecture provides a rigorous, data-driven technique for uncovering the geometric principles that underlie cellular decision-making dynamics without relying on predefined biological assumptions about the underlying molecular mechanisms.

Link: https://journals.aps.org/prx/abstract/10.1103/8vpj-bj7d

> **Curator note:** Formalizes Waddington's epigenetic landscape with signal-tilted potential wells and bifurcations—bridging directly to [Geometry-Manifolds](Geometry-Manifolds.md), [Self-Organizing](Self-Organizing.md) (morphogenesis), and Galvão (2026) (*Riverbed thesis*) / Finlayson et al. (2026) above.

## SEE ALSO - [Attention](Attention.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Residual Stream](Residual%20Stream.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), [Transformers and Time](Transformers%20and%20Time.md), [Self-Organizing](Self-Organizing.md), [Resonance-Entrainment](Resonance-Entrainment.md), [Rhythm-Oscillations](Rhythm-Oscillations.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md), [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md), [Human-Identity-Personality-Behavior](Human-Identity-Personality-Behavior.md), [Human-Consciousness](Human-Consciousness.md), [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [AI Reasoning](AI%20Reasoning.md), [Latent-Hidden](Latent-Hidden.md), [Hallucinations](Hallucinations.md), [Symbolic](Symbolic.md), [Entity-State Tracking](Entity-State%20Tracking.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Interpretability](Interpretability.md), [Grokking-Compression](Grokking-Compression.md), [Multi-Agent](Multi-Agent.md), [Dyadic-Interactions](Dyadic-Interactions.md), [Sycophancy](Sycophancy.md), [Post-Training](Post-Training.md), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Building-Harness-Architecture](Building-Harness-Architecture.md), [Distributed Cognition](Distributed%20Cognition.md), [Other](Other.md), and [Measurement](Measurement.md)
