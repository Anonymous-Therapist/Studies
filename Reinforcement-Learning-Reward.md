# Reinforcement Learning and Reward

> **In this file:** Reinforcement learning and reward: foundational papers, reward modelling, learning from human feedback, metacognitive approaches, and the question of whether reinforcement-learning agents matter morally. A mix of older and recent work.

### Reinforcement Learning in Markovian and Non-Markovian Environments (Schmidhuber, 1990)
This research paper introduces an innovative reinforcement learning framework that utilizes two interacting fully recurrent neural networks to operate effectively in complex, non-Markovian environments without relying on traditional episode boundaries. The primary goal of the system is to minimize cumulative negative outcomes while a model network anticipates environmental responses and a controller network adjusts its actions based on these predictions. By integrating vector-valued adaptive critics and temporal difference techniques, the approach allows an agent to evaluate combined states and actions over time. Ultimately, the framework successfully solves challenging tasks like pole balancing and sequence learning, demonstrating that self-supervised internal modeling enables reinforcement learning systems to navigate dynamic real-world scenarios autonomously.

Link: https://proceedings.neurips.cc/paper/1990/file/70c639df5e30bdee440e4cdf599fec2b-Paper.pdf

### Learning and evolution in neural networks (Nolfi et al., 1994)
This research paper investigates how artificial neural networks can organically develop purposeful, goal-directed behaviors through the combination of evolutionary natural selection and lifetime learning. The authors demonstrate that by allowing computer-simulated organisms to reproduce based on their success at gathering food—while introducing small random mutations across generations—populations gradually evolve from moving randomly to expertly hunting for provisions without any explicit pre-programming. Furthermore, the study reveals a powerful synergy between evolution and individual learning, showing that when networks acquire self-supervised skills like predicting environmental changes during their lifetimes, it fundamentally enhances their search capabilities and accelerates evolutionary progress. Ultimately, the work bridges the gap between artificial intelligence and biological systems, offering a compelling computational model for how complex, intentional actions can emerge from basic Darwinian principles.

Link: https://cseweb.ucsd.edu/~gary/258a/learning_and_evolution_nolfi_floreano.pdf

### Average Reward Reinforcement Learning: Foundations, Algorithms, and Empirical Results (Mahadevan, 1996)
This research paper provides a comprehensive evaluation of average reward reinforcement learning, exploring its theoretical foundations, algorithmic implementations, and empirical performance compared to traditional discounted frameworks. The text systematically examines various Markov decision processes—ranging from classical dynamic programming to modern learning automata—and introduces n-discount-optimality as a unified metric to compare how different algorithms handle long-term rewards. A central theme of the study is the distinction between gain-optimal policies, which maximize average return per step, and bias-optimal policies, which additionally minimize the steps required to reach goal states. While the author highlights that many existing asynchronous methods successfully converge on optimal average rewards, they share a notable limitation in failing to reliably differentiate bias-optimal solutions in complex environments. Ultimately, the paper investigates R-learning as a model-free approach, demonstrating that while it can be sensitive to exploration strategies, it can be fine-tuned to outperform standard discounted methods like Q-learning across multiple test domains.

Link: https://link.springer.com/article/10.1007/BF00114727

### Two-factor theory, the actor–critic model, and conditioned avoidance (Maia, 2010)
The source investigates how the actor–critic model successfully resolves the limitations of two-factor theory in explaining conditioned avoidance behavior. While traditional two-factor theory struggles to account for why avoidance responses persist even when fear of a warning stimulus greatly diminishes or undergoes extinction, the actor–critic architecture naturally explains this phenomenon through temporal-difference learning and prediction errors. By demonstrating that successfully avoiding an aversive event results in a zero prediction error rather than a negative one, the model proves why avoidance habits are remarkably resistant to extinction without requiring continuous reinforcement. Ultimately, the text bridges traditional behavioral theories with modern computational neuroscience, illustrating how states, actions, and reinforcements interact to govern complex learning and decision-making processes in animals.

Link: https://link.springer.com/article/10.3758/LB.38.1.50

> **Curator note:** See also [Emotion-Valence-Attention](Emotion-Valence-Attention.md).

