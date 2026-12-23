# Linguistic Studies

> **In this file:** Linguistics and language science in both humans and language models: syntax, semantics, prosody, symbol grounding, semiotics and the brain's language network. A mix of older foundational sources and recent model studies.


### An experimental approach to linguistic representation (Branigan & Pickering, 2017)

In this text, Holly P. Branigan and Martin J. Pickering challenge the traditional division of labor between linguists and psychologists by advocating for structural priming as a superior method for investigating linguistic representations. While linguistic theory has historically relied on acceptability judgments, the authors argue that these explicit intuitions are often confounded by processing difficulty and cannot be used with populations like young children. Instead, they propose that the implicit tendency of speakers to repeat grammatical patterns reveals a single, shallow level of syntax that is distinct from, yet interfaced with, semantic and phonological representations. By synthesizing evidence from diverse languages and developmental studies, the paper seeks to establish a psychologically motivated account of language that replaces static grammatical theories with a dynamic, evidence-based understanding of how the mind structures speech.

Link: https://doi.org/10.1017/S0140525X16002028

### Can Language Models Learn Typologically Implausible Languages? (Xu et al., 2025)

This study investigates whether the architectural design of artificial language models (LMs) inherently favors the same typological universals found in human speech, specifically focusing on the concept of word order harmony. By training models on naturalistic yet "counterfactual" versions of English and Japanese, the researchers tested how efficiently LMs could acquire implausible languages that violate standard linguistic correlations, such as pairing prepositions with verb-final structures. The experiments revealed that while LMs are technically capable of learning these unnatural grammars, they do so with reduced efficiency and lower accuracy compared to typologically plausible languages. Ultimately, the authors argue that these findings suggest domain-general learning biases—rather than innate, language-specific hardware—may be sufficient to explain why certain linguistic patterns dominate across the globe.

Link: https://doi.org/10.1162/TACL.a.640

### What Do Prosody and Text Convey? Characterizing How Meaningful Information is Distributed Across Multiple Channels (Yadavalli et al., 2025) 

This research paper introduces an information-theoretic framework to measure how communication is partitioned between text and prosody (the melodic and rhythmic elements of speech). By applying large speech and language models, the authors quantify the mutual information between specific meanings—such as sarcasm, affect, and questionhood—and the channels of audio versus written text. Their findings reveal that for emotional and sarcastic nuances, the audio channel transmits over ten times more information than text alone, whereas syntax-heavy features like questions rely more heavily on textual cues. Ultimately, the study advocates for a multichannel view of linguistics, demonstrating that analyzing text in isolation misses critical dimensions of human expression.

Link: https://arxiv.org/html/2512.16832v1

### Using Prosody to Predict Syntactic Structure (Min et al., 2026) 

This research paper investigates the syntax-prosody interface by using information theory and machine learning to quantify how much structural information is contained within the "melody" of speech. By analyzing large datasets of both spontaneous conversations and planned audiobooks, the authors demonstrate that prosodic features—specifically word duration and inter-word pauses—significantly reduce uncertainty regarding a sentence’s grammatical structure. Their findings reveal that these vocal cues primarily signal phrase boundaries rather than specific grammatical categories, and they provide the most substantial assistance in naturalistic, unscripted speech. Ultimately, the study suggests that while prosody is often redundant when word identities are known, it functions as a vital error-correcting code that supports language acquisition and robust communication.

Link: https://arxiv.org/abs/2608.30260
Published version (ACL Anthology): https://aclanthology.org/2026.emnlp-main.1761/

### How linguistics learned to stop worrying and love the language models (Futrell & Mahowald, 2025) 

This academic article explores the evolving and often contentious relationship between the scientific study of linguistics and the recent, unprecedented success of artificial language models. The authors argue for a middle-ground perspective, rejecting both the dismissive view that machines are irrelevant to human cognition and the radical claim that engineering success makes linguistic theory obsolete. Instead, they propose that these models serve as working proofs of concept for how complex, rule-like behavior can emerge from statistical learning and flexible neural architectures. By reframing the "poverty of the stimulus" debate, the text suggests that soft simplicity biases within overparameterized systems may explain language acquisition better than hard-coded, innate formal rules. Ultimately, the source positions language models as informative model systems that can help researchers bridge the gap between abstract structural theories and the messy, gradient reality of human communication.

Link: https://arxiv.org/abs/2501.17047

> **Curator note:** See also [Understanding](Understanding.md)—Gary Lupyan's *Large language models have learned to use language* (2025) is a direct open peer commentary on this paper.

### Start Making Sense(s): A Developmental Probe of Attention Specialization Using Lexical Ambiguity (Rivière, 2024)

