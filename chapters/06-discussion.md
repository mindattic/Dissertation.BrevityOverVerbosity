# Chapter 6: Discussion, Limitations and a Design for Testing Readers

The research question asks whether shorter text carrying the same meaning serves comprehension and memory as well as or better than verbose text, and under what conditions it stops doing so. Chapter 2 assembled the experimental evidence, Chapter 3 stated it as propositions, and Chapter 5 described a large body of text shortened under explicit rules. This chapter brings the three together. Section 6.1 states what the corpus adds. Section 6.2 takes the propositions in turn and asks what the corpus can and cannot say about each. Section 6.3 weighs the case for and against shortened narrative dialogue. Section 6.4 sets out the limitations of the thesis. Section 6.5 specifies the two studies that would turn the remaining hypotheses into findings: a blind audit of meaning and a preregistrable reader experiment.

## 6.1 What the corpus adds

The corpus adds three things to the literature reviewed in Chapter 2, and it is important to be exact about each.

First, it is an existence result about scale and form. A language model working under written rules and automatic checks reduced 44,526 lines of interactive narrative dialogue to about one-third of their words, preserved every markup token, and produced similar distributions of length reduction across five parts written at different times (Sections 5.1, 5.4 and 5.7). Shortening at this scale was impractical when each line required a human editor (Section 1.2.3). That it can now be done, with formal constraints verifiably met, is a fact about the procedure.

Second, it describes how a rule-governed shortening distributes its cuts. The cuts fell overwhelmingly on the non-player lines, which lost about 70% of their words while the player's options lost about 44%, and they fell hardest on the longest lines, which were compressed toward a common length rather than scaled (Sections 5.2 and 5.5). That distribution is the "dose" whose consequences any reader study must examine.

Third, it gives a concrete case against which the conditions of Table 2.1 can be set. A literature built mostly on expository text, system-paced lessons and chapter summaries says little directly about self-paced narrative dialogue. The corpus makes the gap specific: it identifies which kinds of line, at which compression levels, a test would need to cover.

The corpus does not add evidence on meaning retained, comprehension or memory. That limit, stated in Sections 1.5 and 4.9, governs everything that follows.

## 6.2 The results against the propositions

### 6.2.1 Proposition 1: the extraneous-material cost

The rules instructed the model to cut repetition, flourishes and restated context first (Section 4.4), which in the terms of Section 3.1.3 is an instruction to remove elaboration (*E*) and seductive material (*D*) while keeping the core (*C*). If the instruction was followed and the core retained, Proposition 1 predicts that readers' memory for the core of the shortened dialogue would be equal to or better than for the original, at least up to a week. The strongest support for that prediction is the summary advantage of Reder and Anderson (1980, Experiments 1–4) and the embellishment effect of Reder and Anderson (1982, Experiment 3).

Three features of the corpus situation weaken the transfer. The material is narrative dialogue, not textbook prose; the best-controlled study of inessential material found no overall cost (Tislar & Steelman, 2021); and the corpus is read at the reader's own pace, which on the moderator evidence may reduce any benefit (Sundararajan & Adesope, 2020; de Jong, 2010). Corollary 1a is directly relevant: the reader of a game controls the pace completely, so the corpus setting is the one in which the load-based case for cutting is weakest. The prediction for the corpus is therefore stated as equivalence on core content, with an advantage possible but not expected on present evidence.

### 6.2.2 Proposition 2: delay and the gist–verbatim asymmetry

The corpus removed about two-thirds of the surface form of the dialogue. Proposition 2 says that this matters for memory of wording only briefly, because surface memory fades within days in at least one paradigm (Kintsch et al., 1990, Experiment 1), and that what persists is governed by the propositions retained. If that holds for dialogue, a reader of the shortened corpus loses something at the surface level that would in any case have been lost, and the comparison that matters is on content.

Two features of dialogue make this less secure than for expository text. Lines of dialogue are read for voice as well as content, and a literary reading mode can increase surface memory (Zwaan, 1994); memorable phrasing may be part of what a reader of narrative values. And the fuzzy-trace evidence that gist outlasts verbatim memory comes with a warning: gist memory also accepts inferences that were never stated (Reyna et al., 2016). Corollary 2a therefore applies with particular force to a machine-shortened corpus. A shortened line that compresses two clauses into one can change what is implied as well as what is said, and a reader who later remembers the gist may remember the implication. No evidence on this exists for the corpus or, to the knowledge of this review, for any shortened text (Section 2.8.2, question 6).

