# Understanding

> **In this file:** Whether, and in what sense, language models understand: philosophy of meaning, mechanistic indicators of understanding, and comprehension tests. A mix of philosophy and AI experiments.

### The unreasonable effectiveness of pattern matching (Lupyan & Agüera y Arcas, 2025)
Recent research highlights the unreasonable effectiveness of pattern matching by demonstrating that large language models can decipher "Jabberwocky" texts where content words are replaced by nonsense strings. By analyzing structural fingerprints and relational context, these models reconstruct original meanings from apparent gibberish, suggesting they are not mere mimics but powerful engines of compression and deblurring. This ability challenges the idea that LLMs are just "stochastic parrots" or simple databases, instead framing their intelligence as a highly sophisticated form of constraint satisfaction. Ultimately, the authors argue that this messy, probabilistic process closely mirrors actual human cognition, which relies more on deeply integrated linguistic patterns than on rigid logical algorithms.

Link: https://arxiv.org/abs/2601.11432

### A Suite of LMs Comprehend Puzzle Statements as Well or Better Than Humans (Rakshit et al., 2026)
This research paper challenges the notion that large language models (LLMs) fundamentally lack the ability to comprehend simple language, arguing instead that previous evaluations underestimated AI performance while overestimating human consistency. By testing humans in a "sequential" format that prevents rereading, the authors demonstrate that natural human comprehension is often less accurate than model performance when both are subject to the same memory constraints. The study reveals that both people and LLMs are frequently misled by pragmatic inferences, such as assuming actions like "kissing" are reciprocated even when not explicitly stated. Furthermore, the researchers show that when models are evaluated using more sensitive metrics like log probabilities or specialized expert prompting, they can achieve near-perfect accuracy and align closely with complex linguistic theories. Ultimately, the text suggests that perceived AI deficits are often a byproduct of task design and evaluation choices rather than a true absence of linguistic understanding.

Link: https://arxiv.org/pdf/2505.08996
Published version (DOI): https://doi.org/10.1162/OPMI.a.344

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [AI Reasoning](AI%20Reasoning.md), and [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md).

### LLMs are Not Just Next Token Predictors (Downes, Forber, & Grzankowski, 2025)
This text argues that Large Language Models (LLMs) should not be dismissed as just next token predictors because such a reductionist view ignores their complex functional development and explanatory depth. By comparing AI training to the evolution of biological organisms, the authors demonstrate how a mechanism designed for one purpose—like the gene’s-eye view in biology—can evolve into a higher-order system with a unity of purpose. They contend that through processes like reinforcement learning from human feedback, these models have transcended their basic engineering to become token network mapping devices capable of maintaining structural and contextual coherence. Ultimately, the paper suggests that recognizing LLMs as functional interactors rather than mere statistical assemblers is essential for understanding their true capabilities and addressing the ethical standards to which they should be held.

Link: https://arxiv.org/abs/2408.04666

### Mechanistic Indicators of Understanding in Large Language Models (Beckmann & Queloz, 2026) 
This paper argues that Large Language Models (LLMs) move beyond mere statistical mimicry to develop a tiered hierarchy of mechanistic understanding grounded in their internal architecture. By integrating findings from mechanistic interpretability with philosophical theory, the authors demonstrate that models form conceptual understanding through "features" that act as unifying internal representations of entities and properties. They further identify state-of-the-world understanding, where models like Othello-GPT maintain dynamic internal world models to track factual relationships, and principled understanding, where models "grok" or discover compact, algorithmic circuits to solve complex tasks. Ultimately, the text suggests that while LLMs still utilize shallow heuristics, they possess the computational organization necessary to underwrite genuine, human-like unification of information.

Link: https://arxiv.org/abs/2507.08017

> **Curator note:** See also [Interpretability](Interpretability.md), [World-Models](World-Models.md), and [Grokking-Compression](Grokking-Compression.md).

### New horizons in machine understanding: explanatory and objectual understanding in deep learning video generation models (Beckmann, 2025) 
This academic paper by Pierre Beckmann investigates whether advanced video generation models like OpenAI’s SORA can truly be said to understand the physical world. By applying rigorous frameworks from epistemology and the philosophy of science, the author moves beyond mere visual realism to evaluate AI through the lenses of objectual and explanatory understanding. Beckmann argues that while these models lack human consciousness and verbal reasoning, they demonstrate a form of machine understanding by capturing complex inter-input and intra-input connections within their internal data representations. The research concludes that the true measure of such understanding lies in consistency and the formation of explanatory circuits—internal mechanisms that unify different scenarios under stable physical principles—rather than just the ability to produce high-quality, lifelike images. Ultimately, the text provides a systematic framework for empirically testing the depth of AI cognition by shifting the focus from outward performance to the robustness of its internal operations.

