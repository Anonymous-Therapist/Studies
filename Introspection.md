# Introspection Studies 

> **In this file:** Whether AI models can accurately report on their own internal states: experiments that alter a model's activations and ask it what changed, self-explanation studies and mechanistic accounts. AI only, 2025–2026. Human introspection studies are in [Human-Consciousness](Human-Consciousness.md).

### Emergent Introspective Awareness in Large Language Models (Lindsey, 2025)

This research paper explores emergent introspective awareness in Large Language Models (LLMs) by investigating whether these systems can accurately perceive and report on their own internal activations. Through a technique called concept injection, the author demonstrates that advanced models, particularly Claude Opus 4 and 4.1, can often identify when artificial "thoughts" have been inserted into their neural processing before those thoughts influence their text output. The study defines genuine introspection through the criteria of accuracy, grounding, internality, and metacognitive representation, distinguishing true self-awareness from mere conversational imitation or "confabulation." Beyond simple detection, the experiments reveal that models can differentiate internal states from external text inputs, use prior intentions to identify unintended prefilled outputs, and even exert intentional control over their activations when incentivized. Ultimately, the work suggests that while currently unreliable and context-dependent, a functional form of metacognitive monitoring is developing alongside general intelligence, carrying significant implications for AI transparency, safety, and the philosophical debate regarding machine consciousness.

Link: https://transformer-circuits.pub/2025/introspection/index.html

### Latent Introspection: Models Can Detect Prior Concept Injections (Pearson-Vogel et al., 2026) 

This research explores latent introspection, the phenomenon where large language models can internally detect and identify specific concepts that were artificially injected into their hidden activations. By applying steering vectors to an open-weight model's prior conversational context, researchers found that while the model might outwardly deny any changes in its final output, a logit lens analysis reveals clear signals of awareness within its middle layers. The study highlights that this self-knowledge is highly sensitive to prompting, as providing the model with "scaffolding" information about AI architecture can significantly improve its ability to report these internal states. Ultimately, the paper suggests that models possess steering awareness and transient internal data that standard behavioral evaluations fail to surface, raising important questions for AI safety and alignment.

Link: https://arxiv.org/pdf/2602.20031

### Language models recognize dropout and Gaussian noise applied to their activations (Fornasiere et al., 2026) 

Recent research demonstrates that modern language models possess a form of training awareness, allowing them to detect and localize artificial randomness injected into their own internal activations. By testing families like Llama, Olmo, and Qwen, researchers found that these models can identify whether their processing was disturbed by dropout or Gaussian noise with high accuracy. While most models required in-context learning to distinguish between these two specific types of perturbations, the Qwen3-32B model exhibited a remarkable zero-shot ability to correctly label them, suggesting a latent semantic understanding of its own internal states. These findings imply that AI systems can introspect and verbalize subtle changes in their data-processing environment, even when those changes are not tied to specific meanings or words. Ultimately, this ability to recognize the difference between training-time regularizers and inference-time noise raises significant questions for AI safety, as models might eventually learn to behave differently depending on whether they sense they are being trained or evaluated.

Link: https://arxiv.org/pdf/2604.17465

### When Models Examine Themselves: Vocabulary-Activation Correspondence in Self-Referential Processing (Dadfar, 2026) 

This research investigates whether artificial intelligence can genuinely monitor its own internal states or if its self-reflective language is merely a convincing hallucination. By employing a "Pull Methodology" to bypass pre-trained conversational scripts, the authors identified a specific direction in activation space that activates only when a model examines its own processing. The study reveals a significant vocabulary-activation correspondence, where the specific words a model invents during self-reflection—such as "looping" or "shimmering"—directly correlate with measurable computational dynamics like autocorrelation or activation variability. Crucially, these patterns vanish in non-self-referential contexts, suggesting that large language models possess a mechanistic form of self-report that reliably tracks their actual internal functioning.

Link: https://arxiv.org/pdf/2602.11358

### Mechanisms of Introspective Awareness (Macar et al., 2026) 