### 6.2.3 Proposition 3: the density limit

The dose–response pattern of Section 5.5 is the corpus result that bears most directly on Proposition 3. The longest lines kept a median of 24% of their words. If those lines retained all their idea units, their idea density rose about fourfold (Section 3.2.5). If the density limit *k\** exists and lies anywhere in the range of compression the corpus reached, it is in the longest bins that lines are most likely to have crossed it.

Two observations from the procedure are consistent with a density limit, without demonstrating one. The polish pass was prompted by a report of stilted, over-shortened lines with glued fragments and broken grammar (Section 4.3.3), and it restored connectives and function words, the material that in Jaeger's (2010) account spreads information more evenly. That is what the uniform-information-density hypothesis would predict an over-compressed text to lack. But the report was a single anecdote, the pass did not measure comprehension, and the restoration of fluency changed the corpus reduction for cue lines by only about one percentage point. The most that can be said is that the first pass appears to have produced lines that at least one reader found too dense, and that correcting them cost few words.

### 6.2.4 Proposition 4: reader-knowledge moderation

The corpus offers a single shortened version to all readers. Proposition 4 says that no single version is best for all: removing links and frame hurts readers who cannot supply them and may help those who can (McNamara et al., 1996; Kalyuga et al., 2003). Interactive narrative makes this sharper than in most expository settings, because the same reader's knowledge grows as the story proceeds. A line that restates a fact a player learned an hour earlier is elaboration for a player who remembers it and frame for one who does not.

The procedure addresses this in one way only: the reader can switch to the original at any time (Section 4.6). Whether readers use the switch when they need it is unknown. The metacognitive evidence gives reason for caution: on screen and under self-regulation, readers predicted their performance less accurately and regulated their study less well (Ackerman & Goldsmith, 2011), and paper readers were better calibrated in a meta-analysis (Clinton, 2019). A reader who does not notice that a shortened line has lost something they needed has no reason to switch. The reader-chosen condition of Section 6.5.2 is designed to test whether choice repairs the mismatch or merely relocates it.

### 6.2.5 Proposition 5: procedure and consequence

The rules required the model to keep anything telling the player what a choice leads to, including bracketed action labels at the start of answers, and set a higher kept ratio for answers so that options stayed distinguishable (Section 4.4). The results are consistent with the length side of that rule: answers kept a median of 60% of their words, more than the target (Section 5.2). In the terms of Proposition 5, the procedure protected the material most likely to be procedural or consequential, which on the evidence of Reder et al. (1986) is the material whose removal would most directly harm what the reader does. Whether consequential content was in fact retained in each answer, and whether shortened options remain as distinguishable as the originals, are questions of meaning that the audit of Section 6.5.1 includes.

### 6.2.6 Proposition 6: affect and style

The rules asked the model to keep each speaker's voice and the setting's tone in plainer, shorter sentences, and to keep more words for lines of emotional weight. Proposition 6 predicts that plainer sentences will carry less affect even when they keep the propositions, because foregrounded wording is associated with slower reading, strikingness and affect (Miall & Kuiken, 1994) and emotionally charged words are remembered more vividly (Kensinger & Corkin, 2003). The rule to keep "voice ... in plainer sentences" is, on this evidence, an attempt to keep something that plainness tends to remove.

The corpus contains one piece of evidence that the tension was real: flattened voices were among the problems that prompted the polish pass (Section 4.3.3). There is no evidence on how far the polish pass corrected them, and none on readers' affect, transportation or memory for emotional lines in either version. Proposition 6 is the hypothesis on which narrative dialogue most clearly differs from the expository evidence behind Proposition 1, and it is the one most likely to cut against the shortened corpus. It should be tested, not assumed in either direction.

### 6.2.7 Proposition 7: the faithfulness constraint

The corpus was produced by an instruction-tuned model. The closest evidence on such models is encouraging on news (Zhang et al., 2024) and on constrained rewriting for comprehension (Guidroz et al., 2025), but it does not cover line-by-line rewriting of narrative dialogue at an input-to-output compression of about 3:1, nor the deeper compression of the longest lines. The earlier evidence that more compression goes with lower consistency (Fabbri et al., 2021) and that a model pushed toward brevity loses completeness and invents content (Devaraj et al., 2021) identifies where to look. The pass-2 report of "lost meaning" shows that meaning loss occurred in pass 1. Its rate after correction is unknown.