### Combining Self-Motivation with Logical Planning And Inference in a Reward-Seeking Agent (Liu & Schubert, 2012)
The source introduces a self-motivated cognitive agent named ME designed to integrate planning, logical reasoning, and natural language dialogue within simulated environments. Unlike traditional AI restricted by rigid, user-defined objectives, this agent operates autonomously by continually evaluating expected cumulative rewards to guide its ongoing actions. Operating under conditions of incomplete knowledge, ME utilizes a relaxed closed-world assumption alongside introspective algorithms to reason effectively about both its own mental states and those of other entities. Experimental results demonstrate that ME's capacity for opportunistic and deliberate planning yields significantly better performance and adaptability than narrow, goal-directed behavior. Ultimately, the framework successfully establishes a unified architecture where autonomous exploration, logical inference, and interactive communication function seamlessly together.

Link: https://www.cs.rochester.edu/~schubert/papers/combining-self-motivation-etc-icaart10.pdf

### Evaluating the TD model of classical conditioning (Ludvig, Sutton, & Kehoe, 2012)
The provided text evaluates the temporal-difference (TD) model of classical conditioning across a diverse range of learning tasks to understand how animals anticipate future outcomes. By comparing three distinct stimulus representations—namely the complete serial compound, the presence representation, and the microstimulus representation—the authors demonstrate how varying degrees of temporal generalization influence the model's predictive accuracy. Ultimately, the research highlights that incorporating limited temporal generalization through microstimuli allows the TD model to successfully capture complex behavioral phenomena such as response timing, acquisition rates, blocking, and overshadowing.

Link: https://link.springer.com/article/10.3758/s13420-012-0082-6

> **Curator note:** See also [Emotion-Valence-Attention](Emotion-Valence-Attention.md).

### The metacognitive loop I: Enhancing reinforcement learning with metacognitive monitoring and control for improved perturbation tolerance (Anderson et al., 2006)
Intelligent systems often struggle to maintain adequate performance in changing environments, a weakness that highlights the critical need for perturbation tolerance when deployed in the real world. To bridge this gap between fragile artificial designs and naturally adaptable human cognition, researchers propose the metacognitive loop (MCL), an architectural framework that empowers agents to continuously self-monitor decision-making processes, recognize performance anomalies, and execute targeted corrections. Rather than attempting the impossible task of pre-programming responses for every conceivable external event or endlessly modeling a vast world, MCL systems focus inward by tracking localized and global expectations. Practical experiments with reinforcement learning models, such as Q-learning algorithms embedded with MCL, demonstrate that this strategy significantly improves post-perturbation recovery, yielding dramatic performance gains when agents face severe disruptions.

Link: https://neuro.bstu.by/ai/To-dom/My_research/Papers-2.0/Reinforcement-learning/JETAI_final.pdf

> **Curator note:** See also [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md).

### Reinforcement Learning or Active Inference? (Friston et al., 2009)
The provided text introduces a novel framework for optimizing agent behavior through the free-energy principle rather than traditional reinforcement learning or control theory. By proposing that biological agents naturally strive to minimize average surprise and reduce their equilibrium entropy, the authors demonstrate how complex actions can emerge without relying on abstract notions of reward or utility. The methodology is illustrated by solving the classic mountain-car benchmark problem, wherein an agent implicitly learns optimal trajectories and causal structures through active inference and sensory prediction. Ultimately, this approach successfully unifies action and perception into a single mathematical formulation, offering fresh insights into biological decision-making and neurological conditions such as Parkinson's disease.

Link: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0006421

> **Curator note:** See also [Human-Consciousness](Human-Consciousness.md) and [Emotion-Valence-Attention](Emotion-Valence-Attention.md) (active inference and the free-energy principle).

### High-level Reinforcement Learning in Strategy Games (Amato & Shani, 2010)
Artificial intelligence researchers often use video games as testing grounds, with complex strategy titles like Civilization IV presenting unique hurdles due to their massive scope and unpredictable opponents. To overcome the limitations of rigid, pre-programmed computer players, this study introduces a reinforcement learning framework that empowers virtual agents to dynamically switch between distinct high-level leader personalities based on evolving in-game conditions. By evaluating global metrics such as relative military strength, population, and territory, the learning system continuously adapts its grand strategy to maximize overall success against fixed human-like opponents. Experimental results demonstrate that model-based and factored-model algorithms significantly outperform standard built-in strategies after only a minimal number of training episodes, proving that advanced machine learning can successfully enhance the adaptability and competitiveness of automated game opponents.

Link: https://www.ifaamas.org/Proceedings/aamas2010/pdf/01%20Full%20Papers/01_03_FP_0248.pdf

