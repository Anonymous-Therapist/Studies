# Good Overall Explanations for Various Topics regarding Transformers! 

> **In this file:** Explainers, textbooks and tools for understanding transformers and language processing, followed by survey papers on specific topics. A good place to start when a topic is unfamiliar.


### A Primer on the Inner Workings of Transformer-based Language Models (Ferrando et al., 2024)
This text serves as a technical primer for decoding the inner mechanics of Transformer-based language models, bridging the gap between high-level AI capabilities and low-level architectural interpretation. The source systematically breaks down the anatomy of a decoder-only model by examining its core components—including layer normalization, attention blocks, and feedforward networks—while viewing information flow through the lens of a continuous residual stream. Furthermore, it explores the mathematical decompositions that allow researchers to treat predictions as either a sum of individual component outputs or an ensemble of shallow network pathways. Ultimately, the passage lays the foundation for advanced behavior localization and interpretability research, providing the essential framework needed to understand how neural networks process text and generate predictions.

Link: https://arxiv.org/abs/2405.00208

> **Curator note:** Ideal starting primer before diving into [Interpretability](Interpretability.md), [Residual Stream](Residual%20Stream.md), and [Attention](Attention.md); pairs directly with Rai et al. (2024) below.

### Between words and characters: A Brief History of Open-Vocabulary Modeling and Tokenization in NLP (Mielke et al., 2021)
This survey paper explores the evolution of tokenization and open-vocabulary modeling within natural language processing, tracing the transition from traditional whole-word approaches to modern subword and character-level techniques. The authors categorize these methods into a taxonomy that covers pre-tokenization heuristics, morphological segmentation, unsupervised subword algorithms like BPE, and tokenization-free byte or pixel models. Ultimately, the text demonstrates that no single tokenization strategy is universally optimal, as different applications and languages require distinct compromises between computational efficiency and linguistic accuracy.

Link: https://arxiv.org/abs/2112.10508

> **Curator note:** Foundational tokenization primer routing directly into [Tokens-KV Caches](Tokens-KV%20Caches.md) (Kaplan et al., 2025 on the inner lexicon), [Building-Harness-Architecture](Building-Harness-Architecture.md) (Schaeffer & Koyejo, 2026 on tokenizer myths), and [Historical-Foundational AI](Historical-Foundational%20AI.md) (Sennrich et al., 2015).

### Agentic Large Language Models (van Duijn et al., 2026)
The provided source material serves as an introductory textbook for graduate students on agentic large language models, which blend traditional language generation with the capacity to independently navigate and influence the real world. Structurally, the text lays a foundation by defining core concepts—specifically the synergy between language models and a controlling computer code harness—before dividing its focus into crucial themes like multi-step reasoning, tool use, and multi-agent social simulations. A primary purpose of the book is to outline how these systems shift learning paradigms toward inference-time adaptation, allowing agents to dynamically generate fresh data and initiate a recursive self-improvement cycle. Ultimately, the authors aim to equip researchers with both the theoretical background and the practical tools needed to understand, construct, and safely guide the future of autonomous artificial intelligence.

Link: https://arxiv.org/abs/2610.13455

> **Curator note:** Graduate-level textbook bridging [Building-Harness-Architecture](Building-Harness-Architecture.md), [AI Reasoning](AI%20Reasoning.md), and [Multi-Agent](Multi-Agent.md); pairs directly with Ren et al. (2026) (*Self-Improvements in Modern Agentic Systems*) below.

### Foundations of Statistical Natural Language Processing
This webpage serves as the **official companion site** for a prominent textbook on computational linguistics authored by Chris Manning and Hinrich Schütze. Its main purpose is to support readers and educators by providing **chapter-by-chapter breakdowns**, supplementary lecture slides, and lists of errata. Additionally, the platform encourages community engagement by welcoming **reader feedback and corrections** while documenting the numerous international universities that utilize the text in their curricula.

Link: https://nlp.stanford.edu/fsnlp/

> **Curator note:** Classic pre-neural statistical NLP textbook companion; pairs with Jurafsky & Martin below and provides historical grounding for [Linguistics](Linguistics.md) and [Historical-Foundational AI](Historical-Foundational%20AI.md).