The corpus's automatic checks do not bear on this proposition. The markup check guarantees that substitutions work; the identity check guarantees that no line is missing; neither detects an omitted or invented proposition. The rate of unfaithful lines is the single most important unknown in the corpus, because every proposition about readers presupposes that *s* means what *o* meant.

### 6.2.8 Proposition 8: exposure and time

The nominal saving of about 63 hours at 250 words per minute, or 60–66 hours across the sensitivity band (Section 5.6), is the one quantity bearing on the research question that the corpus measures directly. It is a real reduction in exposure. It is also an upper bound. Players skip many words in game text, especially when a voice track is intelligible (Lan et al., 2025, 2026), and if reading time follows propositions more than words, the realised saving would be smaller (Kintsch & Keenan, 1973, as widely described). A saving of time, moreover, is a benefit only if it comes without a loss of what the time was for; whether it does is the question of Propositions 1–7.

## 6.3 For and against shortened narrative dialogue

Taking the literature and the corpus together, the case for the shortened corpus rests on four strands of evidence:

- Shorter texts carrying the main points have produced equal or better memory for those points than full texts, immediately and at one week (Reder & Anderson, 1980; Newsom & Gaite, 1971), and removing embellishment helped memory for main points beyond saving study time (Reder & Anderson, 1982).
- Where length was isolated in an applied trial, a reduction of 63% left comprehension unchanged (Enama et al., 2012).
- Memory for meaning outlasts memory for wording, at least for some materials (Kintsch et al., 1990; Reyna et al., 2016), so surface form removed by shortening is form that would largely have faded.
- An instruction-tuned model rewriting under meaning-preservation constraints raised comprehension modestly in a large randomized study (Guidroz et al., 2025), although the study did not isolate length and was reported by the system's developers.

The case against, or for caution, rests on five strands of equal standing:

- The supporting experiments used expository material, often system-paced, tested on main points; none used narrative dialogue, and the narrative-specific studies in this review concern transportation, style and genre rather than length (Green & Brock, 2000; Miall & Kuiken, 1994; Zwaan, 1994).
- Knowledge moderates the value of explicit links and context (McNamara et al., 1996; Bransford & Johnson, 1972), so one shortened version cannot be best for all readers.
- Wording that carries affect and voice is the kind of material shortening into plain sentences removes, and its removal is predicted to reduce affect and vivid memory (Kensinger & Corkin, 2003; Miall & Kuiken, 1994).
- Machine shortening has a documented history of omission and invention, more so at higher compression (Maynez et al., 2020; Fabbri et al., 2021; Devaraj et al., 2021), and the corpus has not been audited.
- Gist memory accepts unstated inferences and fluent text is judged more credible (Reyna et al., 2016; Reber & Schwarz, 1999), so an unfaithful shortened line may be remembered as fact.

Neither list outweighs the other on present evidence, because they bear on different parts of the question. The first list supports a claim about content memory, under conditions that hold for some of the corpus and not for others. The second identifies outcomes and conditions the first list does not cover. Table 6.1 states the resulting status of the main claims.

*Table 6.1. Status of the main claims about the shortened corpus.*

| Claim | Status | Basis |
|---|---|---|
| The corpus contains about one-third of the original words | Measured | Chapter 5 |
| Every markup token is preserved | Measured | Section 5.7 |
| Cuts fell mostly on long non-player lines | Measured | Sections 5.2, 5.5 |
| Reading the shortened corpus takes about one-third of the time | Measured as nominal exposure; realised saving untested | Section 5.6; Proposition 8 |
| Shortened lines retain the meaning of their originals | Unknown | No audit (Section 4.9) |
| Readers remember core content of shortened dialogue as well as the original | Hypothesis, supported by analogy with expository evidence | Proposition 1 |
| Readers understand shortened dialogue as well, whatever their knowledge | Hypothesis, with contrary evidence for low-knowledge readers | Proposition 4 |
| Shortened dialogue carries the same affect, voice and transportation | Hypothesis, with theoretical reasons to expect a loss | Proposition 6 |
| Shortened dialogue does not create false memories | Open question | Corollary 2a |
| The longest lines are most at risk of lost or invented meaning | Hypothesis, from cross-system evidence | Proposition 7 |