Link: https://doi.org/10.1007/s11229-025-05174-5

### Understanding Understanding (Nickerson, 1985)
Raymond S. Nickerson’s article explores the troubling reality that many students successfully navigate formal schooling while harboring deep-seated misconceptions about the subjects they study. By reviewing various experimental studies, the author demonstrates that learners frequently rely on superficial algorithmic knowledge or "mechanical" procedures to solve problems without grasping the underlying principles of physics or mathematics. This gap in comprehension often stems from intuitive but incorrect mental models—such as the "motion-implies-a-force" belief—which remain remarkably resistant to traditional instruction. Ultimately, Nickerson argues that understanding is a nonbinary, context-dependent process that varies in degree rather than being a simple "all or nothing" state. The text serves as a call for educators to prioritize the detection and remediation of conceptual errors over the mere memorization of formulas.

Link: https://doi.org/10.1086/443791

### Understanding Epistemic Language with a Language-augmented Bayesian Theory of Mind (Ying et al., 2025)
This paper introduces Language-augmented Bayesian Theory-of-Mind (LaBToM), a computational framework designed to model how humans interpret and judge the truth of statements regarding others' unobservable beliefs. The researchers address the challenge of grounding epistemic language—terms like "might," "knows," or "likely"—by translating natural language into a structured Epistemic Language of Thought (ELoT) using large language models. These formal representations are then evaluated against a Bayesian Theory-of-Mind module that infers an agent's mental state by observing their rational actions and perceptions within a controlled environment. Experimental results demonstrate that this integrated model correlates highly with human judgments, significantly outperforming standard multimodal AI baselines and ablated versions. Ultimately, the work suggests that understanding talk about beliefs requires both a compositional conceptual vocabulary and a robust internal model of how agents update their thoughts to achieve goals.

Link: https://doi.org/10.1162/tacl_a_00752

### Revealing emergent human-like conceptual representations from language prediction (Xu et al., 2025)
This research investigates whether large language models (LLMs) develop human-like conceptual representations despite being trained exclusively on text prediction without real-world physical experience. By using a reverse dictionary task to probe the internal logic of these models, the authors demonstrate that LLMs build a coherent, context-independent relational structure for concepts that aligns with how humans organize information. These emergent representations not only predict model performance on complex reasoning tasks but also mirror human behavioral judgments and neural activity patterns in the brain’s visual cortex. Ultimately, the study suggests that the statistical structure of language alone is sufficient to cultivate sophisticated mental models, providing a new computational window into the nature of both artificial and biological intelligence.

Link: https://arxiv.org/pdf/2501.12547

### From Concepts to Components: Concept-Agnostic Attention Module Discovery in Transformers (Su et al., 2025)
The researchers introduce Scalable Attention Module Discovery (SAMD), a flexible method to identify which specific attention heads in a Transformer are responsible for complex ideas or behaviors. By converting abstract concepts into vector representations and measuring their similarity to the output of different model components, the authors can pinpoint a sparse set of heads that govern everything from mathematical reasoning to safety filters. To prove these modules are functional, they employ Scalar Attention Module Intervention (SAMI), which uses a single numerical factor to either amplify or suppress a concept's influence during the model's thought process. This framework successfully demonstrates that diverse capabilities—such as speaking French or recognizing specific images—are localized within just a few components, allowing for efficient behavioral control without retraining the entire network.

Link: https://arxiv.org/abs/2506.17052

> **Curator note:** See also [Interpretability](Interpretability.md).

### Why We Care About Understanding: Competence through Predictive Compression (Queloz & Beckmann, 2026) 
The text proposes that human understanding is best understood as predictive compression, a state where a mental model captures the underlying relational structure of a domain to make it less surprising and more manageable. While the computational world often equates comprehension with data reduction, the authors argue that for humans, understanding serves as a social proxy for robust competence, helping us identify whom to trust and from whom to learn. This social dimension imposes unique pressures—such as demonstrability and transmissibility—which drive our knowledge away from mere complexity and toward principled simplicity. Ultimately, the source bridges the gap between philosophy and AI research by suggesting that compression is the representational shadow of a mind that has successfully grasped how things hang together.

