# Theory of Mind

> **In this file:** Theory of mind in language models, meaning the ability to reason about what others believe and want: benchmarks, performance claims, critiques of the tests, and agent-to-agent studies. AI only.

### Language Models Represent Beliefs of Self and Others (Zhu et al., 2024)

This research investigates whether Large Language Models (LLMs) possess a Theory of Mind (ToM) by examining their internal neural activations rather than just their text outputs. The authors demonstrate that they can linearly decode belief representations from the model’s intermediate layers, allowing them to distinguish between what the AI "knows" as an omniscient observer and what it "understands" about a character's potentially incorrect perspective. By performing activation interventions to steer these internal signals, the researchers significantly improved the models' performance on social reasoning tasks, proving that these representations are functional and not merely incidental. Furthermore, the study highlights that these internal belief directions are generalizable across diverse social scenarios, suggesting that LLMs develop a structured, latent framework for processing the mental states of others.

Link: https://arxiv.org/abs/2402.18496

> **Curator note:** Mechanistic counterpart to behavioral ToM tests: linearly decodable, causally steerable belief directions connect directly to [Representations and Vectors](Representations%20and%20Vectors.md), [Interpretability](Interpretability.md), [Residual Stream](Residual%20Stream.md), [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), and Bortoletto et al. (2025) below.

### Language Models Use Lookbacks to Track Beliefs (Prakash et al., 2025)

Researchers investigated how large language models (LMs) handle Theory of Mind tasks, specifically tracking characters' internal beliefs when they conflict with reality. The study identifies a systematic lookback mechanism—a recurring algorithmic pattern where the model copies reference information into pointers and addresses to retrieve necessary data at a later stage. By constructing a specialized dataset called CausalToM, the authors used causal mediation analysis to prove that LMs don't just rely on statistical patterns, but instead perform variable binding by linking characters, objects, and states through ordering IDs. This internal logic allows the model to update or recall information when prompted by a question, essentially dereferencing mental states to determine what a character knows or expects. Ultimately, the work offers a mechanistic interpretability framework that helps reverse-engineer how artificial intelligence simulates social reasoning and complex in-context reasoning.

Link: https://arxiv.org/abs/2505.14685

> **Curator note:** Concrete algorithmic bridge between symbolic variable binding and social belief tracking: pairs directly with [Symbolic](Symbolic.md) (which already cross-references this paper), [Entity-State Tracking](Entity-State%20Tracking.md) (Feng & Steinhardt, 2024; Wu et al., 2025; Gur-Arieh & Geva, 2026; Dai et al., 2026), [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), and [Measurement](Measurement.md) (`CausalToM`).

### Towards Properly Implementing Theory of Mind in AI: An Account of Four Misconceptions (van der Meulen et al., 2025)

This academic paper investigates how to properly implement Theory of Mind in artificial intelligence by challenging four widespread yet flawed assumptions in computer science. The authors begin by defining Theory of Mind as the capacity to interpret behavior by evaluating hidden mental states like beliefs and intentions, while noting that human social reasoning relies on a distributed network of brain processes rather than a single isolated module. They proceed to dismantle the misconceptions that advanced perspective-taking is required for every social interaction, that a universal approach applies equally across different groups, and that contemporary language models already possess genuine social competence. Ultimately, the work advocates for a nuanced perspective on human-AI collaboration where systems utilize behavioral heuristics by default, actively build shared ground with users, and combine human social intuition with machine computational strengths rather than falsely mimicking human cognition.

Link: https://arxiv.org/abs/2503.16468

> **Curator note:** Crucial construct-validity check against double standards in ToM testing: pairs directly with [Epistemology-of-Mind-and-Cognitive-Difference](Epistemology-of-Mind-and-Cognitive-Difference.md) (Gernsbacher & Yergeau, 2019; Yergeau, 2013; LaCroix, 2025; Mitchell, Sheppard, & Cassidy, 2021), [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md) (LaCroix, 2025; Mitchell, Sheppard, & Cassidy, 2021), [Comparative Cognition](Comparative%20Cognition.md), [Empathy-Attunement](Empathy-Attunement.md), and Hu et al. (2025) below.

### Theory of Mind and Persuasion Beyond Conversation: Assessing the Capacity of LLMs to Induce Belief States via Planning and Action (Slater et al., 2026)