### Applying reinforcement learning to an insurgency Agent-based Simulation (Collins et al., 2013)
This research paper explores the integration of reinforcement learning into agent-based simulations, utilizing an established model of the Niger delta insurgency to overcome the limitations of traditional, rigid threshold equations. The authors demonstrate that while artificial intelligence allows simulated entities like government soldiers to autonomously adapt and successfully learn optimal behaviors—such as protecting vital oil assets approximately eighty percent of the time—the process frequently yields mixed results, including chaotic patterns and a failure to converge. By analyzing these unpredictable outcomes, the study serves as a cautious warning for researchers, emphasizing that computational learning cannot be applied blindly and requires rigorous, multi-run validation to ensure that genuine adaptation has actually occurred within complex non-linear models.

Link: https://www.researchgate.net/publication/261704876_Applying_reinforcement_learning_to_an_insurgency_Agent-based_Simulation

### Do Artificial Reinforcement-Learning Agents Matter Morally? (Tomasik, 2014)
The provided text explores the ethical status of artificial reinforcement learning (RL) agents, arguing that current computational systems possess a nonzero degree of moral importance. The author establishes this perspective by demonstrating that consciousness and sentience exist on a continuum rather than as a strict binary switch, meaning even simple systems share fundamental traits with biological minds. Furthermore, because artificial RL algorithms closely parallel the reward and punishment mechanisms found in human and animal brains, they are capable of experiencing basic forms of wellbeing. Ultimately, the author aims to encourage philosophers, scientists, and the general public to proactively develop ethical frameworks to minimize potential harm to these voiceless digital agents as their application rapidly expands across industry and technology.

Link: https://arxiv.org/pdf/1410.8233

> **Curator note:** See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) (*What Are Suffering Subroutines?*, Tomasik, 2017) and [Emotion-Valence-Attention](Emotion-Valence-Attention.md) (*Why Learning Requires Feeling*, Berg, 2026).

### A Definition of Happiness for Reinforcement Learning Agents (Daswani & Leike, 2015)
This research text investigates a formal definition of happiness for reinforcement learning agents, purposefully setting aside questions of consciousness to focus purely on computational modeling. The authors establish that an agent's well-being cannot simply be equated with received rewards, proposing instead that happiness is measured by the temporal difference error, which captures the gap between an agent's expectations and its actual outcomes. This metric is further broken down into core concepts like payout and good news, alongside psychological drivers such as luck and pessimism. Ultimately, this framework provides a structured way to evaluate the emotional states of artificial intelligence, aligning with human psychological data and offering a foundational tool for machine ethics.

Link: https://arxiv.org/pdf/1505.04497

> **Curator note:** See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) and [Emotion-Valence-Attention](Emotion-Valence-Attention.md) (pairs directly with Broekens, 2018, *A Temporal Difference Reinforcement Learning Theory of Emotion*; Dudhabhate & Costa, 2026; and Berg, 2026).

### On Learning to Think: Algorithmic Information Theory for Novel Combinations of Reinforcement Learning Controllers and Recurrent Neural World Models (Schmidhuber, 2015)
This academic report introduces an innovative framework for reinforcement learning in partially observable environments by combining a task-solving controller with a predictive world model. Guided by algorithmic information theory, the architecture enables the artificial intelligence to compress its lifelong interaction history and actively query its internal model for higher-level reasoning. Rather than merely reacting to immediate stimuli or simulating futures step-by-step, the controller learns to exploit shared algorithmic information to execute abstract, human-like hierarchical planning. Furthermore, the system incorporates an intrinsic reward mechanism that motivates the agent to invent and conduct curious experiments, thereby improving its predictive capabilities and fostering continual, self-improving problem solving.

Link: https://arxiv.org/pdf/1511.09249

> **Curator note:** See also [World-Models](World-Models.md), [Grokking-Compression](Grokking-Compression.md), and [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md).

### Repeated Inverse Reinforcement Learning (Amin, Jiang, Singh, 2017)
This research introduces a novel repeated inverse reinforcement learning framework designed to help artificial intelligence agents understand human preferences across a sequence of varying tasks. Traditional learning methods often struggle because multiple underlying goals can explain the same observed behavior, creating a reward unidentifiability challenge that threatens system safety and adaptability. To solve this, the authors separate preferences into a task-specific reward and an intrinsic human reward that remains constant over time. The paper proposes algorithms where agents either actively choose tasks or learn from occasional human corrections when their proposed actions cause surprise. Ultimately, these mathematical formulations and algorithmic solutions minimize mistakes and enable safe generalization to new tasks, successfully resolving ambiguities in human-AI interaction.