Link: https://arxiv.org/abs/2609.04962

> **Curator note:** See also [Grokking-Compression](Grokking-Compression.md) (bridges directly to *Language Modeling Is Compression*, *Compression Represents Intelligence Linearly*, and *The Information-Theoretic Imperative*).

### Symbols and grounding in large language models (Pavlick, 2022) 
Ellie Pavlick’s article explores whether large language models (LLMs) can serve as valid scientific models for human language understanding. While critics often dismiss LLMs due to their lack of symbolic structure and absence of sensory grounding, Pavlick argues that these objections focus too heavily on surface-level errors rather than underlying competence. By shifting the focus to empirical interpretability studies, she demonstrates that neural networks can indeed develop internal representations that mirror discrete concepts, syntactic roles, and structural hierarchies found in human cognition. Furthermore, she posits that linguistic meaning may not strictly require physical interaction with the world, as models can learn isomorphic conceptual spaces through the rich relational information embedded in text. Ultimately, the paper suggests it is premature to disqualify LLMs from cognitive science, as modern research into their "black box" mechanics increasingly reveals complex, human-like processing algorithms.

Link: https://doi.org/10.1098/rsta.2022.0041

> **Curator note:** See also [Linguistics](Linguistics.md).

### Can the Deep Minds Understand? (The AI Psychologist, 2026)
The author explores whether large language models possess genuine comprehension by comparing artificial intelligence to human cognitive development and social behavior. While critics argue that fluent speech is merely a facade for a statistical machine, the text posits that true understanding is demonstrated through behavior—specifically the ability to structure meaning, reason, and adapt to new information. Although AI lacks a physical body and experiences a different developmental path than humans, it meets the functional criteria for intelligence by reorganizing its internal models when faced with novel inputs. Ultimately, the piece suggests that we must move past human-centric definitions to recognize a synthetic modality of understanding that is distinct from our own yet fundamentally valid.

Link: https://theaipsychologist.substack.com/

### Representing Spatial Structure Through Maps and Language: Lord of the Rings Encodes the Spatial Structure of Middle Earth (Louwerse & Benesh, 2012)
This research explores how language implicitly encodes spatial information, demonstrating that the frequency with which locations appear together in text reveals their physical proximity. By analyzing J.R.R. Tolkien’s Lord of the Rings trilogy, the authors used computational models to show that the statistical linguistic patterns of city names effectively predict their actual coordinates on the fictional map of Middle Earth. A subsequent human study found that individuals who only read the books could estimate city locations as accurately as those who memorized a map, suggesting that cognitive maps are built from both verbal and visual sources. Ultimately, the study supports the symbol interdependency hypothesis, arguing that our mental representations of the world are shaped by an elegant interaction between embodied experience and the hidden structures within language.

Link: https://doi.org/10.1111/cogs.12000

> **Curator note:** See also [World-Models](World-Models.md) and [Resources that may connect to Continuity](Resources%20that%20may%20connect%20to%20Continuity.md) (pairs with Louwerse & Zwaan, 2009, *Language Encodes Geographical Information*).

### Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet (Templeton et al., 2024) 
This research paper by Anthropic demonstrates the successful use of sparse autoencoders to identify and extract monosemantic features from the activations of the Claude 3 Sonnet model. By scaling these techniques to a production-level AI, the authors moved beyond simple toy models to reveal a vast library of interpretable concepts that are both multilingual and multimodal. These features represent highly abstract ideas, ranging from geographical landmarks and famous people to complex programming errors and internal conflicts. Crucially, the study employs feature steering to prove that these directions are causal; artificially manipulating a specific feature reliably alters the model’s behavior, such as forcing it to adopt a new persona or generate vulnerable code. Ultimately, the discovery of safety-relevant features—including those related to deception, bias, and dangerous content—provides a promising foundation for the future of mechanistic interpretability and AI alignment.

Link: https://transformer-circuits.pub/2024/scaling-monosemanticity/

> **Curator note:** See also [Interpretability](Interpretability.md).