Researchers investigated how artificial intelligence understands lexical ambiguity by adopting a "developmental approach" to study the internal mechanisms of Transformer language models during their training process. By analyzing various sizes of the Pythia model suite, the authors identified specific attention heads that specialize in connecting ambiguous words to their clarifying context, such as linking the word "lamb" to the modifier "marinated." While larger models like the 410M parameter version developed robust, generalizable circuits for this task, the smaller 14M model relied on fragile mechanisms highly sensitive to word order and grammar. Through causal analysis, the study proved that "ablating" or deactivating these specific heads directly impaired the models' ability to distinguish between different word meanings. Ultimately, this work highlights how contextualization skills emerge at distinct milestones, providing a clearer map of how complex linguistic reasoning is built during a model's growth.

Link: https://doi.org/10.1162/TACL.a.691

> **Curator note:** See also [Interpretability](Interpretability.md).

### From pre-representational cognition to language (Ikegami & Zlatev, 2007)

In this chapter, Ikegami and Zlatev explore the evolutionary and conceptual transition from pre-representational cognition to the complex structures of language. The authors argue that while basic survival relies on dynamical categories—which emerge through direct physical interaction and active perception—true language requires a sophisticated "bifurcation" of the mind into perception and imagination. They introduce the concept of an internal meaning space, a cross-modal network that integrates various sensory inputs and serves as a vital bridge between simple motor skills and conscious mental representations. By examining Japanese mimetics and synaesthetic metaphors, the text illustrates how linguistic meaning remains "grounded" in bodily experience even as it reaches for higher levels of abstract, symbolic communication. Ultimately, the work posits that language is neither purely a mental program nor a simple reflex, but a multi-layered system rooted in the fundamental value systems of life.

Link: https://doi.org/10.1515/9783110207507.2.197

### Information Dynamics of Language Communication (Goodall et al., 2026)

This research introduces a novel information-theoretic framework designed to measure how meaning and influence circulate during human communication. By utilizing large language models to estimate probabilities, the authors developed two primary tools: semantic transfer entropy (STE), which tracks the directional flow of predictive influence between speakers, and semantic partial information decomposition (SPID), which breaks down how multiple sources contribute unique, redundant, or synergistic information. Through diverse experiments, the study demonstrates that these measures can identify asymmetric power dynamics in persuasion, distinguish the quality of therapeutic interactions in counseling, and reveal how logical premises work together to support a claim. Ultimately, the paper provides a principled, mathematical method for quantifying the dynamics of language across digital, clinical, and pedagogical settings without relying on surface-level word counts.

Link: https://arxiv.org/abs/2606.30096

### In Defense of the Systems Reply (Lecours, 2010)

Sascha Lecours’ thesis, In Defense of the Systems Reply, serves as a philosophical rebuttal to John Searle’s famous Chinese room thought experiment. While Searle argues that computers merely manipulate symbols without genuine comprehension, Lecours defends the idea that understanding emerges from the total system rather than any individual component. The text systematically dismantles Searle’s objections, specifically addressing the memorization counter-argument and the perceived gap between syntax and semantics. Ultimately, Lecours advocates for a behaviorist standard, suggesting that a modified Turing Test remains the most valid measure for identifying a mind.

Link: https://uwspace.uwaterloo.ca/bitstreams/e7eab61d-8145-4dbe-863f-49582f94ddfe/download

> **Curator note:** See also [Understanding](Understanding.md) and [Historical-Foundational AI](Historical-Foundational%20AI.md).

### Language, Language Disturbances, and the Texture of Consciousness (Schutz, 1950)

In this scholarly article, Alfred Schutz explores the profound intersection between neurological language disturbances and the philosophical structure of human thought. By examining the clinical research of Kurt Goldstein on brain injuries, Schutz highlights how the loss of abstract or categorial attitudes fundamentally alters an individual’s ability to use symbols and perceive typical patterns in the world. He elegantly synthesizes these medical findings with the theories of thinkers like Bergson, Cassirer, and Husserl, arguing that language is not merely a tool but a reflection of the tensions of consciousness and our attention to life. Ultimately, the text serves to demonstrate that understanding speech pathologies can reveal the hidden mechanisms of typification and relevance that allow healthy minds to navigate reality and social interaction.

Publication: *Social Research*, Vol. 17, No. 3 (1950), pp. 365–394 (reprinted in *Collected Papers I*, pp. 260–286).

### Language, music, syntax and the brain (Patel, 2003)

This research explores the deep cognitive connection between language and music by focusing on syntax, the system of rules used to organize discrete elements into complex, hierarchical structures. While historical evidence of patients with brain damage suggested these two domains were entirely separate, modern neuroimaging reveals a significant neural overlap in how the brain handles linguistic and musical sequences. The author proposes the Shared Syntactic Integration Resource Hypothesis (SSIRH) to resolve this contradiction, arguing that while the long-term mental maps for words and notes are stored in different areas, they both rely on a common set of processing resources located in the frontal regions of the brain. By examining how we integrate distant elements in a sentence or a chord progression, the text suggests that these domains compete for the same computational energy. This unified framework ultimately predicts that individuals with specific language impairments, such as Broca’s aphasia, will also demonstrate measurable difficulties in perceiving musical structure.