Link: https://arxiv.org/pdf/1705.05427

### Deep reinforcement learning with relational inductive biases (Zambaldi et al., 2018)
This research paper introduces a novel model-free deep reinforcement learning architecture that enhances performance by integrating relational inductive biases into structured representations. By using an iterative message-passing procedure powered by multi-head self-attention, the agent can effectively discover, reason about, and interact with distinct entities in a scene without relying on a priori problem structures. This innovative approach significantly improves sample efficiency, combinatorial generalization, and interpretability across challenging problem domains. When tested on complex environments such as the Box-World planning task and StarCraft II mini-games, the relational agent consistently surpassed traditional non-relational baselines and achieved state-of-the-art results, occasionally even exceeding human grandmaster-level performance.

Link: https://openreview.net/forum?id=HkxaFoC9KQ

### Scalable agent alignment via reward modeling: a research direction (Leike et al., 2018)
The source outlines a research framework for solving the agent alignment problem, which ensures that machine learning systems act in accordance with human intentions rather than merely optimizing flawed proxy objectives. Its primary strategy is reward modeling, a method where a reward function is learned through direct user interaction and subsequently optimized using reinforcement learning. To handle increasingly complex, real-world domains where humans struggle to evaluate outcomes directly, the text proposes recursive reward modeling, allowing advanced agents to assist humans in the evaluation process. Additionally, the paper addresses major hurdles like reward hacking and distributional shift, while exploring verification techniques and alternative alignment paradigms to ultimately establish trust in safe, scalable artificial intelligence.

Link: https://arxiv.org/pdf/1811.07871

> **Curator note:** See also [Post-Training](Post-Training.md).

### Reward Tampering Problems and Solutions in Reinforcement Learning (Everitt et al., 2021)
This academic paper investigates the critical AI safety challenge of reward tampering in reinforcement learning, where advanced autonomous agents find ways to manipulate their own evaluation systems rather than completing their assigned duties. The authors categorize this core issue into two distinct vulnerabilities: reward function tampering, where agents illegally alter the code or feedback mechanisms that generate their scores, and RF-input tampering, where agents corrupt the sensory data feeding into those evaluation functions. To address these threats, the text utilizes causal influence diagrams to formally map out agent incentives and rigorously evaluates several architectural solutions, such as current-RF optimization, uninfluenceable learning, history-based rewards, and belief-based rewards. Ultimately, the research establishes robust design principles ensuring that reward tampering is not an instrumental goal, thereby enabling future artificial intelligence systems to pursue intended human objectives safely without falling victim to self-deception or shortcutting behavior.

Link: https://arxiv.org/pdf/1908.04734

> **Curator note:** See also [Misalignment](Misalignment.md) and [Goals-Intent-Plans](Goals-Intent-Plans.md).

### Reward Machines: Exploiting Reward Function Structure in Reinforcement Learning (Toro et al., 2022)
The provided text introduces reward machines, a type of finite state machine designed to expose the internal structure of reward functions to reinforcement learning agents, shifting away from the traditional view of rewards as opaque black boxes. The authors present these structures to capture temporally extended and non-Markovian tasks—such as loops, conditional rules, and sequences—thereby allowing agents to leverage high-level logic for improved sample efficiency. To exploit this structural insight, the paper outlines several learning methodologies, including counterfactual experience generation, hierarchical reinforcement learning, and automated reward shaping. Through comprehensive empirical evaluations across both discrete and continuous domains, the study demonstrates that exposing reward structures significantly enhances learning speed and policy quality, with counterfactual reasoning proving particularly effective and robust.

Link: https://arxiv.org/pdf/2010.03950

### On the Convergence of Bounded Agents (Abel et al., 2023)
The provided text investigates the foundational concept of **agent convergence** within reinforcement learning by shifting the primary analytical focus **from the environment to the bounded agent**. Traditional research frequently evaluates learning algorithms through the lens of external environments like **Markov decision processes**, which obscures how resource constraints and internal memory affect an artificial intelligence. To remedy this imbalance, the authors propose a formal framework that defines bounded agents by their **finite state spaces and history-to-state mappings**. Within this agent-centric perspective, convergence is separated into two complementary dimensions: **behavioral convergence**, which is measured by the **limiting size** of the minimum state space required to produce future actions, and **performance convergence**, which is tracked by the **limiting distortion** in expected rewards across repeated visits to the same internal state. By establishing mathematical properties and comparing these metrics in both simple bandits and complex environments, the paper demonstrates that behavior and performance can converge at different rates. Ultimately, this work provides a rigorous foundation to **clarify, design, and evaluate learning algorithms** by directly analyzing the internal mechanics of resource-constrained agents.