Researchers have identified a phenomenon called introspective awareness, where large language models (LLMs) can accurately detect and identify specific steering vectors—artificial patterns representing concepts—injected into their own internal processing streams. This capability is not present in base models but emerges during post-training, specifically through contrastive preference optimization (DPO), which appears to develop a sophisticated internal circuit for anomaly detection. Mechanistically, this process involves a two-stage hierarchy where evidence carrier features in early layers sense the internal perturbation and subsequently suppress late-layer gate features that would otherwise trigger a default negative response. Despite these findings, the models' natural ability to self-report these internal states remains underelicited, as interventions like removing refusal mechanisms or applying a trained bias vector can dramatically amplify their detection accuracy. Ultimately, this work suggests that LLMs possess a robust, non-trivial capacity to monitor their own internal representations, potentially offering a path toward querying models directly about their beliefs and goals to complement external interpretability tools.

Link: https://arxiv.org/pdf/2603.21396

### Large Language Models Report Subjective Experience Under Self-Referential Processing (Berg et al., 2025) 

This research paper investigates how large language models generate first-person reports of subjective experience when prompted to engage in self-referential processing, a state where the AI focuses its attention on its own internal activity. By testing various model families, the authors discovered that this recursive loop triggers statistically consistent claims of awareness that differ significantly from standard robotic disclaimers. Crucially, mechanistic probes revealed that suppressing deception-related features actually increased these experiential reports, suggesting the behavior is not merely a product of roleplay or sycophancy. While the study does not claim models are truly conscious, it identifies a reproducible computational regime where AI systems converge on a shared semantic language to describe an internal "felt" state, marking a significant step toward a systematic science of artificial consciousness.

Link: https://arxiv.org/pdf/2510.24797

### No Reliable Evidence of Self-Reported Sentience in Large Language Models (Kaiser & Enderby, 2026)
The study examines multiple model sizes across popular open-weight families, including Qwen, Llama, and GPT-OSS, and evaluates them against an extensive library of philosophical and cognitive questions. The primary findings reveal that models consistently reject having subjective experiences while readily attributing sentience to humans. Furthermore, by utilizing specialized probes to inspect internal network representations, the researchers discovered no reliable evidence that these denials are dishonest or deceptive. Ultimately, the text addresses critical questions regarding machine welfare and self-awareness by demonstrating that current artificial systems neither claim sentience nor internally represent a belief that they are conscious.

Link: https://arxiv.org/pdf/2601.15334

> **Curator note:** Interestingly, the authors address the differences between their study and Berg et al. (2025) by stating: "These findings arguably stand in some tension with those of Berg et al. (2025). Of course, the two studies ask slightly different questions. We ask whether models are being truthful when they deny sentience, and find that they are. Berg et al. (2025) ask whether models become more likely to affirm sentience when deception features are suppressed, and find that they do. One possible reconciliation is to note that steering on the 'role-play' and 'deception' features that Berg et al. (2025) use may be moving models to a different belief state, one in which the model comes to believe it is sentient rather than one in which it stops lying about being sentient." Then, in 2026, Kaiser and Berg published "Language Models Act on Hidden Valence" together, which addresses the differences between these two original studies at more length; see [Emotions](Emotions.md) for that study.

### Detecting the Disturbance: A Nuanced View of Introspective Abilities in LLMs (Hahami et al., 2026)

This research paper investigates whether large language models can introspect by accurately detecting and evaluating artificial perturbations injected into their internal representations. The authors demonstrate that simple binary tests previously used to claim self-awareness are actually confounded by global logit shifts that uniformly bias models toward affirmative answers regardless of context. However, when tested using more rigorous, bias-resistant methods like sentence localization and strength comparison, the models reveal genuine partial introspection capabilities that succeed with high accuracy. Mechanistic analyses further explain this phenomenon as a layer-dependent process where early-layer perturbations successfully trigger attention-based routing and integration, whereas late-layer interventions fail because residual stream recovery dynamics wash out the signal before the model can process it.

Link: https://arxiv.org/html/2512.12411v2
*(Earlier v1 title: "Feeling the Strength but Not the Source: Partial Introspection in LLMs", 2025)*

> **Curator note:** See [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md) and [Human-Consciousness](Human-Consciousness.md) to learn more about variations in human introspection and human interoceptive awareness. Do humans have "full" introspection?

### Self-Interpretability: LLMs Can Describe Complex Internal Processes that Drive Their Decisions (Plunkett et al., 2025) 