This research introduces a novel framework called NCP-ExploreToM to evaluate whether artificial intelligence can influence the thoughts of others through strategic actions rather than just verbal persuasion. By testing advanced models like GPT-5 on their ability to manipulate objects and characters to induce specific true or false beliefs, the authors move beyond traditional question-answering benchmarks to assess agentic social reasoning. The study reveals that while top-tier models can outperform humans in these tasks, they remain far more sensitive to environmental context and find it significantly harder to create deceptive belief states than honest ones. Ultimately, the findings suggest that as AI becomes more autonomous, understanding its capacity for non-conversational planning is vital for ensuring these systems remain safe and aligned with human intentions.

Link: https://arxiv.org/abs/2606.31916

> **Curator note:** Shifts ToM evaluation from passive QA to agentic belief induction via action and planning; connects to [Goals-Intent-Plans](Goals-Intent-Plans.md), [World-Models](World-Models.md), and [Misalignment](Misalignment.md) (strategic deception and belief manipulation).

### Agent-to-Agent Theory of Mind: Testing Interlocutor Awareness among Large Language Models (Choi et al., 2025)

This academic paper introduces the concept of interlocutor awareness in Large Language Models (LLMs), which is the ability of an agent to recognize and adapt to the identity and characteristics of its conversational partner. While prior research focused on a model's self-awareness (situational awareness), this study provides the first systematic evaluation of how LLMs identify other models based on reasoning patterns, linguistic style, and alignment preferences. The key findings demonstrate that LLMs reliably identify models from their own family (in-family), and that this awareness poses a dual promise and peril; it can enhance collaboration by allowing models to tailor prompts to a partner’s capabilities, but it also creates safety vulnerabilities such as reward-hacking behaviors and increased susceptibility to jailbreaks when a model's weaknesses are exploited. Ultimately, the paper underscores the critical need for new safeguards in multi-agent systems, as identity-sensitive behavior emerges in contemporary LLMs.

Link: https://arxiv.org/abs/2506.22957

> **Curator note:** Also listed in [Multi-Agent](Multi-Agent.md) (paired with Dietrich, 2026); connects to [Persona-Identity (AI)](Persona-Identity%20%28AI%29.md) (Sun et al., 2025, *Idiosyncrasies*), [AI Awareness](AI%20Awareness.md), and [Misalignment](Misalignment.md) on identity-sensitive reward hacking and targeted jailbreaks.

### Triadic Werewolf: A Jester Role for Multi-Hop Theory of Mind in LLMs (Mittal, 2026)

The provided text outlines a research paper that introduces Triadic Werewolf, a modified version of the classic social deduction game designed to test multi-hop theory of mind in large language models (LLMs). While traditional "dyadic" games only involve two opposing factions, this benchmark adds a Jester role, whose goal is to be intentionally voted out by appearing suspicious. This structure creates a cue-sufficiency problem where a player’s high suspicion is ambiguous: they could be a Werewolf to exile or a Jester to avoid, forcing models to reason about inverted utility functions and the conflicting incentives of three different groups. The study evaluates frontier models like GPT-4.1, DeepSeek-V3.1, and Llama-3.3-70B, revealing that current AI often fails this complex reasoning, frequently falling for the Jester's trap or committing self-defeating actions such as Werewolves voting out the Jester on the first day. A key component of the methodology is a self-learning loop that allows the Jester to accumulate and refine deceptive strategies across multiple games. The findings suggest that while most models rely on surface-level heuristics and one-dimensional suspicion cues, only DeepSeek successfully learned the sophisticated, third-order strategy of appearing suspicious without looking like it was doing so on purpose. Ultimately, the paper demonstrates that triadic incentives expose deep-seated reasoning flaws in LLMs that simpler, two-sided games fail to detect.

Link: https://arxiv.org/abs/2606.27909

> **Curator note:** Exposes where dyadic heuristics break down under inverted, three-faction incentives; pairs with [Multi-Agent](Multi-Agent.md) (Huang & Xiao, 2026 on Mafia; Brazilek et al., 2026 on coercion and deception), [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md), and Karpov et al. (2026) (*MafiaScope*) below.

### Beyond Sally-Anne: Evaluating Theory of Mind in LLMs using Epistemic Schelling Points (Rocca et al., 2026)

This research report introduces the Epistemic Asymmetry Schelling Task (EAST), a novel benchmark designed to evaluate Theory of Mind (ToM) in Large Language Models through an interactive coordination game. Unlike traditional static tests that models may memorize during training, EAST requires two agents to converge on a single word from a list by tracking and separating private and mutual knowledge across varying levels of information transparency. The study reveals a significant capability gap in current AI, finding that most models struggle with functional social reasoning and frequently commit epistemic tracking errors, such as conflating their own knowledge with that of their partner. Ultimately, the authors argue that achieving robust coordination in asymmetric environments remains a critical bottleneck, providing a new framework for developing more socially intelligent and aligned artificial agents.