### The LINGUIST List
**The LINGUIST List** serves as a **comprehensive global hub** for academic professionals, researchers, and students dedicated to the **study of language**. The platform's homepage organizes a vast array of resources, including **scholarly publications**, professional services, and community directories. Furthermore, it highlights **recent announcements** concerning academic jobs, upcoming conferences, and specialized workshops spanning various subfields of the discipline. Ultimately, its primary purpose is to **foster international collaboration** and keep scholars informed about the **latest developments** in linguistic research and education.

Link: https://linguistlist.org/

> **Curator note:** Core disciplinary hub routing into [Linguistics](Linguistics.md) for readers cross-checking AI language claims against formal and empirical linguistics.

### Speech and Language Processing (3rd ed. draft) Open Access Textbook
This text provides an overview of an **open-access academic textbook** authored by Daniel Jurafsky and James H. Martin, titled **"Speech and Language Processing."** It outlines the contents of its **third edition draft**, which is organized into multiple volumes covering foundational concepts, advanced language models, and linguistic structures. Additionally, the page highlights **recent updates and improvements**, such as newly revised chapters on transformers and large language models, while inviting instructors and students to **utilize and provide feedback** on the material.

Link: https://web.stanford.edu/~jurafsky/slp3/

> **Curator note:** Best free full-text reference bridging classical linguistics through modern transformers and LLMs—ideal entry point into [Linguistics](Linguistics.md), [Attention](Attention.md), and [Historical-Foundational AI](Historical-Foundational%20AI.md).

### Ecco: An Open Source Library for the Explainability of Transformer Language Models
**Ecco** is an open-source Python library designed to help developers and researchers **explore and understand pre-trained Natural Language Processing models** directly inside Jupyter notebooks. Built on top of PyTorch and Hugging Face, the tool offers **interactive visualizations** that decode the inner workings of popular Transformer architectures like GPT-2, BERT, and T5 without requiring any model training. Users can easily examine **feature attributions**, monitor candidate token probabilities, and track **neuron activation patterns** across different internal layers. Ultimately, this software bridges the gap in AI interpretability by providing clear, visual insights into **how language models process text and make predictions**.

Link: https://github.com/jalammar/ecco

> **Curator note:** Hands-on interactive companion to Ferrando et al. (2024), Rai et al. (2024), and the LM Transparency Tool below—feeds directly into [Interpretability](Interpretability.md).

### LM Transparency Tool: Interactive Tool for Analyzing Transformer Language Models (Tufanov et al., 2024)
The provided source introduces the **LM Transparency Tool**, an innovative open-source web application designed to **demystify the internal decision-making processes** of large Transformer-based language models. By filtering out irrelevant operations, the toolkit maps out the **critical information flow subgraph** that directly contributes to a specific model output, making the analysis significantly faster and more manageable than traditional methods. Furthermore, the platform offers an **interactive graphical user interface** that allows researchers to drill down into fine-grained components like individual attention heads and feed-forward neurons while utilizing **vocabulary projections** to interpret how internal representations evolve. Ultimately, the framework serves as a practical asset for the AI safety and interpretability community, enabling experts to **efficiently validate hypotheses**, check for factual reliability, and uncover hidden biases in complex neural networks.

Link: https://github.com/facebookresearch/llm-transparency-tool

> **Curator note:** Practical GUI counterpart to attribution-graph and vocabulary-projection papers in [Interpretability](Interpretability.md) (Ameisen et al., 2025; Geva et al., 2022) and [Residual Stream](Residual%20Stream.md).

## Surveys

### A Survey of Natural Language Generation (Dong et al., 2021)
This text provides a comprehensive academic survey on Natural Language Generation, detailing core deep learning architectures and methodologies used to produce human-like text from various non-linguistic inputs. It systematically categorizes NLG into four major tasks—text abbreviation, text expansion, text rewriting and reasoning, and image-to-text generation—while thoroughly reviewing the underlying datasets, state-of-the-art models, and evaluation metrics associated with each category. Furthermore, the paper highlights ongoing challenges such as factual consistency, evaluation difficulties, and multimodal integration, offering a structured roadmap for future research and development in artificial intelligence and computational linguistics.

Link: https://arxiv.org/abs/2112.11739

> **Curator note:** Pre-ChatGPT NLG baseline routing into [Linguistics](Linguistics.md) and [Historical-Foundational AI](Historical-Foundational%20AI.md).