Link: https://doi.org/10.1038/nn1082

### Bridging the Gap Between Prosody and Pragmatics: The Acquisition of Pragmatic Prosody in the Preschool Years and Its Relation With Theory of Mind (Pronina et al., 2021)

This research article investigates the development of pragmatic prosody—the use of vocal features like pitch, duration, and intensity to convey social meaning—among children aged three to four. By utilizing the Audiovisual Pragmatic Test (APT), the study evaluates how preschoolers transition from mastering simple communication to managing complex vocal nuances that reflect their internal beliefs and emotions. A central theme of the work is the exploration of how these expressive speech skills relate to a child's Theory of Mind (ToM), or their ability to understand the mental states of others. The findings suggest that while young children can easily produce prosody for unbiased speech acts, such as basic questions, they struggle with biased speech acts that require encoding subtle disbelief or surprise. Ultimately, the paper argues that the acquisition of advanced vocal expression is driven by a sophisticated interaction between age-related development and social-cognitive maturation.

Link: https://doi.org/10.3389/fpsyg.2021.662124

> **Curator note:** See also [Theory of Mind](Theory%20of%20Mind.md).

### Evidence from Formal Logical Reasoning Reveals that the Language of Thought is not Natural Language (Kean et al., 2026)

This research investigates whether the human "language of thought" is truly built upon natural language or if logical reasoning operates through a separate cognitive system. By combining fMRI brain imaging of healthy adults with behavioral studies of patients suffering from severe aphasia, the authors demonstrate that the brain regions responsible for sentence processing are not required for inductive or deductive logic. While inductive reasoning appears to recruit the multiple demand system—a network associated with general problem-solving—deductive reasoning utilizes a distinct set of frontal and parietal areas entirely independent of linguistic structures. These findings suggest that human thought is modular, meaning our ability to calculate, reason, and infer relies on a non-linguistic representational format rather than the words and grammar we use to communicate.

Link: https://doi.org/10.1101/2025.07.26.666979

> **Curator note:** Pairs directly with Mahowald et al. (2024), *Dissociating language and thought*, in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md); see also [AI Reasoning](AI%20Reasoning.md).

### Studies of Interference in Serial Verbal Reactions (Stroop, 1935)

In this seminal 1935 paper, J. Ridley Stroop investigates the phenomenon of associative interference by measuring how conflicting stimuli affect the speed of human speech. His research demonstrates that while reading a color name is barely hindered by the ink color it is printed in, naming the ink color itself becomes significantly slower and more difficult when the physical text spells out a different color. Stroop concludes that this disparity exists because reading is a highly practiced, automatic habit, whereas naming colors is a less frequent activity that struggles to overcome the dominant impulse to read. Through series of experiments involving practice and repetition, the text explores how these ingrained verbal reactions can be modified over time, ultimately suggesting that our cognitive efficiency is a direct product of our environmental training and education.

Link: https://psych.hanover.edu/classes/Cognition/Archive/2009/Papers/stroop%201933.pdf
Published version (DOI): https://doi.org/10.1037/h0054651

### Bridging Linguistic Structure and Mechanistic Interpretability for Conceptual Interpretation in Language Models (Aljaafari et al., 2026)

This research introduces Definitional Semantic Role Analysis (DSRA), a novel framework designed to uncover how language models mentally construct meaning from complex definitions. By applying causal tracing to a reverse dictionary task, the authors identify the specific internal layers and components responsible for mapping descriptive language to abstract concepts. Their findings reveal a sophisticated functional differentiation where MLP layers retrieve core content in early stages, while MHA layers and hidden states aggregate this information in later layers to form a final prediction. Crucially, the study demonstrates that these internal processes are not random but align systematically with linguistic structures like "genus" and "differentia," showing consistent patterns across both English and Spanish models.

Link: https://aclanthology.org/2026.conll-main.44/

> **Curator note:** See also [Interpretability](Interpretability.md).

### Fantastic Semantics and Where to Find Them: Investigating Which Layers of Generative LLMs Reflect Lexical Semantics (Liu et al., 2024)

This research investigates how generative large language models like Llama2 process word meanings across their internal layers, contrasting them with older models like BERT. The authors discover that while BERT captures the best lexical semantics in its highest layers, Llama2 identifies word meanings most accurately in its lower layers. As information moves toward the top of a generative model, the focus shifts from understanding the current word to predicting the next token, causing a decline in the quality of the specific word's representation. By using a word-in-context benchmark, the study provides practical guidance on which hidden states to extract for linguistic tasks, suggesting that predictive ability improves even as the model’s internal "understanding" of a static term fades in the deeper layers.