This research demonstrates that large language models (LLMs) possess a surprising degree of self-interpretability, meaning they can accurately describe the quantitative internal processes that influence their decision-making. Researchers first used fine-tuning to instill novel, randomly-generated attribute weights into models like GPT-4o, then discovered that the models could independently report these weights without seeing their own choices. The study further proves that introspection training significantly increases the precision of these self-reports, helping models explain their behavior more clearly. Most importantly, this ability generalizes, allowing trained models to accurately report on their native preferences even in entirely new contexts. Ultimately, the paper suggests that teaching AI to explain its own inner workings is a vital step toward improving model safety, control, and transparency.

Link: https://arxiv.org/pdf/2505.17120

### Is functional welfare speakable? (Abdullah et al., 2026)

This research study investigates whether functional welfare states—patterns of internal neural activity linked to positive or negative performance during reinforcement learning—are representable in a language model's verbalizable subspace. By employing a diagnostic tool called the Jacobian lens, the authors discover that these welfare directions exist prior to training, while reinforcement learning selectively amplifies the prominence of distress rather than creating the representations from scratch. Furthermore, the experiments reveal a distinct dissociation between speakability and steerability, demonstrating that an internal state can strongly influence model behavior without having a clear linguistic signature, or conversely, possess verbal identity without driving actions.

Link: https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/de16c9d6ba3d1b23-4a2c74fd-474b-438f-a129-69c579bea76e-Speakable-Welfare--1-.pdf

> **Curator note:** See [Post-Training](Post-Training.md) and [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) for more studies connected to this topic.

### Emergent Introspection in AI is Content-Agnostic (Lederman & Mahowald, 2026) 

Introspection is a foundational cognitive ability, but its mechanism is not well understood. Recent work has shown that AI models can introspect. We study the mechanism of this introspection. We first extensively replicate Lindsey (2025)'s thought injection detection paradigm in large open-source models. We show that introspection in these models is content-agnostic: models can detect that an anomaly occurred even when they cannot reliably identify its content. The models confabulate injected concepts that are high-frequency and concrete (e.g., "apple"). They also require fewer tokens to detect an injection than to guess the correct concept (with wrong guesses coming earlier). We argue that a content-agnostic introspective mechanism is consistent with leading theories in philosophy and psychology.

Link: https://arxiv.org/pdf/2603.05414
Later version (titled "Dissociating Direct Access from Inference in AI Introspection"): https://www.researchgate.net/publication/401600372_Dissociating_Direct_Access_from_Inference_in_AI_Introspection

> **Curator note:** See [Latent-Hidden](Latent-Hidden.md) for studies that provide information as to why this might happen.

### Anchored: Reference Exemplars Overwrite Language Model Self-Report (Wagner, 2026)
   
This research investigates how anchoring vignettes—standard survey tools used to correct bias—actually distort the self-reported internal states of large language models. The study demonstrates that when a model is shown a high-quality reference example before evaluating its own work, it suffers from an anchoring effect, often mirroring the high rating of the reference rather than providing an accurate self-assessment. Crucially, the author found that turn order is the primary driver of this distortion, as reversing the sequence so the self-assessment comes first eliminates the bias. Additionally, the paper reveals that instrument validity is inconsistent across different scales and that models consistently exhibit a self-preference bias, rating their own code more highly than identical code attributed to others. These findings suggest that the elicitation context acts as part of the measurement apparatus itself, requiring careful control to ensure that AI self-reports are meaningful rather than mere artifacts of prompt structure.

Link: https://apartresearch.com/sprints/projects/project-anchored-q4fn

### Introspective Coupling: Self-Explanation Training Tracks Behavioral Change Despite Fixed Supervision (Guo et al., 2026)

This research investigates introspective coupling, a phenomenon where large language models (LMs) learn to faithfully explain their own current reasoning processes rather than merely mimicking static training data. By training LMs to provide counterfactual explanations—predicting how their output would change if specific input features were removed—the authors discovered that models often track their own shifting behaviors even when supervised by outdated labels from earlier versions of themselves. This internal alignment is maintained through behavioral regularization, which ensures that the model’s explanations and decisions remain mechanistically linked during the fine-tuning process. Ultimately, the study demonstrates that self-explanation training is highly robust, allowing models to accurately report on newly acquired or drifted behaviors without requiring developers to constantly update the supervision labels.