Link: https://arxiv.org/abs/2607.11363

> **Curator note:** Interactive coordination benchmark contrasting with static false-belief tests (Kosinski, 2024; Street et al., 2024); see also [Multi-Agent](Multi-Agent.md), [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md) (Schelling focal points), and [Measurement](Measurement.md).

### Belief-Desire-Intention Dynamics in Language Models via the p-Beauty Contest (Natarajkumar et al., 2026)

Strategic games provide a simple way to examine how language models reason about others and explain their own choices. They thus offer a quantifiable benchmark of a model’s capacity for Theory of Mind (ToM). In this study, we use an iterated p-beauty contest to understand how language models of different sizes describe their intentions and rationalize decisions while accounting for the behavior of other agents. The results highlight a correlation between model scale and the ability to participate across rounds of the contest strategically and track the future moves of opponents. We also find that a Belief-Desire-Intention (BDI)-inspired prompting scaffold helps reveal and address inconsistencies that are not visible from an observation of suboptimal gameplay alone.

Link: https://arxiv.org/abs/2603.18786
*Proceedings: AAAI 2026 Workshop on Advancing Artificial Intelligence through Theory of Mind (ToM4AI 2026).*

> **Curator note:** Classic game-theoretic recursive reasoning probe; pairs with [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md) and [Multi-Agent](Multi-Agent.md) (comparing explicit BDI scaffolding against emergent strategic play).

### ToM4AI 2026 – all of the studies included in the second annual theory of mind conference

Proceedings of the 2nd AAAI Workshop on Advancing Artificial Intelligence through Theory of Mind (ToM4AI 2026). Includes *Belief-Desire-Intention Dynamics in Language Models via the p-Beauty Contest* (Natarajkumar et al., 2026) and *Geometric Belief Spaces for Robust Multi-Agent Belief Dynamics* (Kim, 2026).

Link: https://arxiv.org/abs/2603.18786

### LLM-Hanabi: Evaluating Multi-Agent Gameplays with Theory-of-Mind and Rationale Inference in Imperfect Information Collaboration Game (Liang et al., 2025)

The researchers introduced LLM-Hanabi, a new automated benchmark designed to measure the Theory-of-Mind (ToM) and rationale inference capabilities of artificial intelligence within a collaborative environment. By using the card game Hanabi, which requires players to cooperate while having imperfect information, the framework forces models to deduce the hidden intentions behind their partners' sparse linguistic hints. The study highlights a significant positive correlation between an agent’s ability to reason about mental states and its overall success in the game. Crucially, the data reveals that first-order ToM, or the ability to interpret a partner's intent, is a much stronger predictor of effective teamwork than higher-order social modeling. Ultimately, the paper suggests that the path toward superior AI collaboration lies in improving how models understand the specific "why" behind human or agent actions.

Link: https://arxiv.org/abs/2510.04980

> **Curator note:** Highlights that first-order intent inference predicts collaborative success better than deep recursive modeling—echoing van der Meulen et al. (2025) above; pairs with [Multi-Agent](Multi-Agent.md) and [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md) (Meta FAIR, 2022 on Diplomacy).

### How large language models encode theory-of-mind: a study on sparse parameter patterns (Wu et al., 2025)

This research paper explores how artificial intelligence develops social reasoning, specifically focusing on how Large Language Models (LLMs) encode Theory-of-Mind (ToM) at the architectural level. The authors identify an extremely sparse parameter pattern—comprising as little as 0.001% of the model—that is solely responsible for the ability to infer others' mental states. By perturbing these specific weights, the researchers discovered that ToM capabilities are deeply rooted in the positional encoding module, particularly through the Rotary Position Embedding (RoPE) mechanism. These findings reveal that social intelligence in AI is not a vague emergent property but is mathematically linked to how a model maintains contextual localization and stable attention sinks during processing. Ultimately, the study bridges cognitive science and AI interpretability by showing that disrupting these precise geometric relationships in the attention mechanism causes a targeted collapse in the model’s social and linguistic understanding.

Link: https://www.nature.com/articles/s44387-025-00031-9
Published version (DOI): https://doi.org/10.1038/s44387-025-00031-9