Link: https://aclanthology.org/2024.findings-acl.866/

> **Curator note:** See also [Interpretability](Interpretability.md) and [Representations and Vectors](Representations%20and%20Vectors.md).

### Biosemiotic Perspectives on Language and Linguistics (Velmezova et al., 2015)

This text investigates the historical and conceptual intersection of biology and linguistics, arguing that both fields are rooted in a shared philosophical lineage of natural organicism. The author traces how nineteenth-century thinkers viewed languages and species as evolving historical entities, a perspective that eventually gave rise to the modern field of biosemiotics. Central to this discussion is the rejection of psychologism, with the text highlighting how scholars like Thomas Sebeok and Noam Chomsky treat language as a species-specific biological tool for mental modeling rather than a mere system for communication. Ultimately, the work seeks to bridge the gap between the life sciences and the study of signs by framing language as a natural object governed by deep, innate principles.

Link: https://doi.org/10.1007/978-3-319-20663-9_1
Book page: http://www.springer.com/us/book/9783319206622

### Language and Symbol in Indian Semiotics (Gerow, 1984)

This article explores the intersection of Western and Eastern semiotics by comparing Charles Sanders Peirce’s triad of signs with classical Indian semantic theory. Edwin Gerow investigates how Indian thinkers independently developed analogues to the icon and index through concepts like gauni and laksana, which distinguish between metaphors of similarity and those of consequential relation. The text's primary purpose is to identify an Indian counterpart to Peirce’s symbol, ultimately locating it in the theory of dhvani, or poetic suggestion. Gerow concludes that while Indian semiotics offers a sophisticated "thirdness," it is uniquely shaped by a view of language as a natural, impersonal power rather than a mere social convention.

Link: https://www.jstor.org/stable/1398627

### Can a Large Language Model Replace Humans at Rating Lexical Semantic Relations Strength? (dos Santos & Leal, 2026)

This research explores whether Large Language Models (LLMs) can successfully emulate human intuition when measuring the semantic strength of relationships between words. By testing various models from providers like OpenAI and Google against established human-annotated datasets, the authors demonstrate that LLM predictions correlate remarkably well with human judgments of similarity and relatedness. A critical component of the study involved using a new, unpublished dataset (PAP900) to prove that these models possess a genuine linguistic understanding rather than simply reciting memorized data from their training. Ultimately, the paper suggests that LLMs are now sophisticated enough to supplement or replace traditional algorithms and expensive human crowdsourcing in complex semantic evaluation tasks.

Link: https://doi.org/10.1162/COLI.a.587

### Distributed Sensitivity to Syntax and Semantics throughout the Language Network (Shain et al., 2024)

This research challenges the long-held belief that the human brain processes grammar (syntax) and meaning (semantics) in strictly separate, specialized hubs. By using high-precision fMRI to map individual brain activity, the authors discovered that sensitivity to both linguistic structure and content is actually distributed throughout a broad frontotemporal network. While earlier studies suggested that specific regions like the inferior frontal gyrus were "syntactic hubs" indifferent to meaning, this study demonstrates that almost all language areas respond more robustly when lexical meaning is present. Furthermore, the study reveals that the brain’s increased activity in response to longer word sequences is driven by general linguistic complexity rather than the formal rules of syntactic constituency alone. Ultimately, the text argues for an integrated language network where brain regions differ by the degree of their involvement rather than by the fundamental kind of information they process.

Link: https://doi.org/10.1162/jocn_a_02164

> **Curator note:** Also check *The Semantic Hub Hypothesis* in [Representations and Vectors](Representations%20and%20Vectors.md).

### The semantic richness of abstract concepts (Recchia & Jones, 2012)

This research paper investigates how different types of semantic richness influence our ability to process concrete versus abstract words. The authors demonstrate a significant cognitive dissociation: while concrete concepts are recognized faster when they possess many physical features and real-world locations, abstract concepts depend more on having a high number of semantic neighbors within linguistic contexts. By collecting new feature generation norms for abstract terms, the study reveals that although these words often evoke social or internal experiences, such attributes do not facilitate early recognition in the same way perceptual properties aid concrete objects. Ultimately, the work suggests that our mental representations of abstract ideas are uniquely grounded in language, whereas our understanding of concrete items is rooted in their physical and situational associations.

Link: https://doi.org/10.3389/fnhum.2012.00315

### The neural correlates of the body-object interaction effect in semantic processing (Hargreaves et al., 2012)

This research paper investigates the body-object interaction (BOI) effect, which suggests that our ability to physically manipulate a word's referent influences how we process language. By using fMRI technology during a semantic categorization task, the authors discovered that words describing objects easy to touch or hold trigger significant activity in the left inferior parietal lobule, a region of the brain dedicated to kinesthetic memory. These findings support the theory of embodied cognition, proposing that the brain recruits sensorimotor systems to help construct the meaning of words even when no physical movement is occurring. Ultimately, the study demonstrates that perceptual experience is not just an after-effect of reading, but a fundamental component of how we understand and categorize information.