### Deep Learning: A Comprehensive Overview on Techniques, Taxonomy, Applications and Research Directions (Sarker, 2021)
This academic review article provides a comprehensive exploration of deep learning as a foundational technology of the Fourth Industrial Revolution, detailing its theoretical underpinnings, structural variations, and real-world utility. The author outlines the historical evolution of artificial neural networks, positions deep learning within the broader frameworks of artificial intelligence and machine learning, and highlights critical operational dependencies such as data volume, specialized hardware, and automated feature extraction. To navigate the complexities of real-world problem-solving, the text introduces a structured taxonomy that categorizes deep networks into supervised discriminative learning, unsupervised generative learning, and hybrid learning models. Finally, the literature review serves as a guiding reference for both researchers and industry practitioners by synthesizing prominent application domains—ranging from computer vision to healthcare—and outlining future research directions for next-generation modeling.

Link: https://doi.org/10.1007/s42979-021-00815-1
PubMed: https://pubmed.ncbi.nlm.nih.gov/34426802/

> **Curator note:** Broad architectural taxonomy bridging [Historical-Foundational AI](Historical-Foundational%20AI.md) (LeCun, Bengio, & Hinton, 2015; Schmidhuber, 2014) to modern deep learning applications.

### A Survey on Non-Autoregressive Generation for Neural Machine Translation and Beyond (Xiao et al., 2022)
This comprehensive survey explores the landscape of non-autoregressive generation (NAR) in neural machine translation and other related domains, focusing on how these parallel-decoding models overcome their primary limitation of failing to capture target-side dependency. The text is methodically structured to first contrast traditional autoregressive and non-autoregressive models, highlighting how NAR dramatically accelerates inference speeds at the cost of translation accuracy. It then systematically categorizes the various algorithmic solutions designed to bridge this performance gap, including data manipulation strategies, advanced modeling frameworks, optimized training criteria, improved decoding algorithms, and the integration of pre-trained models. Furthermore, the survey extends its scope beyond machine translation by examining how non-autoregressive techniques successfully enhance diverse applications such as automatic speech recognition, text summarization, and diffusion models. Ultimately, the publication serves as an invaluable roadmap for researchers and industry practitioners seeking to understand, improve, and deploy cutting-edge sequence generation algorithms.

Link: https://arxiv.org/abs/2204.09269

> **Curator note:** Useful architectural contrast against standard left-to-right autoregressive generation in [Tokens-KV Caches](Tokens-KV%20Caches.md) (Gloeckle et al., 2024 on multi-token prediction) and [Transformers and Time](Transformers%20and%20Time.md) (Blondel et al., 2026).

### A Survey on In-context Learning (Dong et al., 2022)
This text provides a comprehensive overview of in-context learning, an emergent paradigm where large language models perform complex tasks by reading a prompt containing a few input-output examples rather than updating their underlying parameters. The authors explore advanced methodologies such as specialized model training, effective prompt design, and various scoring functions that optimize how models interpret queries. Furthermore, the survey examines the theoretical mechanisms behind why this approach works—comparing Bayesian inference to gradient descent—while outlining practical applications in data engineering and knowledge updating. Finally, the paper highlights current challenges like computational efficiency, generalization limits, and performance drops in long-context scenarios to establish a roadmap for future research.

Link: https://arxiv.org/abs/2301.00234

> **Curator note:** Primary entry survey for [In-Context Learning](In-Context%20Learning.md); pairs directly with Liu et al. (2021) (*Pre-train, Prompt, and Predict*) and Moeini et al. (2025) (*In-Context RL*) below.

### Self-Improvements in Modern Agentic Systems: A Survey (Ren et al., 2026)
This source provides a comprehensive academic survey of self-improving modern agentic systems, examining how autonomous artificial intelligence can systematically evolve its own capabilities with minimal human intervention. The text traces the historical roots of this concept from classical optimization and symbolic AI to modern foundation models and meta-learning, establishing that true self-improvement requires a system to explicitly inspect and modify its own operational logic. To organize this complex field, the authors introduce a unified framework that splits agents into a neural core and a dynamic operational scaffold, dividing self-improvement into two primary pathways: updating the foundation model parameters through internal data and feedback, or refining the surrounding scaffolding components such as prompts, memory, and tools. Ultimately, the survey serves as a structured taxonomy to help researchers understand how agents can continuously learn from experience, paving the way toward more adaptable, intelligent, and general AI systems.

Link: https://arxiv.org/abs/2607.13104

> **Curator note:** Separates neural-core updates from scaffold/harness evolution—routing directly into [Building-Harness-Architecture](Building-Harness-Architecture.md) (Gan et al., 2026; Li et al., 2026; Luo et al., 2026), [Post-Training](Post-Training.md), and [Misalignment](Misalignment.md).