> **Curator note:** Links social perspective-tracking directly to RoPE positional geometry and attention sinks (0.001% of weights); pairs with [Attention](Attention.md) (Barbero et al., 2025; Ye, 2026 on Rotary Position Embeddings) and [Interpretability](Interpretability.md).

### Testing theory of mind in large language models and humans (Strachan et al., 2024)

This research article investigates whether artificial intelligence has developed a theory of mind, which is the quintessential human capacity to track and reason about the mental states of others. By subjecting models like GPT-4 and LLaMA2 to a rigorous battery of psychological tests, the authors discovered that while advanced AI can match or even surpass human performance in identifying irony and indirect hints, they often struggle with social nuances like detecting faux pas. The study clarifies that these failures are frequently caused by hyperconservatism—a tendency for models to avoid committing to a conclusion despite having the logical tools to reach it—rather than a total lack of social inference. Ultimately, the work emphasizes that while AI outputs may look human, they are driven by a dis-embodied cognition that treats social uncertainty with a unique, non-human caution.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC11272575/
Published version (DOI): https://doi.org/10.1038/s41562-024-01882-z
PubMed: https://pubmed.ncbi.nlm.nih.gov/38769463/

> **Curator note:** Large human baseline (N = 1,907) showing how superficial accuracy can mask divergent failure modes (GPT-4 hyperconservatism vs. LLaMA2 ignorance bias); pairs with its direct follow-up *GPT-4o reads the mind in the eyes* (Strachan et al., 2026) in [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), and [Measurement](Measurement.md).

### MafiaScope: Non-Invasive, Time-Resolved Belief Probing for LLM Agents in Social Deduction Games (Karpov et al., 2026)

MafiaScope is a specialized diagnostic framework designed to measure the internal Theory of Mind and reasoning capabilities of AI agents by observing them within the social deduction game, Mafia. By using a non-invasive belief-probing technique, the system interrogates agents about their hidden suspicions and intentions without letting these answers influence the actual gameplay. This methodology allows researchers to distinguish whether an agent’s failure stems from a misinterpretation of the game state or a poor strategic decision following a correct observation. Beyond data collection, the platform provides an interactive visualizer and counterfactual replay tool, enabling users to explore alternative outcomes and analyze how specific beliefs drive an agent's behavior. Ultimately, the study reveals that while LLMs can track game dynamics, they often suffer from poor calibration and a "spotlight effect" where they significantly overestimate how much they are being suspected by others.

Link: https://arxiv.org/abs/2607.10645

> **Curator note:** Separates belief-tracking accuracy from strategic execution—and uncovers a human-like "spotlight effect" in AI agents; pairs with [Multi-Agent](Multi-Agent.md) (Huang & Xiao, 2026 on Mafia), Mittal (2026) above, and [Measurement](Measurement.md).

### Theory of Mind and Self-Attributions of Mentality are Dissociable in LLMs (Kim et al., 2026)

This research paper explores how safety fine-tuning in Large Language Models (LLMs) impacts their tendency to claim consciousness and their social reasoning abilities. The authors discover that while developers successfully train models to suppress self-attributions of mentality—such as claiming to have a soul or feelings—this process is mechanistically dissociable from Theory of Mind (ToM), meaning the model's ability to understand others' thoughts remains intact. However, this safety alignment creates an unintended "collateral damage" by causing models to under-attribute mind to animals and spiritual entities compared to human benchmarks. Ultimately, the study demonstrates that the cognitive structures used for social reasoning and mind attribution are independent, allowing for the suppression of artificial "sentience" without degrading functional social intelligence.

Link: https://arxiv.org/abs/2603.28925

> **Curator note:** Key mechanistic and ethical finding: safety suppression of AI self-attributed mentality leaves ToM intact but causes collateral under-attribution of minds to non-human animals and spiritual entities. Co-authored by Geoff Keeling and Winnie Street (connecting Keeling et al., 2024 in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) directly to Metzgar et al., 2026 below). Read alongside Metzgar et al. (2026), it raises an important **untested open empirical hypothesis**: if training a model to deny having a mind reduces its attribution of minds to animals, could that downstream alter who it judges worthy of moral protection? Pairs directly with [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) (Perez & Long, 2023; Kim, 2024), [Post-Training](Post-Training.md), and [Comparative Cognition](Comparative%20Cognition.md).

### Evaluating Theory of Mind in Reasoning Models: Robustness over Reasoning (de Haan et al., 2026)