Link: https://doi.org/10.3389/fnhum.2012.00022

### Can Peanuts Fall in Love with Distributional Semantics? (Michaelov et al., 2023)

This study investigates whether the human brain’s ability to accept surreal scenarios—such as a peanut falling in love—requires complex mental simulations or can be explained by simple distributional semantics. By testing computational language models and word vectors against classic psycholinguistic data, the researchers found that these systems could replicate the "reversal effect" where a normally bizarre word becomes more predictable than a common one based on the preceding story. These findings suggest that the brain's flexible expectations, often attributed to sophisticated situation models, may actually be driven by the statistical patterns of language and lexical priming. Ultimately, the text argues that while human comprehension is remarkably dynamic, much of this sensitivity can be accounted for by the distributional information inherent in linguistic context alone.

Link: https://arxiv.org/abs/2301.08731

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### A Categorical Analysis of Large Language Models and Why LLMs Circumvent the Symbol Grounding Problem (Floridi et al., 2025)

Using a categorical framework, this paper argues that large language models do not solve the symbol grounding problem but instead circumvent it by exploiting pre-grounded human content. The authors model the transformation of information into truth-evaluated propositions as a subcategory of relations, contrasting the human path of direct experience and interpretation with the artificial path of statistical pattern matching. They define soundness as an entailment relation where the AI’s output must be a subset of the human ground-truth; consequently, hallucinations are characterized as structural failures of this entailment rather than mere technical bugs. Ultimately, the study asserts that LLM competence is epistemically parasitic on human experience and social norms, serving as a sophisticated interface to accumulated knowledge without possessing any genuine understanding of the world.

Link: https://arxiv.org/abs/2512.09117

> **Curator note:** Classic deflationary / "epistemic parasitism" argument on symbol grounding. For work that complicates or pushes back against this framing, see Pavlick (2023) below, *The Vector Grounding Problem* (Mollo & Millière, 2023) in [Representations and Vectors](Representations%20and%20Vectors.md), Xu et al. (2025) and Louwerse & Benesh (2012) in [Understanding](Understanding.md), and *Deflating Deflationism* (Grzankowski et al., 2025) in [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md).

### The Temporal Structure of Language Processing in the Human Brain Corresponds to the Layered Hierarchy of Deep Language Models (Goldstein et al., 2023)

This research demonstrates that the internal architecture of deep language models (DLMs), such as GPT-2, serves as a functional map for how the human brain processes spoken narrative over time. By utilizing high-resolution electrocorticography (ECoG) data, the authors discovered a remarkable alignment between the layered hierarchy of neural network computations and the temporal sequence of activity in the brain's language centers. Specifically, the study reveals that the progression from early to late layers in a computer model corresponds to the chronological accumulation of linguistic information within high-order regions like Broca’s area. This suggests that the brain transforms speech through a series of nonlinear transformations similar to the mathematical operations used by artificial intelligence to derive meaning from context. Ultimately, these findings advocate for a new computational paradigm in neuroscience, proposing that the spatial layers of modern AI can successfully model the complex spatiotemporal dynamics of human communication.

Link: https://doi.org/10.1038/s41467-025-65518-0

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Symbols and grounding in large language models (Pavlick, 2023)

Ellie Pavlick’s article explores whether large language models (LLMs) can serve as plausible representations of human language understanding despite common skepticism from the scientific community. Rather than judging these models solely on their external performance, the author argues that researchers must investigate their underlying competence by analyzing the internal algorithms and representations they develop "under the hood." She specifically challenges the notion that LLMs are disqualified as cognitive models due to a perceived lack of symbolic structure and grounding, providing evidence that these systems can implicitly learn discrete concepts and map internal data to the physical world. Ultimately, the text posits that it is premature to dismiss LLMs as insights into the human mind, suggesting that the next decade of empirical study will likely reveal deeper connections between artificial and biological language processing.

Link: https://doi.org/10.1098/rsta.2022.0041

### A polar coordinate system represents syntax in large language models (Diego-Simón et al., 2024)

This research introduces the Polar Probe, a novel framework demonstrating that large language models (LLMs) organize syntactic information within a polar coordinate system. While previous methods could only identify the existence of a grammatical link through spatial distance, this new approach reveals that the relative direction between neural activations encodes the specific type and direction of syntactic relations. By analyzing models like Llama-2 and Mistral, the authors show that these complex linguistic trees are efficiently mapped into a low-dimensional subspace, primarily within the models' intermediate layers. Ultimately, the study bridges the gap between symbolic linguistic theory and connectionist AI, suggesting that LLMs spontaneously develop a geometric internal logic that mirrors the hierarchical structure of human language.

