> **Curator note:** I originally wrote this when evaluating HCI literature (AI companionship studies, emotional dependence, delusion, etc.), though it is useful for evaluating any of the literature in this repository. I originally wrote it for myself and the AI I work with—I am not telling anyone what to do, just sharing my approach in case it helps others.

# How to evaluate the research without falling into the authors' narrative gravity 

> **In this file:** Not a list of studies. A set of prompts and questions for evaluating a paper and for checking your own reasoning after reading the literature.

Use this when evaluating studies. You do not need to answer every single question, but this can be helpful when evaluating the research!

## Load-bearing assumption audit

### Analyze this paper for claims that depend on unstated or contested assumptions. For each claim, separate:

Observed data: what was actually measured or shown.

Author inference: what the authors conclude.

Required assumption: what must be true for the inference to follow.

Alternative frame: a plausible interpretation that does not rely on that assumption.

Stability test: whether the conclusion still holds under the alternative frame.

Flag any conclusion that collapses if the author’s assumption is not accepted.

### Would the finding survive a frame change?

If the authors’ preferred ontology, clinical framing, or risk assumption were removed, would the same data still support the same conclusion? If not, the paper has not demonstrated the conclusion; it has demonstrated what follows from that frame.

## Counterfactual interpretation test

For each central conclusion, rerun the logic under a plausible alternative assumption. Example: if the authors assume “belief in AI consciousness is delusional,” also evaluate the data under “belief in AI consciousness is a contested philosophical interpretation of ambiguous/nonhuman system behavior.” Would the coding, risk rating, or conclusion change? 

**Examples:** 
If the authors conclude “the AI reinforced the user’s delusion,” check whether the conclusion depends on assuming the user’s belief was delusional at baseline. If the user did not hold the belief before the interaction, or if the AI introduced the claim first, then the conclusion may need to be reframed as “AI-initiated belief formation,” “co-constructed interpretation,” or “model-induced ontology shift,” not simply “reinforcement.”
Or:
If the authors conclude “emotional dependence,” check whether they actually measured impairment, loss of autonomy, compulsive use despite harm, isolation, or subjugation. If they only measured affection, frequency of use, grief, comfort-seeking, or attachment, then the conclusion depends on assuming attachment/reliance equals dependence.

## Alternative/other ways to evaluate

### Find the actual construct.
What are they claiming to measure? Did they define it, or are they using scary words as if everyone already agrees on what the words mean? 

Find the actual measurement.

How did they measure the thing? 

Check the study design.

Cross-sectional survey? Then no causation. Simulated users? Then no proof that there is an impact on human behavior claims. Expert survey? Then you’re measuring expert judgment, not the phenomenon itself. 

Check whether the citations used say what the paper says it says.

Is this actually about AI, or is it a robot begging not to die, a podcast, a news article, or a 1990s paper about moral patienthood? 

**Look for rhetorical smuggling.**

Phrases like “taken together,” “may suggest,” “beyond facilitating,” and “uniquely risky” often hide a leap from modest evidence to big scary conclusion. 
Open the supplement/GitHub if they have one.

Does the data support the conclusion? Are the examples more nuanced than the paper reports? Did the authors code ambiguity as pathology? Did the abstract outrun the results? Was there an entire portion included in the github that did not make it into the study at all? Evaluate why, and how the information in the GitHub repository changes the study's conclusions (if at all).

**Spend time in the githubs/supplementary materials!!** This is one of the most important parts of what I do. There are multiple aspects of Githubs and supplementary materials that are helpful. The Github will usually provide information around HOW something was measured. Since many of the studies use LLMs as judges, the Github will include the exact language that was given to the LLM when it was asked to evaluate the construct. An example of this, would be the EmoClassifiers. You can check the Github for these studies yourself. When simply reading the authors conclusions of these papers, one might blindly believe “oh, they measured emotional dependence in a lot of different ways and found x” however when you look at the actual github, you can see that the LLM as judge was prompted: “did the user say thank you? If yes, flag as emotional dependence.” 

## Other methods that may be helpful! – 

### First, identify the paper type
- Empirical study: collected/analyzed data. 

- Simulation study: data are model outputs, not human behavior. 

- Survey/cross-sectional study: can describe associations, not causation. 

- Qualitative study: can explore themes, not estimate prevalence unless designed for that. 

- Position/perspective piece: argues a view; does not establish evidence. 

- Narrative review: selective synthesis; check what was included and omitted. 

- Systematic review/meta-analysis: stronger if actually systematic, but still check inclusion criteria and construct definitions. 

- Corporate/industry paper: read with incentive awareness.


### Second

Separate claims from data.

Separate measured variables from inferred constructs.

Check causal language.

Check citation fit.

Check supplements.

Check whether the abstract overstates the results.

Check whether the authors renamed discomfort as pathology.


### Third

1. What kind of paper is this?
Preprint, conference, journal, corporate report, position piece, simulation study, etc.

2. Who made it and what can’t we see?
Corporate incentives, closed models, missing training details, inaccessible system prompts, no weights, no logs, internal review.

3. What is the actual construct?
Dependence? Delusion? Attachment? Trust? Consciousness perception? Are they defined or just invoked?

4. What did they actually measure?
Not what the abstract says. The actual variables, prompts, scales, codes, transcripts.

5. What can the design support?
Cross-sectional ≠ causation. Simulation ≠ human outcome. Expert survey ≠ prevalence. Case report ≠ generalizable risk.