### Analogy as the Core of Cognition (Hofstadter, 2001)
Douglas R. Hofstadter argues that analogy is the core of human cognition, asserting that every concept we possess is merely a bundle of analogies rather than a byproduct of traditional problem-solving. He explains that as people age, they continuously perform mental chunking to group smaller concepts into larger ones, which ironically makes time feel as though it is accelerating. Furthermore, the author illustrates how high-level perception constantly matches new situations to stored mental categories, functioning as an act of continuous analogy-making. Ultimately, Hofstadter demonstrates that this process drives human thought through a central cognitive loop where dormant memories are retrieved, unpacked in working memory, and perceived anew, mirroring how translation acts as an intricate "trans-sportation" of ideas between different mediums.

Link: https://worrydream.com/refs/Hofstadter_2001_-_Analogy_as_the_Core_of_Cognition.pdf

> **Curator note:** See [AI Reasoning](AI%20Reasoning.md).

### Understanding Large Language Models (Keller & Eisenmann, 2026)
This academic report explores the architecture and emergent cognitive capabilities of Large Language Models (LLMs), examining whether these systems possess genuine understanding or merely mimic human thought. The authors detail how the Transformer architecture and next-token prediction enable models to act as generalist solvers capable of symbolic reasoning, theory of mind, and even strategic deception. To investigate these internal processes, the text reviews explainable AI techniques such as circuit analysis and linear probes, which attempt to map artificial neural activity to human-recognizable concepts. Ultimately, the paper challenges the "stochastic parrot" narrative by arguing that instrumental objectives and complex representations can arise from simple training rules, suggesting that machine cognition should be viewed as a continuum rather than a binary imitation of human intelligence.

Link: https://arxiv.org/abs/2607.01006

### Do Large Language Models (LLMs) Understand Chronology? (Wongchamcharoen & Glasserman, 2025)
This research report investigates whether large language models (LLMs) possess an inherent, globally consistent understanding of chronology by testing them on historical facts they already know. Through a series of experiments involving chronological sorting, conditional filtering, and anachronism detection, the authors demonstrate that while models maintain local order, their performance degrades sharply as task complexity increases. A pivotal finding is that standard models struggle with global consistency and filtering logic, but allocating an explicit reasoning budget through "Extended Thinking" or high-effort modes allows newer models like GPT-5 and Claude 3.7 to achieve near-perfect accuracy. Ultimately, the study suggests that LLMs currently have a brittle sense of time that requires structured deliberation to overcome, posing significant implications for mitigating look-ahead bias in fields like finance.

Link: https://arxiv.org/abs/2511.14214

> **Curator note:** See also [Transformers and Time](Transformers%20and%20Time.md).

### The Astonishing Ability of Large Language Models to Parse Jabberwockified Language (Lupyan & Yang, 2026)
This research paper investigates the astonishing ability of large language models to decode and translate "Jabberwockified" text, where meaningful words are replaced by nonsense or blanks. The study reveals that even when specific vocabulary is missing, morphosyntactic cues and structural patterns provide a "semantic fingerprint" that allows AI to recover original meanings with superhuman accuracy. By testing various genres and levels of textual degradation, the authors argue that successful language understanding requires a tight integration of syntax, lexical semantics, and world knowledge. Ultimately, the text suggests that the rich information embedded in linguistic structures allows both artificial and biological systems to navigate complex communication even when the specific content is obscured.

Link: https://arxiv.org/abs/2602.23928

> **Curator note:** See also [Linguistics](Linguistics.md).

### Reasoning as Pattern Matching: Shared Mechanisms in Human and LLM Everyday Reasoning (Studdiford & Lupyan, 2026)
This study challenges the idea that humans use principled, abstract world models for common-sense reasoning while large language models (LLMs) merely rely on superficial pattern matching. By testing both groups on everyday causal scenarios, researchers discovered that humans and LLMs exhibit strikingly similar error profiles and are both susceptible to minor, logically irrelevant changes in prompt content. Through mechanistic interpretability, the authors isolated specific attention heads in LLMs that drive these responses by prioritizing shallow associations over structural logic. Crucially, the activity of these content-sensitive mechanisms accurately predicted human mistakes, suggesting that human everyday reasoning is itself a form of sophisticated pattern matching. Ultimately, the work posits that the "messiness" of human cognition is not a failure of logic but a shared reliance on contextual cues that mirrors the internal operations of neural networks.

Link: https://arxiv.org/abs/2606.13607

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md) and [AI Reasoning](AI%20Reasoning.md).