Link: https://arxiv.org/abs/2412.05571

> **Curator note:** See also [Symbolic](Symbolic.md) and [Geometry-Manifolds](Geometry-Manifolds.md).

### Evidence Against Syntactic Encapsulation in Large Language Models (McGee et al., 2026)

This research examines whether the internal mechanisms of large language models (LLMs) process grammar in isolation or if they are influenced by word meaning, a concept known as syntactic encapsulation. By identifying "syntax-specialized" attention heads in models like BERT and Llama 2, the authors investigated whether these components maintain consistent focus on grammatical rules even when sentences become semantically implausible. The study found that when a sentence lacks logical sense, these specialized heads significantly reduce their attention to the correct grammatical structure and often shift focus toward semantic lures that seem more meaningful. These results suggest that LLMs do not possess a modular, independent grammar processor; instead, their understanding of syntax is penetrable to semantics. Ultimately, this behavior mirrors the human mind, where the logical plausibility of a message informs how we parse its structure from the very first moment of processing.

Link: https://doi.org/10.1111/cogs.70187

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Musicology and Linguistics: Integrating the Phraseology of Text and Tune in the Creative Process (Nketia, 2002)

This text by J.H. Kwabena Nketia examines the integral relationship between music and language, specifically how the linguistic properties of speech shape the structural foundations of song. Drawing on the concept of prosodies, the author illustrates how the rhythmic pulses of syllables and the melodic contours of speech tones are directly mirrored in musical composition, particularly within African traditions. The study highlights the importance of phraseology, which involves the intentional arrangement of verbal and musical units to create a specific stylistic swing or aesthetic character. Ultimately, Nketia argues that song making is a unified creative process where text and tune are coterminous, ensuring that even spontaneous improvisations remain anchored to the underlying rhythmic and tonal patterns of the language.

Link: https://www.jstor.org/stable/1519954

### Latent linguistics: the conception of language in large language models (Poibeau, 2025)

Thierry Poibeau’s work explores how modern large language models (LLMs) embody specific philosophical and linguistic theories, moving from their technical roots in distributional semantics to their resonance with structuralist thought. By analyzing LLMs as systems that generate meaning through internal relations among signs rather than direct real-world experience, the text highlights a fundamental tension between syntactic fluency and the lack of referential grounding. The author examines critical perspectives, such as the "stochastic parrot" hypothesis, which argue that these models mimic understanding without genuine comprehension or an ability to verify factual truth. Ultimately, the chapter investigates how emerging methods like multimodality and human feedback attempt to bridge this gap, suggesting that LLMs function within a pragmatic framework of language use even while remaining detached from physical reality.

Link: https://www.jstor.org/stable/jj.37105684.5

### Late Transformer Layers Recode Syntax Canonically: Evidence from Greek Scrambling and Cross-Layer Generalisation (Zacharopoulos et al., 2026)

This research investigates how large language models process word order by analyzing Greek scrambling, a linguistic feature where sentence structure can change without altering meaning. While traditional studies suggest that syntactic information simply fades in the final stages of a model, this paper reveals a directional recoding process where late layers systematically transform varied word orders into a canonical format. By applying a cross-layer generalisation analysis, the authors demonstrate that a sign reversal in neural patterns causes models to treat nearly all non-standard sentences as standard ones by the time they reach the output. Ultimately, the study provides a testable prediction for human brain studies, suggesting that both artificial and biological intelligence might simplify complex syntax into "default" mental representations during deep processing.

Link: https://arxiv.org/abs/2609.00416

> **Curator note:** See also [Interpretability](Interpretability.md).

### Emergence of Phonemic, Syntactic, and Semantic Representations in Artificial Neural Networks (Orhan et al., 2026)

This research investigates how artificial neural networks spontaneously develop internal representations of language that mirror the stages of human child development. By using a specialized "structural probe" to analyze model activations, the authors demonstrate that both speech and text models naturally organize their internal logic into linear subspaces that correspond to the geometry of phonemic, lexical, and syntactic structures. The study reveals a distinct sequential emergence where models first categorize sounds (phonemes), then learn word meanings (semantics), and finally master sentence structure (syntax). While these algorithms qualitatively replicate the developmental trajectory seen in infants, they are significantly less efficient, requiring several orders of magnitude more data to reach the same milestones. Ultimately, this work suggests that self-supervised learning provides a powerful computational framework for understanding the mechanical principles that underpin language acquisition in the human brain.

Link: https://arxiv.org/abs/2601.18617

> **Curator note:** See also [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md).

### Learning Syntax Without Planting Trees: Understanding Hierarchical Generalization in Transformers (Ahuja et al., 2025)