### A Survey of In-Context Reinforcement Learning (Moeini et al., 2025)
This academic paper provides a comprehensive overview of in-context reinforcement learning, an innovative paradigm where pretrained agents successfully solve entirely new tasks simply by processing contextual data like past observations and actions, all without modifying their internal network parameters. The authors outline the primary pretraining methodologies utilized to build these adaptable models, comparing traditional supervised learning approaches with direct reinforcement training techniques. Furthermore, the survey examines how these agents perform at test time, highlights recent theoretical advancements that explain their underlying mechanisms, and discusses the structural network designs necessary for handling lengthy historical sequences. Ultimately, the text highlights current open research problems in the field, pointing toward exciting future opportunities in multi-agent environments and robotics.

Link: https://arxiv.org/pdf/2502.07978

> **Curator note:** Also listed in [In-Context Learning](In-Context%20Learning.md); bridges directly into [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md) and Dong et al. (2022) above.

### Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG (Singh et al., 2025)
This source is an academic survey that provides a comprehensive overview of Agentic Retrieval-Augmented Generation (Agentic RAG), an advanced framework that integrates autonomous artificial intelligence agents into traditional search and generation pipelines. The text traces the historical evolution of RAG paradigms, moving from basic keyword matching and static setups to sophisticated, multi-agent systems capable of complex problem-solving. Furthermore, it details foundational agentic design patterns, such as reflection, planning, tool usage, and collaborative workflows, which empower models to dynamically adapt to real-time information. Ultimately, the paper categorizes existing architectures through a principled taxonomy while discussing practical implementation strategies, domain-specific applications, and open research challenges to guide future developments in the field.

Link: https://arxiv.org/abs/2501.09136

> **Curator note:** Pairs directly with Peng et al. (2024) (*Graph RAG*) and Sharma (2025) below, routing into [Building-Harness-Architecture](Building-Harness-Architecture.md) and [Hallucinations](Hallucinations.md).

### Graph Retrieval-Augmented Generation: A Survey (Peng et al., 2024)
This academic survey provides a comprehensive exploration of Graph Retrieval-Augmented Generation, an innovative framework that integrates external structured knowledge graphs with Large Language Models to significantly reduce hallucinations and improve factual accuracy. The authors systematically organize this burgeoning field into three fundamental stages: Graph-Based Indexing for structuring data, Graph-Guided Retrieval for extracting relevant relational information, and Graph-Enhanced Generation for synthesizing precise, context-aware responses. Furthermore, the text investigates various retrieval paradigms and granularities, details diverse generation enhancement techniques, and highlights real-world industrial applications across multiple specialized domains. Ultimately, this review serves as a foundational roadmap for researchers seeking to advance the intersection of graph-structured data and natural language processing.

Link: https://arxiv.org/abs/2408.08921

> **Curator note:** Pairs with Singh et al. (2025) and Sharma (2025) here, and connects structured relational retrieval to [Building-Harness-Architecture](Building-Harness-Architecture.md) (MPRG, 2026, *The Context Lattice*) and [Hallucinations](Hallucinations.md).

### Retrieval-Augmented Generation: A Comprehensive Survey of Architectures, Enhancements, and Robustness Frontiers (Sharma, 2025)
This comprehensive academic survey provides a thorough analysis of Retrieval-Augmented Generation (RAG) systems, which improve large language models by integrating external information sources at inference time. The text establishes a clear structural taxonomy that categorizes RAG architectures into retriever-centric, generator-centric, hybrid, and robustness-oriented designs, mapping out how different frameworks tackle core engineering challenges like grounding fidelity and system latency. Furthermore, the source synthesizes key performance enhancements across retrieval, filtering, efficiency, robustness, and reranking, while offering empirical comparative analyses and evaluation benchmarks to guide future advancements in trust calibration and adaptive reasoning.

Link: https://arxiv.org/abs/2506.00054

> **Curator note:** Completes the RAG survey triad with Singh et al. (2025) and Peng et al. (2024) above—pair with Ma et al. (2023) (*Vector Databases*) below and [Building-Harness-Architecture](Building-Harness-Architecture.md).