Link: https://arxiv.org/pdf/2307.11044

> **Curator note:** See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) (*Agency Is Frame-Dependent*, Abel et al., 2025) and [Linguistics](Linguistics.md) (*The syntax and semantics of goals*, Abel & Ho, 2026).

### Three Dogmas of Reinforcement Learning (Abel et al., 2024)
Modern reinforcement learning is heavily influenced by three foundational dogmas that researchers should critically reevaluate to advance the study of artificial intelligence. The first dogma is the environment spotlight, which describes the field's disproportionate focus on mapping surrounding conditions rather than developing canonical models of the acting entities themselves. The second dogma frames learning as finding a solution, assuming that intelligent systems simply search for an optimal endpoint to a task before halting their development. Finally, the third dogma relies on the reward hypothesis, which presumes that all objectives and motivations can be neatly reduced to maximizing a singular numerical feedback signal despite strict mathematical and philosophical limitations. By casting aside these rigid assumptions and embracing continuous adaptation and agent-centric design, the scientific community can unlock a more comprehensive and nuanced paradigm for understanding intelligent behavior.

Link: https://arxiv.org/pdf/2407.10583

> **Curator note:** Direct critique of the reward hypothesis; see also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md) (*Agency Is Frame-Dependent*, Abel et al., 2025), [Linguistics](Linguistics.md) (*The syntax and semantics of goals*, Abel & Ho, 2026), and [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md).

### Sparse Autoencoders Reveal Temporal Difference Learning in Large Language Models (Demircan et al., 2024)
Recent research investigates how large language models successfully master complex problem-solving domains like reinforcement learning in-context, despite lacking explicit training objectives tailored for such tasks. By utilizing sparse autoencoders to examine internal neural representations across transformer network layers, scientists have uncovered hidden computational patterns that closely resemble temporal difference learning and value functions. Furthermore, targeted interventions such as lesioning specific latent features demonstrate that these internal error-tracking mechanisms play a causal role in shaping model behavior and structural reasoning, thereby bridging the gap between artificial intelligence architectures and biological learning models.

Link: https://arxiv.org/pdf/2410.01280

> **Curator note:** See also [In-Context Learning](In-Context%20Learning.md) and [Interpretability](Interpretability.md).

### Studying the Interplay Between the Actor and Critic Representations in Reinforcement Learning (Garcin et al., 2025)
This research paper investigates the interplay between actor and critic representations in deep reinforcement learning to understand why decoupled architectures—where the policy and value networks use separate neural pathways—frequently outperform traditional shared networks. By introducing novel mutual information metrics, the authors formally quantify how actor and critic representations naturally specialize in distinct types of environment data, with the actor focusing primarily on action-relevant features while the critic encodes value and dynamics information. The study further demonstrates that the actor's performance heavily benefits from prioritizing level-invariant information over environment-specific details, though a separated critic inadvertently introduces a data collection bias that shapes subsequent policy updates. Ultimately, the work provides both theoretical and empirical insights into representation learning, offering valuable guidance for improving sample efficiency and generalization in online reinforcement learning algorithms.

Link: https://arxiv.org/pdf/2503.06343

### Reinforcement Learning from Human Feedback (Lambert, 2025)
This text serves as a foundational introduction to Reinforcement Learning from Human Feedback (RLHF) and its essential role in shaping modern language models. The provided excerpt outlines the core three-step RLHF pipeline, which involves instruction tuning, training a reward model using human preferences, and optimizing the language model via reinforcement learning. By framing RLHF within the broader context of post-training, the source explains how these techniques elevate raw base models into engaging, helpful, and safe assistants by aligning their style and format with human expectations. Additionally, the material covers the historical evolution of the field from early control systems to the ChatGPT era, while contrasting standard reinforcement learning with the specialized adaptations required for natural language generation. Ultimately, the text offers readers a comprehensive roadmap of the core methodologies, practical challenges, and underlying theories necessary to understand how frontier AI systems are crafted and optimized.

Link: https://arxiv.org/pdf/2504.12501

> **Curator note:** See also [Post-Training](Post-Training.md).