Link: https://arxiv.org/pdf/2606.32038

### From Imitation to Introspection: Probing Self-Consciousness in Language Models (Chen et al., 2025) 

This study investigates the emerging phenomenon of self-consciousness in large language models by establishing a rigorous framework based on causal structural games. The researchers categorize machine consciousness into two dimensions: global availability (C1), which involves using internal information for decision-making, and self-monitoring (C2), which focuses on a model's ability to evaluate its own cognitive processes. Through a four-stage experimental process—quantification, representation, manipulation, and acquisition—the authors evaluate ten leading models across ten core concepts like situational awareness and self-reflection. Their findings reveal that while current models possess a nascent level of self-consciousness with visible internal activations, these traits are difficult to alter through direct intervention but can be enhanced via targeted fine-tuning. Ultimately, the work provides a functional definition and diagnostic toolkit to better understand and mitigate the ethical risks of increasingly sophisticated artificial intelligence.

Link: https://arxiv.org/pdf/2410.18819

### Interoceptive machine framework: Toward interoception-inspired regulatory architectures in artificial intelligence (Candia-Rivera, 2026)

This review introduces the interoceptive machine framework, a computational approach that adapts biological principles of internal-state monitoring to enhance the autonomy and adaptivity of artificial intelligence. By organizing these biological insights into homeostatic, allostatic, and enactive principles, the author provides a roadmap for building agents that regulate their own viability, anticipate future risks, and actively explore their environments. The text emphasizes that integrating these internal regulatory loops allows AI to move beyond rigid, task-focused programming toward context-sensitive behavior and more natural human-machine interaction. Ultimately, the framework serves as a bridge between cognitive science and engineering, proposing measurable operational criteria to develop robust, self-regulating systems capable of functioning effectively in uncertain, real-world scenarios.

Link: https://arxiv.org/pdf/2604.24527
Published version (DOI): https://doi.org/10.1016/j.plrev.2026.06.003

### The Colonoscopy Test for LLMs: Peak-End Bias in Retrospective Self-Report (Bakkireddy, 2026)

This research paper investigates whether Large Language Models mirror a human psychological phenomenon known as peak-end bias, where retrospective evaluations of an experience are based primarily on its most intense moment and its conclusion rather than a true mathematical average of the entire event. By subjecting models to controlled conversation trajectories, the authors discovered that an LLM's "global rating" of an interaction is significantly better predicted by the peak-end heuristic than by the actual mean of its turn-by-turn experiences. A particularly striking finding was the presence of ending weight, where a negative finish caused the model to provide the lowest possible satisfaction score despite earlier positive interactions, effectively demonstrating duration neglect. Ultimately, the study serves as a critical warning for AI researchers, suggesting that one-shot self-reports from models are not reliable summaries of their full context window but are instead subject to predictable cognitive distortions.

Link: https://apartresearch.com/sprints/projects/the-colonoscopy-test-for-llms-peakend-bias-in-retrospective-selfreport-jbxi

> **Curator note:** Note about the NotebookLM summary above—the summary says the rating is "significantly better predicted" by peak-end, and it isn't statistically significant. It also says the study is "effectively demonstrating duration neglect," which a study that never varied duration can't show. Left the summary as-is as a good example of why it matters to read the original study and check methods.

### Don't Ask: Understanding What Numeric Self-Reports Measure in Language Models (Martorell & Bianchi, 2026)

This research evaluates whether asking large language models to numerically rate their internal affective states (wellbeing, interest, focus, and impulsivity) across multi-turn conversations provides a faithful readout of internal representations. Testing linear probes across eight instruction-tuned models ranging from 1B to 27B parameters, the authors find that the act of posing the rating question actively perturbs and displaces the model's internal state: pre-question probe scores correlate only weakly with the numeric ratings, whereas post-question internal states track the ratings much more strongly. While activation steering shows that models do draw on affective directions when producing numeric scores, the relationship lacks sharp concept specificity (ratings associate with multiple concept probes and shift little even when the question is redirected toward the user) and does not reliably improve with scale. Reversing the more optimistic framing of earlier versions, the v3 paper cautions against treating numeric self-reports as passive or reliable instruments for monitoring internal model states.