### A Comprehensive Survey in LLM(-Agent) Full Stack Safety: Data, Training and Deployment (Wang et al., 2025)
This comprehensive research overview examines the full-stack safety lifecycle of large language models and autonomous agents, addressing vulnerabilities from initial data preparation through training and final deployment. The text systematically categorizes security threats across multiple stages, highlighting how data poisoning, privacy leakage, and adversarial post-tuning attacks can severely compromise an AI model's integrity. To counteract these pervasive risks, the survey explores advanced defensive mechanisms such as rigorous data filtering, robust alignment techniques, and post-hoc safety recovery protocols. Ultimately, the purpose of this extensive literature review is to establish a standardized safety architecture and strategic roadmap that guides researchers and engineers in building reliably secure artificial intelligence systems.

Link: https://arxiv.org/abs/2504.15585

> **Curator note:** End-to-end safety survey routing directly into [Misalignment](Misalignment.md), [Post-Training](Post-Training.md), and [Building-Harness-Architecture](Building-Harness-Architecture.md) (Luo et al., 2026, *AdvCLI*).

### A Practical Review of Mechanistic Interpretability for Transformer-Based Language Models (Rai et al., 2024)
This text provides a comprehensive, task-centric review of mechanistic interpretability for transformer-based language models, serving as a beginner's roadmap to the field. The source is structured around three fundamental objects of study—features, circuits, and universality—and details the core technical methods used to reverse-engineer model internals, including vocabulary projection, intervention-based approaches, and sparse autoencoders. By organizing current research into actionable workflows and highlighting technique-specific evaluations, findings, and future challenges, the text equips researchers with a practical guide for navigating model interpretability.

Link: https://arxiv.org/abs/2407.02646

> **Curator note:** Actionable companion to Ferrando et al. (2024) above and Sharkey et al. (2025) (*Open Problems in Mechanistic Interpretability*) in [Interpretability](Interpretability.md).

### LLM With Tools: A Survey (Shen, 2024)
This survey paper investigates the integration of external tools with large language models, exploring how supplemental utilities can overcome inherent probabilistic limitations and reduce factual errors. The text outlines a standardized operational framework where systems translate user requests into executable plans, invoke appropriate software interfaces, and dynamically adjust actions based on environmental feedback. Furthermore, the survey evaluates current research challenges and methodologies, including model fine-tuning, in-context learning, and advanced techniques where artificial intelligence systems independently generate their own custom tools.

Link: https://arxiv.org/abs/2409.18807

> **Curator note:** Entry survey for tool-using agents routing directly into [Building-Harness-Architecture](Building-Harness-Architecture.md) (Hu et al., 2026; Agrawal & Nagpal, 2026) and [Goals-Intent-Plans](Goals-Intent-Plans.md).

### A Survey on the Memory Mechanism of Large Language Model based Agents (Zhang et al., 2024)
This academic source provides a comprehensive survey on the memory mechanism of large language model (LLM) based agents, systematically exploring how these cognitive modules function and evolve. The text is structured around several core inquiries, starting with fundamental definitions and necessity by analyzing memory through the lenses of cognitive psychology, self-evolution, and practical applications. It then dives into the technical implementation of memory, breaking it down into distinct sources, varying storage forms, and essential operational processes. Furthermore, the survey outlines standard strategies for evaluating memory performance through both direct and indirect assessments, while also highlighting real-world agent applications and future research directions. Ultimately, the primary purpose of this paper is to bridge the gap in existing literature by offering a holistic, unified framework and clear taxonomies for designing advanced agent memory systems.

Link: https://arxiv.org/abs/2404.13501

> **Curator note:** Foundational agent-memory survey updated by Du (2026) in [Building-Harness-Architecture](Building-Harness-Architecture.md); see also [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md).

### Low-Rank Adaptation for Foundation Models: A Comprehensive Review (Yang et al., 2024)
This comprehensive survey explores Low-Rank Adaptation (LoRA) as a transformative, parameter-efficient technique for fine-tuning massive foundation models without requiring excessive computational resources. The text meticulously breaks down LoRA by examining its technical foundations—such as parameter efficiency, rank adaptation, training refinements, and theoretical insights—while also highlighting advanced architectural frontiers like mixture-of-experts integration, continual learning, and distributed frameworks. Furthermore, the review demonstrates LoRA's widespread versatility by detailing its successful applications across diverse domains, including natural language processing, computer vision, scientific discovery, and recommender systems. Ultimately, the purpose of the source is to provide researchers and practitioners with a structured, holistic guide to understanding how low-rank adaptation resolves the computational bottlenecks of modern artificial intelligence.