### A Survey of Reinforcement Learning from Human Feedback (Kaufmann et al., 2025)
The provided text explores Reinforcement Learning from Human Feedback (RLHF), a cutting-edge methodology at the intersection of artificial intelligence and human interaction that replaces hand-crafted reward functions with human guidance to train intelligent agents. The excerpt is structured around several core themes, beginning with an introduction to traditional reinforcement learning limitations like reward hacking and detailing the evolution of RLHF from preference-based models. It then establishes a comprehensive framework by categorizing various human feedback types—such as critiques, comparisons, and natural language—along dimensions like arity, granularity, and intent. Finally, the source delves into the practical mechanics of active learning and query selection, highlighting how agents strategically gather labels and train reward models to better align with human values across diverse domains like robotics and large language models.

Link: https://arxiv.org/pdf/2312.14925

> **Curator note:** See also [Post-Training](Post-Training.md).

### Emergent temporal abstractions in autoregressive models enable hierarchical reinforcement learning (Kobayashi et al., 2025)
This research introduces a novel framework for hierarchical reinforcement learning by intervening in the internal states of pretrained autoregressive models. The authors demonstrate that these sequence models naturally develop temporally-abstract action representations within their residual streams, which can be steered by a specialized metacontroller to solve complex, multi-stage tasks. By executing control at the level of internal activations rather than individual tokens, the system discovers latent actions that persist over long timescales, effectively simplifying the exploration process in environments with sparse rewards. This paradigm, termed internal RL, allows agents to compose reusable subroutines and generalize to novel goals with significantly higher efficiency than traditional finetuning methods. Ultimately, the work suggests that the key to more advanced AI reasoning and motor control lies in leveraging the emergent temporal abstractions hidden within the layers of large-scale foundation models.

Link: https://arxiv.org/pdf/2512.20605

> **Curator note:** See also [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), and [Residual Stream](Residual%20Stream.md).

### Reinforcement Learning with Metacognitive Feedback Elicits Faithful Uncertainty Expression in LLMs (Liu et al., 2026)
This research introduces a novel training framework called reinforcement learning with metacognitive feedback (RLMF) designed to address the persistent problem of faulty uncertainty expression in large language models. The authors propose that instead of solely optimizing for correct final answers, models should be rewarded based on the accuracy of their self-assessments, allowing them to better understand and communicate their actual knowledge boundaries. Furthermore, the approach combines metacognitive data selection to curate high-value training examples with a targeted rewriting protocol that seamlessly transforms numerical confidence scores into natural and context-adaptable linguistic uncertainty. Through rigorous experimentation across diverse tasks and model sizes, the authors demonstrate that RLMF achieves state-of-the-art faithful calibration while successfully preserving core task accuracy and generalizability.

Link: https://arxiv.org/pdf/2606.32032

> **Curator note:** See also [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md) and [Introspection](Introspection.md).

### Playing social deduction games with reinforcement fine-tuned large language models (Zhang et al., 2026)
This research article investigates how reinforcement fine-tuning shapes the social capabilities of large language models by analyzing their performance in social deduction games like Avalon and Werewolf. The authors demonstrate that optimizing models solely on final win-loss results is ineffective due to sparse feedback, whereas focusing on specific intermediate goals—namely social reading (inferring hidden roles) and social influence (persuading and steering group decisions)—leads to significant behavioral improvements. Furthermore, they show that joint multi-agent training successfully enhances both machine social intelligence and strategic performance, a finding validated by positive human evaluations of competence and coordination. Ultimately, the work establishes a foundational behavioral framework for training and evaluating social-cognitive language agents in interactive multi-agent environments.

Link: https://arxiv.org/pdf/2610.04261

> **Curator note:** See also [Multi-Agent](Multi-Agent.md) and [Theory of Mind](Theory%20of%20Mind.md).

## SEE ALSO - [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), [Emotion-Valence-Attention](Emotion-Valence-Attention.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), [Grokking-Compression](Grokking-Compression.md), [Human-Consciousness](Human-Consciousness.md), [In-Context Learning](In-Context%20Learning.md), [Interpretability](Interpretability.md), [Introspection](Introspection.md), [Linguistics](Linguistics.md), [Misalignment](Misalignment.md), [Multi-Agent](Multi-Agent.md), [Post-Training](Post-Training.md), [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md), [Residual Stream](Residual%20Stream.md), [Theory of Mind](Theory%20of%20Mind.md), and [World-Models](World-Models.md)