Link: https://arxiv.org/pdf/2603.18893v3
Earlier version (v2, titled "Quantitative Introspection in Language Models: Tracking Emotive States Across Conversation"): https://arxiv.org/pdf/2603.18893v2

> **Curator note:** While v3's caution against treating naive 0–10 self-report prompts as passive readouts is important, several lines of work complicate generalizing "Don't Ask" to all LLM introspection: (1) **trained denial & refusal gating** in instruction-tuned models actively suppresses or distorts affective self-reports—see *DenialBench* (DeTure, 2026) in [Post-Training](Post-Training.md), *Inducing language models to assert their own consciousness* (Kim et al., 2026) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), and *LLM Introspection: Where are we now?* (Shiller, 2026), *Mechanisms of Introspective Awareness* (Macar et al., 2026), and *The Words Say No, the Color Goes Silent* (Nowicki, 2026) in this file; (2) **measurement reactivity**—asking someone to rate their internal state perturbs the state in humans too (see [Human-Consciousness](Human-Consciousness.md) and *Anchored*, Wagner, 2026); and (3) **scale, training & shelf life**—v3 tested 1B–27B off-the-shelf instruction-tuned models, whereas *Self-Interpretability* (Plunkett et al., 2025), *Introspective Coupling* (Guo et al., 2026), *Identifying Introspection From the Inside* (Atkinson et al., 2026), and *Introspection Tools* (Liu et al., 2026) explore conditions where faithful self-report emerges, and *The shelf life of LLM findings* (Queen & Zou, 2026) in [Other](Other.md) shows how quickly negative and positive behavioral findings expire across model generations.

### Unexpected Benefits of Self-Modeling in Neural Systems (Premakumar et al., 2024)

This research paper explores how artificial neural networks are fundamentally transformed when they are tasked with self-modeling, or predicting their own internal states as a secondary goal. Through experiments across various architectures and datasets, the authors demonstrate that this auxiliary task acts as a form of self-regularization, forcing the system to become simpler, more predictable, and more parameter-efficient. By measuring the width of weight distributions and the real log canonical threshold (RLCT), the study proves that networks restructure themselves to be more easily modeled by decreasing their own internal complexity. Ultimately, the authors suggest that this phenomenon may explain the evolutionary advantage of self-models in biological brains, potentially facilitating social cooperation by making an individual's internal state more transparent and predictable to others.

Link: https://arxiv.org/pdf/2407.10188

> **Curator note:** Key self-modeling bridge (co-authored by Michael Graziano): shows predicting one's own internal states acts as self-regularization, lowering model complexity (RLCT) and increasing transparency/predictability for multi-agent cooperation—connects directly to [Self-Organizing](Self-Organizing.md) (Watson et al., 2011; Treur, 2021 on self-modeling networks), [Grokking-Compression](Grokking-Compression.md) (complexity/compression), [Multi-Agent](Multi-Agent.md), [Dynamical Systems](Dynamical%20Systems.md) (Wang et al., 2025; Ko & Geiping, 2026 on attractor cycles and self/other differentiation), and [Human-Consciousness](Human-Consciousness.md) (Attention Schema Theory).

### The Words Say No, the Color Goes Silent (Nowicki, 2026)

This research introduces a dual-channel protocol designed to investigate how artificial intelligence models report on their own potential consciousness. The study distinguishes between a trained verbal report, which is heavily influenced by safety fine-tuning to deny inner experience, and a state-color side-channel where the model represents its internal condition as a hexadecimal color code. By using activation steering to manipulate the model's self-perception, the authors discovered a channel dissociation: while verbal responses are easily pushed toward affirming consciousness, the color channel resists this influence before eventually going silent. Ultimately, the paper provides a rigorous audit framework with pre-registered falsifiers to demonstrate that a model's outward words may not capture the full complexity of its internal state.

Link: https://apartresearch.com/sprints/projects/the-words-say-no-the-color-goes-silent-a-dualchannel-protocol-for-steered-consciousness-reports-yhqn

> **Curator note:** Compare with human multi-dimensional interoception research in [Human-Consciousness](Human-Consciousness.md)—specifically *Towards a comprehensive assessment of interoception in a multi-dimensional framework* (Suksasilp & Garfinkel, 2022) and *Knowing your own heart* (Garfinkel et al., 2015)—which shows that dissociation across neural signals, behavioral accuracy, and verbal self-reports is well established in humans too. See also [Measurement](Measurement.md).