Link: https://arxiv.org/abs/2501.00365

> **Curator note:** Reference guide to LoRA routing directly into [Post-Training](Post-Training.md) and [Building-Harness-Architecture](Building-Harness-Architecture.md) (Vijayvargiya & Lokesh, 2026 using sparse LoRA ranks for decaying user memory).

### A Comprehensive Survey of Continual Learning: Theory, Method and Application (Wang et al., 2023)
This provided text is an extensive academic survey on continual learning, which explores how artificial intelligence systems can progressively acquire and update knowledge over time while preventing catastrophic forgetting. The literature establishes a foundational framework by addressing the delicate stability-plasticity trade-off, analyzing the generalizability of models across dynamic distributions, and formalizing common evaluation metrics and scenarios. To resolve the core challenge of preserving past memories without sacrificing the ability to learn new tasks, the survey categorizes representative solutions into five distinct approaches: regularization, experience and generative replay, optimization adjustments, representation learning, and architectural modifications. Ultimately, the text aims to provide a comprehensive, holistic perspective on modern continual learning to guide future advancements in the field and facilitate successful deployment in complex, real-world applications.

Link: https://arxiv.org/abs/2302.00487

> **Curator note:** Canonical stability-plasticity reference routing into [Transformers and Time](Transformers%20and%20Time.md) (Abbes et al., 2026 on catastrophic forgetting), [Building-Harness-Architecture](Building-Harness-Architecture.md), and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md).

### Prompt Compression for Large Language Models: A Survey (Li et al., 2024)
This academic survey provides a comprehensive exploration of prompt compression techniques for large language models, detailing how shrinking lengthy text inputs can successfully reduce memory usage and accelerate processing speeds. The text systematically categorizes these efficiency solutions into hard prompt methods, which utilize human-readable filtering and paraphrasing to remove unnecessary words, and soft prompt methods, which encode information into dense continuous vectors or special tokens. Furthermore, the survey evaluates the underlying mechanisms of these architectures by drawing parallels to attention optimization, fine-tuning strategies, and multimodal integration, while also outlining their downstream applications in tasks like question answering and retrieval-augmented generation. Finally, the author addresses current technological hurdles such as fine-tuning degradation and limited efficiency gains, concluding with promising future research directions to inspire subsequent advancements in the field.

Link: https://arxiv.org/abs/2410.12388

> **Curator note:** Bridges directly to [Tokens-KV Caches](Tokens-KV%20Caches.md) (Krishnan & Schulz, 2026; Wu et al., 2025), [Grokking-Compression](Grokking-Compression.md), and [Building-Harness-Architecture](Building-Harness-Architecture.md) (Li et al., 2026, *ContextEvo*).

### A Comprehensive Survey on Long Context Language Modeling (Liu et al., 2025)
This survey text provides a comprehensive overview of long context language models, examining how they efficiently process massive amounts of text that exceed traditional token limits. The authors organize their analysis around three foundational pillars: data engineering strategies, architectural designs including position embeddings and attention mechanisms, and advanced infrastructure optimization for training and deployment. Furthermore, the source evaluates model performance through comprehension and generation benchmarks, details various real-world applications, and outlines promising future research directions to advance natural language processing.

Link: https://arxiv.org/abs/2503.17407

> **Curator note:** Routes directly into [Tokens-KV Caches](Tokens-KV%20Caches.md), [Attention](Attention.md) (RoPE & position embeddings), and [Building-Harness-Architecture](Building-Harness-Architecture.md) (Bui et al., 2025; Lencevicius, 2026).

### A Comprehensive Survey on Vector Database: Storage and Retrieval Technique, Challenge (Ma et al., 2023)
This comprehensive academic survey explores vector databases, which are specialized systems designed to efficiently manage and search high-dimensional mathematical embeddings used in modern artificial intelligence. The text is structured around several core themes, beginning with foundational storage techniques like sharding and partitioning, alongside retrieval methods that span exact and approximate nearest neighbor searches. It then evaluates the practical performance landscape by comparing mainstream open-source vector databases, highlighting their architectural trade-offs, capacity limits, and varying search capabilities. Furthermore, the source addresses current technological challenges, such as handling high-dimensional data scaling, diverse data types, and ensuring robust security. Finally, it examines the synergy between vector databases and large language models, detailing how vector storage powers essential AI frameworks like Retrieval-Augmented Generation and semantic caching to overcome model limitations.

Link: https://arxiv.org/abs/2310.11703