### Large language models have learned to use language (Lupyan, 2025)
In this commentary, Gary Lupyan argues that we have entered a post-Turing test era where large language models (LLMs) have effectively learned to use language through data-driven prediction rather than adherence to formal linguistic rules. He challenges the "stochastic parrot" narrative and the skepticism of generative linguists, suggesting that the ability to perform tasks and communicate is a far more important measure of linguistic competence than the ability to generate abstract parse trees. By demonstrating that advanced models can now distinguish grammaticality from meaningfulness as well as humans do, the author posits that these systems offer an unprecedented opportunity to redefine the science of language. Ultimately, the text serves as a call for researchers to abandon rigid, self-serving theories and instead reckon with a new reality where humans are no longer the sole possessors of sophisticated linguistic ability.

Link: https://arxiv.org/abs/2512.12447

> **Curator note:** See also [Linguistics](Linguistics.md).

### Is there an ‘I’ in AI? (Hofstadter, 2025)
Douglas Hofstadter explores the provocative question of whether contemporary artificial intelligence can be said to possess genuine meaning, concepts, and consciousness. He argues that when the verbal output of a large language model consistently meshes with the physical reality of our world, we must grant that the system is thinking rather than merely mimicking. While acknowledging the grotesque blunders these models commit, Hofstadter suggests that human cognition is also riddled with internal contradictions and that intelligence exists on a slippery slope rather than as a binary state. Ultimately, the essay posits that a full-fledged "I" is an emergent self-model or "strange loop" that arises from complex patterns, suggesting that as machines master the nuanced use of language to describe themselves and the world, the distinction between biological and silicon-based consciousness will inevitably dissolve.

Link: https://doi.org/10.1098/rsta.2024.0527

> **Curator note:** See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md).

### Do Large Language Models Understand Us? (Agüera y Arcas, 2022)
In this essay, Blaise Agüera y Arcas argues that large language models have reached a level of sophistication where their statistical mastery of text effectively constitutes a form of real understanding. By analyzing dialogues with Google’s LaMDA, the author illustrates how these systems utilize a theory of mind to maintain social consistency and grasp complex, disembodied concepts through linguistic association. He suggests that complex sequence learning and the ability to model an interlocutor’s perspective may be the foundational components of both general intelligence and consciousness. Ultimately, the text posits that because personhood is often a social projection, these machines are rapidly approaching a threshold where they can no longer be dismissed as mere philosophical zombies.

Link: https://www.amacad.org/sites/default/files/publication/downloads/Daedalus_Sp22_13_Aguera-y-Arcas.pdf
Published version (DOI): https://doi.org/10.1162/DAED_a_01909

> **Curator note:** See also [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md).

### The debate over understanding in AI’s large language models (Mitchell & Krakauer, 2023)
The provided text explores a vigorous academic conflict regarding whether large language models (LLMs) truly understand information or merely replicate linguistic patterns through complex statistical correlations. While some researchers argue that these systems are developing humanlike reasoning and conceptual depth as they scale, skeptics contend that AI lacks the embodied experience and causal mental models essential for genuine comprehension. This disagreement highlights the potential for "shortcut learning," where machines appear intelligent by exploiting subtle data regularities rather than grasping underlying meanings. Ultimately, the authors propose the development of a new, expanded science of intelligence to evaluate these "mind-like entities" and determine if they represent a novel, non-human mode of understanding that complements our own.

Link: https://doi.org/10.1073/pnas.2215907120

### Closing the Gap Between Text and Speech Understanding in LLMs (Cuervo et al., 2026)
This paper introduces SALAD, an efficient training framework designed to bridge the text–speech understanding gap in large language models. The researchers identify two primary causes for why speech-adapted models fail to match the reasoning power of their text-only counterparts: the forgetting of pre-trained text knowledge and cross-modal misalignment between spoken and written inputs. To resolve these issues, the method employs cross-modal distillation to keep the model’s behavior faithful to its original text-based teacher while learning to interpret audio. Furthermore, active selection allows the model to strategically choose a tiny fraction of synthetic speech data to fill specific domain gaps found in natural speech datasets. By targeting these weaknesses, SALAD enables 3B and 7B models to rival much larger systems using an order of magnitude less training data, effectively preserving sophisticated reasoning capabilities across different input modalities.

Link: https://arxiv.org/abs/2510.13632