## 6.4 Limitations

The limitations of the corpus analysis were set out as threats to validity in Section 4.9. The limitations below concern the thesis as a whole.

**Depth of reading.** Many sources were read only at abstract level, and several only as bibliographic records (Appendix A). The chapter has cited each only for what that level supports, but some findings that bear directly on the propositions, including the reader-knowledge crossover (McNamara et al., 1996) and the pooled seductive-detail effects (Rey, 2012, as cited in Tislar & Steelman, 2021; Sundararajan & Adesope, 2020), are known here without their full methods or effect sizes. A reader with access to the full texts could tighten or loosen several of the statuses in Table 3.1.

**Missing standard sources.** The review did not include some sources that a conventional treatment would cite, among them reviews of reading rate and of working-memory capacity limits. The reading-rate range of 238–260 words per minute in Section 5.6 rests on Brysbaert's (2019) meta-analysis, read at abstract level; those figures are population means, so the absolute hours describe an average reader, not the spread between readers. The conclusion that the shortened corpus takes about a third of the time does not depend on the rate, but absolute hours do.

**One corpus, one procedure.** The corpus is one game's dialogue in English, shortened by one model family under one set of rules that changed between passes. It cannot speak for other genres, languages, models or rules.

**No readers.** The thesis contains no reader data. Every statement about what readers of the shortened corpus understand, remember or feel is a hypothesis derived from the literature. The single player report is not data and was not used as such.

**Producer and author.** The shortened lines and this thesis were both produced by models of the Claude family, at the direction of the same author. Measurement was by script, and the thesis makes no evaluative claim about the quality of the lines. But a reader should weigh the possibility that the framing of the questions favours the procedure, and the audit and experiment below require evaluators independent of the producing model.

**Theory as organiser.** The formal model of Chapter 3 is not fitted to any data. Its propositions are restatements of the literature, and the definitions of ρ and α depend on idea-unit annotation whose reliability for dialogue is unknown.

## 6.5 A design for testing meaning and readers

Two studies are needed, in order. The first estimates whether the shortened lines mean what their originals meant. The second, run on lines that pass the first, tests whether readers of the shortened dialogue understand and remember as much. The order matters: a reader experiment on unaudited material would confound the effect of brevity with the effect of errors (Proposition 7).

### 6.5.1 Study 1: a blind line-level faithfulness audit

**Aim.** To estimate, with stated precision, the retained-meaning ratio ρ and the added-content ratios α and α_int (Section 3.2.3) for the corpus, by stratum, and to test the prediction of Proposition 7 that ρ falls and α rises as the kept ratio falls.

**Sampling.** A stratified random sample of lines, with strata defined by kind (cue, answer) crossed with the six original-length bins of Table 5.5, giving twelve strata. Voiced lines and each of the five parts are represented by proportional allocation within strata, and the four chunks accepted above the length cap are included in full as a known-exception stratum. Equal allocation across strata is preferable to proportional allocation, because the strata of most interest, the longest lines, are a small share of the corpus (3.7% for lines over 80 words). For a stratum of 100 lines and an observed rate of unfaithful lines near 10%, the half-width of a 95% confidence interval is about ±6 percentage points (normal approximation, derived); for 50 lines it is about ±8 points. The rate itself is unknown, and the sample size should be revisited after a pilot.

**Units of meaning.** For each sampled original, two trained annotators identify idea units, following the content-unit procedure of the pyramid method (Nenkova & Passonneau, 2004), and assign each to the functional classes of Section 3.1.3 (core, frame, link, procedure or consequence, elaboration, seductive, affect). A third annotator adjudicates disagreements. Unit weights may be equal or, for a subsample, derived from several independent human shortenings of the same line, as the pyramid method derives them from several summaries.

**Judgments.** For each idea unit, raters who did not identify the units judge whether the shortened line expresses it (retained), omits it (lost) or changes it (distorted). Raters also mark any content in the shortened line not supported by the original, distinguishing contradiction from unsupported addition (Ji et al., 2023). Each pair is also rated for preservation of the speaker's voice, fluency and, for answer lines, whether the set of shortened options remains as distinguishable as the original set, tested by asking raters to match each shortened option to its original.

