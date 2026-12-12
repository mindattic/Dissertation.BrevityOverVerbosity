# Abstract

This thesis asks a single question: when the same meaning can be carried in fewer words, does the shorter text serve comprehension and memory as well as or better than the verbose text, and under what conditions does it stop doing so? It answers from two kinds of material. The first is a review of experimental and synthetic research in cognitive psychology, educational psychology, psycholinguistics, document design and natural language processing. That research covers how readers represent and forget text, the limits of working memory and the evidence on extraneous material, direct comparisons of full texts with their summaries, plain-language and consent-form trials, information-theoretic accounts of efficiency in language, the faithfulness of automatic shortening, and narrative, emotional and on-screen reading. Each source is cited only for what the reading of it supports, and the level at which it was read is recorded. The review finds conditions in which shorter text was remembered as well as or better than longer text, conditions in which it made no measurable difference, and conditions in which removing words removed something readers needed: orienting context, causal links for readers without domain knowledge, wording that carries emotion or style, and content that automatic systems drop or distort. The second kind of material is a descriptive analysis of a corpus of interactive narrative dialogue from a commercial role-playing game and four expansions, shortened line by line by a large language model under human-written rules and automatic checks: 44,526 lines, reduced from 1,415,558 words to 476,575, a reduction of 66.3%. The corpus analysis can show how much text was removed, where, and how the removal was distributed across kinds of line. It cannot show whether readers of the shorter text understood or remembered as much, because no reader was tested. A formal model states the trade-off between fewer words and retained meaning as testable propositions, and the thesis closes by stating which of its conclusions the evidence supports, which remain hypotheses, and what studies of meaning and of readers would test them.

**Keywords:** brevity; text comprehension; memory for text; gist and verbatim memory; cognitive load; redundancy; seductive details; summaries; text simplification; faithfulness; narrative dialogue; reading time

# Statement on Sources and Method

This thesis was drafted by an AI model (Claude, working as a Claude Code agent) at the request of its author, MindAttic, who directed the case study it reports.

**Literature.** Every source cited in Chapters 1 and 2 was located and checked in a separate research pass, which recorded how much of it was actually read. Three levels are used throughout. *Full text read* means the body of the article was read, with the sections named in the research notes. *Abstract or publisher page read* means only the abstract or landing page was available. *Record located* means only the bibliographic record was confirmed; such sources are cited only for what is widely documented about them, and no specific figure is attributed to them. Where a figure is known only from another paper's report of it, the text says so and cites it as a secondary report. Appendix A gives the level for every source.

**Corpus.** The corpus figures are computed from the project's own records of the exported dialogue and its shortened form. The game and its setting are not named, and nothing in the analysis depends on them.

**What this thesis is not.** It is not an experiment on readers. The corpus analysis measures text, not comprehension or memory. Statements about what readers of the shortened corpus would understand or remember are labelled as hypotheses.

# Terms

**Idea unit / proposition.** The smallest unit of meaning that can be true or false: a predicate with its arguments, such as *the summary* (argument) *was shorter* (predicate). Comprehension theories that represent a text as a network of propositions treat it as the unit of meaning rather than the word (Kintsch, 1988; Kintsch & van Dijk, 1978). In recall studies the same unit is often scored as an *idea unit*. A clause-sized unit of content used to score summaries (a *summary content unit*) is a close relative (Nenkova & Passonneau, 2004).

**Surface code, textbase, situation model.** Three levels at which a text is represented in memory: its exact wording (surface code), the propositions it states (textbase), and the state of affairs it describes, integrated with the reader's knowledge (situation model) (Kintsch, 1998; Zwaan & Radvansky, 1998).

**Gist versus verbatim memory.** In fuzzy-trace theory, two kinds of memory trace stored in parallel: a verbatim trace of the exact form of what was encountered and a gist trace of its meaning. Verbatim traces fade faster; gist traces are more stable and can also support false memories of meaning-consistent things that were never stated (Brainerd & Reyna, 2002; Reyna et al., 2016).

**Extraneous load.** In cognitive load theory, the part of the demand on working memory that is created by how material is presented rather than by the material itself (Sweller, 2010).

**Seductive detail.** Interesting but inessential material added to a text or lesson, such as an anecdote that does not bear on its main ideas (Garner et al., 1989).

**Expertise reversal.** The finding that a presentation technique that helps learners with little prior knowledge can lose its benefit, or become harmful, for learners with more knowledge (Kalyuga et al., 2003).

**Faithfulness.** The extent to which a shortened or generated text stays consistent with, and supported by, its source (Ji et al., 2023; Maynez et al., 2020).

**Hallucination.** Content in a generated text that contradicts its source (*intrinsic* hallucination) or cannot be verified from it (*extrinsic* hallucination) (Ji et al., 2023).

**Compression ratio.** A measure of how much a text has been shortened, expressed as the length of the output relative to the length of the input. Conventions differ between studies (output as a percentage of input, or input divided by output), so each figure in this thesis states its direction.

**Kept ratio.** In this thesis, the number of words in a shortened line divided by the number of words in its original. A kept ratio of 0.25 means a quarter of the words remain. The corpus-level reduction (66.3%) is one minus the ratio of total words after to total words before, which is not the same as the mean or median of the line-level kept ratios.

# Chapters

1. Introduction
2. Literature Review
3. A Formal Model of Brevity and Retained Meaning
4. Method: The Corpus and the Shortening Procedure
5. Corpus Analysis: Results
6. Discussion, Limitations and a Design for Testing Readers
7. Conclusion and Open Questions

References

Appendix A: Source Verification Ledger