> **Curator note:** Infrastructure companion to the RAG surveys above (`Singh et al., 2025`; `Sharma, 2025`) and [Representations and Vectors](Representations%20and%20Vectors.md).

### Deep Multiagent Reinforcement Learning: Challenges and Directions (Wong et al., 2022)
This academic review paper explores deep multiagent reinforcement learning, examining how artificial intelligence systems learn and interact when multiple decision-makers operate within the same environment. The authors establish a comprehensive taxonomy of algorithmic solutions, categorizing current research into five major areas that address the complexities of multiagent settings: centralized training with decentralized execution, opponent modeling, communication protocols, efficient coordination, and reward shaping. Furthermore, the text analyzes the fundamental hurdles that make multiagent scenarios significantly harder than single-agent tasks, specifically highlighting computational complexity, nonstationarity, partial observability, and the credit assignment problem. Ultimately, the paper advocates for an interdisciplinary approach that integrates insights from evolutionary algorithms and psychology to overcome existing technological limitations and build more adaptable, realistic artificial intelligence systems.

Link: https://arxiv.org/abs/2106.15691

> **Curator note:** RL foundation for [Multi-Agent](Multi-Agent.md) and [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md); pair with Tran et al. (2025) below for LLM-native multi-agent systems.

### Ensemble Reinforcement Learning: A Survey (Song et al., 2023)
This academic survey provides a comprehensive examination of ensemble reinforcement learning, an advanced artificial intelligence framework that merges the predictive strengths of ensemble learning with the decision-making capabilities of reinforcement learning. The text systematically outlines the foundational concepts of these two underlying fields while detailing various improvement strategies, such as modifying Q-functions, rewards, loss functions, and combining distinct models and training algorithms. Furthermore, the review explores the practical implementation of these techniques across diverse sectors like energy, cloud computing, and finance, before concluding with an analysis of open research questions and future directions aimed at overcoming current computational hurdles and optimizing system performance.

Link: https://arxiv.org/abs/2303.02618

> **Curator note:** Routes directly into [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md) and [Rational-Utility-Decision Theories](Rational-Utility-Decision%20Theories.md).

### Multi-Step Reasoning with Large Language Models, a Survey (Plaat et al., 2024)
This survey explores how Large Language Models have evolved from basic text generators into powerful problem solvers capable of multi-step reasoning, which involves breaking down complex challenges into manageable substeps. To organize this rapidly expanding field, the authors establish a foundational taxonomy of three core stages: generating the initial reasoning steps, evaluating their accuracy through self-assessment or external validation tools, and controlling the reasoning flow using strategies ranging from simple greedy selection to advanced reinforcement learning. While these models have achieved impressive breakthroughs across diverse domains like mathematics, robotics, and coding, they still face notable limitations regarding hallucination and logical faithfulness, necessitating external scaffolding and ongoing research into meta-reasoning.

Link: https://arxiv.org/abs/2407.11511

> **Curator note:** Primary onboarding survey for [AI Reasoning](AI%20Reasoning.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), and [Latent-Hidden](Latent-Hidden.md) (CoT faithfulness).

### Model-based Reinforcement Learning: A Survey (Moerland et al., 2020)
This academic text provides a comprehensive survey of model-based reinforcement learning, which is a powerful artificial intelligence paradigm that combines planning and reinforcement learning to solve complex sequential decision-making problems. The survey is structured around two fundamental pillars: first, it systematically examines the technical hurdles and methodologies involved in dynamics model learning, such as managing stochasticity, uncertainty, partial observability, and state representation; second, it categorizes how learning and planning are integrated by analyzing critical design choices regarding planning budgets, search directions, and algorithmic execution. Ultimately, the paper aims to establish a broad conceptual framework for understanding how agents can effectively utilize learned models and global solutions to optimize their behavior in Markov Decision Processes.

Link: https://arxiv.org/abs/2006.16712