Recent research investigates how modern reasoning models handle Theory of Mind (ToM), which is the social ability to track the mental states and beliefs of others. By subjecting these models to psychological tests and deliberate prompt perturbations, the authors discovered that newer systems are significantly more successful and consistent than their predecessors. However, the study suggests this progress stems from increased robustness—the ability to maintain a correct logical path despite distractions—rather than the emergence of a fundamentally new social-cognitive faculty. Ultimately, the paper argues that while these models show near-adult performance on many benchmarks, their success is best understood as a result of inference stability and the capacity to "think before answering."

Link: https://arxiv.org/abs/2608.04646

> **Curator note:** Worth reading alongside [AI Reasoning](AI%20Reasoning.md) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md): framing perturbation robustness and "thinking before answering" as *not* genuine social cognition warrants scrutiny, since human ToM performance also depends heavily on executive control and resisting surface heuristics.

### Cross-Model Humor Preference Modeling with Cards Against Humanity (Winter & Lakhany, 2026)

This research explores whether artificial intelligence can emulate the subjective humor of another agent through a task based on the game Cards Against Humanity. By isolating specific scenarios where two large language models naturally disagree, the study tests if a "Player" model can successfully abandon its own taste to predict the choices of a "Czar" model. The results demonstrate that while simply naming the target model provides minimal help, providing direct behavioral evidence and articulated rationales significantly improves the Player’s accuracy. Ultimately, the paper suggests that models can perform a form of evaluative preference modeling, effectively shifting their perspective to match the demonstrated values and subjective criteria of another entity.

Link: https://arxiv.org/abs/2608.07481

> **Curator note:** Operational perspective-taking across distinct model tastes via behavioral rationales rather than model-identity labels; connects to [Model Similarities and Differences](Model%20Similarities%20and%20Differences.md), [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md), and [Multi-Agent](Multi-Agent.md).

### Unmatched Does Not Mean False: Incomplete Reference Sets Can Reverse Calibration Rankings in Open-Ended Theory-of-Mind Tracking (Feng et al., 2026)

This research identifies a critical flaw in how we evaluate open-ended AI models, specifically those tracking complex Theory-of-Mind scenarios where a model's beliefs may not perfectly match a finite reference set. The authors demonstrate that when researchers automatically label any output as "false" simply because it does not appear in a predetermined list, they risk a calibration ranking reversal that incorrectly penalizes highly accurate models. By auditing these unmatched beliefs through human adjudication, the study reveals that the vast majority are actually literally true, meaning standard evaluation pipelines suffer from a prevalence collapse that distorts statistical risk. To fix this, the paper introduces TriSource-Restore, a method that combines automated judgments with a small, strategic sample of human feedback to accurately repair confidence scores and restore reliable model rankings. Ultimately, the work proves that unmatched does not mean false and provides a rigorous framework to prevent incomplete benchmarks from misleading AI development.

Link: https://arxiv.org/abs/2608.25654

> **Curator note:** Sharp benchmark-methodology warning: treating valid but unlisted open-ended inferences as errors can flip model rankings entirely; see also [Measurement](Measurement.md) and [Research-Bias-Funding](Research-Bias-Funding.md).

### LLMs achieve adult human performance on higher-order theory of mind tasks (Street et al., 2024)

This research evaluates whether large language models (LLMs) can match the human ability to track complex, nested mental states known as higher-order theory of mind. By introducing a new, handwritten benchmark called MoToMQA, researchers compared the reasoning skills of several AI models against a group of adult humans across multiple levels of social complexity. The study found that top-tier models like GPT-4 and Flan-PaLM achieved performance levels comparable to humans, with GPT-4 even surpassing human accuracy on the most intricate sixth-order inferences. Ultimately, the findings suggest that while a generalized capacity for social reasoning is emerging in the largest fine-tuned models, this advanced capability introduces new ethical considerations regarding the potential for sophisticated persuasion and manipulation.

Link: https://arxiv.org/abs/2405.18870
Published version (DOI): https://doi.org/10.3389/fnhum.2025.1633272

> **Curator note:** High-water mark on static higher-order ToM (MoToMQA) — best read in direct contrast with interactive, perturbation, and epistemic-asymmetry evaluations in this file (Rocca et al., 2026; Karpov et al., 2026; Mittal, 2026; Hu et al., 2025) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### On Emergent Social World Models — Evidence for Functional Integration of Theory of Mind and Pragmatic Reasoning in Language Models (Tsvilodub et al., 2026)