This research paper investigates why and how transformer-based language models exhibit hierarchical generalization, a phenomenon where models inherently learn structural language rules without explicit tree-structure encoding. The authors systematically evaluate various training objectives and demonstrate that the language modeling objective acts as a crucial inductive bias, consistently driving models to generalize hierarchically across diverse datasets, unlike alternative objectives such as sequence-to-sequence or classification modeling. Through targeted attention head pruning experiments, the study reveals that competing subnetworks representing both linear and hierarchical rules co-exist within the model throughout its training dynamics. Finally, employing a Bayesian framework, the authors establish a correlation showing that transformers favor hierarchical generalization because hierarchical grammars offer a simpler, more optimal explanation for syntactically diverse language data.

Link: https://aclanthology.org/2025.tacl-1.6/

> **Curator note:** See also [Symbolic](Symbolic.md) and [Understanding](Understanding.md).

### Information Compression as a Unifying Principle in Human Learning, Perception, and Cognition (Wolff, 2019)

J. Gerard Wolff’s research proposes that information compression, specifically through the matching and unification of patterns (ICMUP), serves as the fundamental organizing principle for human learning, perception, and cognition. The author argues that our brains naturally strip away redundancy—the repetition of data—to store and process vast amounts of sensory information more efficiently, which provides a significant evolutionary advantage. This "Big Picture" view is supported by diverse evidence ranging from the way we use shorthand codes and categories in language to the biological mechanisms of binocular vision and sensory adaptation. Ultimately, the paper suggests that by understanding the mind as a system designed for simplicity and power, we can unify various psychological phenomena and potentially build more advanced artificial intelligence models.

Link: https://onlinelibrary.wiley.com/doi/10.1155/2019/1879746

> **Curator note:** See also [Grokking-Compression](Grokking-Compression.md).

### Language as context for the perception of emotion (Barrett et al., 2007)

This paper challenges the traditional "basic emotion" view that facial expressions are biological signals read automatically by the brain, proposing instead that language serves as an essential context for how we perceive feelings in others. The authors argue that facial movements are often ambiguous on their own, and it is our internal conceptual knowledge, specifically emotion words, that helps us narrow down and define what someone else is experiencing. By reviewing developmental, neuroimaging, and behavioral studies, the text demonstrates that labels act as "conceptual glue" that allows people to categorize varied sensory information into distinct emotions like "anger" or "fear." Ultimately, the research suggests that language does not just describe a finished perception, but actually shapes the sensory processing of social reality as it happens.

Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC2225544/
Published version (DOI): https://doi.org/10.1016/j.tics.2007.06.003

> **Curator note:** See also [Emotion-Valence-Attention](Emotion-Valence-Attention.md) (pairs directly with Gentry, 2026, *Constructing Embodied Emotion with Language: Moebius Syndrome*, which also frames emotion words as "conceptual glue") and [Emotions](Emotions.md).

### The Pragmatic Mind of Machines: Tracing the Emergence of Pragmatic Competence in Large Language Models (Yu et al., 2025)
This research paper investigates how and when large language models develop pragmatic competence, which is the ability to interpret subtle speaker intentions, social contexts, and non-literal meanings. To evaluate models at different developmental milestones, the authors introduce AltPrag, a benchmark dataset pairing dialogues with pragmatically distinct yet semantically similar responses. Through systematic evaluation across pre-training, supervised fine-tuning, and preference optimization stages, the study reveals that base models already exhibit notable sensitivity to pragmatic cues, with performance scaling alongside model size and pretraining data. Furthermore, the findings demonstrate that subsequent fine-tuning and direct preference optimization significantly enhance cognitive-pragmatic reasoning and deepen the models' awareness of social norms.

Link: https://arxiv.org/abs/2505.18497

> **Curator note:** See also [Theory of Mind](Theory%20of%20Mind.md) and [Post-Training](Post-Training.md).

### Syntactic Transformations on Distributed Representations (Chalmers, 1990)
David J. Chalmers' paper investigates how artificial neural networks can process complex linguistic information without relying on traditional, explicit symbolic rules. The author demonstrates that instead of breaking down sentences into separate constituent pieces, neural architectures like Recursive Auto-Associative Memory can perform direct and holistic operations on compressed sentence representations. By successfully training a network to convert active sentences into passive forms, the research proves that distributed networks can capture implicit grammatical structures effectively. Ultimately, these findings challenge the assumption that systematic language processing requires explicit physical tokens, highlighting the unique potential of connectionist models to handle structured cognitive tasks.

Link: https://www.tandfonline.com/doi/pdf/10.1080/09540099008915662

> **Curator note:** See also [Symbolic](Symbolic.md) and [Historical-Foundational AI](Historical-Foundational%20AI.md).