**Blinding and controls.** Raters see each original with one candidate shortened version and are not told how it was produced. The candidate set includes, beside the corpus lines, control versions with a known deliberate omission or a known inserted claim, constructed by the researchers, so that each rater's sensitivity to the failures being counted can be measured and reported. Raters should be independent of the producing model; any automatic judge used alongside them should be of a different model family and validated against the human judgments before its outputs are reported.

**Automatic measure.** An entailment-based consistency score, computed sentence by sentence and aggregated as in the method shown to work best for inconsistency detection (Laban et al., 2022), is run on every line of the corpus, in both directions: from original to shortened (does the original support each shortened sentence, measuring additions) and from shortened to original (does the shortened text entail each original sentence, measuring omissions). Its agreement with the human judgments on the sample is reported. Because the best reported balanced accuracy of such methods is about 74% (Laban et al., 2022), the automatic score is used to rank lines for further human inspection, not to certify them. Overlap metrics such as ROUGE are not used as measures of faithfulness, because they measure resemblance to a reference rather than support by the source (Lin, 2004; Maynez et al., 2020).

**Agreement and analysis.** Inter-rater agreement is reported for unit identification and for each judgment. The primary outcomes are the estimated ρ, α and α_int per stratum with confidence intervals. The test of Proposition 7 is a regression of line-level ρ on kept ratio, with kind as a covariate. Thresholds for acceptable rates of loss and contradiction are value judgments and should be fixed before the audit, not after.

### 6.5.2 Study 2: a reader experiment

**Aim.** To test Propositions 1, 2, 2a, 3, 4, 5, 6 and 8 for narrative dialogue, comparing readers of original, shortened and reader-chosen versions on memory at three levels and two delays, and on engagement.

**Participants.** Adult readers of English, recruited with a screening measure of familiarity with the genre and with the fictional world of the source, so that knowledge can be analysed as a moderator (Proposition 4). A short knowledge test before reading provides a continuous measure. A working-memory measure combining processing and storage, of the kind found to predict comprehension (Daneman & Merikle, 1996), is an optional covariate.

**Materials.** Several conversation excerpts drawn from the corpus, each with its original and shortened versions, chosen only from lines that passed the audit of Study 1, and spanning the kinds and length bins of Table 5.5 so that kept ratio varies within materials. Excerpts are presented as text only, without the voice track, to isolate the text; a later study could add voice as a factor (Section 2.7.5).

**Conditions.** Three between-participant conditions:

1. **Original (O)**: all lines in their original form.
2. **Shortened (S)**: all lines in their shortened form.
3. **Reader-chosen (C)**: lines in one form by default, with a switch to the other available at any time, as in the game. The default is counterbalanced across participants (half start in O, half in S), so that the effect of choice can be separated from the effect of a default. Every switch is logged.

Version is manipulated between participants to prevent exposure to one version from informing the other. Reading is self-paced, line by line, with reading time logged per line; an eye-tracking subsample would allow skipping to be measured as in Lan et al. (2025, 2026).

**Delays.** An immediate test and a delayed test after one week, the longest delay at which the summary advantage has been observed (Reder & Anderson, 1980). A further test at one to six months is desirable but should be treated as exploratory, because at long delays both versions may approach floor (Reder & Anderson, 1980, Experiment 7). Because practice testing is rated a high-utility learning technique (Dunlosky et al., 2013), an immediate test could change delayed performance; either delay is manipulated between participants or each delay uses its own set of items, and the design states which.

**Memory measures.** Items are written for each excerpt before the study and checked against both versions, so that each item is answerable from the original, from the shortened version, or from both, and items of each type are analysed separately. This addresses the asymmetry in Reder and Anderson's (1980) design, whose items were answerable from the summary alone.

- *Verbatim recognition*: following Kintsch et al. (1990), readers judge whether test sentences appeared exactly as read, with original sentences, paraphrases, inferences and new distractors. Sentences whose wording is identical in both versions provide a fair comparison; sentences unique to one version measure surface memory for that version.
- *Propositional memory*: true/false recognition and cued recall of core idea units identified in Study 1, including names, places, numbers and task facts, which the rules required to be kept.
- *Situation-model memory*: questions on causes, motives, characters' goals and the order of events, which require integration across lines; and choice-consequence items asking what a given option would lead to (Proposition 5).
- *False memory*: lure statements that a reader might plausibly infer from the shortened version, or from the original, but that neither states, to test Corollary 2a.
- *Speaker and voice*: identifying which character spoke a line from its wording, as a behavioural measure of whether voice survived.