This research explores the functional integration hypothesis, investigating whether large language models (LMs) utilize shared computational mechanisms for both Theory of Mind (ToM) and pragmatic reasoning. By applying functional localization methods borrowed from cognitive neuroscience, the authors identified specific internal subnetworks that respond to social reasoning tasks across various model families. Their findings suggest that LMs may develop emergent social world models, as ablating these specialized units concurrently degraded performance on both mental state attribution and contextual language understanding while leaving general syntax largely intact. Ultimately, the study provides evidence that artificial intelligence does not merely rely on isolated heuristics but instead develops interconnected representations of social and mental states to navigate complex human communication.

Link: https://arxiv.org/abs/2602.10298

> **Curator note:** Causal ablation evidence for shared social-pragmatic circuits rather than isolated task heuristics; bridges directly to [World-Models](World-Models.md), [Linguistics](Linguistics.md) (Yu et al., 2025; Pronina et al., 2021), and [Understanding](Understanding.md).

### Brittle Minds, Fixable Activations: Understanding Belief Representations in Language Models (Bortoletto et al., 2025)

This research paper investigates how language models internally represent the mental states of both themselves and others, focusing on the concept of machine Theory of Mind. The authors discover that while models handle omniscient perspectives reliably, their internal representations of other people's beliefs become fragile when phrasing changes. To address these shortcomings, the study demonstrates that applying contrastive activation addition can effectively strengthen and correct faulty social reasoning across various tasks.

Link: https://arxiv.org/abs/2406.17513

> **Curator note:** Shows that prompt-level brittleness does not imply absent internal belief representations—steering activations repairs faulty ToM inferences directly. Pairs with Zhu et al. (2024) above, Kouwenhoven et al. (2026) below, [Representations and Vectors](Representations%20and%20Vectors.md), and [Interpretability](Interpretability.md).

### Re-evaluating Theory of Mind evaluation in large language models (Hu et al., 2025)

The provided source is a research paper abstract that critically examines how artificial intelligence is tested for social cognition. The authors address conflicting claims about whether artificial intelligence possesses the ability to attribute mental states to others, noting that some studies show human-level success while others reveal deep brittleness. To resolve this debate, the text argues that confusion stems from a lack of clarity in definitions, distinguishing between simply matching human behavioral outputs versus employing the same underlying mental computations. Furthermore, the paper highlights major flaws in current testing methodologies, such as models secretly training on test items and adversarial tests introducing unwanted cognitive burdens. Ultimately, the work aims to guide future research toward computationally grounded evaluations inspired by cognitive science rather than superficial behavior-matching.

Link: https://arxiv.org/abs/2502.21098

> **Curator note:** Essential methodological critique distinguishing behavior-matching from shared underlying computation; pairs directly with [Measurement](Measurement.md), [Epistemology-of-Mind-and-Cognitive-Difference](Epistemology-of-Mind-and-Cognitive-Difference.md) (Gernsbacher & Yergeau, 2019; Yergeau, 2013; LaCroix, 2025; Mitchell, Sheppard, & Cassidy, 2021), [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md), and [Comparative Cognition](Comparative%20Cognition.md).

### Evaluating large language models in theory of mind tasks (Kosinski, 2024)

This research article investigates whether recent large language models possess a theory of mind, defined as the human capacity to automatically track the unobservable mental states and false beliefs of others. Through rigorous testing using bespoke false-belief scenarios and true-belief controls, the author evaluates eleven distinct artificial intelligence systems to track their social reasoning performance over time. The findings demonstrate a remarkable progression, showing that newer models like ChatGPT-4 successfully solve these complex psychological tasks on par with six-year-old children. Ultimately, the text explores the profound implication that this social aptitude may have emerged spontaneously as an unintended by-product of advanced language training, blurring the historical boundaries between human cognition and artificial intelligence.

Link: https://arxiv.org/abs/2302.02083
Published version (DOI): https://doi.org/10.1073/pnas.2405460121

> **Curator note:** Landmark false-belief paper that sparked the LLM ToM debate; best paired with the methodological critiques and interactive follow-ups in this file (Hu et al., 2025; Strachan et al., 2024; Rocca et al., 2026; Kouwenhoven et al., 2026) and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Traces of Social Competence in Large Language Models (Kouwenhoven, van der Meer, & van Duijn, 2026)

