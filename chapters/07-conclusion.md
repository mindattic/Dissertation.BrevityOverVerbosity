# Chapter 7: Conclusion and Open Questions

## 7.1 The answer the evidence permits

The thesis asked whether, when the same meaning can be carried in fewer words, shorter text serves comprehension and memory as well as or better than verbose text, and under what conditions it stops doing so.

The answer the evidence permits is conditional, and its conditions concern meaning and readers more than length. For expository text, a shorter version that keeps the main points has produced memory for those points equal to or better than the full text, immediately and at one week (Reder & Anderson, 1980, Experiments 1–4; Newsom & Gaite, 1971), and removing embellishment has improved memory for main points beyond the effect of study time (Reder & Anderson, 1982). Where length was most nearly isolated, a cut of nearly two-thirds left comprehension unchanged (Enama et al., 2012). At six to twelve months, the one comparison available found no significant difference, near floor (Reder & Anderson, 1980, Experiment 7). The evidence therefore supports "as well as" more consistently than "better than", and supports neither beyond a week.

Shorter text stops serving readers, on the evidence reviewed, when what is removed is not elaboration but something the reader needs: an orienting frame placed first (Bransford & Johnson, 1972), an explicit link that a reader without domain knowledge cannot supply (Britton & Gülgöz, 1991; McNamara et al., 1996), or a procedural elaboration that supports a skill (Reder et al., 1986). It is predicted, though not yet shown on rewritten text, to stop serving readers when it removes wording that carries affect and style (Kensinger & Corkin, 2003; Miall & Kuiken, 1994), and when it compresses information more densely than readers can absorb (Jaeger, 2010). When the shortening is automatic, a prior condition applies: the shorter text must actually carry the same meaning, which earlier systems frequently failed to ensure and which grew less likely as compression increased (Maynez et al., 2020; Fabbri et al., 2021; Devaraj et al., 2021), even though instruction-tuned models have been judged highly faithful on news (Zhang et al., 2024).

The formal model of Chapter 3 compresses this into one statement. A shortened text serves a given reader at least as well as its original, for memory of content up to about a week, when it retains the units of meaning that reader needs, adds nothing that contradicts the original, removes predominantly elaboration and inessential detail rather than frame, links, procedure or affect, and stays above the density at which comprehension falls. Each of these conditions is about meaning, about the reader, or about both. The word count enters only as the reading time saved and as a risk factor for lost meaning.

## 7.2 What the corpus shows and does not show

The corpus analysis shows that a language model working under written rules and automatic checks reduced 44,526 lines of interactive narrative dialogue from 1,415,558 words to 476,575, a reduction of 66.3%, with every markup token preserved. It shows where the cuts fell: about 70% of the words of non-player lines and about 44% of the player's options, rising with original length from about half the words of lines of 11–20 words to about three-quarters of lines over 80 words. It shows that the base game and four expansions, shortened at different times, differ by at most 1.4 percentage points in reduction. At an assumed rate of 250 words per minute, it implies a nominal saving of about 63 of 94 hours of reading, an upper bound on any realised saving.

It does not show that any shortened line means what its original meant, that the lines are fluent and in character, or that readers understand, remember or enjoy them as well. No meaning was audited and no reader was tested. Every statement in this thesis about readers of the shortened corpus is a hypothesis, drawn from evidence on other materials and labelled as such.

## 7.3 What is supported, and what is not

The following can be stated with the support of the cited research or the measured data:

1. Memory for the meaning of connected text is more durable than memory for its wording, in at least some materials and tasks, though the authors of the clearest study describe the pattern as task-dependent (Kintsch et al., 1990).
2. Shorter versions that keep main points can produce equal or better memory for those points than full versions, at delays up to one week, on expository material and tests of main points (Reder & Anderson, 1980, 1982).
3. The value of explicit words depends on the reader's knowledge, so no single length is best for every reader (Kalyuga et al., 2003; McNamara et al., 1996).
4. Automatic shortening can omit and invent content, at rates that have varied widely with the system and the task (Maynez et al., 2020; Zhang et al., 2024).
5. The analysed corpus contains about one-third of the original words, with every markup token preserved, and its cuts are concentrated in long non-player lines (Chapter 5).

The following are not supported and remain hypotheses:

1. That readers of the shortened corpus remember its content as well as readers of the original.
2. That shortened dialogue preserves transportation, character voice and emotional memory.
3. That shortened dialogue serves readers with little knowledge of the fictional world as well as those with more.
4. That the shortened lines retain their meaning at a rate comparable with the faithfulness reported for instruction-tuned models on news.
5. That the reading time saved is close to the nominal saving.

The claim that brevity has a lasting advantage beyond a week is not supported by any evidence in this review, and the one long-delay comparison found none (Reder & Anderson, 1980, Experiment 7).

## 7.4 Open questions

The open questions listed in Section 2.8.2 remain open. The corpus analysis and the model sharpen several of them and add three.

1. **Length isolated.** Does shortening alone, holding structure and vocabulary constant, improve comprehension, or only preserve it (Section 2.8.2, question 1)?
2. **Delay.** Does any advantage of shorter text persist beyond a week (question 2)?
3. **Pacing.** Do the benefits of cutting hold when readers pace themselves through long texts, as players do (question 3; Corollary 1a)?
4. **Narrative.** Does shortened narrative dialogue preserve transportation, voice, emotional memory and the inferences narrative relies on (question 4; Proposition 6)?
5. **Reader choice.** Does letting readers switch between versions repair the mismatch between one shortened text and readers of different knowledge, or do readers fail to notice when they need the original (question 5; Proposition 4)?
6. **False memory.** Do readers of shortened text come to remember as stated things the original only implied, or did not say (question 6; Corollary 2a)?
7. **Faithfulness at scale.** At what rate do line-by-line machine rewrites of narrative dialogue lose or invent meaning, and does the rate rise with compression within a corpus as it does across systems (question 7; Proposition 7)?
8. **Propositions and time.** Does reading time follow propositions more than words in edited text, so that the time saved is smaller than the word count implies (question 8; Proposition 3)?
9. **The density limit.** Is there a kept ratio below which comprehension of dialogue falls, and did the most heavily compressed lines of the corpus cross it (Proposition 3)? This question is new to this thesis.
10. **Measuring meaning in dialogue.** Can idea units, voice and the distinguishability of options be annotated reliably enough in dialogue for the retained-meaning ratio to be estimated with useful precision? This question is new to this thesis.
11. **Realised exposure.** How much of the nominal saving in reading time is realised, given that readers of game text already skip many words (Proposition 8)? This question is new to this thesis.

## 7.5 Closing

The opening of this thesis noted that the recommendation to write shorter rests on an assumption that is rarely tested directly. The evidence reviewed here tests it more than is usually acknowledged, and the tests mostly favour the assumption, within limits that are seldom stated with the recommendation: for main points, for expository text, for readers who can supply what was cut, and up to about a week. Outside those limits the evidence is thinner, and in places it points the other way.

Cheap machine shortening has turned a question about style into a practical one. A large narrative corpus can now be offered at a third of its length, with formal constraints verifiably met, and the corpus analysed here is an instance. Whether such a corpus serves its readers as well as its original is a question the corpus cannot answer about itself. The audit and the experiment specified in Chapter 6 can answer it, and until they are run, the honest description of the shortened corpus is that it is shorter, that it was produced with care for its form, and that whether it carries the same meaning to its readers is not yet known.