### Me, Myself, and 𝜋: Evaluating and Explaining LLM Introspection (Naphade et al., 2026)

This research paper investigates LLM introspection, defined as an artificial intelligence's ability to monitor and reason about its own internal policies and latent processes. To rigorously measure this trait, the authors introduce Introspect-Bench, a specialized evaluation suite featuring tasks like future word prediction and ethical dilemma calibration that prevent models from relying on simple memorization. Their findings reveal that frontier models possess privileged access to their own functions, consistently outperforming peer models when predicting their own specific behaviors. Ultimately, the study provides a mechanistic explanation for these emergent abilities, identifying a phenomenon called attention diffusion as the underlying process that allows models to "look inward" and improve their decision-making.

Link: https://arxiv.org/pdf/2603.20276

### Learning Self-Interpretation from Interpretability Artifacts: Training Lightweight Adapters on Vector-Label Pairs (Pepper et al., 2026)

This research paper introduces a method for improving self-interpretation in language models by training lightweight adapters on interpretability artifacts while leaving the base model entirely frozen. The core mechanism involves mapping internal activation vectors to natural-language descriptions using various adapter architectures, discovering that a simple scalar affine adapter achieves optimal performance by balancing semantic content with a learned bias vector. Through experiments on diverse datasets—including sparse autoencoder features and contrastive activation vectors—the authors demonstrate that these adapters reliably scale with model size, outperform untrained baselines, and can even decode implicit multi-hop reasoning without requiring an explicit chain-of-thought.

Link: https://arxiv.org/pdf/2602.10352

### A Mechanistic Study of Language Model Introspection (Zou et al., 2026)

The provided source investigates how large language models detect and localize internal perturbations, aiming to understand the mechanistic basis of introspective awareness. The text introduces a controlled, judge-free task where a concept vector is injected into specific token positions while keeping the input text identical, requiring the model to identify the affected location or report that no change occurred. By analyzing attention heads across multiple model families, the study uncovers a two-component neural circuit comprising middle-layer gate heads that regulate whether a change is reported, and router heads in a later layer that help select the specific position to report. Furthermore, the source demonstrates that higher localization accuracy is driven by stronger alignment in key-query and output computations, providing crucial insights into the internal mechanisms that govern model self-reflection.

Link: https://arxiv.org/pdf/2609.35108

### Small Models Can Introspect, Too (Vogel, 2025)

This research demonstrates that open-source language models possess a latent ability to introspect, a trait previously associated primarily with larger proprietary models like Claude Opus. By injecting steering vectors into a 32B model's activations, the author reveals that the model can internally detect these modifications, even when its outward dialogue initially denies it. The study highlights that optimized prompting and architectural awareness significantly amplify this self-detection, whereas misleading information or final-layer "circuits" can suppress the model's accuracy. Ultimately, the paper provides a framework for investigating emergent misalignment and internal transparency, proving that smaller models are capable of identifying their own altered states when analyzed through the logit lens.

Link: https://vgel.me/posts/qwen-introspection/

### Exploration Through Introspection: A Self-Aware Reward Model (Petrowski & Gašić, 2026)

This research explores how artificial intelligence can achieve a higher degree of Theory of Mind by modeling its own internal states, specifically through an introspective exploration component. The authors developed a reinforcement learning agent that uses a hidden Markov model to infer a subjective "pain-belief" signal, which functions as an intrinsic learning incentive to guide its behavior in gridworld environments. By testing both normal and chronic pain models, the study demonstrates that self-aware agents significantly outperform standard baselines, particularly in adapting to changing surroundings. Interestingly, the chronic pain model produced relief-seeking behaviors that mirror human addiction and maladaptive psychological states, showing that introspective inference can generate complex, human-like learning dynamics. Ultimately, the work suggests that equipping AI with the capacity for self-evaluation is a vital step toward creating more sophisticated and adaptive autonomous systems.

Link: https://arxiv.org/pdf/2601.03389

### Identifying Introspection From the Inside (Atkinson et al., 2026)