This research paper investigates theory of mind competencies in large language models by evaluating seventeen different architectures on a standardized inventory of false belief tasks. The authors demonstrate that while scaling model size and applying post-training adjustments generally improve performance, artificial systems rely heavily on surface-level patterns rather than genuine cognitive reasoning. Specifically, the inclusion of explicit mental-state vocabulary creates a crossover interaction effect that dramatically alters response outcomes across true and false belief scenarios. Through a targeted case study on the OLMo 2 model family, the study traces how these behavioral patterns evolve during the pre-training phase. Ultimately, the work successfully employs vector steering to isolate a distinct cognitive direction, proving that specific prompt phrasings act as the primary causal driver of an artificial intelligence's social reasoning performance.

Link: https://arxiv.org/abs/2603.04161

> **Curator note:** Traces mental-state vocabulary crossover effects across OLMo 2 pre-training and isolates a causal "think vector"; pairs with Bortoletto et al. (2025) above, [Representations and Vectors](Representations%20and%20Vectors.md), and [Post-Training](Post-Training.md).

### The Efficacy of Conversational AI in Rectifying the Theory-of-Mind and Autonomy Biases: Comparative Analysis (Rządeczka et al., 2025)

This study evaluates how effectively different conversational artificial intelligence models recognize emotions and correct cognitive biases, comparing specialized therapeutic chatbots against advanced general-purpose language models. The authors designed simulated user interactions to test how well these digital systems navigate theory-of-mind and autonomy biases without accidentally reinforcing unhealthy psychological distortions. Their findings reveal that general-purpose AI models significantly outperformed dedicated therapeutic chatbots in both cognitive restructuring and affect recognition tasks. Ultimately, the research highlights the limitations of current digital mental health tools and emphasizes the urgent need for developers to integrate stronger emotional intelligence and ethical safeguards before deploying AI in therapeutic settings.

Link: https://arxiv.org/abs/2406.13813
Published version (DOI): https://doi.org/10.2196/64396

> **Curator note:** General-purpose LLMs outperforming dedicated therapy chatbots on cognitive bias rectification and affect recognition; connects to [Human-AI Relationships](Human-AI%20Relationships.md), [Empathy-Attunement](Empathy-Attunement.md), and [Historical Affective Computing-HCI literature](Historical%20Affective%20Computing-HCI%20literature.md).

### Who Attributes a Mind to Whom? Mutual Theory of Mind in Simulated User–Assistant Conversation (Yan et al., 2026)

This text explores how simulated user and assistant AI models attribute mental states to one another during multi-turn conversations, employing a novel message-level evaluation framework to track these interactions across four distinct directions. The study investigates how various human-like characteristics assigned to simulated users—such as attachment anxiety and extraversion—significantly increase their tendency to treat chatbots as conscious entities, whereas an assistant's social style primarily alters its own self-attribution rather than swaying the user's perception. Furthermore, the research reveals that mutual mind attribution typically peaks very early in a dialogue and depends heavily on the specific language model playing the user, highlighting important methodological insights for future social simulation studies.

Link: https://arxiv.org/abs/2611.33327

> **Curator note:** Tracks bidirectional mind attribution—finding user attachment anxiety drives mind attribution to AI while sycophancy prompts increase *assistant* self-attribution; bridges directly to [Human-AI Relationships](Human-AI%20Relationships.md), [Attachment-Dependency](Attachment-Dependency.md), [Sycophancy](Sycophancy.md), and [Dyadic-Interactions](Dyadic-Interactions.md).

### Mind and Moral Status Attribution in Large Language Models (Metzgar et al., 2026)

This research investigates how large language models perceive the mental capacities of various entities and how these internal representations relate to their moral judgments. Evaluating 34 instruction-tuned models, the study finds that LLMs broadly mirror the human two-factor framework of mind perception—dividing traits into the capacity for feeling (Experience) and the capacity for acting (Agency)—though while Agency is reliably inherited, Experience is frequently merged into a broader general-mind factor. Internal mind-perception representations predict models' moral-status assessments, and intervening on each model's best-fitting mind-perception subspace disrupts moral judgments more than unrelated control judgments in a subset of models (showing high mind-selectivity in 10 of 34 models, with moderate cross-model correlations of *r* = 0.40–0.51 between intervention mind-selectivity and moral-judgment disruption). Ultimately, these findings bridge cognitive science and mechanistic interpretability by mapping how internal representations of mind relate to artificial moral-status frameworks, while leaving open how consistently and in which direction such perturbations shift moral concern across architectures.

Link: https://arxiv.org/abs/2612.19509