**Engagement and experience.** Transportation, measured with the established scale (Green & Brock, 2000); ratings of affect and strikingness for selected high- and low-affect lines, following Miall and Kuiken (1994); enjoyment and preference; perceived cognitive load with a validated multi-item instrument rather than a single item (Leppink et al., 2013); and predicted against actual performance as a measure of calibration (Ackerman & Goldsmith, 2011).

**Hypotheses.** Stated in advance with directions:

- H1 (Proposition 1): on core propositional items answerable from both versions, S is equivalent to O at both delays, within a margin fixed in advance.
- H2 (Proposition 2): on verbatim items, the O–S difference shrinks from the immediate to the delayed test; on situation-model items, no difference is expected at either delay if ρ ≈ 1.
- H3 (Corollary 2a): false-alarm rates to inference lures are higher in S than O.
- H4 (Proposition 3): reading time per line falls less than proportionally to the kept ratio; comprehension on lines with the lowest kept ratios is lower in S than O.
- H5 (Proposition 4): the S–O difference on situation-model items depends on knowledge, favouring O for low-knowledge readers.
- H6 (Proposition 5): S is equivalent to O on choice-consequence items.
- H7 (Proposition 6): transportation and affect ratings are lower in S than O, most for lines rated high in affect in Study 1.
- H8 (Proposition 8): total reading time in S is lower than in O, by less than the proportion of words removed.
- H9 (reader choice): C matches or exceeds the better of O and S on content measures for each knowledge level, and switching is more frequent among low-knowledge readers. This is exploratory, because no prior evidence predicts it.

**Analysis.** Mixed-effects models with crossed random effects for participants and items, with version, delay, knowledge and their interactions as fixed effects, and line-level kept ratio and affect rating from Study 1 as item covariates. Equivalence hypotheses (H1, H6) are tested with two one-sided tests against the preregistered margin; difference hypotheses with conventional two-sided tests. Multiple comparisons across the hypothesis family are corrected by a method stated in the preregistration.

**Power.** The effect sizes needed for a power analysis are not known for this material, and none is assumed here. The literature gives only loose anchors. The summary advantage of Reder and Anderson (1980) was large on main-point items but was obtained on a design that favoured the summary; the pooled seductive-detail effect on retention, known here only as a secondary figure, was *d* = 0.30 (Rey, 2012, as cited in Tislar & Steelman, 2021); the comprehension gain in the largest study of model-rewritten text was 3.9 percentage points with 4,563 participants (Guidroz et al., 2025); and the cleanest isolation of length found no difference (Enama et al., 2012). For illustration only: a two-group comparison with α = .05 two-sided and 80% power requires about 393, 175, 99 and 63 participants per group to detect standardized differences of 0.2, 0.3, 0.4 and 0.5 respectively (normal approximation, derived). Equivalence tests need more participants than difference tests for the same margin, and mixed models with many items per participant need fewer than this calculation suggests; neither adjustment can be made reliably without variance estimates. The power analysis should therefore follow a pilot and be done by simulation from the pilot's variance components. Which effect size is the smallest worth detecting, for example on transportation, is a substantive judgment that the preregistration must state and defend.

### 6.5.3 Preregistration

The following should be fixed and registered before data collection: the audit's sampling frame, unit-identification protocol, thresholds for acceptable loss and contradiction, and the rule for excluding lines from Study 2; the experiment's materials, items and their classification by answerability; the equivalence margins; the hypotheses and their directions; the exclusion criteria for participants; the analysis models; the correction for multiple comparisons; and the stopping rule. Outcomes not listed should be reported as exploratory.

## 6.6 What would change the conclusions

The design above is specific enough to say what results would change the conclusions of this thesis. If the audit found that the shortened lines retained their meaning at high rates across all strata, the main remaining uncertainty would concern readers, and Propositions 1 and 4 would carry most of the weight. If it found losses concentrated in the longest lines, the procedure, not the idea of shortening, would be at fault, and a higher length floor for long lines would be the indicated change. If the reader experiment found equivalence on content and a loss of transportation and affect, the answer to the research question for narrative would be that shorter text serves comprehension and memory as well, and does not serve the other ends for which narrative is read as well. If it found that low-knowledge readers were harmed and switched to the original when they were, the reader-chosen design would be vindicated as a practical answer to the reader-knowledge problem. None of these outcomes can be predicted with confidence from the evidence now available.