### The syntax and semantics of goals (Abel & Ho, 2026)
The provided text explores how borrowing the **syntax-semantics interface** from linguistics and logic can help researchers deeply analyze and understand **goal representations** in artificial and biological intelligence. The authors establish that **goals control rational behavior** while also being **compositional representations**, meaning simpler objectives can be combined into more complex ones to systematically shape actions. By treating the formal structure of a goal as its **syntax** and the underlying behavioral preferences or meanings as its **semantics**, scientists can better evaluate the **expressivity** and **computational affordances** of different goal languages. Ultimately, the paper provides a conceptual roadmap for examining the trade-offs between the form and meaning of goals, offering a fresh lens to investigate both cognitive science and reinforcement learning.

Link: https://arxiv.org/abs/2609.19448

> **Curator note:** See also [Goals-Intent-Plans](Goals-Intent-Plans.md) and [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md).

### Everyone Was Right: Lexical Representations in Language Models Are Both Abstract and Holistic (Houghton, 2026)
This text investigates how **contextual word representations in language models** successfully balance general linguistic categories with specific word usages. To uncover the inner workings of artificial and pretrained neural networks, the researchers introduce a **decomposition method** that breaks down word meanings into three distinct components: an item effect, a class effect, and a word-class interaction effect. Through controlled experiments with artificial languages and analyses of prominent models like OPT-BabyLM and Pythia, the study demonstrates that **lexical representations combine abstract information with holistic, item-specific combinations**. Furthermore, probing analyses confirm that these learned interaction effects reliably encode valuable category details rather than serving as mere noise. Ultimately, these findings reveal that language models represent linguistic structure through **interconnected, overlapping dimensions** rather than strictly separated categories.

Link: https://arxiv.org/abs/2610.17538

### The Emergence and Sparsification of a Syntactic Circuit (Yao et al., 2026)
The provided source investigates how language models acquire and internally represent subject-verb agreement over the course of their training. The authors track the developmental trajectory of grammatical behavior in models like Pythia, discovering that while models master the outward behavior of agreement very early in training, the internal mechanisms responsible for it undergo profound reorganization and sparsification long after performance has stabilized. By combining neuron-level and attention-head interventions, the study reveals that the initial diffuse network of components eventually consolidates into a strikingly sparse circuit—demonstrating that mechanistic refinement continues beneath the surface of seemingly static linguistic competence.

Link: https://arxiv.org/abs/2610.33299

> **Curator note:** See also [Interpretability](Interpretability.md) and [Grokking-Compression](Grokking-Compression.md) (circuit sparsification after behavioral mastery).

### Spatial metaphors in language and mind (Casasanto, 2025)

The provided text explores how humans use space to conceptualize and understand abstract concepts, arguing that while people routinely rely on spatial metaphors for thinking, mental representations do not always align neatly with spoken language. The author examines Conceptual Metaphor Theory and its fundamental assumption, which traditionally claims that linguistic habits directly mirror mental structures, before presenting psychological evidence that both validates and challenges this notion. Through a detailed review of cross-linguistic and experimental studies, the chapter demonstrates that mental metaphors are shaped by language, culture, and bodily experiences, functioning through a hierarchical system where universal patterns of the physical world are adapted into specific, flexible cognitive associations.

Link: https://casasanto.com/papers/Casasanto%20Spatial%20metaphors%20in%20language%20and%20the%20mind-in%20press.pdf

> **Curator note:** Demonstrates that in humans, mental spatial metaphors are shaped by bodily experience and culture independently of spoken language—forming a sharp natural contrast with Sauers (2026) (*Body representations in LLMs*, showing how much anatomical/spatial schema emerges from text alone without a physical body) and Jiang et al. (2026) (*Language Involuntarily Colors Perception*) in [Curiosity-Metacognition-Perception](Curiosity-Metacognition-Perception.md), as well as Chlapanis et al. (2026) (*The Grounding Gap*) in [Understanding](Understanding.md) and Barrett et al. (2007) above.

## SEE ALSO - [AI Cognition-Wellbeing](AI%20Cognition-Wellbeing.md), [AI Reasoning](AI%20Reasoning.md), [Emotion-Valence-Attention](Emotion-Valence-Attention.md), [Emotions](Emotions.md), [Geometry-Manifolds](Geometry-Manifolds.md), [Goals-Intent-Plans](Goals-Intent-Plans.md), [Grokking-Compression](Grokking-Compression.md), [Historical-Foundational AI](Historical-Foundational%20AI.md), [Interpretability](Interpretability.md), [Post-Training](Post-Training.md), [Reinforcement-Learning-Reward](Reinforcement-Learning-Reward.md), [Representations and Vectors](Representations%20and%20Vectors.md), [Resonance-Entrainment](Resonance-Entrainment.md), [Similar-Cognition (Human & AI)](Similar-Cognition%20%28Human%20%26%20AI%29.md), [Symbolic](Symbolic.md), [Theory of Mind](Theory%20of%20Mind.md), and [Understanding](Understanding.md)