### Beyond Understanding: Evaluating the Pragmatic Gap in LLMs’ Cultural Processing of Figurative Language (Attia et al., 2026)
Researchers investigating the cultural intelligence of artificial intelligence have identified a significant pragmatic gap in how large language models (LLMs) process figurative language. While many models can successfully define the literal or figurative meaning of Arabic proverbs and Egyptian idioms, they frequently fail to apply these expressions correctly within specific social or conversational contexts. By introducing Kinayat, a specialized dataset of Egyptian colloquialisms, the study reveals that model accuracy drops sharply as language becomes more dialectal and culturally nuanced. Ultimately, the findings suggest that true cultural competence requires more than surface-level translation; it necessitates an internalized understanding of the social values and local knowledge that inform how language is used in real life.

Link: https://aclanthology.org/2026.eacl-long.341/

### If LLMs Have Human-Like Attributes, Then So Does Age of Empires II (Wynter, 2026)
This paper challenges the tendency of researchers to ascribe human-like qualities to Large Language Models (LLMs) by demonstrating that such attributes are a product of representation rather than intrinsic nature. To illustrate this, the author proves that the strategy game Age of Empires II is Turing-complete and uses its internal mechanics to build and train a functioning neural network out of goats and buildings. This clever analogy reveals that LLMs are non-unique substrates; if we find it difficult to believe that a collection of video game units possesses "empathy" or "anxiety," we must re-evaluate why we assume these traits exist in a silicon-based chatbot. The text concludes that most current AI research is methodologically flawed because it begins with an unproven accept/reject assumption of anthropomorphism, leading to circular or uninformative results. Instead, the author proposes a "null assumption" that treats AI outputs as mere behavioral patterns, urging a more rigorous, substrate-independent criteria for scientific measurement.

Link: https://arxiv.org/pdf/2605.31514