> **Curator note:** Canonical dynamics-model and planning taxonomy routing directly into [World-Models](World-Models.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), and [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### The Gricean Maxims in NLP - A Survey (Krause & Vossen, 2024)
This survey paper investigates how Gricean maxims are integrated into natural language processing systems to bridge the gap between literal text generation and human-like contextual understanding. The authors systematically review four decades of computational research—spanning datasets, benchmarks, and specific tasks like summarization, translation, and conversational agents—to demonstrate how principles of quantity, quality, relation, and manner guide artificial intelligence. Furthermore, the study evaluates the pragmatic capabilities and current shortcomings of large language models, highlighting how adherence to conversational norms significantly improves interaction quality and user satisfaction. Finally, the review addresses critical limitations in the framework, notably the challenges of cultural adaptability and the rigid assumptions of cooperation in real-world communication.

Link: https://aclanthology.org/2024.inlg-main.39/
DOI: https://doi.org/10.18653/v1/2024.inlg-main.39

> **Curator note:** Four-decade pragmatics survey routing straight into [Linguistics](Linguistics.md), [Dyadic-Interactions](Dyadic-Interactions.md) (grounding & conceptual pacts), and [Theory of Mind](Theory%20of%20Mind.md) (Tsvilodub et al., 2026 on pragmatic reasoning).

### Pre-train, Prompt, and Predict: A Systematic Survey of Prompting Methods in Natural Language Processing (Liu et al., 2021)
This document provides a comprehensive academic survey of prompt-based learning, a modern paradigm in natural language processing that replaces traditional task-specific training with unsupervised language models. The text details the fundamental architecture of this approach, explaining how an input is transformed through a prompt template with unfilled slots and mapped to a specific answer space to generate predictions. Furthermore, it systematically organizes the core components of prompt engineering, answer engineering, multi-prompt learning strategies, and parameter tuning methods. Ultimately, the survey serves as a structured guide and typology for researchers and beginners aiming to understand how manipulating textual prompts allows a single pre-trained model to adapt to a vast array of downstream tasks with minimal labeled data.

Link: https://arxiv.org/abs/2107.13586

> **Curator note:** Landmark survey marking the shift to prompt-based NLP—routes directly into [In-Context Learning](In-Context%20Learning.md) and [Historical-Foundational AI](Historical-Foundational%20AI.md) (Brown et al., 2020).

### Large Language Models Empowered Agent-based Modeling and Simulation: A Survey and Perspectives (Gao et al., 2023)
This academic review examines how Large Language Models revolutionize agent-based modeling and simulation by replacing traditional, rule-bound systems with sophisticated, human-like digital entities. The authors establish foundational concepts and critical capabilities, emphasizing that modern artificial intelligence agents must master perception, reasoning, adaptive learning, and heterogeneity to successfully emulate complex real-world actions through structured planning, memory, and reflection. Furthermore, the paper categorizes diverse simulation applications across social, physical, cyber, and hybrid domains, illustrating how these virtual environments accurately replicate intricate human behaviors and systemic dynamics. Finally, the survey outlines persistent hurdles such as scaling efficiency and standardization benchmarks, ultimately offering a comprehensive roadmap for future advancements in interdisciplinary computational simulation.

Link: https://arxiv.org/abs/2312.11970

> **Curator note:** Direct bridge from Park et al. (2023) (*Generative Agents* in [Historical-Foundational AI](Historical-Foundational%20AI.md)) into [Multi-Agent](Multi-Agent.md) and social-simulation studies.

### Multi-Agent Collaboration Mechanisms: A Survey of LLMs (Tran et al., 2025)
This text provides a comprehensive academic survey of Multi-Agent Systems powered by Large Language Models, exploring how groups of AI agents can coordinate to solve complex problems. The authors establish a structured architectural framework that categorizes collaboration through key dimensions like cooperation, competition, and coopetition, alongside various communication topologies and operational strategies. Furthermore, the report examines the practical implementation of these systems across diverse real-world fields, ranging from wireless communications and the Internet of Things to natural language generation and social domains. Ultimately, the work aims to serve as a foundational guide for researchers by identifying current challenges, performance metrics, and future research directions on the path toward achieving artificial collective intelligence.

Link: https://arxiv.org/abs/2501.06322

> **Curator note:** Also listed in [Multi-Agent](Multi-Agent.md); updates Wong et al. (2022) and Gao et al. (2023) above for modern LLM multi-agent coordination topologies.

## SEE ALSO - [Interpretability](Interpretability.md), [Building-Harness-Architecture](Building-Harness-Architecture.md), [In-Context Learning](In-Context%20Learning.md), [AI Reasoning](AI%20Reasoning.md), [Multi-Agent](Multi-Agent.md), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [World-Models](World-Models.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), [Linguistics](Linguistics.md), [Post-Training](Post-Training.md), [Misalignment](Misalignment.md), [Historical-Foundational AI](Historical-Foundational%20AI.md), [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md)