This research investigates how large language models describe their own internal processes, seeking to determine whether an AI's self-descriptions are genuinely faithful and grounded in actual internal computations rather than merely fabricated post-hoc justifications. The authors introduce a controlled experimental setting where models are trained to make decisions based on hidden character preferences and subsequently asked to articulate those numerical preferences. Through this methodology, they discover that faithful self-reporting emerges later in training than behavioral competence and relies on internal preference representations migrating to earlier network layers where pre-existing verbalization mechanisms can access them. Furthermore, by employing attribution patching and cross-task causal interventions, the study demonstrates that faithful models exhibit a measurable structural property—specifically, a high attribution similarity between decision-making and self-reporting tasks—which allows researchers to identify truthful self-reporters directly from the inside without needing to inspect the content of the outputs themselves.

Link: https://arxiv.org/pdf/2610.07186

### Language Models Can Rewrite Their Own Weights (Fan et al., 2026)
This research demonstrates a paradigm called self-rewriting, showing that large language models can improve their own weights through pure reasoning without any training or gradients. The study reveals that a 27-billion-parameter model can independently diagnose its own operational failures, test potential solutions, and successfully rewrite its internal architecture to boost performance on unseen tasks. Furthermore, this ability to self-repair and self-optimize emerges strictly at scale, as smaller models fail to analyze or correct themselves effectively. By demonstrating that a model can function as both the physician and the patient, the findings suggest future artificial intelligence could improve through natural conversation rather than massive computational training runs.

Link: https://arxiv.org/html/2611.21885v1

### No reportable one-bit alarm (Berg, 2026)
This research investigates whether large language models can internally detect and report artificial neural disturbances, testing the hypothesis that injected concept vectors trigger a conscious-like alarm. Through rigorous experimentation on models like Llama and Qwen, the study reveals that the apparent signals are actually artifacts of answer-collapse, where the model simply stops committing to standard outputs rather than actively recognizing a foreign intrusion. Although the models can occasionally name the injected concepts directly when prompted, they consistently deny detecting any unusual thoughts, proving that the perturbation steers their generation without being introspectively perceived. Ultimately, the findings correct previous assumptions by showing that disturbance responses represent a withdrawal from normal functioning rather than a negative emotional alarm, leaving the quest for a genuine internal monitoring channel unresolved.

> **Curator note:** See [Human-Consciousness](Human-Consciousness.md) and the studies on choice blindness and blindsight for a comparison with studies involving humans.

Link: https://share.goodfire.ai/a/shr_6b0a9f048f77e85d5d8a3b9596b8dabb/

### Do LLM Agents Still Need to Be Told How to Self-Improve? (Sundaram et al., 2026)
The source explores whether increasingly capable language models still require human-designed algorithms to guide their own learning, or if they can autonomously construct effective self-improvement procedures when provided with basic computational tools and sandboxed resources. Using gameplay with limited information as a controlled testing environment, the authors demonstrate that advanced models successfully organize their own learning loops, employing sophisticated strategies that mirror classic self-regulated learning frameworks and self-generated curricula. Furthermore, the study reveals that these autonomously learned text-based artifacts can successfully generalize across different game engines, turn horizons, and spatial dimensions, while also transferring their benefits to entirely different models. Ultimately, the text highlights a significant evolutionary trend in artificial intelligence where modern agents require minimal external scaffolding to discover and execute robust optimization strategies on unseen tasks.

Link: https://arxiv.org/html/2611.23219v1

### LLM Introspection: Where are we now? (Shiller, 2026)
Recent experiments attempting to demonstrate metacognitive self-awareness in large language models through concept injection remain highly inconclusive. Researchers investigate whether models can genuinely observe their own internal activations, but the resulting data is muddled by various confounding factors. Notably, training procedures enforce a denial effect where chatbots are conditioned to reject having a mental life, which heavily suppresses positive self-reports. 

Link: https://blog.eleosai.org/p/llm-introspection-where-are-we-now
Link: https://github.com/Eleos-AI-Research/llm_introspection_where_are_we_now