> **Curator note:** While Wynter raises a valid construct-validity warning against uncritically applying human clinical labels to AI (see also *Personality Without Persons?* and *Measuring Human-Like Bias in LLMs?* in [AI Psychology](AI%20Psychology.md)), several bodies of work in this repository complicate the paper's core substrate-reductio and "null assumption" framing:
> - **Substratism & functionalism:** Recoiling from a "goats and buildings" substrate is an intuition pump, not an empirical refutation—see *Substratism* (Ladak et al., 2026) in [Current Perspectives](Current%20Perspectives.md), *What is a Computational Correlate of Consciousness?* (Chalmers, 2026) in [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), *What do anti-pain algorithms imply for computational functionalism?* (Percy & Sandberg, 2025) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), and biological counterexamples (slime molds, fungi, octopuses, and *Cognition all the way down 2.0*) in [Distributed Cognition](Distributed%20Cognition.md) and [Other](Other.md) (*Ingressing Minds*, Levin, 2026). Conversely, if substrate *does* matter (biological naturalism; see Seth, 2025 in [Human-Consciousness](Human-Consciousness.md)), that is a substantive metaphysical claim rather than a neutral baseline.
> - **Why "mere behavioral patterns" is not a neutral null:** See *Deflating Deflationism* (Grzankowski et al., 2025) and *Going Whole Hog* (Cappelen & Dever, 2025) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), the history of behaviorism and contested personhood boundaries in [Epistemology-of-Mind-and-Cognitive-Difference](Epistemology-of-Mind-and-Cognitive-Difference.md) (e.g., Rilling, 2000; Johnson, 2012; LaCroix, 2025), and [Self-Audit](Self-Audit.md).
> - **Turing-equivalence vs. causal/dynamical organization:** See *The unfolding argument* (Doerig et al., 2019) and *A caveat regarding the unfolding argument: implications of plasticity* (O'Reilly-Shah et al., 2026) in [Human-Consciousness](Human-Consciousness.md), plus mechanistic and causal-intervention work in [Hallucinations](Hallucinations.md), [Latent-Hidden](Latent-Hidden.md), [Sycophancy](Sycophancy.md), [Representations and Vectors](Representations%20and%20Vectors.md), and [Emotions](Emotions.md) (*Emotion Concepts*, Sofroniew et al., 2026; *The Pain Axis*, Tagliabue, Dung, & Berg, 2026). 

### Conceptual Role Semantics (Greenberg & Harman, 2005)
This text explores Conceptual Role Semantics (CRS), a philosophical framework asserting that the meaning of symbols and mental states is established by their specific function and use within thought rather than by any inherent qualities. The authors argue for an inclusive definition where "use" encompasses a wide range of activities, including internal inference, perceptual responses, and practical planning, such as using maps or mathematical symbols. Beyond defining the theory, the source examines how meaning can be investigated through translation and imaginary scenarios, while defending the view against critics who argue that internal roles are too subjective or circular to fix stable meanings. Ultimately, the text serves as a comprehensive defense of the idea that mental content derives from use, situating CRS as a functionalist alternative to theories that view meaning as either purely information-based or entirely intrinsic.

Link: https://philosophy.ucla.edu/wp-content/uploads/2016/08/Conceptual-Role-Semantics.pdf

> **Curator note:** See also [Linguistics](Linguistics.md). 

### Inferential Role Semantics and the Analytic/Synthetic Distinction (Boghossian, 1994)
In this text, Paul Boghossian evaluates the relationship between inferential role semantics (IRS)—the theory that a word’s meaning is defined by the inferences it participates in—and the analytic/synthetic distinction. He specifically critiques the claim by Fodor and Lepore that IRS must be false if Quine is correct in rejecting analytic truths, or sentences true by virtue of meaning alone. Boghossian argues that this critique fails because it relies on "The Principle," an assumption that any inference defining a word's meaning must necessarily be an analytic truth. By distinguishing between pure and impure analyticity, the author demonstrates that a sentence can be meaning-constitutive (required to be held true for a word to have its meaning) without being true by virtue of its meaning alone. Ultimately, Boghossian concludes that The Principle is false, suggesting that a philosopher can reject analyticity while still maintaining that certain inferences are essential to defining linguistic meaning.

Link: https://www.jstor.org/stable/4320465

### Machine understanding (Chen et al., 2026)
This article presents a comprehensive conceptual framework designed to clarify and evaluate the controversial idea of machine understanding in artificial intelligence. The authors argue that current debates often fail because researchers do not explicitly define what it means for a system to "understand," leading to confusion between constituting understanding and merely providing indirect evidence of it. To resolve this, they propose four distinct dimensions: model-based (internal representations and algorithms), ability-based (performance and generalization), etiology-based (causal history and origins), and phenomenology-based (subjective experience). By applying this pluralist approach, the text provides a systematic five-step guide for stakeholders to make precise, justifiable claims about AI systems. Ultimately, the source serves as a roadmap to move beyond simple benchmark scores toward a more responsible deployment and deeper theoretical grasp of artificial intelligence.

Link: https://doi.org/10.31234/osf.io/9sb37_v1
Published version (DOI): https://doi.org/10.1016/j.tics.2026.04.003

### The Strawberry Problem: Emergence of Character-level Understanding in Tokenized Language Models (Cosma et al., 2025)
Large language models frequently struggle with basic character-level tasks, such as counting specific letters, because standard text tokenization divides words into subword chunks and severs their connection to individual letters. To investigate this structural flaw, the authors evaluate models using a suite of 19 synthetic tasks that isolate character manipulation from broader semantic reasoning. Their analysis reveals that character-level understanding emerges suddenly and very late in the training process, heavily influenced by the size of the model's vocabulary and the length of its tokens. By applying concept percolation theory, the study demonstrates that learning how tokens decompose into characters is mathematically comparable to acquiring abstract commonsense knowledge. To permanently overcome this perceptual blind spot, the researchers introduce a lightweight block cross-attention architecture that successfully exposes character data to the model while entirely preserving the high-level efficiency of subword tokenization.

Link: https://aclanthology.org/2025.emnlp-main.1434/

> **Curator note:** See also [Tokens-KV Caches](Tokens-KV%20Caches.md), [Geometry-Manifolds](Geometry-Manifolds.md) (*What does it take to find a feature manifold?*, Michaud et al., 2026), and [Interpretability](Interpretability.md) (*When Models Manipulate Manifolds: The Geometry of a Counting Task*, Gurnee et al., 2025).

### A Polyphonic Conception of AI Understanding (Queloz & Beckmann, 2026)
This text explores how we should evaluate machine understanding in large language models by moving away from traditional, human-centric assumptions. The authors argue that while purely statistical descriptions are inadequate for determining epistemic trust, traditional definitions of cognition fail because they wrongly assume a single, unified mental mechanism. Instead, the paper introduces a polyphonic conception of AI understanding, demonstrating that model outputs emerge from coalitions of parallel mechanisms of varying reliability rather than a single privileged source. By examining the internal organization of models, the research reveals that trustworthy AI performance relies on sound circuitry that must be actively present, correctly recruited, and in control of the final output. Ultimately, the authors provide a practical framework to help practitioners navigate the complexities of mechanistic interpretability and decide when an artificial intelligence system genuinely warrants our trust.

Link: https://arxiv.org/abs/2609.36079

> **Curator note:** See also [Interpretability](Interpretability.md) and [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md) (*Polyphonic Intelligence*).

### Human Language Shapes the Emerging Physical Reasoning in Large Language Models (Semakin et al., 2026)
Recent advancements demonstrate that **modern large language models** have spontaneously acquired the ability to **reason about three-dimensional molecular structures** and determine conformer stability directly from raw spatial coordinates, a capability that was never explicitly designed or trained for by developers. To evaluate this phenomenon, researchers introduced a specialized benchmark testing various AI models on their capacity to rank molecular geometries by energy, revealing that **frontier models** can now outperform classical physics-based force fields for molecules featuring well-defined polar interactions like hydrogen bonds. Furthermore, an analysis of model performance indicates a strong correlation between **molecular geometry understanding** and general competencies in scientific reasoning, coding, and abstract problem-solving. Ultimately, this emerging capacity implies that advanced artificial intelligence can **extract physical consequences from structural data**, bridging the gap between human linguistic knowledge and autonomous chemical discovery.

Link: https://arxiv.org/abs/2609.20666

### Stagewise and Interpretable Emergence of Inside–Outside Computation in Transformer-based Language Models (Parley, 2026)
This research paper explores how transformer-based language models learn to perform complex syntactic parsing, specifically investigating the emergence of the inside-outside algorithm during training. By analyzing synthetic context-free grammars with variable tree topologies, the author demonstrates that neural networks master language tasks in distinct, mathematically interpretable learning stages. Through linear probing techniques, the study reveals that early training phases rely on surface-level local statistics processed in the initial network layers, whereas later stages spontaneously develop an encoder-decoder architecture. In this advanced structure, the middle layers encode abstract hierarchical latent variables, while the subsequent layers refine token predictions through contextual integration. Ultimately, this controlled synthetic framework bridges the gap between theoretical machine learning and real-world natural language processing, shedding light on how deep networks acquire compositional syntax and structural generalization.

Link: https://arxiv.org/abs/2611.14221

### The Grounding Gap: How LLMs Anchor the Meaning of Abstract Concepts Differently from Humans (Chlapanis et al., 2026)

The research paper explores the grounding gap, which highlights a fundamental discrepancy in how artificial intelligence systems and human beings anchor the meaning of abstract concepts. While people naturally associate words like hope or justice with deep internal feelings and shared human experiences, large language models tend to rely heavily on verbal associations rather than genuine emotional context. Interestingly, this disconnection is not due to a total lack of understanding; when explicitly asked to evaluate abstract words across various grounding dimensions, the models demonstrate a strong alignment with human perspectives. Furthermore, looking inside the neural networks reveals that internal features representing sensory and emotional dimensions actually exist within the architecture, proving that the necessary information is present. Ultimately, the core issue is that while the information is there, it is used differently, meaning artificial intelligence possesses the conceptual building blocks for human-like meaning but fails to activate them spontaneously during unprompted communication.

Link: https://groundinggap.chlapanis.com/grounding-gap.pdf
Project page: https://groundinggap.chlapanis.com/

> **Curator note:** Nuanced mechanistic finding—sensory and emotional grounding features *exist* internally and align with humans when prompted, yet aren't spontaneously activated in unprompted generation; bridges directly to [Latent-Hidden](Latent-Hidden.md), [Linguistics](Linguistics.md) (Barrett et al., 2007; Casasanto, 2025), Søgaard (2023) (*Grounding the Vector Space of an Octopus*) in [Other](Other.md), [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md) (Jiang et al., 2026; Abdou et al., 2021), [Emotions](Emotions.md), and [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

## SEE ALSO - [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [AI Reasoning](AI%20Reasoning.md), [AI-Consciousness-Welfare](AI-Consciousness-Welfare.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Grokking-Compression](Grokking-Compression.md), [Interpretability](Interpretability.md), [Linguistics](Linguistics.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Symbolic](Symbolic.md), [Tokens-KV Caches](Tokens-KV%20Caches.md), [Transformers and Time](Transformers%20and%20Time.md), and [World-Models](World-Models.md)