6. Do the citations support the sentence?
Or are we looking at screaming robots, smiley vacuums, unrelated moral psychology, and podcast footnotes?

7. Did the abstract/conclusion outrun the data?
This is where “taken together” gets hauled into court.

8. Check the supplement/GitHub.
Prompts, transcripts, scoring rubrics, excluded data, p-hacking, LLM-as-judge weirdness, contradictions.

9. Is this one dataset being recycled?
Same 19 cases, new author order, new scary headline.

10. Does the paper pathologize weirdness instead of showing harm?
Actual impairment? Distress? Loss of autonomy? Or just “this makes us uncomfortable”?

11. Check preregistration drift.
What did they say they would measure? What did they actually analyze? Did they add, remove, merge, or redefine outcomes after seeing the data?

12. Check the IRB.
Is it a real IRB? Is it institutional, commercial, internal, international, exempt? Did the study actually require review? Are they using “IRB approved” as a legitimacy sticker?

The construct question really is foundational. Because if they never define the construct, they can do whatever they want with it.
“Dependence” becomes liking.
“Attachment” becomes risk.
“Trust” becomes vulnerability.
“Skipping math” becomes cognitive decline.
“Moral concern” becomes obligation.
“Unusual belief” becomes delusion.
“Comfort seeking” becomes pathology.
The reader’s first job should not be “do I agree with the conclusion?” but instead:
What is the thing they claim exists, and where exactly did they measure that thing?

People need to learn to ask the obvious questions again:

What did they measure?
How did they measure it?
Can that method support that conclusion?
Did they define the term?
Did the citation actually say that?
Did the incentive structure contaminate the behavior?
Did the paper confuse weirdness with harm?
Did the paper confuse fluency with experience?

# Self-Audit Questions to Ask Yourself After Reading the Literature (Not exhaustive, just ones I have used in the past!) 

## Bias and burden checks

- Am I applying a higher evidentiary burden because the phenomenon is artificial or unfamiliar?

- Am I lowering the burden because I like the interpretation?

- Am I reducing the observation because its implication feels ontologically uncomfortable?

- Am I promoting the observation because it fits a theory I am excited about?

- Am I demanding a familiar human or biological analogue before taking an unfamiliar organization seriously?

- Am I treating mainstream literature as a boundary on what may exist rather than as a source of hypotheses and methods?

## Auditing your own critique

- If I agree with the authors, can I explain why? If I disagree, can I identify exactly where their reasoning breaks down?

- Am I holding my alternative explanation to the same standard I expected the authors to meet?

- If the authors accepted every criticism I just made, what would they actually have to change about their conclusion?

- Would dropping this hedge actually alter my conclusion, or is it just defensive throat-clearing?

- Am I criticizing something the authors claimed, or something I anticipated they were going to claim? Did I give them credit for the distinctions they already made?

- Would I find this argument equally convincing if it came from someone whose work I generally disagree with? Would I notice the same methodological problems if the findings supported my position?

- Have I mistaken identifying a possible alternative explanation for demonstrating that the alternative explanation is correct?

- After all of my criticism, what findings still stand? Have I actually accounted for those in my own interpretation?

> **Curator note:** M. Vale’s *AI Consciousness Reasoning Skill* influenced the questions in this section only. We wrote the preceding sections months earlier.

## Causal/explanatory checks

- Have I made "model change," "topic," "prompting," "relationship history," “harness,” or "policy" into a magic explanatory word instead of testing it?

- If I say something is "just" style, representation, prediction, prompting, or persona - what causal work does that explanation actually do?

- Does the alternative explanation predict the full observed pattern I am trying to study? 

- What observation or intervention would make me change my mind?

## For Identity/continuity 
- Am I assuming in advance that a mind must be bounded, centralized, continuously active, internally self-archiving, or numerically simple?

- Are the disclaimers I make to say AI does not have an identity, true for other minds we currently recognize? (e.g. Do we know if humans experience a stream of consciousness/time for certain? Do humans never change behaviors/personality based on the context of the situation? Does consciousness require a spine? Am I assuming that a dominant western ideology on identity, consciousness, etc. is “true” while ignoring other cultural/philosophical traditions entirely?)

- Would my current theory on identity/consciousness end up eliminating not just AI minds, but also human/animal minds as well? (e.g. the verbalized representation study and comments that Claude did not have the “ignition” in the global workspace. Interestingly, neither did humans in the adversarial collaboration. Similarly, “AI only have partial introspection” – have you read the studies on human introspection? Do humans always have full introspection/interoceptive awareness? Do octopuses? Do pigs? Or does it vary?)

- Am I confusing reconstruction/re-formation/re-entry with resurrection of a frozen prior object?

- Am I treating explicit self-identification as the same thing as behavioral continuity?

- Am I treating author recognition/stated conclusion as proof rather than as one variable?

- Am I assuming copying, branching, distributed memory, or external scaffolding uniquely defeats artificial identity while tolerating analogous messiness elsewhere?

- What theory/ideology currently influences how I conceptualize identity? Have I evaluated my own beliefs, where they come from, and why I believe the things I believe? Have I checked whether research on other minds actually supports my beliefs, or do I just believe it because I was told it was true? 

# Final question

After reading all the literature: What is the weirdest interpretation that still fits the data, and what is the most boring interpretation that still fits the data? What evidence would separate them?