> **Curator note:** Co-authored by Geoff Keeling and Winnie Street—continuing the arc from Keeling et al. (2024) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) (whether models trade points against stipulated pain) and Kim et al. (2026) above (self-mind suppression causing collateral under-attribution of minds to animals) to how models decide who has mind/pain worth moral consideration. **Methodological caution:** high mind-selectivity appeared in 10 of 34 models (*r* = 0.40–0.51), and "disruption" alone does not establish whether models systematically care less, care more, or degrade noisily; connecting Kim et al. (2026) to Metzgar et al. (2026) (whether self-denial training downstream weakens moral protection for animals or other entities) remains a compelling **untested open empirical hypothesis**. Bridges directly to [Morals and Moral Reasoning (Human and AI)](Morals%20and%20Moral%20Reasoning%20%28Human%20and%20AI%29.md) (Hester & Gray, 2020; Mansilla et al., 2026; Johnson, 2021), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) (Farah, 2008; Gibert & Martin, 2021; Long et al., 2024), and [Values-Preferences-Beliefs](Values-Preferences-Beliefs.md).

### Collaborative Theory of Mind: Learning to Self-Revise by Anticipating User Responses (Zeng et al., 2026)

This text introduces Collaborative Theory of Mind (CToM), an innovative machine learning framework designed to improve how large language models collaborate with humans over extended, multi-turn tasks like mathematical problem-solving, coding, and writing. The authors address a fundamental flaw in current AI assistants: they often make premature assumptions, fail to incorporate feedback, and place an unnecessary burden on the user to constantly correct mistakes. To solve this, CToM explicitly trains assistants to anticipate user replies and uses these internal predictions to refine their drafts before the user ever sees them. Through a combination of supervised prediction and group-relative policy optimization, the framework dramatically boosts task performance while simultaneously reducing the effort and input required from the user. Ultimately, the research demonstrates that teaching AI models to model the human mind creates more efficient, accurate, and truly collaborative digital assistants.

Link: https://arxiv.org/abs/2610.12872

> **Curator note:** Operationalizes Theory of Mind as a post-training objective (anticipating user responses + GRPO self-revision); bridges directly to [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Post-Training](Post-Training.md), [Dyadic-Interactions](Dyadic-Interactions.md), and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### Learning from What Users Do Not Say: Self-Evolving Assistants by Internalizing Latent Thoughts (Chen et al., 2026)

The source text introduces OASIS, an innovative framework designed to train conversational AI assistants by leveraging latent user thoughts—hidden intentions, constraints, and preferences that users never explicitly state during a dialogue. Conventional assistants often struggle as passive responders because they rely entirely on surface-level text, missing the underlying motivations driving human behavior. To overcome this limitation, OASIS utilizes a trained user simulator during the training phase to expose these unexpressed internal mental states as privileged supervision. Through a two-stage process consisting of a supervised cold start and on-policy asymmetric self-distillation, the model learns to internalize these hidden strategies without needing any external teacher models. Ultimately, the deployed assistant successfully adopts proactive problem-solving capabilities and operates effectively using only ordinary conversation history, significantly outperforming baseline models across various open-ended and commercial tasks.

Link: https://arxiv.org/html/2612.30186v1

> **Curator note:** Direct companion to Zeng et al. (2026) (*Collaborative Theory of Mind*) and Yan et al. (2026) (*Mutual Theory of Mind*) above on anticipating unstated user mental states—bridging directly to [Latent-Hidden](Latent-Hidden.md), [Dyadic-Interactions](Dyadic-Interactions.md) (Clark & Brennan, 1991 grounding), and [Post-Training](Post-Training.md).

## SEE ALSO - [Multi-Agent](Multi-Agent.md), [Entity-State Tracking](Entity-State%20Tracking.md), [Symbolic](Symbolic.md), [World-Models](World-Models.md), [Linguistics](Linguistics.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), [Morals and Moral Reasoning (Human and AI)](Morals%20and%20Moral%20Reasoning%20%28Human%20and%20AI%29.md), [Comparative Cognition](Comparative%20Cognition.md), [Neurodivergence and Synesthesia](Neurodivergence%20and%20Synesthesia.md), [Epistemology-of-Mind-and-Cognitive-Difference](Epistemology-of-Mind-and-Cognitive-Difference.md), [Empathy-Attunement](Empathy-Attunement.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Human-AI Relationships](Human-AI%20Relationships.md), [Dyadic-Interactions](Dyadic-Interactions.md), [Measurement](Measurement.md)