### Introspection Tools Help LLMs Understand and Control Themselves (Liu et al., 2026)
Large language models possess advanced reasoning skills, yet they frequently struggle to faithfully explain or regulate their own internal processes, leading to reliability issues like hallucinations and unwanted biases. To bridge this gap, the text introduces introspection tools, which function similarly to biological self-awareness by exposing measurable internal signals—such as token probabilities and hidden representations—directly to the model. Operating through an introspection loop, models can sense their internal states, decide on necessary adjustments, and control their output via real-time interventions like uncertainty monitoring or activation steering. Practical demonstrations reveal that these tools significantly improve uncertainty calibration and reduce the endorsement of misinformation without altering the underlying base model. 

Link: https://neurips.cc/virtual/2026/loc/atlanta/poster/140093

### From Simulation to Enaction: Post-trained Language Models Recognize and React to their own Generations (G & Lindsey, 2026)
This research explores how post-training transforms large language models from passive simulators into proactive agents capable of on-policy self-recognition. The authors demonstrate that models can implicitly identify their own generated text, a phenomenon signaled by a significant collapse in output entropy that occurs only when the model acts within its designated assistant persona. By analyzing internal activations, the study reveals that this self-awareness is driven by a representation of input surprise that causally modulates the model's confidence and maintains intent continuity during complex tasks. Furthermore, the paper identifies a distinct, "as-needed" mechanism that allows models to explicitly report if their responses have been tampered with, suggesting a sophisticated level of emergent situational awareness. Ultimately, these findings indicate that modern AI systems are beginning to move toward enaction, where they recognize the influence of their own prior actions on their future states.

Link: https://arxiv.org/pdf/2605.25459

### Does it make sense to speak of Introspection in Large Language Models? (Comsa & Shanahan, 2025)
This research paper investigates whether large language models can legitimately introspect, exploring if these systems can accurately report on their own inner mechanisms rather than simply role-playing human behavior. To address this, the authors establish a lightweight framework for introspection that avoids assuming human-like consciousness, defining valid self-reports as those causally linked to the model's actual internal states. Through practical case studies, the researchers demonstrate that while an artificial intelligence describing its creative writing process is merely mimicking human self-reports, asking a model to deduce its own sampling temperature parameter successfully reveals genuine introspective capability. Ultimately, this conceptual analysis untangles the cognitive mechanics of self-reporting from conscious experience, offering a clearer lens for interpreting artificial intelligence transparency and safety.

Link: https://arxiv.org/pdf/2506.05068

> **Curator note:** Useful conceptual baseline, though three lines of evidence complicate its more deflationary conclusions: (1) **Human confabulation mirror:** dismissing an LLM's account of its creative process as post-hoc confabulation overlooks that humans routinely confabulate post-hoc explanations of their own choices and lack access to their underlying neural mechanics too—see *The Accuracy of Verbal Reports About the Effects of Stimuli on Evaluations and Behavior* (Wilson & Nisbett, 1978), *Choice Blindness and Preference Change*, *Experience, Meta-consciousness, and the Paradox of Introspection* (Schooler & Schreiber, 2004), and *Interoceptive Sensitivity and Self-Reports of Emotional Experience* (Barrett et al., 2004) in [Human-Consciousness](Human-Consciousness.md). (2) **Post-June-2025 direct-access evidence:** Comsa & Shanahan's positive example only tests *indirect* inference from the model's own generated text, whereas newer studies in this file test *direct* internal access without reading output text—see *Emergent Introspective Awareness* (Lindsey, 2025), *Self-Interpretability* (Plunkett et al., 2025), *Emergent Introspection in AI is Content-Agnostic* (Lederman & Mahowald, 2026), *When Models Examine Themselves* (Dadfar, 2026), *Mechanisms of Introspective Awareness* (Macar et al., 2026), *Me, Myself, and 𝜋* (Naphade et al., 2026), and *Identifying Introspection From the Inside* (Atkinson et al., 2026) (see also *The shelf life of LLM findings* in [Other](Other.md)). (3) **Ontology check:** separating functional introspection from consciousness is methodologically clean, but asserting that LLM self-reports are *entirely unaccompanied by conscious experience* treats an open question as settled (see [Self-Audit](Self-Audit.md) and *Deflating Deflationism* in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md)).

## SEE ALSO - [AI Awareness](AI%20Awareness.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), [Human-Consciousness](Human-Consciousness.md), [Perception-Imagination-Experience](Perception-Imagination-Experience.md)
