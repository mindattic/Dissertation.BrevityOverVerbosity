# Brevity over Verbosity

**Download:** [PDF](https://raw.githubusercontent.com/mindattic/Dissertation.BrevityOverVerbosity/main/exports/Brevity%20over%20Verbosity.pdf) &middot; [Word](https://raw.githubusercontent.com/mindattic/Dissertation.BrevityOverVerbosity/main/exports/Brevity%20over%20Verbosity.docx)
### Fewer Words, Retained Meaning, and the Limits of Human Memory

_by MindAttic_

## Abstract

This thesis asks a single question: when the same meaning can be carried in fewer words, does the shorter text serve comprehension and memory as well as or better than the verbose text, and under what conditions does it stop doing so? It answers from two kinds of material. The first is a review of experimental and synthetic research in cognitive psychology, educational psychology, psycholinguistics, document design and natural language processing. That research covers how readers represent and forget text, the limits of working memory and the evidence on extraneous material, direct comparisons of full texts with their summaries, plain-language and consent-form trials, information-theoretic accounts of efficiency in language, the faithfulness of automatic shortening, and narrative, emotional and on-screen reading. Each source is cited only for what the reading of it supports, and the level at which it was read is recorded. The review finds conditions in which shorter text was remembered as well as or better than longer text, conditions in which it made no measurable difference, and conditions in which removing words removed something readers needed: orienting context, causal links for readers without domain knowledge, wording that carries emotion or style, and content that automatic systems drop or distort. The second kind of material is a descriptive analysis of a corpus of interactive narrative dialogue from a commercial role-playing game and four expansions, shortened line by line by a large language model under human-written rules and automatic checks: 44,526 lines, reduced from 1,415,558 words to 476,575, a reduction of 66.3%. The corpus analysis can show how much text was removed, where, and how the removal was distributed across kinds of line. It cannot show whether readers of the shorter text understood or remembered as much, because no reader was tested. A formal model states the trade-off between fewer words and retained meaning as testable propositions, and the thesis closes by stating which of its conclusions the evidence supports, which remain hypotheses, and what studies of meaning and of readers would test them.

**Keywords:** brevity; text comprehension; memory for text; gist and verbatim memory; cognitive load; redundancy; seductive details; summaries; text simplification; faithfulness; narrative dialogue; reading time

## Statement on Sources and Method

This thesis was drafted by an AI model (Claude, working as a Claude Code agent) at the request of its author, MindAttic, who directed the case study it reports.

**Literature.** Every source cited in Chapters 1 and 2 was located and checked in a separate research pass, which recorded how much of it was actually read. Three levels are used throughout. *Full text read* means the body of the article was read, with the sections named in the research notes. *Abstract or publisher page read* means only the abstract or landing page was available. *Record located* means only the bibliographic record was confirmed; such sources are cited only for what is widely documented about them, and no specific figure is attributed to them. Where a figure is known only from another paper's report of it, the text says so and cites it as a secondary report. Appendix A gives the level for every source.

**Corpus.** The corpus figures are computed from the project's own records of the exported dialogue and its shortened form. The game and its setting are not named, and nothing in the analysis depends on them.

**What this thesis is not.** It is not an experiment on readers. The corpus analysis measures text, not comprehension or memory. Statements about what readers of the shortened corpus would understand or remember are labelled as hypotheses.

## Terms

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

## Chapters

1. Introduction
2. Literature Review
3. A Formal Model of Brevity and Retained Meaning
4. Method: The Corpus and the Shortening Procedure
5. Corpus Analysis: Results
6. Discussion, Limitations and a Design for Testing Readers
7. Conclusion and Open Questions

References

Appendix A: Source Verification Ledger

## Chapter 1 — Introduction

### 1.1 The question

Most writing could be shorter. Style manuals, plain-language guidance and the conversational norm of saying no more than the exchange requires all recommend it. The recommendation rests on an assumption that is rarely tested directly: that a reader who meets the same meaning in fewer words loses nothing by it, and may gain. This thesis treats that assumption as an empirical question:

> When the same meaning can be carried in fewer words, does shorter text serve comprehension and memory as well as or better than verbose text, and under what conditions does it stop doing so?
>
The question has two parts, and the second is not an afterthought. Brevity has well-described ways of failing. A summary can drop the one fact the reader needed. A terse explanation can leave out a causal link that a newcomer cannot supply. A plain paraphrase of a vivid line can keep its proposition and lose its effect. A machine asked to shorten can add something that was never in the source. A useful answer therefore has to say not only whether shorter text helps on average, but for which readers, which kinds of content, which measures of comprehension or memory, and at which delays.

The phrase "the same meaning" also needs care. If meaning is identified with wording, no shorter text can have the same meaning, and the question is empty. Comprehension research offers a more useful definition. Readers represent a text at several levels, and the level that governs later recall and use is the propositions the text expresses and the situation those propositions describe, not the words in which they arrive (Kintsch, 1988; Kintsch & van Dijk, 1978; Zwaan & Radvansky, 1998). On that account, two texts can carry the same meaning when they express the same propositions and support the same situation model, even if one uses far fewer words. Whether a particular shortening achieves that is itself an empirical matter, and the literature on automatic summarisation shows that it often does not (Maynez et al., 2020).

### 1.2 Why it matters

#### 1.2.1 Reading time

Reading takes time in proportion to what there is to read, and that time cannot simply be compressed by reading faster. A review of the evidence on reading speed concluded that readers are unlikely to double or triple their normal rate (around 250 words per minute, to 500–750) without losing comprehension, that skimming yields only moderate comprehension, and that the route to faster reading without loss is to become a more skilled language user, not to adopt a speed-reading technique (Rayner et al., 2016). If that is right, the only general way to spend less time reading a given message is for the message to contain fewer words. Whether that saving comes at a cost to understanding is the question this thesis addresses.

The scale of the potential saving depends on the text. For the corpus analysed in later chapters, the difference between the original and shortened versions is roughly 939,000 words. At an assumed 250 words per minute, the rate used by Rayner et al. (2016) as a typical value, that is the difference between about 94 hours and about 32 hours of reading. Such figures measure exposure, not comprehension. They show what is at stake; they do not show that anything is gained.

#### 1.2.2 A documented case: consent and terms of service

One domain in which the cost of length has been measured is the mandatory text people are asked to accept: privacy policies, terms of service and research consent forms. Using the 75 most popular websites and an assumed rate of 250 words per minute, McDonald and Cranor (2008) estimated that a single privacy policy takes about 8 to 12 minutes to read. Their Table 7 gives a point estimate of 244 hours a year per person to read the policies of the sites a typical user visits (range 181–304), although their Section 4 states the figure as approximately 201 hours; the paper is inconsistent on this point, and the estimate is model-based and specific to the United States in 2008. In an experimental survey, Obar and Oeldorf-Hirsch (2020) had 543 participants join a fictitious social network. Seventy-four per cent skipped the privacy policy by choosing a "quick join" option; among those who opened it, mean reading time was 73 seconds for a policy that should have taken about half an hour, and 98% missed deliberately planted clauses in the terms of service.

These studies show that long mandatory text is frequently not read, which means its additional words reach few readers. They do not show that shorter text would be read or understood. The consent-form literature comes closer. In a randomized comparison within two vaccine trials, readers of consent forms with an average of 63% fewer words scored as well on comprehension as readers of the standard forms (Enama et al., 2012), and a systematic review of randomized trials found that enhanced consent forms, which often but not always were shorter, improved understanding (Nishimura et al., 2013). Section 2.4 examines this evidence and its limits, including an earlier review in which form changes alone were often ineffective (Flory & Emanuel, 2004).

#### 1.2.3 Machine shortening is now cheap

Until recently, rewriting a long text to carry the same meaning in fewer words required a skilled human editor, and doing it at the scale of a book or a large body of documentation was expensive. Instruction-tuned large language models have changed that. In a human evaluation of news summarisation, zero-shot summaries from an instruction-tuned model were judged faithful to their source in nearly all cases and were preferred about as often as summaries written by freelance writers (Zhang et al., 2024). In a randomized study with 4,563 participants, text rewritten by a language model under explicit meaning-preservation constraints raised multiple-choice comprehension accuracy by 3.9 percentage points over the originals (Guidroz et al., 2025). Earlier systems, by contrast, frequently introduced content not supported by the source (Maynez et al., 2020), and pushing a simplification model toward shorter output traded away completeness and increased invented content (Devaraj et al., 2021).

Cheap shortening makes the research question practical. If shorter text serves readers as well, large bodies of text could be offered in shortened form at little cost. If it serves them worse in specific conditions, those conditions need to be known before the practice spreads. In either case, the faithfulness of the shortening and the comprehension of the shortened text are separate questions, and both need evidence.

### 1.3 What is and is not claimed

The thesis frames a question rather than defending a position. Chapter 2 sets out evidence for and against the benefit of shorter text at comparable weight, reports design, sample and effect sizes where the sources give them, and states the level at which each source was read. Conclusions are limited to what the cited research supports. Statements that go further are labelled as hypotheses or open questions.

Three distinctions recur throughout.

**Brevity is not simplification or summarisation, although it overlaps with both.** Text simplification is usually defined as reducing linguistic complexity while retaining the original information and meaning, and it can include *elaborative* modification, which adds words (Siddharthan, 2014). Summarisation omits peripheral information. The question here concerns texts that express the same central content in fewer words; much of the relevant evidence, however, comes from studies of summaries or simplifications in which length was changed together with other properties. Where a study confounds length with layout, vocabulary, structure or medium, that is noted.

**Being read is not being understood, and being understood is not being remembered.** Some evidence concerns whether text is read at all (Obar & Oeldorf-Hirsch, 2020), some concerns comprehension measured immediately, and some concerns memory after a delay. A finding at one of these levels does not establish the others.

**Text measures are not reader measures.** Readability formulas, overlap metrics and the corpus statistics reported in this thesis describe text. Comprehension and memory are properties of readers, and can be established only by testing readers.

### 1.4 Scope and exclusions

The thesis concerns continuous text read silently by adults for comprehension: expository prose, instructions, legal and consent documents, and narrative, including dialogue read on screen. Some of the evidence comes from school students and from listening rather than reading; where it does, that is stated.

The following are outside its scope:

- **Speed reading and reading-rate training.** They are discussed only as evidence that time cannot be saved by reading the same text faster (Rayner et al., 2016).
- **Typography and legibility.** Font manipulations appear only as evidence on processing fluency and "desirable difficulty" (Section 2.3.7 and Section 2.5.4).
- **Writing summaries as a study strategy.** The evidence that learner-generated summarisation is of limited utility (Dunlosky et al., 2013) concerns producing summaries, not reading them, and is not evidence about shorter text as such.
- **Texts whose wording is the object**, such as poetry, liturgy or quotation read for its form. Section 2.7 considers what is lost when style is removed, but the thesis does not ask whether such texts should be shortened.
- **Persuasion and preference** as ends in themselves. They enter only where they bear on comprehension or memory, for example the finding that easily processed statements are judged more likely to be true (Reber & Schwarz, 1999).
- **Translation and learning to read.** Studies of readers with specific difficulties are included where they bound a claim (Rello et al., 2013), but the thesis does not review reading development or second-language reading.

### 1.5 The corpus analysis

The empirical part of the thesis is descriptive. It analyses a corpus of interactive narrative dialogue from a commercial role-playing game and four expansions: lines spoken by non-player characters, narration of scenes and gestures, and the answers a player chooses between. Every line in scope was shortened by a large language model, working conversation by conversation under written rules that required the meaning, names, facts and the content of each player choice to be kept and that set target lengths by kind of line; people wrote the rules, ran the automatic checks, reviewed exceptions and approved releases, but did not rewrite lines. The corpus comprises 44,526 lines, reduced from 1,415,558 words to 476,575, a reduction of 66.3%.

The corpus suits the question in two ways. It is large, so the distribution of cuts across kinds of line can be described with some precision. And it is narrative dialogue read on screen at the reader's own pace, which is the setting in which several of the boundary conditions identified in Chapter 2 apply: readers control their pace (de Jong, 2010), on-screen reading carries a small comprehension cost for expository text but not, on current evidence, for narrative (Clinton, 2019; Delgado et al., 2018), players skip a large share of the words in game text (Lan et al., 2025, 2026), and dialogue carries character voice and emotion that propositional measures do not capture (Kensinger & Corkin, 2003; Miall & Kuiken, 1994).

What the corpus analysis can show is limited and should be stated at the outset. It can show how much text was removed, how the removal was distributed across kinds of line and parts of the corpus, and whether structural elements survived. It cannot show that the shortened lines carry the same meaning as the originals, and it cannot show that readers of the shortened text understand or remember as much. Those are claims about meaning and about readers, and the corpus contains neither a meaning-preservation audit of every line nor any reader data. Chapter 2 identifies the evidence that bears on those claims; Chapters 6 and 7 state what would be needed to test them.

### 1.6 A note on sources

The literature review is built on a defined set of sources, each checked in a separate research pass that recorded how far it was read (see the Statement on Sources and Method). Many sources were available only as abstracts, because the publisher's full text could not be retrieved; several older papers were available only as bibliographic records. The review cites each source only for what the level of reading supports. For example, several classic studies of verbatim memory are cited for findings that are widely documented, with no figures attributed to them, while studies read in full are reported with their designs, samples and statistics. Where a figure is known only from another paper's report, it is attributed to that report. This makes some passages more cautious than a conventional review would be. The caution is intended: a review of whether fewer words can carry the same meaning should not itself attribute to its sources more than they were seen to say.

### 1.7 Structure of the thesis

**Chapter 2** reviews the literature in seven parts. Section 2.1 describes the levels at which text is held in memory and how fast each fades. Section 2.2 covers the capacity limits of working memory and cognitive load theory, including the evidence on redundant and seductive material and the main critiques of that evidence. Section 2.3 examines direct comparisons of texts with their summaries, the effects of added detail and elaboration, the value of orienting context, the interaction between text coherence and reader knowledge, and the literature on effortful processing. Section 2.4 reviews readability formulas, plain-language rewriting and consent-form trials. Section 2.5 considers accounts of efficiency in language and the effects of processing fluency on judgment. Section 2.6 reviews automatic shortening and the measurement of faithfulness. Section 2.7 covers narrative engagement, style, emotion and reading on screen, including eye-tracking studies of text in games. Section 2.8 synthesises the review in a table of conditions under which fewer words help, make no measurable difference, or hurt, and lists the questions the literature leaves open.

**Chapter 3** states a formal model of the question. It defines a text, its idea units, the kept ratio, the compression ratio and a retained-meaning ratio, and restates the conditions of Table 2.1 as testable propositions, each tied to its sources.

**Chapter 4** describes the method of the corpus analysis: the source text, the shortening procedure and its rules, the automatic checks, the measures, the provenance of the data and the threats to validity.

**Chapter 5** reports the corpus analysis: the overall reduction, its distribution across kinds of line, voicing and parts of the corpus, the relation between original length and amount cut, reading-time estimates and the preservation of markup.

**Chapter 6** discusses the corpus results against the propositions of Chapter 3 and the conditions of Chapter 2, distinguishing what the evidence supports from what remains hypothesis, sets out the limitations, and specifies an audit of meaning and a preregistrable reader experiment that would test the remaining hypotheses.

**Chapter 7** concludes, states the answer to the research question that the evidence permits, and lists the questions that remain open.

## Chapter 2 — Literature Review

This chapter reviews the evidence on whether shorter text serves comprehension and memory as well as longer text carrying the same meaning, and on when it does not. It proceeds from how readers represent text (Section 2.1) and the capacity limits under which they do so (Section 2.2), through direct comparisons of long and short texts (Section 2.3) and applied evidence from document design (Section 2.4), to accounts of efficiency in language (Section 2.5), automatic shortening (Section 2.6), and narrative and on-screen reading (Section 2.7). Section 2.8 brings the findings together.

For each source, the level at which it was read is given in Appendix A. In the text, findings from sources read only as bibliographic records are described without figures; figures known only from a secondary report are attributed to that report.

### 2.1 Levels of text memory

#### 2.1.1 Three levels of representation

The dominant account of text comprehension holds that a reader builds more than one representation of a text. Kintsch and van Dijk (1978) proposed that text is processed in cycles, limited by working memory, into a coherent network of propositions, the *textbase*, and that macro-operators then reduce the textbase to its gist, the *macrostructure*, under the control of the reader's goals. Recall and summaries, on this model, are partly reproductive and partly constructive. In the construction-integration model, Kintsch (1988) added that comprehension begins bottom-up and loosely: word meanings are activated, propositions are formed and inferences are generated with little constraint, after which a spreading-activation process settles the network into a coherent representation and discards what does not fit. Comprehension is shown by the ability to answer questions, recall, summarise, verify and paraphrase, not by the ability to reproduce the wording. The book-length statement of the framework distinguishes three levels: the *surface code* (the exact words and syntax), the *textbase* (the propositions) and the *situation model* (the state of affairs the text describes, integrated with the reader's knowledge) (Kintsch, 1998).

Zwaan and Radvansky (1998) reviewed about fifteen years of research on situation models and concluded that readers build integrated representations of the situation a text describes, that these representations drive comprehension and later retrieval, and that they are multidimensional, tracking time, space, causation, intentionality and protagonists. Most of the evidence they reviewed concerned narratives.

Two features of this framework matter for the research question. First, it defines comprehension by meaning rather than wording, which is what makes "the same meaning in fewer words" a coherent idea. Second, it gives the reader an active role. In Kintsch and van Dijk's (1978) account, summarising is something readers already do internally; a summary written for them externalises a process that comprehension performs anyway. In Kintsch's (1988) account, the reader's knowledge supplies inferences that the text leaves out. Both features cut in two directions. If readers reduce text to its gist regardless, words beyond the gist may add little; but if the reader's knowledge supplies what the text omits, a reader who lacks that knowledge may not recover what a shorter text leaves implicit. Section 2.3.6 returns to this point with experimental evidence.

#### 2.1.2 Wording fades, meaning persists

A group of classic studies is widely cited for the finding that memory for exact wording is short-lived once meaning has been extracted. Sachs (1967) tested recognition of sentences from spoken passages and is widely reported as showing that changes to a sentence's syntax became hard to detect after a short stretch of intervening material, while changes to its meaning continued to be detected. Jarvella (1971) interrupted spoken passages and asked listeners to recall what preceded the interruption as exactly as possible; the study is described in secondary sources as showing that verbatim recall dropped across clause and sentence boundaries. Bransford, Barclay and Franks (1972) argued that memory for sentences stores the situation the sentences describe rather than their linguistic structure. These studies were available to this review only as bibliographic records or secondary descriptions; their figures are not reported here. Two qualifications apply. Sachs and Jarvella studied listening, not reading. And a 2025 replication of Bransford, Barclay and Franks, listed in the FORRT replication atlas, did not reproduce the key interaction in recognition and is classed there as uninformative or mixed (Rachev, 2025).

The clearest evidence available in full text is from Kintsch, Welsch, Schmalhofer and Zimny (1990). In their Experiment 1, participants read script-based texts of 150–200 words, and separate groups took a recognition test immediately or after 40 minutes, 2 days or 4 days. The test contained the original sentences, paraphrases, inferences and new distractors, which allowed memory to be separated by level. Surface memory, knowledge of how something was said, was found only on the immediate test. Textbase memory, knowledge of what was said, was strong at first, declined, and remained above zero at 4 days. Situation-model memory stayed high regardless of delay (delay × trace type interaction, *F*(6, 280) = 6.29, *p* < .001). In Experiment 2, readers without relevant knowledge judged quickly on the basis of surface and textbase features, while readers with knowledge used their situation model, which took longer.

The authors themselves limit the generality of this pattern. Their footnote 2 states that the results are task-dependent: long-term memory for surface form is often found in other contexts, forgetting of situational information is also found, and forgetting rates depend on material and task (Kintsch et al., 1990). Script-based texts, which describe familiar routines, may particularly favour situation models. The finding is therefore strong evidence that, for this kind of text, wording that adds no proposition or situational content leaves little trace after a few days; it is not evidence that wording never matters.

#### 2.1.3 Gist and verbatim traces

Fuzzy-trace theory offers a second framework for the same observation. It holds that people store verbatim traces of the exact form of an experience and gist traces of its meaning in parallel, and it uses this distinction to explain a wide range of true and false memory effects (Brainerd & Reyna, 2002; Reyna & Brainerd, 1995). The application to connected text is reported by Reyna, Corbin, Weldon and Brainerd (2016), who state that verbatim recollection fades with delay while gist is a relatively stable form of memory, and that false memories can outlast true ones. In a narrative experiment reported in that paper, 48 students read eight short stories and were tested about 30 minutes later and again after 12 days. True but never-presented inference sentences were accepted more often than matched false sentences, even when participants were instructed to accept only sentences they had actually read. Verbatim memory could be used to reject meaning-consistent distractors, but often was not retrieved.

This finding supports the view that readers of connected text retain what it meant more durably than how it was put. It also carries a warning that is directly relevant to shortened text. The same gist mechanism that lets readers retain meaning leads them to accept inferences they were never given. A shortened text that invites an unintended inference could therefore produce a memory of something the original did not say, and the reader may later be unable to distinguish it from what was stated (Reyna et al., 2016). The sample was small and entirely student, and the stories were constructed for the experiment.

#### 2.1.4 The shape of forgetting

The forgetting curve is usually traced to Ebbinghaus (1885/1913), who measured his own retention of nonsense syllables as the saving in time needed to relearn them. His text reports savings of roughly half after one hour, a third after one day, a quarter after six days and a fifth after 31 days (Ebbinghaus, 1885/1913, Section 29). The material was deliberately meaningless and there was one participant. The relevance of the curve to text is mainly by contrast: the studies in Sections 2.1.2 and 2.1.3 suggest that the meaning of connected text, particularly at the situation-model level, is retained far better over days than nonsense syllables, although the measures (relearning savings against recognition) are not directly comparable.

#### 2.1.5 Reading cost and the unit of meaning

If memory retains meaning, the cost of reading might be expected to follow meaning too. Kintsch and Keenan (1973) is widely cited as showing that, for sentences of similar length in words, reading time increased with the number of propositions they contained. The paper was available to this review only as a record, and the regression equation commonly quoted from it was seen only in lecture slides; it is not reported here. If the finding holds as usually described, it has a specific implication: removing words that carry no proposition should save less reading time than the word count suggests, and the larger saving would come from removing propositions that are redundant or irrelevant. This implication has not, to the knowledge of this review, been tested directly on edited text.

Eye-movement research establishes that reading time is spent on moment-to-moment cognitive processing, which makes fixation and dwell measures a means of estimating where in a text reading effort goes (Rayner, 1998). The figures for fixation durations and perceptual span reported in that review were not available at the level of reading achieved here.

#### 2.1.6 Implications

On this evidence, the representation of meaning, especially the situation model, is more durable than the representation of wording, although the durability of wording depends on task and material (Kintsch et al., 1990; Reyna et al., 2016). Words that carry nothing at the textbase or situation-model level would then contribute little to what is retained after a delay. The same evidence identifies two ways a shorter text could do harm: by removing a proposition the situation model needs, or by inviting an inference the original did not license.

### 2.2 Capacity and load

#### 2.2.1 Working memory in reading

Working memory is the limited-capacity system that holds and manipulates information during tasks such as comprehension. Baddeley (2012) describes the multicomponent model (a phonological loop, a visuospatial sketchpad, a central executive and an episodic buffer), distinguishes the general framework from specific models, and discusses competing accounts.

The link between working memory and reading comprehension is better established than any particular capacity value. Daneman and Carpenter (1980) introduced the reading span task, in which participants read a series of sentences and must recall the final word of each, so that the task loads processing and storage together; the paper is widely cited for the finding that reading span predicted comprehension better than simple word span. Its correlation values were not verified for this review. The pooled evidence comes from a meta-analysis of 77 studies with 6,179 participants, which found that measures combining processing and storage (reading span, listening span and analogous mathematical tasks) predicted comprehension better than storage-only measures such as word span and digit span (Daneman & Merikle, 1996). The relationship is correlational and concerns differences between people.

Just and Carpenter (1992) proposed a capacity theory in which processing and storage in comprehension draw on a single pool of activation whose size differs between people; when demand exceeds the pool, processing slows or stored information is lost. This gives a mechanism for why non-informative words might impose a cost, especially on readers with lower capacity. The single-resource view has been contested, and the paper is a theoretical and modelling contribution rather than a new experiment.

Ericsson and Kintsch (1995) argued that the demands of text comprehension exceed what short-term storage can meet, and that skilled readers in a familiar domain keep the products of comprehension in long-term memory, retrieving them through cues held in short-term memory (*long-term working memory*). This account bears on the research question in the opposite direction from capacity theory. A reader with domain knowledge may cope with long texts because the knowledge structures make the extra material cheap to hold, and may also be able to reconstruct what a shorter text omits. The benefit of brevity, on this account, may be smaller for such readers.

#### 2.2.2 Cognitive load theory

Cognitive load theory (CLT) applies the capacity limit to instruction. In its developed form, the load imposed by learning material depends on *element interactivity*, the number of elements that must be processed together. Interactivity that is essential to the content constitutes *intrinsic* load; interactivity created by the way the material is presented constitutes *extraneous* load (Sweller, 2010). As quoted by de Jong (2010), the 2003 formulation held that intrinsic load cannot be altered by instructional manipulations, and that the types of load are additive (Paas et al., 2003, as cited in de Jong, 2010). The theory's practical implication is that extraneous load should be minimised so that capacity is available for the content. Words that add elements the reader must process, without being essential to the content, would on this account be extraneous.

The founding evidence for the redundancy effect comes from Chandler and Sweller (1991), who reported six experiments with electrical engineering and biology materials. Integrated instructions outperformed instructions split across separate sources, including over three months in an industrial training setting (Experiment 1), but integration did not help when the sources could be understood separately (Experiment 2). In Experiments 3–5, explanatory material that seemed useful but was not essential, such as a commentary on a diagram, impaired learning even when presented in integrated form. The materials were diagram-and-text instruction, and the abstract gives no effect sizes.

The clearest single demonstration that adding material can reduce understanding is the set of four experiments reported by Mayer, Heiser and Lonn (2001). College students watched a narrated animation of about 140 seconds on how lightning forms. On-screen text that summarised or duplicated the narration lowered retention and transfer. Interesting but irrelevant details added to the narration, and irrelevant video clips inserted within or before the lesson, lowered transfer. Mayer and Moreno (2003) placed these findings within a theory of multimedia learning that assumes limited capacity, and treated weeding out extraneous material as one remedy for overload rather than an end in itself.

The redundancy effect has boundaries that bear directly on how much can be cut. Mayer and Johnson (2008) presented narrated slides on lightning (16 slides) and car brakes (8 slides). Adding two or three printed words per slide, identical to the narration and placed next to the relevant part of the diagram, improved retention (*d* = 0.47 and 0.70 in the two experiments) without affecting transfer. A short, well-placed redundant cue helped where full redundant text had hurt. A meta-analysis of 57 studies of verbal redundancy, mostly with postsecondary participants, found that presentations combining spoken and written words did not differ from written-only presentations but outperformed spoken-only presentations, an advantage that held for low-prior-knowledge learners, for system-paced material and for material without pictures (Adesope & Nesbit, 2012). Presentations that displayed key terms extracted from the narration outperformed those that displayed the narration verbatim, and accounted for much of the advantage over spoken-only presentation. Redundancy in these studies means the same words in two modalities, which is not the same as verbose versus concise wording in a single text. The pooled effect sizes were not available at the level of reading achieved here.

#### 2.2.3 Seductive details

The seductive-details literature asks whether interesting but inessential material harms learning of the main content. It originated in plain prose rather than multimedia. Garner, Gillingham and White (1989) had 20 adults read a three-paragraph expository text about insects, with or without seductive details. Readers given the details were significantly worse at including the three main ideas in recall, while their processing of details (microprocessing) and their interest ratings were unaffected. In a second study with 36 seventh-grade students, seductive details reduced recall of main ideas relative to a version that lacked the details but also signalled the main ideas, which confounds removing details with adding signals.

Pooled estimates indicate a small-to-moderate average cost with substantial inconsistency. The numbers for two meta-analyses are available to this review only as reported by Tislar and Steelman (2021), and are given here as secondary. As reported there, Rey (2012) pooled 39 studies and found weighted mean effects favouring the absence of seductive details of *d* = 0.30 for retention (34 studies, 3,535 participants) and *d* = 0.48 for transfer (21 studies, 1,634 participants); of the 39 studies, 11 supported the effect, 13 were mixed and 15 did not support it. Seductive illustrations showed larger effects than seductive text (Rey, 2012, as cited in Tislar & Steelman, 2021). The abstract of a later meta-analysis states that seductive details can hinder learning and that the effect is moderated by, among other factors, delivery format, learner pacing and the type of recall question (Sundararajan & Adesope, 2020). As reported by Tislar and Steelman (2021), that analysis covered 58 papers and 7,521 participants, with a pooled *g* of −0.41 for retention and transfer combined (43 results, 4,576 participants) and −0.37 for retention alone (19 results, 2,147 participants). None of these pooled figures was verified in the original papers.

Several studies point the other way. Tislar and Steelman (2021), read in full, addressed confounds in earlier work: seductive passages are often longer and differ in reading level from the core text. They crossed detail type (none, low-interest, high-interest) with whether learning objectives were given, using a 10-screen plate-tectonics text of 987 core words and about 460 words of details matched for length and reading level. With 110 undergraduates analysed, the main effect of detail type was not significant for recall, *F*(2, 103) = 1.19, *p* = .31, or transfer, *F*(2, 103) = 2.11, *p* = .13. A seductive-detail effect on recall appeared only when objectives were given (*F*(2, 52) = 4.82, *p* = .01, η*p*² = .16; no details versus high-interest details, *d* = 0.67). Without objectives, learners with no details scored lower on transfer than those with low-interest details (*d* = 0.71). Reported mental effort did not differ. Cells were small (16–22 per group), the topic single and testing immediate. The authors raise publication bias and confounds as possible explanations for the larger pooled effects.

Two further studies found that extra interesting material helped. In two computer-based training studies with college students learning spreadsheet and mail-merge procedures, seductive details had no negative effect on recognition and a facilitative effect on transfer (Towler et al., 2008). Wang, Ardasheva, Carbonneau and Liu (2021) tested seductive text with 93 students in three conditions (none, *n* = 33; short, *n* = 33; long, *n* = 30) and found that students given the longer seductive text significantly outperformed both other groups on transfer; multiple seductive images, tested in a separate experiment with 88 students, showed no such benefit. The participants are described in the abstract as middle school students with a mean age of about 17, which should be checked in the original. Both studies were read only at abstract level.

The evidence on seductive details therefore supports a modest average cost of inessential material on retention and transfer, with considerable variation between studies, at least one well-controlled null result, and occasional benefits. It does not support a claim that removing interesting material always helps.

#### 2.2.4 Expertise reversal

The moderator that recurs most consistently in this literature is the reader's prior knowledge. Kalyuga, Ayres, Chandler and Sweller (2003) reviewed evidence that techniques highly effective with inexperienced learners can lose their effectiveness, and even have negative consequences, with more experienced learners, and named this the *expertise reversal effect*. Kalyuga (2007) linked these findings to the older aptitude–treatment interaction literature and to adaptive instruction. As quoted by de Jong (2010), Kalyuga (2007, p. 515) described methods that enhance germane processing for experts as potentially producing overload for less experienced learners, converting germane load for experts into extraneous load for novices.

The study closest to dialogue-based material is Oksa, Kalyuga and Chandler (2010), in which line-by-line modern English explanations were integrated into Elizabethan dramatic text. Readers new to such text who received the explanations reported lower cognitive load and comprehended better (Experiment 1, replicated with a different play in Experiment 3). For expert readers of the plays, the effect reversed (Experiment 2), and retrospective protocols indicated that the explanations were redundant for them. Comprehension was tested immediately, and the abstract reports no samples or effect sizes.

The implication for brevity is symmetrical. Words that an expert finds redundant can be ones a novice relies on. A shortening calibrated for one reader may therefore help that reader and hurt another, and the evidence does not support a single best length independent of the reader.

#### 2.2.5 Critiques of the load account

The case for brevity drawn from cognitive load theory is bounded by substantial critiques. De Jong (2010) reviewed the 35 most-cited cognitive load articles in education and argued that the theory is hard or impossible to falsify, because outcomes can be explained after the fact as resulting from germane or extraneous load. He noted that the dominant measure of load is a single-item mental-effort rating used in inconsistent forms, which is not concurrent with the task and cannot detect overload, and that many studies show performance differences without corresponding load differences. On external validity, he observed that most studies use psychology students, very short study times (about 2.5 minutes in Mayer & Johnson, 2008) and system pacing that prevents rereading and note-taking, and that the modality effect often disappears when learners control the pace. He also noted that redundant representations can support deep learning.

Schnotz and Kürschner (2007) identified conceptual problems in the theory, observed that it allows contradictory explanations of some results, and stressed that reducing cognitive load can sometimes impair learning rather than enhance it. They distinguished task performance from learning. Leppink, Paas, Van der Vleuten, Van Gog and Van Merriënboer (2013) developed a ten-item instrument to measure intrinsic, extraneous and germane load separately. Component and factor analyses in statistics courses (*n* = 56 for the exploratory analysis; three cohorts of 171, 136 and 148 for confirmatory analyses) supported a three-factor structure, with Cronbach's α of .81, .75 and .82. In a randomized experiment with 58 students, an unfamiliar formula format raised reported extraneous load without a detectable effect on post-test scores. The authors noted that earlier scales were often unvalidated single items, and that the same difficulty may be extraneous for one learner and intrinsic for another.

These critiques matter for the research question in a specific way. The experiments that most clearly show "more material, less understanding" used short, system-paced lessons in which time pressure is created by the procedure. Readers of most real texts, including the dialogue corpus analysed here, control their own pace. Whether the benefits of cutting shrink under learner pacing is an open question for continuous text; the meta-analytic finding that pacing moderates the seductive-details effect (Sundararajan & Adesope, 2020) suggests that it matters. In addition, a claim that a shorter text "reduces extraneous load" usually rests either on a single-item rating or on inference from test scores (Leppink et al., 2013).

### 2.3 Summaries, details and elaboration

#### 2.3.1 Texts against their summaries: Reder and Anderson (1980)

The most direct test of the research question in the literature reviewed here is a series of seven experiments by Reder and Anderson (1980), read in full. They compared memory for full textbook chapters with memory for summaries of the same chapters. The authors report that they expected the full text to do better, on the grounds that its additional material would provide redundant routes to the main points, and that an informal poll of colleagues shared that expectation.

**Materials and measures.** The main materials were the first chapter of an introductory linguistics textbook (about 4,900 words; summary 800 words) and a chapter of an African geography textbook (about 4,300 words; summary 1,000 words). The summaries were roughly one-fifth the length of the originals, stated one main point per line, and had no paragraphs or connecting material. For each topic, 32 true/false test items were written and pretested to be answered at chance (about 50%) by people who had not studied the material. Half were *direct* items, testing a single summary assertion, and half were *indirect*, requiring statements to be combined. No item was verbatim. Each participant, all Yale undergraduates, studied one topic as full text and the other as summary.

**Experiments 1 and 2.** Participants studied each form for 20 minutes (Experiment 1, *N* = 39) or 30 minutes (Experiment 2, *N* = 24) and were tested immediately and after one week. Pooled over both experiments, the summary produced higher accuracy at both delays. For direct items, the proportion correct was .839 for the summary against .651 for the text immediately, and .718 against .607 at one week. For indirect items, it was .752 against .707 immediately and .700 against .647 at one week. The main effect of study form was significant, *F*(1, 38) = 15.13, *p* < .001, and the authors observed that the advantage did not appear to diminish with delay. The additional ten minutes of study in Experiment 2 improved performance by only 1.8 percentage points (Reder & Anderson, 1980, Experiments 1–2).

**Experiment 3** asked whether the text would catch up if given more time. Participants (*N* = 31) studied the summary for 15 minutes and the text for 45. The immediate difference shrank to 2.5 percentage points and was not significant. At the delayed test the summary remained slightly ahead (direct items .68 against .65; indirect .67 against .59). Tripling study time for the text equalised immediate performance but gave the text no retention advantage.

**Experiment 4** (*N* = 20) let participants keep the material in front of them, with unlimited time and payment per correct answer. Summary readers still scored higher (.85 and .80 on direct and indirect items) than text readers (.78 and .72). The authors concluded that some errors arise from not knowing where to look in a long text.

**Experiments 5 and 6** extended the finding. With economics and Russian-history chapters of about 4,000–6,000 words per half and summaries of about 900 words per half (*N* = 32), the summary again led (.758 against .704; *t*(96) = 2.80). Studying the first half as text did not help participants learn the second half, so the details showed no transfer benefit. When the main points were underlined in the full text (*N* = 30), the summary advantage shrank but remained (.734 against .718; *t*(90) = 1.69).

**Experiment 7** retested 50 returning participants from Experiments 1–3 after six to twelve months. Proportions correct for summary against text were .793 against .693 immediately, .675 against .600 at one week, and .595 against .575 at six to twelve months. The difference at the longest delay was not significant, and the authors noted that performance there was approaching the 50% chance floor (Reder & Anderson, 1980, Experiment 7). The evidence from this study therefore shows a summary advantage at the immediate test and at one week, and no significant difference at six to twelve months.

The study has sometimes been described as showing a longer-lasting advantage; Reder, Charney and Morgan (1986), in their introduction, characterised it as holding from 20 minutes to one year. The 1980 data do not support the one-year part of that description.

**Limits stated by the authors.** Reder and Anderson (1980) were explicit about what they had and had not shown. Only the main points contained in the summary were tested, and the items were written so that the summary alone could answer them, which favours the summary. The measure was true/false recognition and inference; they chose not to use free recall. They stated that they had not shown that students better appreciate the nature of a field by reading a summary. In addition, the summary and the text differed in format as well as length, the samples were small and drawn from one university, and the material was expository.

Within those limits, the study is unusually strong evidence on the research question. Across varied materials and study times, a text one-fifth the length, containing the main points, produced recognition and inference about those main points that was equal to or better than the full text, at delays up to one week.

#### 2.3.2 Converging comparisons

Two further studies compared full texts with much shorter versions. Newsom and Gaite (1971), cited by Reder and Anderson, had 200 adults read either a 2,300-word science-fiction passage or a 300-word version derived from the information that readers of the long passage had retained over a week. On a 30-item multiple-choice test based on the long passage, there was no significant difference immediately, and at one week the short passage was retained significantly better (*p* < .01). The short version was built from what readers had actually remembered, so it was tuned to memorable content; the study used a single passage and was read at abstract level.

Mayer, Bove, Bryman, Mars and Tapangco (1996) extended the comparison from recognition to problem solving. In three experiments with 163 college students, those who read a summary consisting of a sequence of short captions with simple illustrations of the steps in a process recalled the steps and solved transfer problems as well as or better than students who read the full text, with or without the summary. This addresses Reder and Anderson's caveat that they had tested only recognition. The summary, however, combined captions with illustrations, so length is confounded with presentation format.

#### 2.3.3 Embellishment

Reder and Anderson (1982) separated two possible explanations for the summary advantage: the absence of details, and the opportunity a short text gives to reread each main point at spaced intervals. Four textbook topics each had 32 main points with three embellishments per point, presented on a computer screen. The experiments crossed embellished against unembellished presentation with spaced against massed study, with 32 participants per experiment. On a true/false test (Experiment 1), only embellishment had a reliable effect, *F*(1, 31) = 7.36, *p* < .02, favouring the version without details by 2.7 percentage points. On a probe-recall test (Experiment 2), the unembellished version was again better, *F*(1, 31) = 90.04, *p* < .001 (for example, .775 against .662 immediately and .661 against .523 at the delayed test, both in the spaced condition), and spacing also helped, *F*(1, 31) = 21.51. Experiment 3 gave both conditions equal study time on the main points and gave the embellished condition additional time for the details. The unembellished condition still performed better (.750 against .689 immediately and .721 against .697 delayed; *F*(1, 15) = 5.60, *p* < .05). The authors concluded that details not only added no benefit but also hurt memory for the main points when they did not compete with them for study time (Reder & Anderson, 1982, General Discussion).

The study is the strongest evidence in this review that added material can interfere with memory for main points beyond diluting study time, and it attributes part of the summary advantage to spacing. Its limits are as clear: the points were isolated statements on a screen rather than continuous prose, the delayed test in Experiment 2 was about an hour later, only memory for the main points was tested, and the authors noted that details may serve interest and credibility, which they did not measure.

A parallel finding in multimedia learning is what Mayer and Moreno (2003) call the *coherence effect*. In their summary of five of their own studies, students performed better on problem-solving transfer after a concise narrated animation than after an embellished one, with a median effect size of .90; removing redundant on-screen text gave a median effect size of .69 over three studies. The extraneous material in these studies included music, video clips and interesting facts, so the comparison is not of verbose and concise prose as such, and the tests were short-term.

#### 2.3.4 When elaboration helps

Reder's own work does not support the conclusion that less is always better. Her review of elaboration in prose comprehension argued for the importance of elaboration to comprehension and retention, meaning the elaborations a reader generates (Reder, 1980). Reder, Charney and Morgan (1986) then examined author-supplied elaborations in an instructional manual for learning to use a personal computer's operating system. In their Experiment 1, both elaborations provided by the authors and elaborations the learners generated from advance information about the tasks improved skill performance; the authors contrasted this with earlier experiments on declarative knowledge in which author-provided elaborations had hurt. In Experiment 2, elaborations about command syntax helped both novice and experienced users, while elaborations about concepts produced no reliable improvement. A replication using a 24-item true/false test of declarative knowledge instead of a skill test (*N* = 32) found no effect of either kind of elaboration (proportions correct between .61 and .68 across the four conditions). The method and results sections of the two main experiments were not read for this review; these findings are taken from the paper's abstract, introduction and later discussion.

The distinction is between knowing *that* and knowing *how*. Extra words that show how to carry out a procedure helped a procedural skill; extra words added to facts did not help memory for those facts.

Reder et al. (1986) also summarised the earlier record. They described Bradshaw and Anderson (1982) as having tried to construct elaborations that would aid recall of whole sentences and, for a fixed study time, achieving at best equivalent performance between elaborated and unelaborated conditions; other descriptions of that study suggest that related elaborations produced the best recall, and the original was not available to resolve the difference. They also reported that Mandl and colleagues had found elaborated texts helpful only for highly knowledgeable readers (Mandl et al., 1984, as cited in Reder et al., 1986). Both characterisations are secondary.

#### 2.3.5 Context first

A short element of a text can be worth far more than its length. In a set of experiments read in full, Bransford and Johnson (1972) presented deliberately vague passages with or without a context that made them interpretable. In Experiment I (50 high-school students), the "balloon" passage was rated 6.10 for comprehension on a seven-point scale, with a mean recall of 8.00 of 14 idea units, when its context was given before it; with no context, the figures were 2.30 and 3.60, and hearing the passage twice without context gave 3.60 and 3.80. Context given after the passage gave 3.30 and 3.60. In Experiment II (*N* = 52), a passage about washing clothes was recalled at a mean of 5.83 of 18 idea units when a single orienting topic sentence preceded it, against 2.82 with no topic and 2.65 when the topic followed the passage. Experiments III and IV, with a longer passage and with sentences about kites, showed the same pattern.

One sentence, placed first, roughly doubled recall; the same sentence placed after the passage did not help, and simple repetition did not help either. For the research question, the implication is that an orienting statement can be the most valuable part of a text per word, and that removing it to save words would remove the frame that makes the remaining words interpretable. The passages were short and constructed to be ambiguous, recall was tested within minutes, and the groups were small (for example, 17–18 per condition in Experiment II).

#### 2.3.6 Coherence and the reverse effect for knowledgeable readers

Several studies show that adding words to make a text more explicit can improve comprehension, which is the opposite of a simple brevity prediction. Britton and Gülgöz (1991) used Kintsch's model to locate the points in a 1,000-word expository text where readers had to make an inference, and revised the text to make each of those links explicit. In two experiments, with 170 undergraduates and 125 Air Force recruits, free recall of the revised text was substantially higher than of the original, and the knowledge structures of recruits who read the revision correlated above .5 with those of the author and experts, against about .1 for the original. Making implicit links explicit generally adds words.

McNamara, Kintsch, Songer and Kintsch (1996) showed that the benefit of such additions depends on the reader. Junior-high students read biology texts. In Experiment 1, globally coherent and more explanatory texts were advantageous. In Experiment 2, which varied local and global coherence independently, readers with little knowledge of the domain benefited from a coherent text, while readers with more knowledge benefited from a minimally coherent text. The advantage for knowledgeable readers appeared on situation-model measures (inference, problem solving and sorting), not on free recall or text-based questions. The authors interpreted this as a consequence of the active processing that a less explicit text demands of a reader able to supply the missing links. Both studies were read at abstract level, and sample sizes for McNamara et al. were not available.

Kintsch and Yarbrough (1982) found that readers comprehended essays in good rhetorical form with explicit structural cues better than essays in poor form without cues, with differences depending on whether the test assessed global or local comprehension. Structural signals, like orienting context, may be among the words that a shortened text most needs to keep.

These studies bear on the research question less as evidence about length than as evidence about which words carry meaning. A connective or an explicit causal statement can be the only carrier of a proposition the reader needs, and for readers without domain knowledge its removal is a loss of meaning. For knowledgeable readers, the same removal may deepen processing. The "good" text in these studies was usually the longer one.

#### 2.3.7 Generation, depth and desirable difficulty

A further body of evidence suggests that effortful processing improves memory, which raises the possibility that a text made too easy is remembered less well. Craik and Tulving (1975), in ten experiments with word lists, found that semantic encoding produced better recall and recognition than encoding of case or rhyme, and that a longer but shallow task produced lower recognition than a brief semantic one; retention depended on the qualitative nature of the encoding, not its duration. Slamecka and Graf (1978) found in five experiments that words participants generated were remembered better than the same words read, across recognition and recall tests, encoding rules and presentation conditions. Both studies used words, not prose.

The term *desirable difficulties* is attributed to Bjork (1994). In a later statement of the idea, Bjork and Bjork (2023) list varying the conditions of practice, interleaving, spacing, and testing rather than re-presentation as desirable difficulties, and state that many difficulties are undesirable; difficulties are desirable only when they trigger encoding and retrieval processes that the learner can complete, and become undesirable when the learner lacks the knowledge or skill to respond to them. Making the text itself harder to read is not among the difficulties they list.

The most direct test of whether harder text aids memory concerns typography rather than length. In a conference report of the study later published as Diemand-Yauman, Oppenheimer and Vaughan (2011), 28 participants who learned features of fictional species from material in hard-to-read fonts recalled 86.5% correctly after a 15-minute distractor, against 72.8% for an easy font, *t*(26) = 2.3, *p* < .05; in a classroom study with 222 high-school students, materials in disfluent fonts were associated with higher scores (Oppenheimer et al., 2010). The authors cautioned that disfluency must at some level impair functioning. The benefit has not proved robust. Meyer et al. (2015) pooled the original disfluent-font reasoning experiment with 16 replications and found no effect on solution rates and no evidence of a benefit under any condition, with slightly longer response times. That paper concerns reasoning rather than memory for text. For learning from text, a reanalysis of the meta-analysis of disfluency effects by Xie et al. (2018) described the pooled effect on recall as almost null and reported a pooled transfer effect of +0.026, which appeared robust to its checks; the reanalysts remained more sceptical about the recall result because of coding errors in the original meta-analysis (Weissgerber et al., 2021).

Two further sources are sometimes cited in this context and need to be placed correctly. Dunlosky, Rawson, Marsh, Nathan and Willingham (2013) rated summarisation as a study technique of low utility, along with rereading and highlighting, and rated distributed practice and practice testing as high utility. Their rating concerns learners *writing* summaries, not reading them, so it is not evidence against shorter text. Their high rating for distributed practice is consistent with Reder and Anderson's (1982) finding that spacing contributes to the summary advantage. Hidi and Anderson (1986), reviewing the production of summaries, argued that good condensation depends on judging importance well, which is difficult.

The effortful-processing literature therefore offers a principled reason to expect that some difficulty can aid memory, and specific evidence that readers who generate information remember it better. It does not show that verbose text is remembered better than concise text, and its proponents exclude difficulties that the reader cannot resolve. Whether a shorter text that leaves more to the reader's inference produces generation-like benefits, or the comprehension failures seen with low-knowledge readers in Section 2.3.6, is an open question that probably depends on the reader.

### 2.4 Readability, plain language and consent

#### 2.4.1 Readability formulas

The best-known operationalisation of "shorter is easier" is the readability formula. Flesch (1948) is widely credited with the Reading Ease formula, which scores text from average sentence length in words and average word length in syllables. The paper was available to this review only as a record, so no coefficients or validation figures are attributed to it here. Formulas of this kind score surface length; they do not measure meaning, and they cannot distinguish a short text that keeps its content from one that has lost it.

Recent work has tested formula scores against human judgments. Crossley, Skalicky, Dascalu, McNamara and Kyle (2017) collected crowd-sourced judgments of comprehension and reading speed from adult readers and modelled them using linguistic features extracted with natural-language-processing tools; the abstract reports that traditional readability formulas were less predictive than models of text comprehension, processing and familiarity. Crossley, Skalicky and Dascalu (2019) extended the approach to science, technology and history texts and report that the new models significantly outperformed classic formulas. Neither abstract gives the effect sizes, and both studies predict judged ease and speed rather than retention. Their relevance here is that counts of length per sentence and per word are a weak proxy for how easy a text is to understand; cohesion and word familiarity carry information the counts miss.

#### 2.4.2 Plain-language rewriting

Plain-language rewriting of legal and official documents usually shortens text, although it also changes vocabulary, syntax and organisation. The most widely cited practitioner compilation is Kimble (1996–1997), read in full, which summarises 25 studies and reports. Among them: in a survey of judges and lawyers in four US states (1,462 returns), plain-language versions of paragraphs were preferred by margins of 80% to 86%; in a government agency's test of one letter to veterans, the share of readers who failed to understand it fell from 56% to 11% after rewriting, and reading time fell from eight minutes to six; in Kimble's own test of a redrafted bill, 43 law students and 24 staff answered about 19% more accurately and were about 7% faster; and 262 naval officers read a rewritten "high-impact" memo in 17% less time. The compilation was written as advocacy, most of its items are unreviewed reports, case studies or preference surveys, and "plain language" in these reports means clarity rather than shortness alone, so the gains cannot be attributed to word count.

A controlled test with a clearer design is Masson and Waldron (1994), who redrafted standard contracts in stages: first removing archaic and redundant terms, then simplifying words and sentence structure, then defining legal terms. Naive readers were tested by paraphrase and by answering questions. Simplifying wording and sentence structure reliably improved comprehension, but absolute comprehension remained very low, and readers' errors suggested that legal concepts conflicted with their prior knowledge and beliefs. This is a direct illustration of both sides of the research question: removing redundancy and simplifying helped, but there was a ceiling set by the difficulty of the concepts, which no reduction in wording removed. Sample and effect sizes were not available at abstract level.

#### 2.4.3 Consent-form trials

Research consent forms provide the most systematic trial evidence on document length. Flory and Emanuel (2004) reviewed 30 studies describing 42 trials of interventions to improve participants' understanding. Of 15 trials of enhanced consent forms, 6 showed significant improvement in understanding, and 5 of those 6 were judged of limited quality. Multimedia interventions succeeded in 3 of 12 trials and extended discussion in 3 of 5; test-and-feedback interventions succeeded in all 5, possibly through rote memorisation. The authors concluded that one-to-one discussion appeared to be the most effective available method. On this evidence, changing the document alone was an unreliable route to better understanding.

A later systematic review reached a more favourable estimate. Nishimura et al. (2013), read in full, screened 1,523 articles and included 39 randomized controlled trials covering 54 interventions, of which 22 were meta-analysed. The pooled standardized mean difference for enhanced consent forms was 1.73 (95% CI 0.99–2.47). For extended discussion, the abstract reports 0.53 (0.21–0.84), while the Results section reports 1.03 (0.79–1.26); the paper is inconsistent and both figures are reported here. Multimedia interventions gave 0.30 (−0.23 to 0.84), not significant. No category of intervention reduced satisfaction or enrolment. The authors' discussion states that the evidence so far suggests shorter forms are no worse than longer ones, and calls for trials comparing short with long forms. "Enhanced" forms in these trials bundled readability, layout, graphics and length, and heterogeneity was high, so the pooled effect cannot be attributed to length.

The trial that most nearly isolates length is Enama et al. (2012). In two Phase I vaccine trials, 111 participants were randomized to a standard or a concise consent form approved by the same ethics board; the concise forms averaged 63% fewer words. Readers of the concise forms scored as well as readers of the standard forms on two comprehension measures (7 against 7, *p* = .79; 20 against 21, *p* = .13), tended to feel better informed, and in both groups judged the length and detail appropriate. Comprehension was equivalent, not better; the sample was small; the consent process included discussion with trained staff; and the abstract does not specify what the two scores measured.

#### 2.4.4 Mandatory text that is not read

The privacy-policy and terms-of-service studies described in Section 1.2.2 add a behavioural dimension (McDonald & Cranor, 2008; Obar & Oeldorf-Hirsch, 2020). They show that long mandatory text is often not read, and that in one experiment information overload negatively predicted reading (Obar & Oeldorf-Hirsch, 2020). They do not show that shortening would lead people to read, because neither study manipulated length. Their relevance is to a different cost of verbosity from the comprehension costs reviewed elsewhere in this chapter: for some kinds of text, the added words of a long document reach very few readers.

In sum, the applied evidence is broadly consistent with the laboratory evidence, with limits. Removing redundancy and simplifying wording improved comprehension of legal text but left it low (Masson & Waldron, 1994); enhanced consent forms improved understanding on average (Nishimura et al., 2013) but document changes alone were unreliable in an earlier review (Flory & Emanuel, 2004); and where length was isolated, a reduction of nearly two-thirds left comprehension unchanged (Enama et al., 2012).

### 2.5 Efficiency in language

#### 2.5.1 Least effort and word length

The idea that language balances effort against communicative success is old. Zipf (1949) is the origin of the principle of least effort and of the widely documented observation that frequent words tend to be short; the book was available to this review only as a record. Piantadosi, Tily and Gibson (2011), read in full, revised the frequency account. Using web-scale n-gram data for 11 languages, they found that a word's average information content in context, that is, how unpredictable it is given the preceding words, predicted its length better than its frequency did. This held in all 11 languages with two-word contexts, in 10 of 11 with three-word contexts, and in 7 of 11 with four-word contexts. In an English replication on the British National Corpus, the correlation of length with frequency was 0.121, against 0.161 and 0.168 for information content with two- and three-word contexts, and frequency's partial correlation, controlling for information content, was −0.009. The correlations are modest and length was mainly measured in letters.

Gibson et al. (2019) reviewed work applying probability and information theory to language from the lexicon to syntax and concluded that a pervasive pressure for efficiency shapes the forms of natural language. On this view, the tendency to express predictable content briefly is a property of language itself, and a shortened text that removes material the context already supplies follows the same principle.

#### 2.5.2 Saying enough: Quantity and relevance

Two pragmatic accounts state the principle normatively. Grice's (1975) maxim of Quantity, as widely reported, asks speakers to make their contribution as informative as the exchange requires and no more informative than that. It cuts in both directions: it is violated by saying too little as well as by saying too much. Relevance theory proposes that the relevance of an utterance increases with the cognitive effects it produces and decreases with the processing effort it requires (Sperber & Wilson, 1986). Both sources were available to this review only as records, and are cited for these widely documented formulations, not for specific arguments. Neither is an empirical claim about comprehension or memory; they provide the frame within which the empirical findings are interpreted. Under relevance theory, a word that adds effort without adding effect lowers relevance; under Quantity, a word that the exchange requires cannot be removed without violating the maxim.

#### 2.5.3 Uniform information density

The most direct evidence that brevity has a limit within this framework comes from speech production. Jaeger (2010) analysed 6,716 complement clauses produced by 346 speakers in a corpus of telephone conversations. The optional complementizer *that* ("I think *that* she left") appeared in 17.5% of them. The higher the information density at the onset of the clause, the more likely speakers were to include *that* (β = 0.47, *z* = 16.9, *p* < .0001). This was the strongest predictor and held after controls for competing accounts. The finding supports the hypothesis of uniform information density: speakers spread information evenly, adding optional, redundant words where information would otherwise arrive too densely.

The relevance to shortened text is that a word carrying no proposition may still serve a function: it lowers the information density at a point where density would otherwise peak. Removing every optional word could create such peaks. Jaeger's data concern production of one English construction, not comprehension or memory, so the comprehension cost of density peaks is an inference rather than a finding of that study.

#### 2.5.4 Fluency and its side effects

Shorter, plainer text is generally easier to process, and ease of processing affects judgment as well as comprehension. Alter and Oppenheimer (2009) reviewed the many ways processing fluency has been manipulated and concluded that fluency reliably influences judgments across a broad range of dimensions and acts as a pervasive metacognitive cue. Reber and Schwarz (1999) showed statements such as "Osorno is in Chile" in colours that were easy or hard to read against a white background; moderately visible statements were judged true at chance level, while highly visible statements were judged true significantly more often than chance. Reber, Schwarz and Winkielman (2004) argued that aesthetic pleasure increases with the ease of processing.

These findings imply a risk for shortened text that is distinct from loss of comprehension. If easier text is judged more credible and more pleasing regardless of its accuracy, a short, fluent rewrite that has introduced an error might be believed more readily than a long, accurate original. The manipulations in these studies were of legibility rather than word count, so the extension to shorter wording is an inference. Section 2.6 shows that such errors are a documented property of automatic shortening, which makes this inference relevant to the corpus analysed in later chapters.

### 2.6 Automatic shortening and faithfulness

The research reviewed so far mostly concerns texts shortened by human authors or experimenters, who could be expected to keep the meaning they intended to keep. When shortening is done by a machine, whether the meaning has been kept becomes a separate empirical question. This section reviews how automatic shortening has been done, how meaning retention has been measured, how often automatic systems fail to preserve meaning, and what is known about readers' comprehension of automatically simplified text.

#### 2.6.1 Compression and simplification

Early work treated shortening as deletion. Knight and Marcu (2002) set out a probabilistic approach to sentence compression; the numbers that follow are from the conference precursor (Knight & Marcu, 2000), read in full. Two models were trained on 1,067 pairs of long and short sentences, and four judges rated outputs for grammaticality and for retention of the most important words. On 32 test sentences averaging 21 words, output length as a percentage of input was 63.70% for the baseline, 70.37% for a noisy-channel model, 57.19% for a decision-based model and 53.33% for human compressions. Both models outperformed the baseline (*p* < .01). An example output from the more aggressive decision-based model was grammatical but, in the authors' words, its semantics were negatively affected; the more conservative model kept more of the meaning. The human compressions were the shortest. The test set was very small, but the pattern anticipates a recurrent finding: at a given length, people kept the important content better than the machines did, and the machine that cut more lost more meaning.

Text simplification is defined in a widely cited survey as reducing the linguistic complexity of a text while retaining its original information and meaning (Siddharthan, 2014). The same survey identifies broader operations, including elaborative modification, which adds redundancy and explicitness to emphasise key points, and summarisation, which omits peripheral information, and states that there is substantial evidence that manual simplification is an effective intervention for many readers while automatic simplification is a young field. The survey was read at abstract level.

The data on which simplification systems are trained and judged are themselves imperfect. Xu, Callison-Burch and Napoles (2015) inspected a widely used corpus of aligned standard and simplified encyclopedia sentences and found that about half of the pairs were not simplifications: 17% were not aligned and 33% were not simpler. They proposed a corpus of news articles rewritten by professional editors at several reading levels. The implication for evaluation is that a "simplified" reference version may be neither simpler nor equivalent in content.

#### 2.6.2 Measuring meaning retention

The standard automatic measures of summary quality compare a system's output with human-written references. ROUGE counts overlapping n-grams, longest common subsequences and skip-bigrams, and was validated by its correlation with human judgments of content coverage for mostly extractive systems in shared evaluation tasks of 2001–2003, where several variants correlated above 0.70 in some settings (Lin, 2004). It measures resemblance to references, not whether the output is entailed by the source.

Xu, Napoles, Pavlick, Chen and Callison-Burch (2016) showed that overlap metrics can reward doing nothing. When a simplification system was tuned toward BLEU with eight references, its output was identical to its input and scored a near-perfect 99.05. They introduced SARI, which scores the words a system adds, keeps and deletes against both the input and the references, and report that SARI had the highest correlation with human judgments of simplicity while BLEU correlated more highly with grammaticality and meaning preservation. No single metric captured both simplicity and retained meaning; the two have to be measured separately. The exact correlation coefficients were read from a text extraction with a broken table layout and are not reported here.

An alternative that measures meaning directly is the pyramid method (Nenkova & Passonneau, 2004), which identifies *summary content units*, units of meaning no larger than a clause, across several human summaries, and weights each by how many of those summaries express it. The method takes as its premise that no single best summary exists, and scores a new summary by the weighted content units it contains. It is labour-intensive. Its relevance here is that it operationalises meaning retention as propositions kept rather than words matched, which is the level of representation that Section 2.1 identified as durable in memory.

Automatic checks of consistency with the source have developed from this concern. Kryscinski, McCann, Xiong and Socher (2020) trained a classifier on rule-transformed source sentences to predict whether each summary sentence is consistent with its source and to highlight supporting and inconsistent spans. In a human study, the highlighted spans made annotators 21% faster and increased their agreement (Fleiss' kappa) by 38%. Laban, Schnabel, Bennett and Hearst (2022) showed that natural language inference models, previously judged weak at detecting inconsistency, perform better when applied sentence by sentence and aggregated; their best method reached 74.4% balanced accuracy across six datasets, about 5 points above prior work. A balanced accuracy of that level still means roughly one judgment in four is wrong.

#### 2.6.3 How often automatic shortening is unfaithful

Ji et al. (2023) define *faithfulness* as staying consistent with and truthful to the provided source, and distinguish *intrinsic* hallucination, which contradicts the source, from *extrinsic* hallucination, which cannot be verified from it and is not necessarily false. Omission of source content is a separate failure.

The rates reported for pre-instruction-tuned systems are high. Maynez, Narayan, Bohnet and McDonald (2020), read in full, had three trained annotators judge 500 news articles each paired with five single-sentence summaries (2,500 pairs). The proportion of summaries containing at least one hallucinated span was 73.1% to 79.3% for four neural systems and 76.9% for the human-written reference summaries of the dataset; only 20.7% to 26.9% of system summaries were fully faithful. Intrinsic hallucination, misrepresenting the article's own information, occurred in 16.9% to 19.9% of system summaries against 7.4% of references. Correlations with human faithfulness judgments were weak for ROUGE-1, ROUGE-2 and ROUGE-L (Spearman's 0.197, 0.162 and 0.162) and for BERTScore (0.190), and moderate for a textual entailment measure (0.431). The very high rates partly reflect the dataset, whose reference summaries are themselves often unfaithful. Other studies are reported as finding factual inconsistencies in up to 30% of abstractive summaries (as cited in Kryscinski et al., 2020) and inconsistent summaries in more than 70% of cases for state-of-the-art pre-trained models (Pagnoni et al., 2021, as cited in Laban et al., 2022); neither figure was checked at source.

There is evidence that the amount of compression is associated with unfaithfulness at the level of systems. Fabbri et al. (2021) benchmarked 23 summarisation models against 12,800 summary-level annotations by crowd and expert raters. At system level, compression ratio correlated −0.4265 (Kendall's tau) with expert consistency ratings, and the proportions of novel bigrams and trigrams correlated −0.5441 and −0.5735: systems that compressed more and introduced more new wording were rated less consistent with the source. The correlation between crowd and expert scores was close to zero. These are correlations across a small number of systems on news text, and they do not show that compression causes inconsistency within any one text.

A study of simplification in a high-stakes domain shows the trade-off directly. Devaraj, Marshall, Wallace and Li (2021) trained a model to produce plain-language versions of medical review abstracts, with a penalty against technical vocabulary. On the authors' manual examination of 40 outputs, the generated texts were all significantly shorter than both the abstracts and the human plain-language summaries. Higher penalty weights produced shorter, more readable summaries at the expense of completeness and increased the likelihood of hallucination; the authors concluded that there is a trade-off between completeness and conciseness. Invented evidence dates were the most common error. The examination was by the authors, not blinded, and the model predates current language models.

#### 2.6.4 Instruction-tuned language models

Results for instruction-tuned large language models are markedly different. Goyal, Li and Durrett (2022) found that annotators chose zero-shot summaries from an instruction-tuned model as best for 58% and 57% of articles in two news datasets, at least 20 points ahead of the next system; annotators often cited misleading or incorrect information as their reason for rejecting a fine-tuned system's summaries. Agreement was low (the choice was unanimous for fewer than 30% of articles), and the authors report that existing automatic metrics could not reliably evaluate the new summaries. The paper is a preprint.

Zhang et al. (2024) evaluated ten language models with human judges and found that instruction tuning, not model size, drove zero-shot summarisation quality. The best instruction-tuned model scored 0.99 and 0.97 on binary faithfulness judgments for two news datasets, against 0.84 and 0.37 for the datasets' reference summaries. When freelance writers re-summarised 100 articles, annotators preferred the writers' and the model's summaries about equally (mean lengths 53.2 and 52.0 words), but individual preferences varied widely (Krippendorff's α = 0.07). Faithfulness was a binary judgment of short news summaries, and readers' comprehension was not tested.

These results suggest that the high hallucination rates of earlier systems are not a fixed property of automatic shortening. They do not establish that current models preserve meaning in other genres, at other compression levels, or line by line in long texts, and they measure judged faithfulness and preference rather than comprehension.

#### 2.6.5 Readers of automatically simplified text

Few studies test readers of automatically shortened or simplified text. The largest available is Guidroz et al. (2025), a preprint by the developers of the system studied. A language model was tuned by automated prompt refinement against a score that combined readability with penalties for completeness and entailment errors. In a randomized study, 4,563 participants answered 49,582 multiple-choice questions on 31 texts from six domains after reading either the original or the simplified version. Accuracy rose by 3.9 percentage points (44.3% to 48.2%; 95% CI 1.6–6.3), with the largest gain for biomedical texts (14.6 points) and smaller gains for finance (5.5), aerospace and computer science (3.8) and law (3.5). When participants could not look back at the text, accuracy fell by up to about 9% in both conditions, but the gain of roughly four points persisted. Perceived ease rose by 0.33 on a five-point scale. The authors acknowledge that the simplification may have introduced inaccuracies or ambiguities, and some texts showed lower accuracy after simplification that they could not attribute to noise or distortion. No length change was reported in the sections read, so the study does not isolate brevity. Base accuracy was low, and the authors note that the questions may have been too easy.

At the word level, Rello et al. (2013) used eye tracking with 46 Spanish readers, 23 with dyslexia and 23 without, to compare texts in which words were replaced by shorter or longer and more or less frequent synonyms. For readers with dyslexia, more frequent words led to significantly faster reading and shorter words to better comprehension; readers without dyslexia showed no significant effects. The substitutions were made by the experimenters and concerned word length rather than text length, but the result bounds the claim in a useful way: a benefit of shorter wording appeared for one group of readers and not for fluent readers.

#### 2.6.6 Implications

Automatic shortening has a documented history of adding and distorting content, which overlap metrics track poorly (Maynez et al., 2020; Xu et al., 2016); more compression has been associated with lower consistency across systems (Fabbri et al., 2021); and instruction-tuned models have been judged highly faithful on news (Zhang et al., 2024). For the corpus analysed in this thesis, the size of the reduction therefore says nothing about whether meaning was preserved, and a separate check of meaning, by content units or entailment, would be required before any claim about readers could be made.

### 2.7 Narrative, style, emotion and screen reading

Most of the evidence above concerns expository text read for learning. Narrative dialogue read on screen differs in purpose, in what readers value, and in the conditions of reading. This section reviews what the literature says about each difference.

#### 2.7.1 Transportation and inference in narrative

Green and Brock (2000) defined *transportation* as absorption into a story, comprising imagery, affect and focused attention, and developed a scale to measure it. Across four experiments (*N* = 97, 69, 274 and 258), greater transportation was associated with more story-consistent beliefs and more favourable evaluations of protagonists, and highly transported readers found fewer "false notes" in the story; when transportation was reduced by processing instructions, story-consistent beliefs fell. A meta-analysis of 132 effect sizes from 76 articles supported transportation as a mediator of narrative effects (van Laer et al., 2014); its pooled estimates were not available at the level of reading achieved here. Neither source manipulated text length, so neither shows that shorter text reduces transportation. They identify a property of narrative reading that a shortened text might affect and that could be measured.

On inference, Graesser, Singer and Trabasso (1994) proposed that readers of narrative build a situation model through a "search after meaning", generating inferences that explain why actions, events and states are mentioned and that maintain local and global coherence, guided by the reader's goals. If readers supply such inferences, a line that only restates what they would infer may be removable; a line that is the only source of a causal or motivational link is not, because its removal would break global coherence. This is a theoretical claim, not a test of shortening.

#### 2.7.2 Genre, style and foregrounding

Reading mode affects what is retained. Zwaan (1994) gave readers the same texts framed either as literary stories or as news stories. The literary framing produced longer reading times, better memory for surface information and poorer memory for situational information than the news framing. Readers allocate processing according to the genre they expect, which implies that a plain, news-like presentation might shift readers toward situation-model processing at the expense of attention to wording. Only the framing was manipulated, not the text.

Miall and Kuiken (1994), read in full, provide the most direct evidence that stylistic features carry their own effects. In four studies, students (60, 60, 48 and 30) read short literary stories segment by segment on screen (77–86 segments per story). Foregrounding, meaning phonetic, grammatical and semantic deviation from ordinary usage, correlated with reading time (*r* = .394, .338, .267 and .281 across the four studies), with ratings of strikingness (*r* = .220, .362, .452 and .300) and with affect ratings (*r* = .229, .334, .289 and .278). The relationships largely held after controlling for segment position, syllable count and stress. Readers with less literary training rated strikingness and affect lower but showed the same reading-time and foregrounding effects, which the authors interpreted as indicating a response independent of literary competence. The data are correlational, from natural variation within stories. They indicate that stylistically marked passages slow reading and evoke feeling; rewriting such passages into plain wording would remove a correlate of affect, which is a cost that measures of propositional content would not detect.

The broader claim that literary style improves social cognition is less secure. Kidd and Castano (2013) reported five experiments in which reading literary fiction temporarily improved theory of mind compared with nonfiction, popular fiction or no reading. Panero et al. (2016) randomly assigned 792 participants across three independent groups to the same kinds of condition and found no advantage for literary fiction on the Reading the Mind in the Eyes Test, while lifetime exposure to fiction predicted scores in every condition. A meta-analysis of 53 effect sizes from 14 studies found a small positive effect of fiction compared with nonfiction or no reading (*g* = .15–.16) without evidence of publication bias (Dodell-Feder & Tamir, 2018); that contrast concerns fiction against nonfiction, not literary against plain style. Mar and Oatley (2008) argued that fiction already functions as a simulation of social experience through abstraction, simplification and compression, and Mar (2011) reported meta-analytic overlap between the brain networks engaged by story comprehension and by reasoning about other minds. These sources suggest that dialogue carrying characters' intentions does social-cognitive work, without showing that a shorter rendering does less of it.

#### 2.7.3 Emotion and memory

Emotional wording is remembered differently. Kensinger and Corkin (2003) found in a series of experiments that negative words were more often "remembered" (rather than merely "known") than neutral words and were recalled with more detail, and that both valence and arousal increased vividness, with a larger effect for arousal. Kensinger (2009) reviewed evidence that emotion enhances memory selectively, for central rather than all aspects of an experience. McGaugh (2004) reviewed animal and human evidence that arousal at encoding strengthens consolidation through the amygdala, with amygdala activation at encoding correlating highly with later recall in human imaging. The first two studies used single words or reviewed mixed materials, and none concerns wording in connected text. Together they suggest a hypothesis relevant to shortening: if a rewrite keeps a line's proposition but replaces emotionally charged words with neutral paraphrase, memory for that line may weaken even though its content is preserved.

#### 2.7.4 Skimming and screen reading

Readers already compress text for themselves when time is short. Duggan and Payne (2009) gave readers time to read only half of each of several expository texts. Skimming improved memory for important ideas compared with reading half the text, but not memory for less important details or for inferences; in a second experiment, skimming had no advantage over reading the first or second half of every paragraph. Eye tracking showed attention weighted toward the start of paragraphs, pages and documents. Further analysis of the same data indicated that skimmers directed attention to the most important information and that readers continued reading until the rate of information gain fell below a threshold, then moved on (Duggan & Payne, 2011). A practitioner report describes a comparable scanning pattern in web reading when text is unformatted and readers are not committed to reading every word, but reports no statistics (Pernice, 2017). Skimming, on this evidence, preserves gist and sacrifices detail and inference. A text shortened in advance may be thought of as doing deliberately what skimmers do unevenly; whether it avoids the loss of inference that skimming shows is not known.

Reading on screen carries a small comprehension cost for some texts. A meta-analysis of studies from 2000 to 2017, with 171,055 participants in 54 designs, found that paper outperformed screens (*g* = −0.21), more so under time constraints than in self-paced reading, for informational or mixed texts but not in studies using only narrative texts (Delgado et al., 2018). A separate meta-analysis of randomized studies from 2008 to 2018 found a similar overall cost (*g* = −.25) that may be limited to expository texts (*g* = −.32) rather than narrative (*g* = −.04), no reliable difference in reading time, and better calibration of judged comprehension on paper (*g* = .20) (Clinton, 2019). Ackerman and Goldsmith (2011) found no difference between media when study time was fixed but worse performance on screen when it was self-regulated, and attributed this to less accurate prediction of performance and more erratic regulation of study time on screen. For a long narrative of about an hour's reading, most comprehension measures did not differ between print and an e-reader, but print readers performed better on chronology (Mangen et al., 2019). On current evidence, then, screen reading of narrative does not carry a general comprehension cost, while self-regulated reading on screen may be prone to overconfidence and early stopping.

#### 2.7.5 Subtitles and text in games

Timed on-screen text provides evidence on reduced text in particular. Szarkowska and Gerber-Morón (2018), read in full, showed 74 viewers clips subtitled at 12, 16 and 20 characters per second. Comprehension did not differ by speed (Experiment 1, *F*(2, 140) = 0.114, *p* = .892; Experiment 2, *F*(1, 66) = .012, *p* = .913). Slow subtitles were reread far more often. When viewers understood the soundtrack, more of them preferred faster subtitles with unreduced text, and slow subtitles caused more frustration and less enjoyment for some groups; when the soundtrack was in a language they did not understand, most preferred slower subtitles with edited-down text. Kruger and Steyn (2014) found that the degree to which viewers read subtitles of academic lectures correlated positively with comprehension, and argued that attention divided between redundant sources leads to partial processing of the subtitles.

Two eye-tracking studies concern text in games directly. Lan, Liao, Kruger and Richardson (2025) had 64 participants play a purpose-built herding game in which instructions arrived every five seconds as text, audio or both. Players skipped about 73–87% of subtitles, with no significant effect of modality or relevance, and skipped action-related words 84–92% of the time; game performance did not differ by modality. Lan, Kruger and Richardson (2026) had 98 participants play the opening chapter of a commercial narrative game with English subtitles, 56 with an English soundtrack and 42 with an unintelligible soundtrack. When the audio could not be understood, players fixated subtitles more, dwelt on them longer and regressed more, and skipped fewer words (estimate −0.30, *p* < .001); the reduction in skipping whole subtitles was not significant (odds ratio = 0.730, *p* = .057). Word skipping was about 64–69%, compared with about 30% typical in ordinary sentence reading. The comprehension and enjoyment results of that study were not in the portion read.

These studies indicate that a large share of the words in game text are not fixated, especially when the text duplicates a voice track, and that reading effort increases when the text is the only channel. They do not show what players understood or remembered of the text they read, and the subtitle studies suggest that viewers who can hear the original may dislike text that diverges from it.

### 2.8 Synthesis

#### 2.8.1 Conditions

Table 2.1 sets out the conditions identified in this review under which fewer words were found to help, to make no measurable difference, or to hurt comprehension or memory, together with the conditions where the evidence points in more than one direction. Level codes: **F**, full text read; **A**, abstract or publisher page read; **R**, record located (cited for widely documented content only); **S**, figures known only from a secondary report.

*Table 2.1. Conditions under which fewer words help, are neutral, or hurt.*

| Condition | Direction | Evidence (level) |
|---|---|---|
| Summary keeping the main points, tested on those main points, immediate to one week | Helps | Reder & Anderson, 1980 (F); Newsom & Gaite, 1971 (A) |
| Same, tested at six to twelve months | Neutral (no significant difference, near floor) | Reder & Anderson, 1980, Exp. 7 (F) |
| Removing embellishments of main points, even with study time equated | Helps (main points) | Reder & Anderson, 1982 (F) |
| Removing interesting but irrelevant material from short, system-paced lessons | Helps | Mayer et al., 2001 (A); Mayer & Moreno, 2003 (F, own studies summarised); Garner et al., 1989 (A) |
| Same, pooled across studies | Helps on average, inconsistently | Rey, 2012 (S); Sundararajan & Adesope, 2020 (A, S) |
| Seductive detail controlled for length and reading level | Neutral overall; varies with learning objectives | Tislar & Steelman, 2021 (F) |
| Extra interesting text in procedural training or transfer tasks | Hurts (removal lost a benefit) | Towler et al., 2008 (A); Wang et al., 2021 (A) |
| Consent form with substantially fewer words, with staff discussion | Neutral | Enama et al., 2012 (A) |
| Removing redundancy and simplifying legal wording | Helps, with a low ceiling set by concepts | Masson & Waldron, 1994 (A); Kimble, 1996–1997 (F, practitioner reports) |
| Enhanced (often shorter) consent forms | Helps on average; unreliable in earlier review | Nishimura et al., 2013 (F); Flory & Emanuel, 2004 (A) |
| Explanations that novices need but experts do not | Removal hurts novices, helps experts | Kalyuga et al., 2003 (A); Oksa et al., 2010 (A) |
| Explicit causal and connective links | Removal hurts low-knowledge readers; may help high-knowledge readers on situation-model measures | Britton & Gülgöz, 1991 (A); McNamara et al., 1996 (A) |
| Orienting context or topic placed first | Removal hurts | Bransford & Johnson, 1972 (F) |
| Structural cues and signals | Removal likely hurts global comprehension | Kintsch & Yarbrough, 1982 (A) |
| Elaborations showing how to perform a procedure | Removal hurts skill | Reder et al., 1986 (F, partly) |
| Short redundant labels beside the relevant content | Removal lost a retention benefit | Mayer & Johnson, 2008 (A); Adesope & Nesbit, 2012 (A) |
| Optional words at points of high information density | Removal predicted to hurt (production evidence only) | Jaeger, 2010 (F, partly) |
| Emotionally charged or stylistically marked wording | Removal predicted to reduce affect and memory vividness (not tested on rewrites) | Kensinger & Corkin, 2003 (A); Miall & Kuiken, 1994 (F); Zwaan, 1994 (A) |
| Aggressive automatic shortening | Hurts faithfulness (completeness, invented content) | Knight & Marcu, 2000 (F); Devaraj et al., 2021 (F); Fabbri et al., 2021 (F); Maynez et al., 2020 (F) |
| Instruction-tuned model rewriting under meaning-preservation rules | Helps comprehension modestly (length not isolated) | Guidroz et al., 2025 (F, preprint); Zhang et al., 2024 (F, faithfulness only) |
| Shorter, more frequent words | Helps readers with dyslexia; neutral for others | Rello et al., 2013 (F) |
| Subtitled or game text duplicating an intelligible voice track | Most words skipped; reduced text may be disliked | Lan et al., 2025, 2026 (F); Szarkowska & Gerber-Morón, 2018 (F) |
| Making text harder to process (disfluency) | No robust benefit of difficulty | Meyer et al., 2015 (A); Weissgerber et al., 2021 (F) |

Read as a whole, the table does not support either "shorter is better" or "longer is safer" as a general rule. It supports a conditional statement: removing material that does not carry the propositions the reader needs, and that the reader does not need to construct the situation model, has been found to help or to make no measurable difference, at least for memory of main points up to a week; removing material that carries orienting context, causal links the reader cannot supply, procedural detail, or, plausibly, affect and style, has been found or is predicted to hurt. When the shortening is automatic, a further condition applies: the shortened text must actually carry the same meaning, which cannot be assumed.

#### 2.8.2 Open questions

The literature leaves the following questions open. Each bears on the corpus analysed in this thesis.

1. **Length isolated from other changes.** Most studies that favour shorter text changed format, structure or vocabulary along with length (Mayer et al., 1996; Nishimura et al., 2013; Reder & Anderson, 1980). The cleanest isolation of length (Enama et al., 2012) found equivalence, not improvement. Whether shortening alone, holding structure and vocabulary constant, improves comprehension is not established.
2. **Long delays.** The longest-delay comparison available (Reder & Anderson, 1980, Experiment 7) found no significant difference at six to twelve months, near floor. Whether a summary advantage persists beyond a week is unknown.
3. **Learner pacing.** The strongest load-based evidence comes from short, system-paced lessons, and critics argue that effects shrink under self-pacing (de Jong, 2010). Whether the benefits of cutting hold when readers control their own pace through long texts has not been tested for continuous prose.
4. **Narrative dialogue.** Almost all comparative evidence concerns expository or instructional text. Whether shortened narrative dialogue preserves transportation, character voice, emotional memory and the inferences that narrative relies on has not been tested.
5. **Reader knowledge in practice.** Expertise reversal and the coherence findings imply that the optimal length depends on what the reader knows (Kalyuga et al., 2003; McNamara et al., 1996). How to set length for a mixed readership, or whether readers should choose, is open.
6. **False memory from compression.** Gist memory accepts plausible inferences (Reyna et al., 2016), fluent text is judged more credible (Reber & Schwarz, 1999), and automatic shortening can introduce unsupported content (Maynez et al., 2020). Whether shortened text increases false memories of things the original did not say has not, to the knowledge of this review, been tested.
7. **Faithfulness at scale.** Instruction-tuned models have been judged highly faithful on short news summaries (Zhang et al., 2024). Whether line-by-line shortening of a long narrative corpus preserves meaning at comparable rates, and how that should be audited (content units, entailment checks or human judgment), is unknown.
8. **Propositions and reading time.** If reading cost follows propositions rather than words, as Kintsch and Keenan (1973) is widely described as showing, the time saved by removing non-propositional words would be smaller than word counts imply. This has not been tested on edited text.

## Chapter 3 — A Formal Model of Brevity and Retained Meaning

Chapter 2 ended with a conditional statement: removing material that carries nothing the reader needs has been found to help or to make no measurable difference, and removing material that carries orienting context, causal links the reader cannot supply, procedural detail or, plausibly, affect, has been found or is predicted to hurt (Section 2.8.1). This chapter makes that statement precise enough to test. It defines the quantities the later chapters use, separates the quantities a corpus can measure from those only readers can supply, and restates the conditions of Table 2.1 as numbered propositions, each tied to the evidence for and against it.

The model is an organising device, not a fitted theory. None of its parameters has been estimated for the corpus in Chapter 5, and several have not been estimated for any text. Its purpose is to make clear which claims about brevity are claims about word counts, which are claims about meaning, and which are claims about readers, because the three are easily confused and only the first is measured in this thesis.

### 3.1 Texts, words and idea units

#### 3.1.1 Text and length

Let a *text* *T* be a finite sequence of word tokens together with any non-verbal tokens it contains, such as formatting or substitution markers. Its *length* |*T*| is the number of word tokens, with non-verbal tokens excluded. In the corpus of Chapter 4, the excluded tokens are the markup tokens described in Section 4.4; they are counted separately because they must survive shortening unchanged and carry no words of their own.

The unit of analysis is a *pair* (*o*, *s*), where *o* is an original text and *s* is a shortened version of it intended to carry the same meaning. In the corpus, *o* and *s* are single lines of dialogue. In the experimental literature they have been whole chapters and their summaries (Reder & Anderson, 1980), passages and reduced passages (Newsom & Gaite, 1971), consent forms (Enama et al., 2012) or single sentences (Knight & Marcu, 2000). The definitions below apply to any of these, but the scale matters for interpretation, because a cut that removes one sentence of a chapter is not comparable with a cut that removes one clause of a line.

#### 3.1.2 Idea units and the three levels

Following the comprehension theories reviewed in Section 2.1, the meaning of a text is represented not by its words but by the propositions it expresses and the situation those propositions describe (Kintsch, 1988; Kintsch & van Dijk, 1978; Zwaan & Radvansky, 1998). Let *P*(*T*) be the set of *idea units* of *T*: the propositions a competent reader would extract from it, each a predicate with its arguments (see Terms). The same notion appears in summary evaluation as the summary content unit, a unit of meaning no larger than a clause (Nenkova & Passonneau, 2004).

Three representational levels are distinguished (Kintsch, 1998):

- the *surface code* *S*(*T*), the exact words and syntax;
- the *textbase* *B*(*T*), which for present purposes is *P*(*T*) together with the links that connect its units; and
- the *situation model* *M*(*T*, *K*), the state of affairs the text describes as integrated with the reader's knowledge *K*.

The situation model is written as a function of *K* because it is not a property of the text alone. Two readers given the same *P*(*T*) may build different situation models, and a reader with more knowledge may build the same situation model from fewer idea units, because knowledge supplies inferences the text leaves out (Kintsch, 1988; Ericsson & Kintsch, 1995). This dependence is the formal source of the reader-knowledge moderation in Proposition 4.

Idea units are not given by the text. Identifying them requires judgment, and studies that score recall in idea units, or summaries in content units, rely on trained annotators and report their agreement (Nenkova & Passonneau, 2004). For that reason every quantity below that depends on *P* is, for the corpus, unmeasured. It can be estimated for a sample by human annotation or approximated by an automatic entailment check, but it cannot be read off word counts (Section 3.2.4).

#### 3.1.3 Functional classes of material

To connect the model with the evidence, the idea units and word spans of an original text are assigned to functional classes. The classes are drawn from the literature reviewed in Chapter 2, and a span may belong to more than one:

- **Core** (*C*): the main points, the propositions a summary would keep. In Reder and Anderson (1980) these were the summary's assertions.
- **Frame** (*F*): orienting context that tells the reader what the rest is about, such as a topic statement placed first (Bransford & Johnson, 1972).
- **Links** (*L*): explicit causal, temporal and connective relations between units, the material whose addition improved recall for readers without domain knowledge (Britton & Gülgöz, 1991; McNamara et al., 1996).
- **Procedural and consequential** (*Q*): material that tells the reader how to do something or what an action will lead to (Reder et al., 1986).
- **Elaboration** (*E*): restatement, embellishment and restated context that adds no new core proposition, the material removed in Reder and Anderson's (1982) unembellished condition.
- **Seductive** (*D*): interesting but inessential material (Garner et al., 1989).
- **Affective and stylistic** (*A*): wording whose contribution is feeling, voice or foregrounding rather than proposition (Kensinger & Corkin, 2003; Miall & Kuiken, 1994).
- **Density buffers** (*U*): words that carry no proposition but spread information more evenly, such as an optional complementizer (Jaeger, 2010).

The classes *E* and *D* are the candidates that the brevity literature most often supports removing. The classes *F*, *L*, *Q*, *A* and *U* are those whose removal Table 2.1 identifies as harmful or predicted to be harmful. The core class *C* is by definition what a meaning-preserving shortening must keep. The rules that governed the corpus (Section 4.4) can be read as an instruction to remove *E* and *D* first and to keep *C* and *Q*; Section 6.2 examines how closely the rules map onto these classes.

### 3.2 Measures of length and meaning

#### 3.2.1 Kept ratio and compression ratio

For a pair (*o*, *s*), the *kept ratio* is

> *k* = |*s*| / |*o*|,
>
the proportion of the original's words that the shortened version contains. A kept ratio of 0.25 means that a quarter of the word count remains. The *compression ratio* is used in the literature in both directions (see Terms). In this thesis, when an inverse figure is needed, it is written explicitly as the input-to-output ratio |*o*| / |*s*| = 1/*k*, so that a kept ratio of 0.25 corresponds to an input-to-output compression of 4:1. When the literature reports output length as a percentage of input, as Knight and Marcu (2000) do, that percentage is a kept ratio multiplied by 100.

#### 3.2.2 Two aggregate measures that differ

For a corpus of *n* pairs, two summaries of compression are possible, and they answer different questions.

The *corpus reduction* is

> *R* = 1 − (Σ|*s*ᵢ|) / (Σ|*o*ᵢ|),
>
the proportion of all words removed. It is a word-weighted quantity: a line of 100 words contributes ten times as much to it as a line of 10 words. *R* is the quantity that bears on total reading time.

The *line-level distribution* of *k*, summarised by its median and quartiles, is an unweighted quantity: each line counts once, whatever its length. It describes what a reader meets line by line.

The two measures diverge whenever *k* varies with |*o*|. If long lines are cut more deeply than short lines, *R* will exceed 1 minus the median *k*, because the long lines that dominate the word total also have the lowest kept ratios. Chapter 5 shows that this is the case in the corpus, and the distinction is the reason both measures are reported.

#### 3.2.3 Retained-meaning ratio and added content

Let *w*ᵢ ≥ 0 be a weight on idea unit *i* of the original, reflecting its importance. In the pyramid method, the weight of a content unit is the number of independent human summaries that express it (Nenkova & Passonneau, 2004); in the simplest case all weights are equal. The *retained-meaning ratio* is

> ρ = Σ_{i ∈ *P*(*o*) ∩ *P*(*s*)} *w*ᵢ / Σ_{i ∈ *P*(*o*)} *w*ᵢ,
>
the weighted proportion of the original's idea units that the shortened version still expresses. A unit counts as retained if the shortened text entails it, not if it repeats its words. Ratio ρ = 1 means nothing of weight was lost; ρ < 1 means something was.

Omission is only one failure. The shortened text may also express units the original did not, which in the terminology of the faithfulness literature are hallucinations: *intrinsic* if they contradict the source and *extrinsic* if they cannot be verified from it (Ji et al., 2023). Let the *added-content ratio* be

> α = |*P*(*s*) \ *P*(*o*)| / |*P*(*s*)|,
>
with the subset of contradicting units, α_int, distinguished from the merely unsupported. A shortening is *faithful* in the sense used here when α_int = 0 and α is small, and *complete* to the degree that ρ is close to 1. The two are separate properties. A shortened line can be entirely faithful and still incomplete, which is the trade-off Devaraj et al. (2021) reported when they pushed a simplification model toward shorter output.

These definitions are idealisations in one important respect. Whether a unit is "retained" depends on the reader. A shortened line that leaves a causal link implicit retains it for a reader who will infer it and loses it for one who will not. Strictly, therefore, ρ should be written ρ(*K*). A text-only audit, by human annotators or by an entailment model, estimates ρ for a competent reader with the knowledge the annotators bring to the task, which may differ from that of the intended audience.

#### 3.2.4 What each measure can be estimated from

The quantities divide into three groups by what is needed to estimate them:

1. **From text alone, exactly:** |*o*|, |*s*|, *k*, *R*, and the preservation of non-verbal tokens. These are the quantities reported in Chapter 5.
2. **From text plus judgment:** *P*(*T*), ρ, α and the functional classes of Section 3.1.3. These can be estimated on a sample by trained annotators (Nenkova & Passonneau, 2004) and approximated at scale by entailment-based consistency checks, whose best reported balanced accuracy on summary benchmarks is 74.4% (Laban et al., 2022). Overlap measures such as ROUGE estimate resemblance to a reference rather than entailment by the source (Lin, 2004) and correlated weakly with human faithfulness judgments in the one study that compared them directly (Maynez et al., 2020). None of these quantities has been estimated for the corpus.
3. **From readers only:** comprehension, memory at each level and delay, reading time, engagement, affect and preference. None of these has been measured for the corpus.

The model below states propositions about group 3 in terms of groups 1 and 2. A finding in group 1 cannot by itself support a proposition about group 3.

#### 3.2.5 Density

Define the *idea density* of a text as δ(*T*) = |*P*(*T*)| / |*T*|, idea units per word. For a pair with no added content (α = 0) and equal weights, the shortened text's density relative to the original is

> δ(*s*) / δ(*o*) = ρ / *k*.
>
A shortening that keeps every idea unit (ρ = 1) while keeping a third of the words (*k* = 1/3) triples density. This identity is trivial, but it makes one point unavoidable: at a fixed meaning, brevity *is* density, and any limit on how much density readers can absorb is a limit on brevity. Whether such a limit exists for reading, and where it lies, is the subject of Proposition 3.

### 3.3 Reader and context parameters

The outcome of interest is the probability that a reader remembers idea unit *i* of the original, at level λ ∈ {surface, textbase, situation}, after delay *t*, having read version *v* ∈ {*o*, *s*}. The literature identifies the following parameters on which that probability depends:

- **Knowledge** *K*: what the reader brings to the domain, which determines what they can infer (Kintsch, 1988; McNamara et al., 1996) and what they find redundant (Kalyuga et al., 2003).
- **Capacity** *W*: individual working-memory capacity, which is correlated with comprehension (Daneman & Merikle, 1996) and, on one account, limits how much processing and storage can proceed together (Just & Carpenter, 1992).
- **Pacing** π: whether the reader controls the rate of presentation. Learner pacing moderated the seductive-details effect (Sundararajan & Adesope, 2020), and critics of the load literature argue that several of its effects shrink under self-pacing (de Jong, 2010). In the corpus setting the reader controls pace.
- **Delay** *t*: the interval between reading and test, across which surface memory declines fastest, textbase memory more slowly, and situation memory least in at least one well-studied paradigm (Kintsch et al., 1990, Experiment 1).
- **Test** τ: recognition, recall, inference or transfer, and whether items test main points or details. The best-known summary advantage was obtained on items written to be answerable from the summary alone (Reder & Anderson, 1980).
- **Channel** χ: whether the text is the only source of the content or duplicates a voice track, which changed how much of game text players fixated (Lan et al., 2026).
- **Genre and purpose**: whether the reader processes the text as literary or informational, which shifted memory between surface and situation levels (Zwaan, 1994).

None of these parameters is recorded in the corpus. They enter the reader experiment of Section 6.5 either as manipulated factors (version, delay, test level) or as measured covariates (knowledge, prior exposure, channel).

### 3.4 The trade-off as propositions

The propositions below restate the conditions of Table 2.1 in the notation of this chapter. Each is stated so that it could be false, each lists the evidence for and against it, and each notes what kind of evidence would test it. Their status is summarised in Table 3.1. A proposition labelled *supported* has direct experimental support in the conditions stated; *partly supported* means the support is indirect or contested; *hypothesis* means it is an inference from evidence on a different material, task or population, or a theoretical prediction not yet tested.

#### Proposition 1: The extraneous-material cost

*If a shortened text removes elaboration and seductive material (E, D) while retaining the core (ρ_C = 1, α = 0), memory for the core at delays up to one week will be equal to or better than after reading the original.*

**For.** A summary about one-fifth the length of a textbook chapter produced higher accuracy on main-point items immediately and at one week (Reder & Anderson, 1980, Experiments 1–2), and the advantage survived tripled study time for the text (Experiment 3) and open-book testing (Experiment 4). Removing embellishments improved main-point memory even when the embellished condition received extra study time for the details (Reder & Anderson, 1982, Experiment 3). Interesting but irrelevant additions lowered transfer in narrated multimedia lessons (Mayer et al., 2001), and Mayer and Moreno (2003) summarised a median effect of .90 for concise over embellished lessons in their own studies. Pooled analyses, available here only as secondary figures, show a small-to-moderate average cost of seductive details (Rey, 2012, as cited in Tislar & Steelman, 2021).

**Against.** A study that controlled seductive passages for length and reading level found no main effect on recall or transfer (Tislar & Steelman, 2021), and two others found that added interesting material helped transfer (Towler et al., 2008; Wang et al., 2021). The cleanest isolation of length in an applied setting found equivalence, not improvement (Enama et al., 2012). Reder and Anderson's (1980) test favoured the summary by construction, because its items were answerable from the summary alone.

**Status and test.** Supported for main-point memory of expository text, immediate to one week, with an inconsistent effect size. Untested for narrative dialogue. The proposition predicts a non-negative difference (shortened minus original) on core items; an equivalence test with a pre-stated margin is the appropriate analysis (Section 6.5.3).

**Corollary 1a (pacing).** *The benefit in Proposition 1 is smaller when the reader controls pace than when presentation is system-paced.* This is a hypothesis drawn from the moderator analysis of Sundararajan and Adesope (2020) and the critique of de Jong (2010). It matters for the corpus, whose readers control pace.

#### Proposition 2: Delay and the gist–verbatim asymmetry

*Differences between readers of o and s at the surface level are confined to short delays; differences at the textbase and situation levels, if any, are governed by ρ and α rather than by k; and at long delays both versions converge toward the same floor.*

**For.** Surface memory for script-based texts was detected only on an immediate test, textbase memory declined but remained above zero at four days, and situation memory stayed high (Kintsch et al., 1990, Experiment 1). In fuzzy-trace theory, verbatim and gist traces are stored in parallel and verbatim traces fade faster (Brainerd & Reyna, 2002; Reyna et al., 2016). Sachs (1967) and Jarvella (1971) are widely cited for related findings, available here only as records. The longest-delay comparison of texts with summaries found an advantage at immediate test and one week, and no significant difference at six to twelve months, .595 against .575, with performance near the 50% chance floor (Reder & Anderson, 1980, Experiment 7).

**Against and limits.** Kintsch et al. (1990, footnote 2) state that their pattern is task-dependent and that long-term memory for surface form is often found elsewhere. A literary reading mode improved surface memory (Zwaan, 1994), so dialogue read for its voice may retain more surface information than script-based prose. The Bransford, Barclay and Franks (1972) finding that sentence memory stores the described situation was not reproduced in its key recognition interaction by a replication listed in a replication atlas, where the result is classed as uninformative or mixed (Rachev, 2025).

**Status and test.** Partly supported. The proposition predicts a version × level × delay interaction: on verbatim recognition of the *original* wording, readers of *o* should outperform readers of *s* immediately (trivially, since *s* readers never saw most of the words), with the gap shrinking with delay; on propositional and situation items the gap should depend on ρ. It also predicts, from Reder and Anderson (1980, Experiment 7), that any difference on core items will not be detectable at very long delays because both groups approach floor. Note that the delayed convergence is a prediction about forgetting, not evidence that brevity has a lasting benefit.

**Corollary 2a (false memory).** *If s invites an inference that o did not license, readers of s will later accept that inference as having been stated, and will do so at a higher rate than readers of o.* Gist memory accepts meaning-consistent statements that were never presented (Reyna et al., 2016), and processing ease raises judged truth (Reber & Schwarz, 1999). The corollary is untested for shortened text (Section 2.8.2, question 6).

#### Proposition 3: The density limit

*For a fixed meaning, there is a kept ratio k\* below which further removal either deletes idea units (ρ < 1) or removes density buffers (U), and below which comprehension falls. Above k\*, reading time per idea unit falls as k falls; below it, the time saved is offset by slower processing or by lost meaning.*

**For.** In conversational speech, speakers inserted an optional complementizer more often where information density at a clause onset was high (Jaeger, 2010), which supports the hypothesis that producers spread information evenly. Word length tracks predictability in context across languages (Piantadosi et al., 2011), and a review concludes that a pervasive pressure for efficiency shapes language (Gibson et al., 2019). Kintsch and Keenan (1973) is widely described as showing that reading time rises with the number of propositions at a fixed number of words; if so, removing words that carry no proposition saves less time than the word count implies.

**Against and limits.** Jaeger's (2010) evidence concerns production of one construction, not comprehension; the comprehension cost of density peaks is an inference. Kintsch and Keenan (1973) was available only as a record. Grice's (1975) Quantity maxim, as widely reported, sets the norm in both directions but does not say where *k\** lies. Readers skip many words in game text even at the original length (Lan et al., 2025, 2026), which suggests that at least some original words are not processed at all and that the reading-time cost of density may differ from that of laboratory sentences.

**Status and test.** Hypothesis. The proposition predicts that reading time per line falls less than proportionally to *k* (Section 2.8.2, question 8), and that comprehension declines among the most heavily compressed lines if any of them crossed *k\**. Both are testable with eye tracking and line-level comprehension items stratified by kept ratio (Section 6.5.2).

#### Proposition 4: Reader-knowledge moderation

*The effect of removing links (L) and frame (F) depends on reader knowledge K: removal lowers textbase and situation memory for readers with low K and may leave unchanged or raise situation-model performance for readers with high K.*

**For.** Making implicit inferential links explicit raised free recall of an expository text for undergraduates and recruits (Britton & Gülgöz, 1991). Low-knowledge readers benefited from a coherent text and high-knowledge readers from a minimally coherent one, on situation-model measures (McNamara et al., 1996). Explanations integrated into dramatic text helped novices and became redundant for experts (Oksa et al., 2010), an instance of the expertise reversal effect (Kalyuga et al., 2003). Experts used their situation model where novices relied on surface and textbase features (Kintsch et al., 1990, Experiment 2).

**Against and limits.** These studies were read at abstract level, the populations were students and recruits, and the materials were expository or dramatic, not interactive dialogue. The crossover for knowledgeable readers appeared on situation-model measures only (McNamara et al., 1996).

**Status and test.** Supported as a moderator for expository text; untested for dialogue. In the corpus setting, knowledge varies within a single reader over time, because a player who has read the earlier story knows more at later points. The proposition predicts a version × knowledge interaction, and it is the theoretical reason for including a reader-chosen condition in the experiment of Section 6.5.

**Corollary 4a (frame priority).** *Per word, frame material has the highest value: removing a short orienting statement placed first lowers comprehension and recall by more than removing any equal number of words from E or D.* One sentence of context placed before a passage roughly doubled recall, while the same sentence placed after did not help (Bransford & Johnson, 1972, Experiments I–II). Status: supported for constructed ambiguous passages; untested for dialogue, where the preceding line may itself supply the frame.

#### Proposition 5: Procedure and consequence

*Removing procedural or consequential material (Q) lowers performance on the action it supports even when memory for facts is unaffected.*

**For.** Elaborations about command syntax improved skill in learning a computer system for novices and experienced users, while elaborations added to declarative content did not improve memory for it (Reder et al., 1986). Short labels placed beside the relevant content improved retention where full redundant text had not (Mayer & Johnson, 2008).

**Status and test.** Supported for procedural skill; the extension to a player's understanding of what a choice will lead to is an inference. The corpus rules required such material to be kept (Section 4.4), so the proposition predicts no loss if the rule was followed and a loss on choice-consequence items wherever it was not.

#### Proposition 6: Affect and style

*If s keeps the propositions of o but replaces emotionally charged or stylistically marked wording (A) with neutral paraphrase, ratings of affect, vividness and transportation, and memory for the affected lines, will be lower for s than for o, even when ρ = 1.*

**For.** Foregrounded passages were read more slowly and rated as more striking and more affecting (Miall & Kuiken, 1994). Negative and arousing words were more often remembered with vivid detail than neutral words (Kensinger & Corkin, 2003), and emotion enhances memory selectively for central aspects of an experience (Kensinger, 2009). Transportation, measurable with an established scale, was associated with story-consistent beliefs and evaluations of characters (Green & Brock, 2000).

**Against and limits.** None of these studies rewrote text to remove its style while keeping its content. The emotional-memory evidence concerns single words or reviews mixed materials. A plain, news-like framing shifted memory toward the situation level (Zwaan, 1994), which would partly offset a loss of surface vividness for propositional and situation measures.

**Status and test.** Hypothesis. It is the proposition on which narrative dialogue most clearly differs from the expository material behind Propositions 1 and 4, and it can be tested with transportation and affect measures and with line-level memory for high- and low-affect lines (Section 6.5.2).

#### Proposition 7: The faithfulness constraint

*Propositions 1–6 compare o with an s that has the meaning of o. For a machine-shortened s, ρ < 1 and α > 0 occur at a rate that must be measured, and the rate is expected to rise as k falls.*

**For.** Neural summarisers that predate instruction tuning added unsupported content in a majority of single-sentence news summaries (Maynez et al., 2020). Across systems, more compression was associated with lower expert consistency ratings (Kendall's τ = −0.4265; Fabbri et al., 2021). The more aggressive of two sentence-compression models lost more meaning (Knight & Marcu, 2000), and penalising technical vocabulary shortened medical summaries at the expense of completeness and with more invented content (Devaraj et al., 2021).

**Against.** An instruction-tuned model's zero-shot news summaries were judged faithful in 0.99 and 0.97 of cases on two datasets (Zhang et al., 2024), and a model rewriting under explicit meaning-preservation constraints raised readers' comprehension accuracy by 3.9 percentage points (Guidroz et al., 2025, a preprint by the system's developers).

**Status and test.** Supported as a constraint: the association between compression and inconsistency is documented across systems, not within texts, and the rates for current models on line-by-line narrative rewriting are unknown (Section 2.8.2, question 7). The proposition predicts that, in an audit of the corpus, the estimated ρ will be lower and α higher in the length bins with the lowest kept ratios. It is the reason the audit of Section 6.5.1 must precede any reader study: a reader experiment on an unfaithful *s* tests the wrong comparison.

#### Proposition 8: Exposure and time

*At a constant reading rate, the reading time saved by a shortening is proportional to the words removed; because readers cannot substantially raise their rate without losing comprehension, removing words is the only general way to reduce that time. The nominal saving is an upper bound on the realised saving wherever readers already skip part of the original.*

**For.** Readers are unlikely to double or triple a typical rate of around 250 words per minute without loss of comprehension (Rayner et al., 2016). Long mandatory texts are often not read at all (Obar & Oeldorf-Hirsch, 2020).

**Against and limits.** In game text, players skipped a large share of words even in the original (Lan et al., 2025, 2026), so the words removed by shortening may partly be words that would not have been read. If reading time follows propositions rather than words (Proposition 3), the time saved will also be smaller than the word count implies.

**Status and test.** The first part is arithmetic given a rate; the second is a hypothesis about realised time. Chapter 5 reports the nominal saving; the experiment of Section 6.5 would measure the realised one.

### 3.5 A combined statement

The propositions can be combined into a single conditional statement of when a shortened text serves a reader as well as or better than its original. For a reader with knowledge *K*, reading at their own pace, tested at level λ and delay *t*, the shortened version *s* is expected to be no worse than *o* when all of the following hold:

1. the weighted retained-meaning ratio for the units this reader needs, ρ(*K*), is close to 1, and contradicting additions are absent (α_int = 0) (Propositions 4, 5 and 7);
2. the removed material is predominantly elaboration and seductive detail rather than frame, links, procedure or affect (Propositions 1, 4a, 5 and 6);
3. the kept ratio is above the density limit *k\**, wherever that lies for this kind of text (Proposition 3); and
4. the outcome is memory for content at the textbase or situation level, not for the original's surface form (Proposition 2).

Under those conditions, the evidence predicts equivalence or an advantage for *s* on core content up to about a week, together with a saving in exposure time (Propositions 1 and 8). Outside them, it predicts specific losses: of comprehension for low-knowledge readers when links are cut, of affect and possibly vivid memory when charged wording is cut, of choice-relevant understanding when consequences are cut, and of accuracy whenever the shortening has added or distorted content.

Two features of the statement deserve emphasis. First, conditions 1 and 2 are about meaning, not length. The word count enters only through condition 3 and through the time saving. A corpus statistic such as the reduction *R* therefore bears on the question only through Proposition 8, and through Proposition 7 as a risk factor. Second, condition 1 is indexed by the reader. No single kept ratio satisfies it for every reader, which is the formal content of the conclusion in Section 2.2.4 that the evidence does not support a single best length independent of the reader.

*Table 3.1. Propositions, status and the evidence needed to test them.*

| No. | Proposition | Status | Evidence needed |
|---|---|---|---|
| 1 | Removing *E* and *D* with core kept: core memory equal or better, to one week | Supported (expository); untested (dialogue) | Reader experiment, core items, equivalence test |
| 1a | Benefit smaller under self-pacing | Hypothesis | Reader experiment with self-pacing; comparison with paced results |
| 2 | Surface differences short-lived; content differences governed by ρ; convergence at long delay | Partly supported | Version × level × delay design |
| 2a | Unlicensed inferences accepted as stated | Hypothesis | Lure items built from possible inferences of *s* |
| 3 | Density limit *k\** | Hypothesis | Eye tracking and comprehension stratified by kept ratio |
| 4 | Effect of removing *L* and *F* moderated by knowledge | Supported (expository); untested (dialogue) | Knowledge measure; reader-chosen condition |
| 4a | Frame material has the highest value per word | Supported (constructed passages) | Line-level items on lines whose frame was cut |
| 5 | Removing *Q* lowers action-relevant understanding | Supported (procedural skill); inferred (choices) | Choice-consequence items |
| 6 | Removing *A* lowers affect, transportation, vivid memory | Hypothesis | Transportation and affect measures; high- versus low-affect lines |
| 7 | Machine shortening: ρ < 1, α > 0 at a rate rising as *k* falls | Supported across systems; unknown for this corpus | Blind line-level faithfulness audit |
| 8 | Time saved proportional to words removed; realised saving bounded by skipping | Arithmetic; realised saving untested | Measured reading time |

The next chapter describes the corpus and the procedure that produced it. Chapter 5 then reports the quantities in the first of the three groups of Section 3.2.4, and Chapter 6 returns to the propositions to ask which of them the corpus can inform and how the others should be tested.

## Chapter 4 — Method: The Corpus and the Shortening Procedure

This chapter describes how the corpus analysed in Chapter 5 was produced and measured. It is written to the standard of a method section: it states what was done, by whom or by what, under which rules, with which checks, and what was not done. The last two sections set out the provenance of the figures and the threats to the validity of any inference drawn from them.

### 4.1 Design

The study is a descriptive analysis of a parallel corpus. Each unit is a pair (*o*, *s*) as defined in Section 3.1.1: one line of dialogue in its original English form and the same line after shortening. The analysis measures the quantities that can be computed exactly from text (Section 3.2.4, group 1): word counts before and after, the kept ratio of each line, the corpus reduction, their distributions across kinds of line and parts of the corpus, and the preservation of markup tokens. It does not estimate retained meaning, and it involves no readers. There is no manipulation, no comparison group and no sampling: every line meeting the inclusion criterion is included.

### 4.2 Source corpus

The source is the English dialogue of a commercial role-playing game and four expansions. The game presents conversations as text on screen, with a minority of lines also voiced. A conversation proceeds as an alternation between two kinds of line:

- **Cue lines**: lines shown to the player from non-player characters, including scene narration and descriptions of gesture or action. In the terms of the analysis, a cue is any line the player reads but does not choose.
- **Answer lines**: the replies from which the player chooses. Many begin with a bracketed action label that tells the player what choosing the line will do.

Lines contain markup tokens enclosed in braces, which the game replaces at run time with, for example, the player character's name, gendered word forms, or links to glossary entries. A token may wrap a span of words. These tokens must reach the game unchanged, or the substitution fails.

Dialogue was exported from the game's English string tables together with, for each line, its kind (cue or answer), its speaker, the conversation it belongs to, the line that precedes it in the conversation, whether it is voiced, and the conversation's location in the game's content hierarchy, from which the part of the corpus (the base game or one of the four expansions) was derived. The export contained 48,932 lines, carrying 48,000 distinct texts; some texts recur in more than one conversation.

The game and its setting are not named in this thesis. Nothing in the analysis depends on them, and the measures reported are properties of the text, not of the fiction it describes.

### 4.3 Shortening procedure

#### 4.3.1 Who wrote the shortened lines

Every shortened line in the corpus was written by a large language model of the Claude family. No person rewrote a line. People wrote the rules (Section 4.4), designed and ran the automatic checks (Section 4.5), reviewed the exceptions those checks raised, and approved each release of the shortened text.

This division of labour matters for interpretation. The corpus is a record of what one model family produced under one set of rules and checks. It is not a record of skilled human editing, and the literature on human shortening, in which authors and experimenters could be expected to keep the meaning they intended to keep (Section 2.6), does not transfer to it without the audit described in Section 6.5.1.

#### 4.3.2 Unit of work and context

The model worked conversation by conversation. Each conversation was divided into chunks of at most 120 lines or 4,000 words, whichever limit was reached first. For each line, the model received the original text, its kind, its speaker and the preceding line, and returned a shortened text for the same line identifier. Lines were therefore shortened with local context: the model could see who was speaking and what had just been said, but not, in general, the whole conversation at once if it exceeded a chunk, nor the rest of the game.

#### 4.3.3 Three passes

The final corpus is the product of three passes.

**Pass 1 (initial).** The first pass processed 39,650 lines and brought cue lines, in aggregate, to about 32% of their original words.

**Pass 2 (polish).** After release, a player reported that the shortened dialogue was over-shortened and stilted. On inspection, the reported problems fell into five kinds: broken grammar; fragments glued together without the connective that related them; flattened character voices; lost meaning; and swaps of one word for another of the same length that saved nothing. A second pass rewrote 5,633 lines showing these problems into fluent and still short English, under revised rules that are those described in Section 4.4. The aggregate reduction for cue lines moved from 71% to 70%; the pass therefore restored a small number of words, about one percentage point of the cue total, in exchange for fluency. The player report that prompted the pass is a single anecdotal signal. It identified a problem worth correcting; it is not data on how readers in general respond to the shortened text, and it is not used as such anywhere in this thesis.

**Pass 3 (new content).** A later expansion added new dialogue, and game patches changed the wording of some existing lines. A third pass shortened 5,446 such lines under the same rules as pass 2. It was run as 24 sequential agent sessions, which used about 2.89 million model tokens in total and took about 3.1 hours of running time.

The passes overlap: pass 2 rewrote lines first produced in pass 1, and pass 3 covered both new lines and lines whose originals had changed. The pass counts therefore do not sum to the size of the analysed corpus, and the analysis does not attribute each final line to a pass. All figures in Chapter 5 describe the final state of the corpus, in which each line has exactly one shortened text.

#### 4.3.4 Lines returned unchanged

Lines judged already short were returned unchanged, as the rules required. Of the 48,000 distinct texts exported, 3,692 were returned unchanged and 44,308 were shortened. The 44,308 shortened texts occur on 44,526 lines, which form the analysed corpus. The remaining 4,406 exported lines carry the unchanged texts. The records used here identify which texts were returned unchanged but not a word threshold for doing so, and none is assumed.

The analysed corpus therefore excludes, by construction, every line the procedure left alone. This has a consequence for the results: kept ratios are reported for shortened lines only, and no line in the analysed corpus has a kept ratio of 1. Corpus-level figures that included the unchanged lines would show a slightly smaller reduction.

### 4.4 Rules

The rules given to the model are paraphrased here, without reference to the game or its setting. They had four parts.

**Meaning.** Keep the meaning of the line. Keep every name, every place, every fact relevant to a quest or task, and every number. Keep each speaker's voice and the tone of the setting, expressed in plainer and shorter sentences.

**Choices.** Keep anything that tells the player what a choice will lead to. In answer lines, keep the bracketed action label at the start exactly.

**Markup.** Keep every markup token exactly, and the same number of times as in the original.

**Length.** For cue lines, aim for 20–40% of the original's words, near 20% for most lines. Keep more only for explanation (background information about the world, instructions, game mechanics) or for emotional weight (a confession, a death, a turning point). Cut repetition, rhetorical flourishes and restated context first. Reduce non-verbal narration to a few words. For answer lines, aim for about 50% of the original, so that the options remain distinguishable from one another. Leave already-short lines unchanged.

In the terms of Section 3.1.3, the rules instruct the model to remove elaboration (*E*) and, by extension, seductive material (*D*) first; to keep core propositions (*C*), procedural and consequential material (*Q*) and some affective material (*A*, in lines of emotional weight); and to set a different kept ratio for answers, whose function is to be discriminable. They say nothing explicit about frame (*F*), links (*L*) or density buffers (*U*), beyond the instruction to cut restated context first. The polish pass of Section 4.3.3 restored links and grammatical function words where their removal had produced glued fragments, which can be read as a correction toward keeping *L* and *U*.

### 4.5 Automatic checks

Each chunk returned by the model was checked automatically before it was accepted. Three checks applied.

1. **Identity.** The set of line identifiers returned had to equal the set sent. No line could be dropped, duplicated or invented.
2. **Markup.** For every line, the multiset of markup tokens in the shortened text had to equal that in the original: the same tokens, each the same number of times. Order could change, because shorter sentences may reorder a substitution.
3. **Length cap.** For cue lines in a chunk, the total words kept had to fall under a cap that depended on the conversation's length: at most 30% of the original cue words for conversations of 200 or more cue words, at most 40% for conversations of 60 to 199 cue words, and no cap for shorter conversations. The cap was applied in aggregate, not per line, so individual lines could exceed it if others fell below.

A chunk that failed a check was sent back to the model. Four chunks were accepted above the length cap after human review, with kept ratios of 53%, 52%, 39% and 36% against their caps, because their excess consisted of name tokens that the rules required to be kept verbatim and that could not be shortened.

These checks constrain form, not meaning. They guarantee that every line exists, that substitutions will work, and that aggregate length targets were met; they cannot detect a line that has lost a proposition, gained one, or changed a speaker's stance. There was no automatic check of meaning. No entailment model, overlap metric or human audit of meaning was applied systematically to the corpus. Section 6.5.1 describes the audit that would be needed.

The length cap also has a consequence for interpreting Chapter 5. Kept ratios for cue lines are not a free outcome of the model's judgment about what each line needed; they were bounded in aggregate by a rule. Where the distribution of kept ratios sits near the cap, that is partly a property of the procedure, and it cannot be read as evidence about how much a line "needed" to keep.

### 4.6 Reader control

In the game, the shortened text is applied at run time by an overlay that replaces the displayed strings. The original text is not deleted. The reader can switch between the original and the shortened text at any moment in play,. The shortened corpus is therefore offered as an option alongside the original, not as a replacement for it.

This design is relevant to Proposition 4 (Section 3.4). A reader who knows the setting well, or who wants the full wording of a particular scene, can return to the original; a reader who wants the gist can keep the shortened text. Whether readers use the option in this way is not known, because no usage was recorded. The design is, however, the basis of the reader-chosen condition in the experiment of Section 6.5.2.

### 4.7 Measures

All measures were computed by a single script from two inputs: the exported lines with their attributes, and the final mapping from line identifier to shortened text.

**Word count.** Markup tokens (any span enclosed in a single pair of braces) were replaced by a space, and the remaining text was split on white space. The number of resulting tokens is the line's word count. A word inside a token, such as the visible text of a glossary link, is therefore not counted in this procedure, and punctuation attached to a word is part of that word. A free-standing dash or bracketed label counts as a word. The same procedure was applied to originals and shortened lines, so these conventions affect absolute counts but not, to a first approximation, ratios.

**Per-line kept ratio** *k* = |*s*| / |*o*|, computed for lines with a non-zero original count; every line in the analysed corpus had at least one word.

**Corpus reduction** *R* = 1 − Σ|*s*| / Σ|*o*| within any group (Section 3.2.2), reported as a percentage.

**Distribution of** *k*: median and first and third quartiles within each group, using the exclusive quartile method of the Python standard library.

**Groups.** Kind of line (cue, answer); voicing (voiced, not voiced); part of the corpus (base game, Expansions 1–4); and original length in words, in six bins (1–5, 6–10, 11–20, 21–40, 41–80, 81 or more).

**Markup preservation.** The percentage of lines whose shortened text has the same multiset of markup tokens as the original.

**Reading time.** Total words before and after divided by an assumed rate, converted to hours. A rate of 250 words per minute is used as the central value because Rayner et al. (2016) give it as typical for skilled readers. Because rate varies between readers and texts, results are also reported at 238 and 260 words per minute. These are the mean adult silent-reading rates for English non-fiction (238 words per minute) and fiction (260 words per minute) estimated by Brysbaert (2019) from 190 studies with 18,573 participants. They describe averages, not the spread between readers, and no claim is made that they bound the rate of any particular population of readers. Reading time so computed is a measure of exposure, not of time actually spent (Proposition 8).

No inferential statistics are reported. The corpus is a population, not a sample, so differences between groups are differences in the population; whether they would recur in another corpus shortened under the same rules is a separate question that the data cannot answer.

### 4.8 Provenance and reproducibility

The figures in Chapter 5 are taken from a single output file of the measurement script, computed from the project's final records of the exported lines and their shortened texts. They are primary data, not citations. Nothing in Chapter 5 was estimated, imputed or smoothed. Where Chapter 5 reports a derived figure, such as a share of the words removed or a difference between groups, it is arithmetic on the reported totals and is labelled as derived.

Three features of the provenance limit reproducibility by others. The source text is commercial and cannot be redistributed. The model's outputs are not deterministic, so rerunning the procedure would produce different lines with, presumably, similar but not identical statistics. And the procedure's prompts were revised between passes, so the corpus is the product of a procedure that changed over time rather than of a single fixed specification. The measurement itself is reproducible exactly from the two input files.

### 4.9 Threats to validity

The threats below are stated in the order in which they bear on the research question.

**Construct validity: words are not meaning.** The corpus measures how many words were removed. The research question concerns whether meaning was retained and whether readers understand and remember as much. A kept ratio of 0.3 is compatible with ρ = 1 and with ρ = 0.5. No result in Chapter 5 is evidence about ρ, α, comprehension or memory.

**No audit of meaning.** The automatic checks constrain identity, markup and length. They would not detect a lost or invented proposition, a changed implication, a misattributed stance or a flattened voice. The pass-2 problems (Section 4.3.3) show that such failures occurred in pass 1 at a rate high enough for a reader to notice. Their rate in the final corpus is unknown.

**Procedure-induced regularity.** Kept ratios for cue lines were bounded by an aggregate cap and guided by target ranges. Regularities in the distribution of *k*, including its relation to original length, may therefore reflect the rules rather than properties of the text. Section 5.5 returns to this point.

**Confounded groupings.** Kind of line, voicing and original length are correlated: answers are shorter than cues, voiced lines are longer than unvoiced ones, and the shortest length bins contain disproportionately many answers. The measurement script reports each grouping separately and does not cross-tabulate them, so differences between groups on one dimension cannot be separated from differences on another. In particular, the relation between original length and kept ratio (Section 5.5) is partly a difference between answers and cues.

**Word-count conventions.** Words inside markup tokens are not counted, and punctuation conventions are those of white-space tokenisation. Lines rich in tokens will have word counts lower than their displayed length. The same conventions apply to both sides of each pair, and the effect on ratios is expected to be small, but it has not been quantified.

**Selection.** Lines the model judged already short were excluded from the analysed corpus (Section 4.3.4). Figures for the shortest length bin describe only the short lines that were shortened, not short lines in general.

**Independence of evaluator and producer.** The shortened lines were written by a model of the Claude family, and this thesis was drafted by a model of the same family (see the Statement on Sources and Method). The thesis reports only text statistics computed by a script, which limits the scope for bias in the measurement. Any judgment of meaning or quality, however, should be made by evaluators independent of the producing model, and the audit design in Section 6.5.1 requires it.

**External validity.** The corpus is one game's dialogue, in one language, shortened by one model family under one set of rules. The genre is interactive narrative read at the reader's own pace on screen. Results do not generalise to expository text, to other languages, to other models or to other rules without evidence.

**Ethics.** The study analysed text only and involved no human participants. The single player report mentioned in Section 4.3.3 was a voluntary comment on the released text; it is described only in summary and contains no personal data.

## Chapter 5 — Corpus Analysis: Results

This chapter reports the measures defined in Section 4.7 for the 44,526 shortened lines of the analysed corpus. All figures are computed from the final state of the corpus. Figures marked *derived* are arithmetic on the reported totals. Every quantity reported belongs to the first group of Section 3.2.4: it describes text, and none of it is evidence about meaning retained, comprehension or memory. Interpretation in this chapter is confined to what the numbers show; Chapter 6 relates them to the propositions of Chapter 3.

### 5.1 Overall reduction

Table 5.1 gives the overall figures.

*Table 5.1. Overall word counts and kept ratios (N = 44,526 lines).*

| Measure | Value |
|---|---|
| Words before | 1,415,558 |
| Words after | 476,575 |
| Words removed (derived) | 938,983 |
| Corpus reduction, *R* | 66.3% |
| Corpus kept proportion, 1 − *R* (derived) | 0.337 |
| Median line kept ratio, *k* | 0.375 |
| Interquartile range of *k* | 0.279–0.545 |
| Mean words per line, before | 31.8 |
| Mean words per line, after | 10.7 |

The shortened corpus contains about one-third of the original words. The typical line keeps somewhat more than that: the median line keeps 37.5% of its words, and half of all lines keep between 27.9% and 54.5%. The difference between the corpus kept proportion (0.337) and the median line kept ratio (0.375) is the divergence anticipated in Section 3.2.2. The corpus reduction is weighted by words, and long lines, which dominate the word total, were cut more deeply than short lines (Section 5.5). The median is weighted by lines and is pulled up by the many short lines that kept a larger share.

In the notation of Section 3.2.1, the corpus as a whole corresponds to an input-to-output compression of about 3:1, and the median line to about 2.7:1 (both derived).

### 5.2 By kind of line

*Table 5.2. Reduction by kind of line.*

|  | Cue lines | Answer lines |
|---|---|---|
| Lines | 30,458 (68.4%) | 14,068 (31.6%) |
| Words before | 1,230,955 | 184,603 |
| Words after | 372,354 | 104,221 |
| Reduction, *R* | 69.8% | 43.5% |
| Median *k* | 0.312 | 0.600 |
| Interquartile range of *k* | 0.250–0.400 | 0.500–0.714 |
| Mean words per line, before → after | 40.4 → 12.2 | 13.1 → 7.4 |
| Share of all words removed (derived) | 91.4% | 8.6% |

Cue lines and answer lines were treated differently, as the rules required (Section 4.4), and the difference is large. Cue lines lost 69.8% of their words and answers 43.5%. The median cue line kept 31.2% of its words; the median answer kept 60%.

Three observations follow directly from the table.

First, the cue lines carry the corpus. They are two-thirds of the lines but held 87.0% of the original words (derived), and they account for 91.4% of all the words removed. The corpus reduction of 66.3% is, to a close approximation, a statement about cue lines.

Second, the realised kept ratios can be set against the targets in the rules. For cue lines, the rules asked for 20–40% of the original, near 20% for most lines. The interquartile range, 0.250–0.400, lies within that band: half of all cue lines kept between a quarter and two-fifths of their words. The median, 0.312, is above the "near 20%" aim, and only a minority of cue lines are near 20%. The aggregate figure after the first pass, about 32% of cue words kept (Section 4.3.3), is consistent with the final median. For answers, the rules asked for about 50%. The first quartile is exactly 0.500 and the median 0.600, so three-quarters of answers kept at least half their words. The procedure, in other words, cut answers less deeply than its own target.

Third, the shortened lines of the two kinds are closer in length than the originals were. Before shortening, the mean cue line was about three times as long as the mean answer (40.4 against 13.1 words); afterwards it was about 1.6 times as long (12.2 against 7.4; derived). Answers rose from 13.0% of the corpus's words to 21.9% (derived). A reader of the shortened corpus therefore spends a larger share of reading on the options among which they choose.

These observations describe the outcome of the rules; they do not explain it. The rules themselves set different targets, so a difference between kinds is expected. The excess of answer kept ratios over the target has at least two candidate explanations that the data cannot separate: the requirement to keep the bracketed action label at the start of answers verbatim, which fixes a minimum length; and the coarseness of ratios for short lines (Section 5.5), since a line of five words can keep only 0.2, 0.4, 0.6 or 0.8 of them.

### 5.3 By voicing

*Table 5.3. Reduction by voicing.*

|  | Voiced | Not voiced |
|---|---|---|
| Lines | 3,203 (7.2%) | 41,323 (92.8%) |
| Words before | 144,728 | 1,270,830 |
| Words after | 44,809 | 431,766 |
| Reduction, *R* | 69.0% | 66.0% |
| Median *k* | 0.323 | 0.385 |
| Interquartile range of *k* | 0.258–0.409 | 0.281–0.556 |
| Mean words per line, before → after | 45.2 → 14.0 | 30.8 → 10.4 |

Voiced lines were cut slightly more deeply than unvoiced lines, by 3 percentage points in aggregate and by about 6 points at the median. They were also longer: the mean voiced line had 45.2 words before shortening, against 30.8 for unvoiced lines.

The difference cannot be attributed to voicing. The rules did not distinguish voiced from unvoiced lines, and longer lines were cut more deeply regardless of voicing (Section 5.5): lines of 41–80 words, the bin into which the mean voiced line falls, had a reduction of 72.1%. Voicing may also be associated with kind of line, but the measurement script did not cross-tabulate voicing with kind, so the proportion of voiced lines that are answers is not known from these data. The difference between voiced and unvoiced lines is therefore what would be expected from the length difference alone, and no separate effect of voicing is claimed.

The voiced lines are of interest for a different reason. On those lines, a reader who has the voice track hears the original wording while reading the shortened text. The text and the soundtrack then diverge, which is the situation in which subtitle viewers who understood the soundtrack preferred unreduced text (Szarkowska & Gerber-Morón, 2018). The corpus does not record whether players listened, read or both.

### 5.4 By part of the corpus

*Table 5.4. Reduction by part of the corpus.*

| Part | Lines | Words before | Words after | *R* | Median *k* | IQR of *k* | Mean words before → after |
|---|---|---|---|---|---|---|---|
| Base game | 27,232 | 885,448 | 296,582 | 66.5% | 0.370 | 0.277–0.542 | 32.5 → 10.9 |
| Expansion 1 | 4,955 | 149,224 | 50,836 | 65.9% | 0.387 | 0.286–0.552 | 30.1 → 10.3 |
| Expansion 2 | 3,557 | 104,272 | 36,313 | 65.2% | 0.389 | 0.286–0.549 | 29.3 → 10.2 |
| Expansion 3 | 4,318 | 136,879 | 46,176 | 66.3% | 0.375 | 0.278–0.550 | 31.7 → 10.7 |
| Expansion 4 | 4,464 | 139,735 | 46,668 | 66.6% | 0.395 | 0.284–0.556 | 31.3 → 10.5 |
| All | 44,526 | 1,415,558 | 476,575 | 66.3% | 0.375 | 0.279–0.545 | 31.8 → 10.7 |

The five parts differ little. Corpus reductions lie within a range of 1.4 percentage points (65.2% to 66.6%), median kept ratios within 0.025 (0.370 to 0.395), and the interquartile ranges overlap almost entirely. The base game is 61.2% of the lines (derived) and its figures are close to those of the whole.

The consistency is notable in one respect. The parts were shortened at different times: most of the base game and the earlier expansions in pass 1 and corrected in pass 2, and the newest expansion's material, with lines changed by patches, in pass 3 (Section 4.3.3). If the rules had drifted between passes, or if pass 3 had behaved differently from passes 1 and 2, the parts might be expected to differ. They do not differ materially in these measures. This is evidence that the procedure produced similar distributions of length reduction across parts written at different times. It is not evidence that it produced similar retention of meaning, which was not measured. Because the analysis does not attribute lines to passes, a direct comparison of passes is not possible.

### 5.5 By original length: the dose–response pattern

*Table 5.5. Reduction by original line length in words.*

| Original length | Lines (% of corpus) | Words before (% of total) | *R* | Median *k* | IQR of *k* | Mean words before → after | Share of all words removed (derived) |
|---|---|---|---|---|---|---|---|
| 1–5 | 928 (2.1%) | 4,314 (0.3%) | 34.5% | 0.600 | 0.600–0.800 | 4.6 → 3.0 | 0.2% |
| 6–10 | 6,561 (14.7%) | 53,519 (3.8%) | 36.0% | 0.667 | 0.556–0.750 | 8.2 → 5.2 | 2.1% |
| 11–20 | 10,674 (24.0%) | 161,057 (11.4%) | 49.0% | 0.500 | 0.412–0.625 | 15.1 → 7.7 | 8.4% |
| 21–40 | 13,081 (29.4%) | 389,852 (27.5%) | 64.5% | 0.348 | 0.281–0.429 | 29.8 → 10.6 | 26.8% |
| 41–80 | 11,613 (26.1%) | 649,216 (45.9%) | 72.1% | 0.276 | 0.231–0.326 | 55.9 → 15.6 | 49.9% |
| 81 or more | 1,669 (3.7%) | 157,600 (11.1%) | 75.9% | 0.240 | 0.204–0.277 | 94.4 → 22.8 | 12.7% |

The clearest regularity in the corpus is that longer lines were cut more deeply. Above ten words, the reduction rises monotonically with original length, from 49.0% for lines of 11–20 words to 75.9% for lines of more than 80, and the median kept ratio falls from 0.500 to 0.240. The two shortest bins do not follow the trend exactly: lines of 6–10 words had a slightly higher median kept ratio (0.667) than lines of 1–5 words (0.600), although their aggregate reductions were similar (36.0% and 34.5%).

Three further features of the table bear on interpretation.

**Shortened length rises with original length, but less than proportionally.** Across the bins, the mean original length rises about twentyfold (4.6 to 94.4 words), while the mean shortened length rises about sevenfold (3.0 to 22.8). Taken across the six bin means, a log–log slope of shortened on original length is about 0.64 (derived; a descriptive summary of six points, not a fitted model of lines). A line twice as long as another ends up, on this summary, about 1.56 times as long after shortening, not twice. The long lines were compressed toward a common range rather than scaled.

**The reduction is concentrated in long lines.** Lines of more than 40 words are 29.8% of the corpus but held 57.0% of the original words and account for 62.6% of all words removed (all derived). Lines of ten words or fewer, 16.8% of the corpus, account for 2.3% of words removed. For total reading time, the long lines are what matters.

**The pattern is not a pure effect of length.** It reflects at least three influences that the data cannot separate. The first is composition: answers, which had a higher target and a median of 13.1 words, are concentrated in the shorter bins, and cue lines in the longer, so part of the gradient is the difference between kinds reported in Section 5.2. The second is the procedure: the length cap was stricter for longer conversations (Section 4.5), and conversations with long lines are likely to be long conversations, so the cap may have pressed hardest on the bins where it bound most. The third is granularity: for lines of very few words, ratios can take only a few values, which accounts for the identical first quartile and median of 0.600 in the shortest bin. An explanation in terms of the content of long lines, for example that they contain proportionally more restatement and flourish, is consistent with the rule to cut those first but is not tested by these data.

The pattern is described here as a *dose–response* only in the descriptive sense that the dose of compression rises with original length. Whether the response that matters, retained meaning, falls with the dose is the question of Proposition 7, and it is not measured. Because the cross-system association between compression and inconsistency (Fabbri et al., 2021) leads one to expect lower faithfulness where compression is greatest, the long bins are where an audit should look hardest (Section 6.5.1).

### 5.6 Reading time

*Table 5.6. Estimated reading time for the analysed corpus at three assumed rates.*

| Assumed rate (words per minute) | Hours, original | Hours, shortened | Hours saved (derived) |
|---|---|---|---|
| 238 | 99.1 | 33.4 | 65.7 |
| 250 | 94.4 | 31.8 | 62.6 |
| 260 | 90.7 | 30.5 | 60.2 |

At the central rate of 250 words per minute, a value Rayner et al. (2016) give as typical, reading every line of the analysed corpus once would take about 94 hours in the original and about 32 hours in the shortened form, a nominal saving of about 63 hours. Across the mean rates for non-fiction and fiction estimated by Brysbaert (2019), 238–260 words per minute (Section 4.7), the original takes 91–99 hours, the shortened version 30–33 hours, and the saving 60–66 hours. Because the saving is a fixed proportion of the total at any constant rate, the conclusion that the shortened version takes about one-third of the time is insensitive to the rate assumed.

These are estimates of exposure, and four qualifications limit them. They count each line once, whereas a player meets only the lines on the paths they take, may meet some lines more than once, and will not see many lines at all; the figures describe the corpus, not a playthrough. They exclude the 4,406 lines returned unchanged (Section 4.3.4), which would add equally to both versions. They assume that every word is read, whereas eye-tracking studies of game text found that most words in subtitles were skipped, especially when a voice track was intelligible (Lan et al., 2025, 2026); if players skip part of the original, the realised saving is smaller than the nominal one (Proposition 8). And if reading time depends on propositions more than words, as Kintsch and Keenan (1973) is widely described as showing, a text that keeps its propositions in fewer words would save less time than these figures imply (Proposition 3). The table states an upper bound on time saved under the assumption of complete reading, not a measured saving.

### 5.7 Preservation of markup and the length checks

All 44,526 lines (100%) have the same multiset of markup tokens in the shortened text as in the original. This is the expected result, since the check described in Section 4.5 rejected any chunk that failed it, and its value here is as confirmation that the final corpus is in the state the checks required. It shows that every substitution the game performs (names, gendered forms, glossary links) will be performed on the shortened text as on the original. It does not show that the words around a token still make sense with it, which is a question of meaning.

The four chunks accepted above the length cap, with cue kept ratios of 53%, 52%, 39% and 36% (Section 4.5), are exceptions in which verbatim name tokens could not be shortened. They show the rule on names taking precedence over the rule on length, as the rules intended. They are four chunks among many and have no material effect on the corpus figures.

### 5.8 Comparison with compression levels in the literature

Table 5.7 places the corpus beside the compression levels of studies reviewed in Chapter 2. The comparison is of length only; the studies differ from the corpus and from one another in unit, genre, method of shortening and what was kept.

*Table 5.7. Kept proportions in the corpus and in studies reviewed in Chapter 2.*

| Source | Unit | Approximate kept proportion | Basis |
|---|---|---|---|
| Newsom & Gaite (1971) | Passage | 0.13 | 300 of 2,300 words (derived) |
| Reder & Anderson (1980), linguistics | Chapter → summary | 0.16 | about 800 of 4,900 words (derived) |
| Reder & Anderson (1980), geography | Chapter → summary | 0.23 | about 1,000 of 4,300 words (derived) |
| Reder & Anderson (1980), Experiments 5–6 | Half-chapter → summary | about 0.15–0.23 | about 900 of 4,000–6,000 words per half (derived) |
| **This corpus, cue lines** | **Line** | **0.30** | 1 − *R* (derived) |
| **This corpus, all lines** | **Line** | **0.34** | 1 − *R* (derived) |
| Enama et al. (2012) | Consent form | about 0.37 | 63% fewer words on average (derived) |
| Knight & Marcu (2000), human compressions | Sentence | 0.53 | output 53.33% of input |
| **This corpus, answer lines** | **Line** | **0.56** | 1 − *R* (derived) |
| Knight & Marcu (2000), models | Sentence | 0.57–0.70 | output 57.19%–70.37% of input |

Three comparisons are informative within the limits stated.

First, the corpus cue lines were compressed less than the summaries in the strongest experimental evidence for brevity. Reder and Anderson's (1980) summaries kept roughly one-sixth to one-quarter of their chapters; the corpus's cue lines kept about three-tenths of their words. But the operations differ in kind. A summary of a chapter keeps the main points and drops everything else, including whole topics; line-by-line rewriting keeps every line and attempts to keep every proposition of each. The corpus compression is lighter in words and much more demanding in what it attempts to retain.

Second, the corpus as a whole lies close to the consent-form trial that most nearly isolated length (Enama et al., 2012), which removed 63% of words and found comprehension equivalent, not better. That trial concerned a single document type with staff discussion, and similarity of kept proportion is not similarity of conditions.

Third, the corpus answer lines kept a proportion close to Knight and Marcu's (2000) human sentence compressions, and at the sentence scale, which is the most comparable unit in the table. In that study the more aggressive model lost more meaning, and the humans kept important content better at a shorter length. Nothing in the corpus data shows where the corpus stands on that comparison, because meaning was not measured.

The comparison places the corpus within the range of compression that the experimental literature has studied. It does not show that results obtained at similar compression in other genres apply to the corpus.

### 5.9 Summary of findings

Within the limits stated, the corpus analysis establishes the following.

1. The 44,526 shortened lines contain 33.7% of the original words: a corpus reduction of 66.3%, from 1,415,558 to 476,575 words.
2. Cue lines were cut much more deeply than answer lines (69.8% against 43.5%), in line with the different targets in the rules. Cue lines account for 91.4% of the words removed. The middle half of cue lines falls within the 20–40% target band, with a median of 31.2%; three-quarters of answers kept at least half their words, more than the 50% target.
3. Longer lines were cut more deeply. Above ten words, reduction rises monotonically with original length, from 49.0% to 75.9%, and shortened length rises less than proportionally to original length. Lines of more than 40 words account for 62.6% of the words removed. The pattern combines differences between kinds, the stricter length cap for long conversations and the granularity of short lines.
4. Voiced lines were cut slightly more than unvoiced lines, a difference consistent with their greater length.
5. The base game and the four expansions differ by at most 1.4 percentage points in reduction.
6. Every line preserves its markup tokens exactly.
7. At an assumed 238–260 words per minute, reading the corpus once would take 91–99 hours in the original and 30–33 hours shortened, a nominal saving of 60–66 hours that is an upper bound on any realised saving.

The analysis does not establish that any shortened line carries the meaning of its original, that the shortened lines are fluent or in character, or that a reader would understand, remember or enjoy them as well. Those are the questions to which Chapter 6 turns.

## Chapter 6 — Discussion, Limitations and a Design for Testing Readers

The research question asks whether shorter text carrying the same meaning serves comprehension and memory as well as or better than verbose text, and under what conditions it stops doing so. Chapter 2 assembled the experimental evidence, Chapter 3 stated it as propositions, and Chapter 5 described a large body of text shortened under explicit rules. This chapter brings the three together. Section 6.1 states what the corpus adds. Section 6.2 takes the propositions in turn and asks what the corpus can and cannot say about each. Section 6.3 weighs the case for and against shortened narrative dialogue. Section 6.4 sets out the limitations of the thesis. Section 6.5 specifies the two studies that would turn the remaining hypotheses into findings: a blind audit of meaning and a preregistrable reader experiment.

### 6.1 What the corpus adds

The corpus adds three things to the literature reviewed in Chapter 2, and it is important to be exact about each.

First, it is an existence result about scale and form. A language model working under written rules and automatic checks reduced 44,526 lines of interactive narrative dialogue to about one-third of their words, preserved every markup token, and produced similar distributions of length reduction across five parts written at different times (Sections 5.1, 5.4 and 5.7). Shortening at this scale was impractical when each line required a human editor (Section 1.2.3). That it can now be done, with formal constraints verifiably met, is a fact about the procedure.

Second, it describes how a rule-governed shortening distributes its cuts. The cuts fell overwhelmingly on the non-player lines, which lost about 70% of their words while the player's options lost about 44%, and they fell hardest on the longest lines, which were compressed toward a common length rather than scaled (Sections 5.2 and 5.5). That distribution is the "dose" whose consequences any reader study must examine.

Third, it gives a concrete case against which the conditions of Table 2.1 can be set. A literature built mostly on expository text, system-paced lessons and chapter summaries says little directly about self-paced narrative dialogue. The corpus makes the gap specific: it identifies which kinds of line, at which compression levels, a test would need to cover.

The corpus does not add evidence on meaning retained, comprehension or memory. That limit, stated in Sections 1.5 and 4.9, governs everything that follows.

### 6.2 The results against the propositions

#### 6.2.1 Proposition 1: the extraneous-material cost

The rules instructed the model to cut repetition, flourishes and restated context first (Section 4.4), which in the terms of Section 3.1.3 is an instruction to remove elaboration (*E*) and seductive material (*D*) while keeping the core (*C*). If the instruction was followed and the core retained, Proposition 1 predicts that readers' memory for the core of the shortened dialogue would be equal to or better than for the original, at least up to a week. The strongest support for that prediction is the summary advantage of Reder and Anderson (1980, Experiments 1–4) and the embellishment effect of Reder and Anderson (1982, Experiment 3).

Three features of the corpus situation weaken the transfer. The material is narrative dialogue, not textbook prose; the best-controlled study of inessential material found no overall cost (Tislar & Steelman, 2021); and the corpus is read at the reader's own pace, which on the moderator evidence may reduce any benefit (Sundararajan & Adesope, 2020; de Jong, 2010). Corollary 1a is directly relevant: the reader of a game controls the pace completely, so the corpus setting is the one in which the load-based case for cutting is weakest. The prediction for the corpus is therefore stated as equivalence on core content, with an advantage possible but not expected on present evidence.

#### 6.2.2 Proposition 2: delay and the gist–verbatim asymmetry

The corpus removed about two-thirds of the surface form of the dialogue. Proposition 2 says that this matters for memory of wording only briefly, because surface memory fades within days in at least one paradigm (Kintsch et al., 1990, Experiment 1), and that what persists is governed by the propositions retained. If that holds for dialogue, a reader of the shortened corpus loses something at the surface level that would in any case have been lost, and the comparison that matters is on content.

Two features of dialogue make this less secure than for expository text. Lines of dialogue are read for voice as well as content, and a literary reading mode can increase surface memory (Zwaan, 1994); memorable phrasing may be part of what a reader of narrative values. And the fuzzy-trace evidence that gist outlasts verbatim memory comes with a warning: gist memory also accepts inferences that were never stated (Reyna et al., 2016). Corollary 2a therefore applies with particular force to a machine-shortened corpus. A shortened line that compresses two clauses into one can change what is implied as well as what is said, and a reader who later remembers the gist may remember the implication. No evidence on this exists for the corpus or, to the knowledge of this review, for any shortened text (Section 2.8.2, question 6).

#### 6.2.3 Proposition 3: the density limit

The dose–response pattern of Section 5.5 is the corpus result that bears most directly on Proposition 3. The longest lines kept a median of 24% of their words. If those lines retained all their idea units, their idea density rose about fourfold (Section 3.2.5). If the density limit *k\** exists and lies anywhere in the range of compression the corpus reached, it is in the longest bins that lines are most likely to have crossed it.

Two observations from the procedure are consistent with a density limit, without demonstrating one. The polish pass was prompted by a report of stilted, over-shortened lines with glued fragments and broken grammar (Section 4.3.3), and it restored connectives and function words, the material that in Jaeger's (2010) account spreads information more evenly. That is what the uniform-information-density hypothesis would predict an over-compressed text to lack. But the report was a single anecdote, the pass did not measure comprehension, and the restoration of fluency changed the corpus reduction for cue lines by only about one percentage point. The most that can be said is that the first pass appears to have produced lines that at least one reader found too dense, and that correcting them cost few words.

#### 6.2.4 Proposition 4: reader-knowledge moderation

The corpus offers a single shortened version to all readers. Proposition 4 says that no single version is best for all: removing links and frame hurts readers who cannot supply them and may help those who can (McNamara et al., 1996; Kalyuga et al., 2003). Interactive narrative makes this sharper than in most expository settings, because the same reader's knowledge grows as the story proceeds. A line that restates a fact a player learned an hour earlier is elaboration for a player who remembers it and frame for one who does not.

The procedure addresses this in one way only: the reader can switch to the original at any time (Section 4.6). Whether readers use the switch when they need it is unknown. The metacognitive evidence gives reason for caution: on screen and under self-regulation, readers predicted their performance less accurately and regulated their study less well (Ackerman & Goldsmith, 2011), and paper readers were better calibrated in a meta-analysis (Clinton, 2019). A reader who does not notice that a shortened line has lost something they needed has no reason to switch. The reader-chosen condition of Section 6.5.2 is designed to test whether choice repairs the mismatch or merely relocates it.

#### 6.2.5 Proposition 5: procedure and consequence

The rules required the model to keep anything telling the player what a choice leads to, including bracketed action labels at the start of answers, and set a higher kept ratio for answers so that options stayed distinguishable (Section 4.4). The results are consistent with the length side of that rule: answers kept a median of 60% of their words, more than the target (Section 5.2). In the terms of Proposition 5, the procedure protected the material most likely to be procedural or consequential, which on the evidence of Reder et al. (1986) is the material whose removal would most directly harm what the reader does. Whether consequential content was in fact retained in each answer, and whether shortened options remain as distinguishable as the originals, are questions of meaning that the audit of Section 6.5.1 includes.

#### 6.2.6 Proposition 6: affect and style

The rules asked the model to keep each speaker's voice and the setting's tone in plainer, shorter sentences, and to keep more words for lines of emotional weight. Proposition 6 predicts that plainer sentences will carry less affect even when they keep the propositions, because foregrounded wording is associated with slower reading, strikingness and affect (Miall & Kuiken, 1994) and emotionally charged words are remembered more vividly (Kensinger & Corkin, 2003). The rule to keep "voice ... in plainer sentences" is, on this evidence, an attempt to keep something that plainness tends to remove.

The corpus contains one piece of evidence that the tension was real: flattened voices were among the problems that prompted the polish pass (Section 4.3.3). There is no evidence on how far the polish pass corrected them, and none on readers' affect, transportation or memory for emotional lines in either version. Proposition 6 is the hypothesis on which narrative dialogue most clearly differs from the expository evidence behind Proposition 1, and it is the one most likely to cut against the shortened corpus. It should be tested, not assumed in either direction.

#### 6.2.7 Proposition 7: the faithfulness constraint

The corpus was produced by an instruction-tuned model. The closest evidence on such models is encouraging on news (Zhang et al., 2024) and on constrained rewriting for comprehension (Guidroz et al., 2025), but it does not cover line-by-line rewriting of narrative dialogue at an input-to-output compression of about 3:1, nor the deeper compression of the longest lines. The earlier evidence that more compression goes with lower consistency (Fabbri et al., 2021) and that a model pushed toward brevity loses completeness and invents content (Devaraj et al., 2021) identifies where to look. The pass-2 report of "lost meaning" shows that meaning loss occurred in pass 1. Its rate after correction is unknown.

The corpus's automatic checks do not bear on this proposition. The markup check guarantees that substitutions work; the identity check guarantees that no line is missing; neither detects an omitted or invented proposition. The rate of unfaithful lines is the single most important unknown in the corpus, because every proposition about readers presupposes that *s* means what *o* meant.

#### 6.2.8 Proposition 8: exposure and time

The nominal saving of about 63 hours at 250 words per minute, or 60–66 hours across the sensitivity band (Section 5.6), is the one quantity bearing on the research question that the corpus measures directly. It is a real reduction in exposure. It is also an upper bound. Players skip many words in game text, especially when a voice track is intelligible (Lan et al., 2025, 2026), and if reading time follows propositions more than words, the realised saving would be smaller (Kintsch & Keenan, 1973, as widely described). A saving of time, moreover, is a benefit only if it comes without a loss of what the time was for; whether it does is the question of Propositions 1–7.

### 6.3 For and against shortened narrative dialogue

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

### 6.4 Limitations

The limitations of the corpus analysis were set out as threats to validity in Section 4.9. The limitations below concern the thesis as a whole.

**Depth of reading.** Many sources were read only at abstract level, and several only as bibliographic records (Appendix A). The chapter has cited each only for what that level supports, but some findings that bear directly on the propositions, including the reader-knowledge crossover (McNamara et al., 1996) and the pooled seductive-detail effects (Rey, 2012, as cited in Tislar & Steelman, 2021; Sundararajan & Adesope, 2020), are known here without their full methods or effect sizes. A reader with access to the full texts could tighten or loosen several of the statuses in Table 3.1.

**Missing standard sources.** The review did not include some sources that a conventional treatment would cite, among them reviews of reading rate and of working-memory capacity limits. The reading-rate range of 238–260 words per minute in Section 5.6 rests on Brysbaert's (2019) meta-analysis, read at abstract level; those figures are population means, so the absolute hours describe an average reader, not the spread between readers. The conclusion that the shortened corpus takes about a third of the time does not depend on the rate, but absolute hours do.

**One corpus, one procedure.** The corpus is one game's dialogue in English, shortened by one model family under one set of rules that changed between passes. It cannot speak for other genres, languages, models or rules.

**No readers.** The thesis contains no reader data. Every statement about what readers of the shortened corpus understand, remember or feel is a hypothesis derived from the literature. The single player report is not data and was not used as such.

**Producer and author.** The shortened lines and this thesis were both produced by models of the Claude family, at the direction of the same author. Measurement was by script, and the thesis makes no evaluative claim about the quality of the lines. But a reader should weigh the possibility that the framing of the questions favours the procedure, and the audit and experiment below require evaluators independent of the producing model.

**Theory as organiser.** The formal model of Chapter 3 is not fitted to any data. Its propositions are restatements of the literature, and the definitions of ρ and α depend on idea-unit annotation whose reliability for dialogue is unknown.

### 6.5 A design for testing meaning and readers

Two studies are needed, in order. The first estimates whether the shortened lines mean what their originals meant. The second, run on lines that pass the first, tests whether readers of the shortened dialogue understand and remember as much. The order matters: a reader experiment on unaudited material would confound the effect of brevity with the effect of errors (Proposition 7).

#### 6.5.1 Study 1: a blind line-level faithfulness audit

**Aim.** To estimate, with stated precision, the retained-meaning ratio ρ and the added-content ratios α and α_int (Section 3.2.3) for the corpus, by stratum, and to test the prediction of Proposition 7 that ρ falls and α rises as the kept ratio falls.

**Sampling.** A stratified random sample of lines, with strata defined by kind (cue, answer) crossed with the six original-length bins of Table 5.5, giving twelve strata. Voiced lines and each of the five parts are represented by proportional allocation within strata, and the four chunks accepted above the length cap are included in full as a known-exception stratum. Equal allocation across strata is preferable to proportional allocation, because the strata of most interest, the longest lines, are a small share of the corpus (3.7% for lines over 80 words). For a stratum of 100 lines and an observed rate of unfaithful lines near 10%, the half-width of a 95% confidence interval is about ±6 percentage points (normal approximation, derived); for 50 lines it is about ±8 points. The rate itself is unknown, and the sample size should be revisited after a pilot.

**Units of meaning.** For each sampled original, two trained annotators identify idea units, following the content-unit procedure of the pyramid method (Nenkova & Passonneau, 2004), and assign each to the functional classes of Section 3.1.3 (core, frame, link, procedure or consequence, elaboration, seductive, affect). A third annotator adjudicates disagreements. Unit weights may be equal or, for a subsample, derived from several independent human shortenings of the same line, as the pyramid method derives them from several summaries.

**Judgments.** For each idea unit, raters who did not identify the units judge whether the shortened line expresses it (retained), omits it (lost) or changes it (distorted). Raters also mark any content in the shortened line not supported by the original, distinguishing contradiction from unsupported addition (Ji et al., 2023). Each pair is also rated for preservation of the speaker's voice, fluency and, for answer lines, whether the set of shortened options remains as distinguishable as the original set, tested by asking raters to match each shortened option to its original.

**Blinding and controls.** Raters see each original with one candidate shortened version and are not told how it was produced. The candidate set includes, beside the corpus lines, control versions with a known deliberate omission or a known inserted claim, constructed by the researchers, so that each rater's sensitivity to the failures being counted can be measured and reported. Raters should be independent of the producing model; any automatic judge used alongside them should be of a different model family and validated against the human judgments before its outputs are reported.

**Automatic measure.** An entailment-based consistency score, computed sentence by sentence and aggregated as in the method shown to work best for inconsistency detection (Laban et al., 2022), is run on every line of the corpus, in both directions: from original to shortened (does the original support each shortened sentence, measuring additions) and from shortened to original (does the shortened text entail each original sentence, measuring omissions). Its agreement with the human judgments on the sample is reported. Because the best reported balanced accuracy of such methods is about 74% (Laban et al., 2022), the automatic score is used to rank lines for further human inspection, not to certify them. Overlap metrics such as ROUGE are not used as measures of faithfulness, because they measure resemblance to a reference rather than support by the source (Lin, 2004; Maynez et al., 2020).

**Agreement and analysis.** Inter-rater agreement is reported for unit identification and for each judgment. The primary outcomes are the estimated ρ, α and α_int per stratum with confidence intervals. The test of Proposition 7 is a regression of line-level ρ on kept ratio, with kind as a covariate. Thresholds for acceptable rates of loss and contradiction are value judgments and should be fixed before the audit, not after.

#### 6.5.2 Study 2: a reader experiment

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

#### 6.5.3 Preregistration

The following should be fixed and registered before data collection: the audit's sampling frame, unit-identification protocol, thresholds for acceptable loss and contradiction, and the rule for excluding lines from Study 2; the experiment's materials, items and their classification by answerability; the equivalence margins; the hypotheses and their directions; the exclusion criteria for participants; the analysis models; the correction for multiple comparisons; and the stopping rule. Outcomes not listed should be reported as exploratory.

### 6.6 What would change the conclusions

The design above is specific enough to say what results would change the conclusions of this thesis. If the audit found that the shortened lines retained their meaning at high rates across all strata, the main remaining uncertainty would concern readers, and Propositions 1 and 4 would carry most of the weight. If it found losses concentrated in the longest lines, the procedure, not the idea of shortening, would be at fault, and a higher length floor for long lines would be the indicated change. If the reader experiment found equivalence on content and a loss of transportation and affect, the answer to the research question for narrative would be that shorter text serves comprehension and memory as well, and does not serve the other ends for which narrative is read as well. If it found that low-knowledge readers were harmed and switched to the original when they were, the reader-chosen design would be vindicated as a practical answer to the reader-knowledge problem. None of these outcomes can be predicted with confidence from the evidence now available.

## Chapter 7 — Conclusion and Open Questions

### 7.1 The answer the evidence permits

The thesis asked whether, when the same meaning can be carried in fewer words, shorter text serves comprehension and memory as well as or better than verbose text, and under what conditions it stops doing so.

The answer the evidence permits is conditional, and its conditions concern meaning and readers more than length. For expository text, a shorter version that keeps the main points has produced memory for those points equal to or better than the full text, immediately and at one week (Reder & Anderson, 1980, Experiments 1–4; Newsom & Gaite, 1971), and removing embellishment has improved memory for main points beyond the effect of study time (Reder & Anderson, 1982). Where length was most nearly isolated, a cut of nearly two-thirds left comprehension unchanged (Enama et al., 2012). At six to twelve months, the one comparison available found no significant difference, near floor (Reder & Anderson, 1980, Experiment 7). The evidence therefore supports "as well as" more consistently than "better than", and supports neither beyond a week.

Shorter text stops serving readers, on the evidence reviewed, when what is removed is not elaboration but something the reader needs: an orienting frame placed first (Bransford & Johnson, 1972), an explicit link that a reader without domain knowledge cannot supply (Britton & Gülgöz, 1991; McNamara et al., 1996), or a procedural elaboration that supports a skill (Reder et al., 1986). It is predicted, though not yet shown on rewritten text, to stop serving readers when it removes wording that carries affect and style (Kensinger & Corkin, 2003; Miall & Kuiken, 1994), and when it compresses information more densely than readers can absorb (Jaeger, 2010). When the shortening is automatic, a prior condition applies: the shorter text must actually carry the same meaning, which earlier systems frequently failed to ensure and which grew less likely as compression increased (Maynez et al., 2020; Fabbri et al., 2021; Devaraj et al., 2021), even though instruction-tuned models have been judged highly faithful on news (Zhang et al., 2024).

The formal model of Chapter 3 compresses this into one statement. A shortened text serves a given reader at least as well as its original, for memory of content up to about a week, when it retains the units of meaning that reader needs, adds nothing that contradicts the original, removes predominantly elaboration and inessential detail rather than frame, links, procedure or affect, and stays above the density at which comprehension falls. Each of these conditions is about meaning, about the reader, or about both. The word count enters only as the reading time saved and as a risk factor for lost meaning.

### 7.2 What the corpus shows and does not show

The corpus analysis shows that a language model working under written rules and automatic checks reduced 44,526 lines of interactive narrative dialogue from 1,415,558 words to 476,575, a reduction of 66.3%, with every markup token preserved. It shows where the cuts fell: about 70% of the words of non-player lines and about 44% of the player's options, rising with original length from about half the words of lines of 11–20 words to about three-quarters of lines over 80 words. It shows that the base game and four expansions, shortened at different times, differ by at most 1.4 percentage points in reduction. At an assumed rate of 250 words per minute, it implies a nominal saving of about 63 of 94 hours of reading, an upper bound on any realised saving.

It does not show that any shortened line means what its original meant, that the lines are fluent and in character, or that readers understand, remember or enjoy them as well. No meaning was audited and no reader was tested. Every statement in this thesis about readers of the shortened corpus is a hypothesis, drawn from evidence on other materials and labelled as such.

### 7.3 What is supported, and what is not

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

### 7.4 Open questions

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

### 7.5 Closing

The opening of this thesis noted that the recommendation to write shorter rests on an assumption that is rarely tested directly. The evidence reviewed here tests it more than is usually acknowledged, and the tests mostly favour the assumption, within limits that are seldom stated with the recommendation: for main points, for expository text, for readers who can supply what was cut, and up to about a week. Outside those limits the evidence is thinner, and in places it points the other way.

Cheap machine shortening has turned a question about style into a practical one. A large narrative corpus can now be offered at a third of its length, with formal constraints verifiably met, and the corpus analysed here is an instance. Whether such a corpus serves its readers as well as its original is a question the corpus cannot answer about itself. The audit and the experiment specified in Chapter 6 can answer it, and until they are run, the honest description of the shortened corpus is that it is shorter, that it was produced with care for its form, and that whether it carries the same meaning to its readers is not yet known.

## References

Works cited only through a secondary source are not listed separately; the secondary source is listed and the in-text citation names both (APA 7, Section 8.6). This applies to Mandl et al. (1984), cited as in Reder et al. (1986), and Pagnoni et al. (2021), cited as in Laban et al. (2022). Where the reading level of a work listed here is below full text, Appendix A says so.

Ackerman, R., & Goldsmith, M. (2011). Metacognitive regulation of text learning: On screen versus on paper. *Journal of Experimental Psychology: Applied, 17*(1), 18–32. https://doi.org/10.1037/a0022086

Adesope, O. O., & Nesbit, J. C. (2012). Verbal redundancy in multimedia learning environments: A meta-analysis. *Journal of Educational Psychology, 104*(1), 250–263. https://doi.org/10.1037/a0026147

Alter, A. L., & Oppenheimer, D. M. (2009). Uniting the tribes of fluency to form a metacognitive nation. *Personality and Social Psychology Review, 13*(3), 219–235. https://doi.org/10.1177/1088868309341564

Baddeley, A. (2012). Working memory: Theories, models, and controversies. *Annual Review of Psychology, 63*, 1–29. https://doi.org/10.1146/annurev-psych-120710-100422

Bjork, E. L., & Bjork, R. A. (2023). Introducing desirable difficulties into practice and instruction: Obstacles and opportunities. In C. E. Overson, C. M. Hakala, L. L. Kordonowy, & V. A. Benassi (Eds.), *In their own words: What scholars and teachers want you to know about why and how to apply the science of learning in your academic setting* (pp. 19–[end page not confirmed]). Division 2, American Psychological Association.

Bjork, R. A. (1994). Memory and metamemory considerations in the training of human beings. In J. Metcalfe & A. P. Shimamura (Eds.), *Metacognition: Knowing about knowing* (pp. 185–205). MIT Press. https://doi.org/10.7551/mitpress/4561.003.0011

Bradshaw, G. L., & Anderson, J. R. (1982). Elaborative encoding as an explanation of levels of processing. *Journal of Verbal Learning and Verbal Behavior, 21*(2), 165–174. https://doi.org/10.1016/S0022-5371(82)90531-X

Brainerd, C. J., & Reyna, V. F. (2002). Fuzzy-trace theory and false memory. *Current Directions in Psychological Science, 11*(5), 164–169. https://doi.org/10.1111/1467-8721.00192

Bransford, J. D., Barclay, J. R., & Franks, J. J. (1972). Sentence memory: A constructive versus interpretive approach. *Cognitive Psychology, 3*(2), 193–209. https://doi.org/10.1016/0010-0285(72)90003-5

Bransford, J. D., & Johnson, M. K. (1972). Contextual prerequisites for understanding: Some investigations of comprehension and recall. *Journal of Verbal Learning and Verbal Behavior, 11*(6), 717–726. https://doi.org/10.1016/S0022-5371(72)80006-9

Britton, B. K., & Gülgöz, S. (1991). Using Kintsch's computational model to improve instructional text: Effects of repairing inference calls on recall and cognitive structures. *Journal of Educational Psychology, 83*(3), 329–345. https://doi.org/10.1037/0022-0663.83.3.329

Brysbaert, M. (2019). How many words do we read per minute? A review and meta-analysis of reading rate. *Journal of Memory and Language, 109*, Article 104047. https://doi.org/10.1016/j.jml.2019.104047

Chandler, P., & Sweller, J. (1991). Cognitive load theory and the format of instruction. *Cognition and Instruction, 8*(4), 293–332. https://doi.org/10.1207/s1532690xci0804_2

Clinton, V. (2019). Reading from paper compared to screens: A systematic review and meta-analysis. *Journal of Research in Reading, 42*(2), 288–325. https://doi.org/10.1111/1467-9817.12269

Craik, F. I. M., & Tulving, E. (1975). Depth of processing and the retention of words in episodic memory. *Journal of Experimental Psychology: General, 104*(3), 268–294. https://doi.org/10.1037/0096-3445.104.3.268

Crossley, S. A., Skalicky, S., & Dascalu, M. (2019). Moving beyond classic readability formulas: New methods and new models. *Journal of Research in Reading, 42*(3–4), 541–561. https://doi.org/10.1111/1467-9817.12283

Crossley, S. A., Skalicky, S., Dascalu, M., McNamara, D. S., & Kyle, K. (2017). Predicting text comprehension, processing, and familiarity in adult readers: New approaches to readability formulas. *Discourse Processes, 54*(5–6), 340–359. https://doi.org/10.1080/0163853X.2017.1296264

Daneman, M., & Carpenter, P. A. (1980). Individual differences in working memory and reading. *Journal of Verbal Learning and Verbal Behavior, 19*(4), 450–466. https://doi.org/10.1016/S0022-5371(80)90312-6

Daneman, M., & Merikle, P. M. (1996). Working memory and language comprehension: A meta-analysis. *Psychonomic Bulletin & Review, 3*(4), 422–433. https://doi.org/10.3758/BF03214546

de Jong, T. (2010). Cognitive load theory, educational research, and instructional design: Some food for thought. *Instructional Science, 38*(2), 105–134. https://doi.org/10.1007/s11251-009-9110-0

Delgado, P., Vargas, C., Ackerman, R., & Salmerón, L. (2018). Don't throw away your printed books: A meta-analysis on the effects of reading media on reading comprehension. *Educational Research Review, 25*, 23–38. https://doi.org/10.1016/j.edurev.2018.09.003

Devaraj, A., Marshall, I., Wallace, B., & Li, J. J. (2021). Paragraph-level simplification of medical texts. In *Proceedings of the 2021 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies* (pp. 4972–4984). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.naacl-main.395

Diemand-Yauman, C., Oppenheimer, D. M., & Vaughan, E. B. (2011). Fortune favors the bold (and the italicized): Effects of disfluency on educational outcomes. *Cognition, 118*(1), 111–115. https://doi.org/10.1016/j.cognition.2010.09.012

Dodell-Feder, D., & Tamir, D. I. (2018). Fiction reading has a small positive impact on social cognition: A meta-analysis. *Journal of Experimental Psychology: General, 147*(11), 1713–1727. https://doi.org/10.1037/xge0000395

Duggan, G. B., & Payne, S. J. (2009). Text skimming: The process and effectiveness of foraging through text under time pressure. *Journal of Experimental Psychology: Applied, 15*(3), 228–242. https://doi.org/10.1037/a0016995

Duggan, G. B., & Payne, S. J. (2011). Skim reading by satisficing: Evidence from eye tracking. In *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems* (pp. 1141–1150). ACM. https://doi.org/10.1145/1978942.1979114

Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J., & Willingham, D. T. (2013). Improving students' learning with effective learning techniques: Promising directions from cognitive and educational psychology. *Psychological Science in the Public Interest, 14*(1), 4–58. https://doi.org/10.1177/1529100612453266

Ebbinghaus, H. (1913). *Memory: A contribution to experimental psychology* (H. A. Ruger & C. E. Bussenius, Trans.). Teachers College, Columbia University. (Original work published 1885)

Enama, M. E., Hu, Z., Gordon, I., Costner, P., Ledgerwood, J. E., Grady, C., & the VRC 306 and 307 Consent Study Teams. (2012). Randomization to standard and concise informed consent forms: Development of evidence-based consent practices. *Contemporary Clinical Trials, 33*(5), 895–902. https://doi.org/10.1016/j.cct.2012.04.005

Ericsson, K. A., & Kintsch, W. (1995). Long-term working memory. *Psychological Review, 102*(2), 211–245. https://doi.org/10.1037/0033-295X.102.2.211

Fabbri, A. R., Kryściński, W., McCann, B., Xiong, C., Socher, R., & Radev, D. (2021). SummEval: Re-evaluating summarization evaluation. *Transactions of the Association for Computational Linguistics, 9*, 391–409. https://doi.org/10.1162/tacl_a_00373

Flesch, R. (1948). A new readability yardstick. *Journal of Applied Psychology, 32*(3), 221–233. https://doi.org/10.1037/h0057532

Flory, J., & Emanuel, E. (2004). Interventions to improve research participants' understanding in informed consent for research: A systematic review. *JAMA, 292*(13), 1593–1601. https://doi.org/10.1001/jama.292.13.1593

Garner, R., Gillingham, M. G., & White, C. S. (1989). Effects of "seductive details" on macroprocessing and microprocessing in adults and children. *Cognition and Instruction, 6*(1), 41–57. https://doi.org/10.1207/s1532690xci0601_2

Gibson, E., Futrell, R., Piantadosi, S. T., Dautriche, I., Mahowald, K., Bergen, L., & Levy, R. (2019). How efficiency shapes human language. *Trends in Cognitive Sciences, 23*(5), 389–407. https://doi.org/10.1016/j.tics.2019.02.003

Goyal, T., Li, J. J., & Durrett, G. (2022). *News summarization and evaluation in the era of GPT-3* (arXiv:2209.12356v2). arXiv. https://doi.org/10.48550/arXiv.2209.12356

Graesser, A. C., Singer, M., & Trabasso, T. (1994). Constructing inferences during narrative text comprehension. *Psychological Review, 101*(3), 371–395. https://doi.org/10.1037/0033-295X.101.3.371

Green, M. C., & Brock, T. C. (2000). The role of transportation in the persuasiveness of public narratives. *Journal of Personality and Social Psychology, 79*(5), 701–721. https://doi.org/10.1037/0022-3514.79.5.701

Grice, H. P. (1975). Logic and conversation. In P. Cole & J. L. Morgan (Eds.), *Syntax and semantics: Vol. 3. Speech acts* (pp. 41–58). Academic Press. https://doi.org/10.1163/9789004368811_003

Guidroz, T., Ardila, D., Li, J., Mansour, A., Jhun, P., Gonzalez, N., Ji, X., Sanchez, M., Kakarmath, S., Bellaiche, M. M. J., Garrido, M. Á., Ahmed, F., Choudhary, D., Hartford, J., Xu, C., Serrano Echeverria, H. J., Wang, Y., Shaffer, J., Cao, E., … Duong, Q. (2025). *LLM-based text simplification and its effect on user comprehension and cognitive load* (arXiv:2505.01980). arXiv. https://doi.org/10.48550/arXiv.2505.01980

Hidi, S., & Anderson, V. (1986). Producing written summaries: Task demands, cognitive operations, and implications for instruction. *Review of Educational Research, 56*(4), 473–493. https://doi.org/10.3102/00346543056004473

Jaeger, T. F. (2010). Redundancy and reduction: Speakers manage syntactic information density. *Cognitive Psychology, 61*(1), 23–62. https://doi.org/10.1016/j.cogpsych.2010.02.002

Jarvella, R. J. (1971). Syntactic processing of connected speech. *Journal of Verbal Learning and Verbal Behavior, 10*(4), 409–416. https://doi.org/10.1016/S0022-5371(71)80040-3

Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y. J., Madotto, A., & Fung, P. (2023). Survey of hallucination in natural language generation. *ACM Computing Surveys, 55*(12), 1–38. https://doi.org/10.1145/3571730

Just, M. A., & Carpenter, P. A. (1992). A capacity theory of comprehension: Individual differences in working memory. *Psychological Review, 99*(1), 122–149. https://doi.org/10.1037/0033-295X.99.1.122

Kalyuga, S. (2007). Expertise reversal effect and its implications for learner-tailored instruction. *Educational Psychology Review, 19*(4), 509–539. https://doi.org/10.1007/s10648-007-9054-3

Kalyuga, S., Ayres, P., Chandler, P., & Sweller, J. (2003). The expertise reversal effect. *Educational Psychologist, 38*(1), 23–31. https://doi.org/10.1207/S15326985EP3801_4

Kensinger, E. A. (2009). Remembering the details: Effects of emotion. *Emotion Review, 1*(2), 99–113. https://doi.org/10.1177/1754073908100432

Kensinger, E. A., & Corkin, S. (2003). Memory enhancement for emotional words: Are emotional words more vividly remembered than neutral words? *Memory & Cognition, 31*(8), 1169–1180. https://doi.org/10.3758/BF03195800

Kidd, D. C., & Castano, E. (2013). Reading literary fiction improves theory of mind. *Science, 342*(6156), 377–380. https://doi.org/10.1126/science.1239918

Kimble, J. (1996–1997). Writing for dollars, writing to please. *The Scribes Journal of Legal Writing, 6*, 1–[end page not confirmed].

Kintsch, W. (1988). The role of knowledge in discourse comprehension: A construction-integration model. *Psychological Review, 95*(2), 163–182. https://doi.org/10.1037/0033-295X.95.2.163

Kintsch, W. (1998). *Comprehension: A paradigm for cognition*. Cambridge University Press.

Kintsch, W., & Keenan, J. (1973). Reading rate and retention as a function of the number of propositions in the base structure of sentences. *Cognitive Psychology, 5*(3), 257–274. https://doi.org/10.1016/0010-0285(73)90036-4

Kintsch, W., & van Dijk, T. A. (1978). Toward a model of text comprehension and production. *Psychological Review, 85*(5), 363–394. https://doi.org/10.1037/0033-295X.85.5.363

Kintsch, W., Welsch, D., Schmalhofer, F., & Zimny, S. (1990). Sentence memory: A theoretical analysis. *Journal of Memory and Language, 29*(2), 133–159. https://doi.org/10.1016/0749-596X(90)90069-C

Kintsch, W., & Yarbrough, J. C. (1982). Role of rhetorical structure in text comprehension. *Journal of Educational Psychology, 74*(6), 828–834. https://doi.org/10.1037/0022-0663.74.6.828

Knight, K., & Marcu, D. (2000). Statistics-based summarization — step one: Sentence compression. In *Proceedings of the Seventeenth National Conference on Artificial Intelligence (AAAI-00)*. AAAI Press.

Knight, K., & Marcu, D. (2002). Summarization beyond sentence extraction: A probabilistic approach to sentence compression. *Artificial Intelligence, 139*(1), 91–107. https://doi.org/10.1016/S0004-3702(02)00222-9

Kruger, J.-L., & Steyn, F. (2014). Subtitles and eye tracking: Reading and performance. *Reading Research Quarterly, 49*(1), 105–120. https://doi.org/10.1002/rrq.59

Kryscinski, W., McCann, B., Xiong, C., & Socher, R. (2020). Evaluating the factual consistency of abstractive text summarization. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)* (pp. 9332–9346). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.750

Laban, P., Schnabel, T., Bennett, P. N., & Hearst, M. A. (2022). SummaC: Re-visiting NLI-based models for inconsistency detection in summarization. *Transactions of the Association for Computational Linguistics, 10*, 163–177. https://doi.org/10.1162/tacl_a_00453

Lan, H., Kruger, J.-L., & Richardson, M. (2026). The impact of task demand on subtitle reading in video games: An eye-tracking study. *Applied Psycholinguistics, 47*, Article e10. https://doi.org/10.1017/S0142716426100605

Lan, H., Liao, S., Kruger, J.-L., & Richardson, M. J. (2025). Processing written language in video games: An eye-tracking study on subtitled instructions. *Journal of Eye Movement Research, 18*(5), Article 44. https://doi.org/10.3390/jemr18050044

Leppink, J., Paas, F., Van der Vleuten, C. P. M., Van Gog, T., & Van Merriënboer, J. J. G. (2013). Development of an instrument for measuring different types of cognitive load. *Behavior Research Methods, 45*(4), 1058–1072. https://doi.org/10.3758/s13428-013-0334-1

Lin, C.-Y. (2004). ROUGE: A package for automatic evaluation of summaries. In *Text Summarization Branches Out* (pp. 74–81). Association for Computational Linguistics. https://aclanthology.org/W04-1013/

Mangen, A., Olivier, G., & Velay, J.-L. (2019). Comparing comprehension of a long text read in print book and on Kindle: Where in the text and when in the story? *Frontiers in Psychology, 10*, Article 38. https://doi.org/10.3389/fpsyg.2019.00038

Mar, R. A. (2011). The neural bases of social cognition and story comprehension. *Annual Review of Psychology, 62*, 103–134. https://doi.org/10.1146/annurev-psych-120709-145406

Mar, R. A., & Oatley, K. (2008). The function of fiction is the abstraction and simulation of social experience. *Perspectives on Psychological Science, 3*(3), 173–192. https://doi.org/10.1111/j.1745-6924.2008.00073.x

Masson, M. E. J., & Waldron, M. A. (1994). Comprehension of legal contracts by non-experts: Effectiveness of plain language redrafting. *Applied Cognitive Psychology, 8*(1), 67–85. https://doi.org/10.1002/acp.2350080107

Mayer, R. E., Bove, W., Bryman, A., Mars, R., & Tapangco, L. (1996). When less is more: Meaningful learning from visual and verbal summaries of science textbook lessons. *Journal of Educational Psychology, 88*(1), 64–73. https://doi.org/10.1037/0022-0663.88.1.64

Mayer, R. E., Heiser, J., & Lonn, S. (2001). Cognitive constraints on multimedia learning: When presenting more material results in less understanding. *Journal of Educational Psychology, 93*(1), 187–198. https://doi.org/10.1037/0022-0663.93.1.187

Mayer, R. E., & Johnson, C. I. (2008). Revising the redundancy principle in multimedia learning. *Journal of Educational Psychology, 100*(2), 380–386. https://doi.org/10.1037/0022-0663.100.2.380

Mayer, R. E., & Moreno, R. (2003). Nine ways to reduce cognitive load in multimedia learning. *Educational Psychologist, 38*(1), 43–52. https://doi.org/10.1207/S15326985EP3801_6

Maynez, J., Narayan, S., Bohnet, B., & McDonald, R. (2020). On faithfulness and factuality in abstractive summarization. In *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics* (pp. 1906–1919). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.acl-main.173

McDonald, A. M., & Cranor, L. F. (2008). The cost of reading privacy policies. *I/S: A Journal of Law and Policy for the Information Society, 4*(3), 543–[end page not confirmed].

McGaugh, J. L. (2004). The amygdala modulates the consolidation of memories of emotionally arousing experiences. *Annual Review of Neuroscience, 27*, 1–28. https://doi.org/10.1146/annurev.neuro.27.070203.144157

McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction, 14*(1), 1–43. https://doi.org/10.1207/s1532690xci1401_1

Meyer, A., Frederick, S., Burnham, T. C., Guevara Pinto, J. D., Boyer, T. W., Ball, L. J., Pennycook, G., Ackerman, R., Thompson, V. A., & Schuldt, J. P. (2015). Disfluent fonts don't help people solve math problems. *Journal of Experimental Psychology: General, 144*(2), e16–e30. https://doi.org/10.1037/xge0000049

Miall, D. S., & Kuiken, D. (1994). Foregrounding, defamiliarization, and affect: Response to literary stories. *Poetics, 22*(5), 389–407. https://doi.org/10.1016/0304-422X(94)00011-5

Nenkova, A., & Passonneau, R. (2004). Evaluating content selection in summarization: The pyramid method. In *Proceedings of the Human Language Technology Conference of the North American Chapter of the Association for Computational Linguistics: HLT-NAACL 2004* (pp. 145–152). Association for Computational Linguistics. https://aclanthology.org/N04-1019/

Newsom, R. S., & Gaite, A. J. H. (1971). Prose learning: Effects of pretesting and reduction of passage length. *Psychological Reports, 28*(1), 123–129. https://doi.org/10.2466/pr0.1971.28.1.123

Nishimura, A., Carey, J., Erwin, P. J., Tilburt, J. C., Murad, M. H., & McCormick, J. B. (2013). Improving understanding in the research informed consent process: A systematic review of 54 interventions tested in randomized control trials. *BMC Medical Ethics, 14*, Article 28. https://doi.org/10.1186/1472-6939-14-28

Obar, J. A., & Oeldorf-Hirsch, A. (2020). The biggest lie on the internet: Ignoring the privacy policies and terms of service policies of social networking services. *Information, Communication & Society, 23*(1), 128–147. https://doi.org/10.1080/1369118X.2018.1486870

Oksa, A., Kalyuga, S., & Chandler, P. (2010). Expertise reversal effect in using explanatory notes for readers of Shakespearean text. *Instructional Science, 38*(3), 217–236. https://doi.org/10.1007/s11251-009-9109-6

Oppenheimer, D. M., Diemand-Yauman, C., & Vaughan, E. B. (2010). Fortune favors the bold (and the italicized): Effects of disfluency on educational outcomes. *Proceedings of the Annual Meeting of the Cognitive Science Society, 32*.

Paas, F., Renkl, A., & Sweller, J. (2003). Cognitive load theory and instructional design: Recent developments. *Educational Psychologist, 38*(1), 1–4. https://doi.org/10.1207/S15326985EP3801_1

Panero, M. E., Weisberg, D. S., Black, J., Goldstein, T. R., Barnes, J. L., Brownell, H., & Winner, E. (2016). Does reading a single passage of literary fiction really improve theory of mind? An attempt at replication. *Journal of Personality and Social Psychology, 111*(5), e46–e54. https://doi.org/10.1037/pspa0000064

Pernice, K. (2017, November 12). *F-shaped pattern of reading on the web: Misunderstood, but still relevant (even on mobile)*. Nielsen Norman Group. https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/

Piantadosi, S. T., Tily, H., & Gibson, E. (2011). Word lengths are optimized for efficient communication. *Proceedings of the National Academy of Sciences, 108*(9), 3526–3529. https://doi.org/10.1073/pnas.1012551108

Rachev, N. R. (2025). *Spontaneous construction of causally relevant spatial models: Bulgarian replication of the model-type effect* [Preregistered replication project]. OSF. https://doi.org/10.17605/osf.io/bu3gm

Rayner, K. (1998). Eye movements in reading and information processing: 20 years of research. *Psychological Bulletin, 124*(3), 372–422. https://doi.org/10.1037/0033-2909.124.3.372

Rayner, K., Schotter, E. R., Masson, M. E. J., Potter, M. C., & Treiman, R. (2016). So much to read, so little time: How do we read, and can speed reading help? *Psychological Science in the Public Interest, 17*(1), 4–34. https://doi.org/10.1177/1529100615623267

Reber, R., & Schwarz, N. (1999). Effects of perceptual fluency on judgments of truth. *Consciousness and Cognition, 8*(3), 338–342. https://doi.org/10.1006/ccog.1999.0386

Reber, R., Schwarz, N., & Winkielman, P. (2004). Processing fluency and aesthetic pleasure: Is beauty in the perceiver's processing experience? *Personality and Social Psychology Review, 8*(4), 364–382. https://doi.org/10.1207/s15327957pspr0804_3

Reder, L. M. (1980). The role of elaboration in the comprehension and retention of prose: A critical review. *Review of Educational Research, 50*(1), 5–53. https://doi.org/10.3102/00346543050001005

Reder, L. M., & Anderson, J. R. (1980). A comparison of texts and their summaries: Memorial consequences. *Journal of Verbal Learning and Verbal Behavior, 19*(2), 121–134. https://doi.org/10.1016/S0022-5371(80)90122-X

Reder, L. M., & Anderson, J. R. (1982). Effects of spacing and embellishment on memory for the main points of a text. *Memory & Cognition, 10*(2), 97–102. https://doi.org/10.3758/BF03209210

Reder, L. M., Charney, D. H., & Morgan, K. I. (1986). The role of elaborations in learning a skill from an instructional text. *Memory & Cognition, 14*(1), 64–78. https://doi.org/10.3758/BF03209230

Rello, L., Baeza-Yates, R., Dempere-Marco, L., & Saggion, H. (2013). Frequent words improve readability and short words improve understandability for people with dyslexia. In *Human-Computer Interaction – INTERACT 2013* (Lecture Notes in Computer Science, Vol. 8120, pp. 203–219). Springer. https://doi.org/10.1007/978-3-642-40498-6_15

Rey, G. D. (2012). A review of research and a meta-analysis of the seductive detail effect. *Educational Research Review, 7*(3), 216–237. https://doi.org/10.1016/j.edurev.2012.05.003

Reyna, V. F., & Brainerd, C. J. (1995). Fuzzy-trace theory: An interim synthesis. *Learning and Individual Differences, 7*(1), 1–75. https://doi.org/10.1016/1041-6080(95)90031-4

Reyna, V. F., Corbin, J. C., Weldon, R. B., & Brainerd, C. J. (2016). How fuzzy-trace theory predicts true and false memories for words, sentences, and narratives. *Journal of Applied Research in Memory and Cognition, 5*(1), 1–9. https://doi.org/10.1016/j.jarmac.2015.12.003

Sachs, J. S. (1967). Recognition memory for syntactic and semantic aspects of connected discourse. *Perception & Psychophysics, 2*(9), 437–442. https://doi.org/10.3758/BF03208784

Schnotz, W., & Kürschner, C. (2007). A reconsideration of cognitive load theory. *Educational Psychology Review, 19*(4), 469–508. https://doi.org/10.1007/s10648-007-9053-4

Siddharthan, A. (2014). A survey of research on text simplification. *ITL – International Journal of Applied Linguistics, 165*(2), 259–298. https://doi.org/10.1075/itl.165.2.06sid

Slamecka, N. J., & Graf, P. (1978). The generation effect: Delineation of a phenomenon. *Journal of Experimental Psychology: Human Learning and Memory, 4*(6), 592–604. https://doi.org/10.1037/0278-7393.4.6.592

Sperber, D., & Wilson, D. (1986). *Relevance: Communication and cognition*. Harvard University Press.

Sundararajan, N., & Adesope, O. (2020). Keep it coherent: A meta-analysis of the seductive details effect. *Educational Psychology Review, 32*(3), 707–734. https://doi.org/10.1007/s10648-020-09522-4

Sweller, J. (2010). Element interactivity and intrinsic, extraneous, and germane cognitive load. *Educational Psychology Review, 22*(2), 123–138. https://doi.org/10.1007/s10648-010-9128-5

Szarkowska, A., & Gerber-Morón, O. (2018). Viewers can keep up with fast subtitles: Evidence from eye movements. *PLOS ONE, 13*(6), Article e0199331. https://doi.org/10.1371/journal.pone.0199331

Tislar, K. L., & Steelman, K. S. (2021). Inconsistent seduction: Addressing confounds and methodological issues in the study of the seductive detail effect. *Brain and Behavior, 11*(9), Article e2322. https://doi.org/10.1002/brb3.2322

Towler, A., Kraiger, K., Sitzmann, T., Van Overberghe, C., Cruz, J., Ronen, E., & Stewart, D. (2008). The seductive details effect in technology-delivered instruction. *Performance Improvement Quarterly, 21*(2), 65–86. https://doi.org/10.1002/piq.20023

van Laer, T., de Ruyter, K., Visconti, L. M., & Wetzels, M. (2014). The extended transportation-imagery model: A meta-analysis of the antecedents and consequences of consumers' narrative transportation. *Journal of Consumer Research, 40*(5), 797–817. https://doi.org/10.1086/673383

Wang, Z., Ardasheva, Y., Carbonneau, K., & Liu, Q. (2021). Testing the seductive details effect: Does the format or the amount of seductive details matter? *Applied Cognitive Psychology, 35*(3), 761–774. https://doi.org/10.1002/acp.3801

Weissgerber, S. C., Brunmair, M., & Rummer, R. (2021). Null and void? Errors in meta-analysis on perceptual disfluency and recommendations to improve meta-analytical reproducibility. *Educational Psychology Review, 33*(3), 1221–1247. https://doi.org/10.1007/s10648-020-09579-1

Xie, H., Zhou, Z., & Liu, Q. (2018). Null effects of perceptual disfluency on learning outcomes in a text-based educational context: A meta-analysis. *Educational Psychology Review, 30*(3), 745–771. https://doi.org/10.1007/s10648-018-9442-x

Xu, W., Callison-Burch, C., & Napoles, C. (2015). Problems in current text simplification research: New data can help. *Transactions of the Association for Computational Linguistics, 3*, 283–297. https://doi.org/10.1162/tacl_a_00139

Xu, W., Napoles, C., Pavlick, E., Chen, Q., & Callison-Burch, C. (2016). Optimizing statistical machine translation for text simplification. *Transactions of the Association for Computational Linguistics, 4*, 401–415. https://doi.org/10.1162/tacl_a_00107

Zhang, T., Ladhak, F., Durmus, E., Liang, P., McKeown, K., & Hashimoto, T. B. (2024). Benchmarking large language models for news summarization. *Transactions of the Association for Computational Linguistics, 12*, 39–57. https://doi.org/10.1162/tacl_a_00632

Zipf, G. K. (1949). *Human behavior and the principle of least effort: An introduction to human ecology*. Addison-Wesley.

Zwaan, R. A. (1994). Effect of genre expectations on text comprehension. *Journal of Experimental Psychology: Learning, Memory, and Cognition, 20*(4), 920–933. https://doi.org/10.1037/0278-7393.20.4.920

Zwaan, R. A., & Radvansky, G. A. (1998). Situation models in language comprehension and memory. *Psychological Bulletin, 123*(2), 162–185. https://doi.org/10.1037/0033-2909.123.2.162

## Appendix A — Source Verification Ledger

This thesis follows a strict rule: no source is cited as if it had been checked unless it was. This appendix records the level at which each work in the reference list was read, and the research-note file in which the reading is recorded, so that a reader or examiner can see how much weight each citation bears. The checks were made in a separate research pass that recorded, for each source, what was read and from where. Several publishers refused automated access, so many sources were read only as abstracts or records, and the levels are conservative.

Note files are cited by number: **01** memory and comprehension; **02** cognitive load; **03** summaries and elaboration; **04** readability, fluency and efficiency; **05** simplification and faithfulness; **06** narrative and screen reading.

**Levels.**

- **Full text read.** The body of the work was opened and the cited content checked against it. Where only part was read, the entry says which part.
- **Abstract or publisher page read.** The abstract, publisher page or an index record carrying the abstract was read; the body was not. Claims attributed to these works are confined to what such pages establish.
- **Record located.** The bibliographic record was confirmed but the content was not read. Such works are cited only for widely documented content, and no specific figure is attributed to them.
- **Secondary only.** A figure or finding is known only from another work's report of it. These are cited as "(X, as cited in Y)".

### A.1 Full text read (39)

- Bjork & Bjork (2023), 03. The authors' essay; paraphrased without page locators. Only the first page (p. 19) and the reference-list page (p. 27) were seen in a form that fixes pagination, so the end page is not confirmed.
- Bransford & Johnson (1972), 03. Experiments I–IV.
- de Jong (2010), 02.
- Devaraj, Marshall, Wallace & Li (2021), 05.
- Ebbinghaus (1885/1913), 01. Section 29 locator.
- Fabbri et al. (2021), 05.
- Goyal, Li & Durrett (2022), 05. arXiv preprint.
- Guidroz et al. (2025), 05. arXiv preprint by the developers of the system studied; flagged as such in the text.
- Jaeger (2010), 04. Read in part.
- Ji et al. (2023), 05.
- Kimble (1996–1997), 04. Practitioner compilation; end page not confirmed.
- Kintsch, Welsch, Schmalhofer & Zimny (1990), 01. Abstract, Experiment 1 method and results, Figure 2 discussion, footnote 2; simulation sections skimmed. Sample sizes not extracted.
- Knight & Marcu (2000), 05. Abstract, decision-based model, Evaluation section, Figure 5, Table 1; page range not confirmed.
- Kryscinski, McCann, Xiong & Socher (2020), 05.
- Laban, Schnabel, Bennett & Hearst (2022), 05.
- Lan, Kruger & Richardson (2026), 06. The comprehension and enjoyment results were not in the portion read.
- Lan, Liao, Kruger & Richardson (2025), 06. About the first 100,000 of 123,000 characters (abstract, methods, results, discussion). The middle initial of the fourth author is unconfirmed.
- Leppink, Paas, Van der Vleuten, Van Gog & Van Merriënboer (2013), 02.
- Lin (2004), 05.
- Maynez, Narayan, Bohnet & McDonald (2020), 05.
- Mayer & Moreno (2003), 03 (one section read in full); 02 (abstract). Cited for the authors' summary of their own studies.
- McDonald & Cranor (2008), 04. The paper gives both 244 hours (Table 7) and about 201 hours (Section 4); both are reported. End page not confirmed; no DOI.
- Miall & Kuiken (1994), 06. Introduction, Studies 1–4, related analyses, conclusions, from the authors' copy.
- Nenkova & Passonneau (2004), 05.
- Nishimura et al. (2013), 04. The extended-discussion effect differs between abstract and results; both are reported.
- Oppenheimer, Diemand-Yauman & Vaughan (2010), 03. Conference version; the source of the disfluency figures.
- Pernice (2017), 06. Practitioner report, labelled as such; no statistics.
- Piantadosi, Tily & Gibson (2011), 04.
- Reder & Anderson (1980), 03. All seven experiments. The 6–12-month result (.595 against .575) was not significant.
- Reder & Anderson (1982), 03.
- Reder, Charney & Morgan (1986), 03. Abstract, introduction and later discussion; the method and results sections of the two main experiments were not read.
- Rello, Baeza-Yates, Dempere-Marco & Saggion (2013), 05. The INTERACT paper.
- Reyna, Corbin, Weldon & Brainerd (2016), 01.
- Szarkowska & Gerber-Morón (2018), 06. Methods and results of both experiments and the general discussion; about the first 100,000 of 132,000 characters.
- Tislar & Steelman (2021), 02. Also the source of the secondary figures for Rey (2012) and Sundararajan & Adesope (2020).
- Weissgerber, Brunmair & Rummer (2021), 03. Abstract, introduction and discussion; about the first 100,000 of 125,000 characters.
- Xu, Callison-Burch & Napoles (2015), 05.
- Xu, Napoles, Pavlick, Chen & Callison-Burch (2016), 05. Table 7 coefficients deliberately not quoted because the table layout was broken in the copy read.
- Zhang et al. (2024), 05.

### A.2 Abstract or publisher page read (65)

- Ackerman & Goldsmith (2011), 06.
- Adesope & Nesbit (2012), 02. Pooled effect sizes not available.
- Alter & Oppenheimer (2009), 04.
- Brysbaert (2019), 00.
- Baddeley (2012), 01.
- Brainerd & Reyna (2002), 01.
- Britton & Gülgöz (1991), 03.
- Chandler & Sweller (1991), 02.
- Clinton (2019), 06.
- Craik & Tulving (1975), 03.
- Crossley, Skalicky & Dascalu (2019), 04.
- Crossley, Skalicky, Dascalu, McNamara & Kyle (2017), 04.
- Daneman & Merikle (1996), 01.
- Delgado, Vargas, Ackerman & Salmerón (2018), 06.
- Dodell-Feder & Tamir (2018), 06.
- Duggan & Payne (2009), 06.
- Duggan & Payne (2011), 06. The full title should be checked against the ACM record.
- Dunlosky, Rawson, Marsh, Nathan & Willingham (2013), 03.
- Enama et al. (2012), 04. Equivalence, not superiority; consent process included staff discussion.
- Ericsson & Kintsch (1995), 01.
- Flory & Emanuel (2004), 04.
- Garner, Gillingham & White (1989), 02.
- Gibson et al. (2019), 04. An erratum exists (*23*(12), 1087).
- Graesser, Singer & Trabasso (1994), 06.
- Green & Brock (2000), 06.
- Hidi & Anderson (1986), 03.
- Just & Carpenter (1992), 01.
- Kalyuga (2007), 02. The p. 515 quotation is taken from de Jong (2010).
- Kalyuga, Ayres, Chandler & Sweller (2003), 02.
- Kensinger (2009), 06.
- Kensinger & Corkin (2003), 06. The *Memory & Cognition* paper.
- Kidd & Castano (2013), 06.
- Kintsch (1988), 01.
- Kintsch & van Dijk (1978), 01.
- Kintsch & Yarbrough (1982), 03.
- Kruger & Steyn (2014), 06.
- Mangen, Olivier & Velay (2019), 06.
- Mar (2011), 06.
- Mar & Oatley (2008), 06.
- Masson & Waldron (1994), 04.
- Mayer, Bove, Bryman, Mars & Tapangco (1996), 03.
- Mayer, Heiser & Lonn (2001), 02.
- Mayer & Johnson (2008), 02.
- McGaugh (2004), 06.
- McNamara, Kintsch, Songer & Kintsch (1996), 03. Sample sizes not available.
- Meyer et al. (2015), 03, 04.
- Newsom & Gaite (1971), 03.
- Obar & Oeldorf-Hirsch (2020), 04. Published online 2018.
- Oksa, Kalyuga & Chandler (2010), 02.
- Panero et al. (2016), 06.
- Rayner (1998), 01. Fixation and span figures not available at this level.
- Rayner, Schotter, Masson, Potter & Treiman (2016), 01. Source of the typical rate of about 250 words per minute.
- Reber & Schwarz (1999), 04.
- Reber, Schwarz & Winkielman (2004), 04.
- Reder (1980), 03.
- Schnotz & Kürschner (2007), 02.
- Siddharthan (2014), 05.
- Slamecka & Graf (1978), 03.
- Sundararajan & Adesope (2020), 02. Moderators cited from the abstract; pooled *g* values only as cited in Tislar & Steelman (2021). The overall *g* of −0.33 and the transfer *g* are not used.
- Sweller (2010), 02. Crossref gives "load" in the singular in the title.
- Towler et al. (2008), 02.
- van Laer, de Ruyter, Visconti & Wetzels (2014), 06. Pooled estimates not available.
- Wang, Ardasheva, Carbonneau & Liu (2021), 02. The participants' description (middle school, mean age about 17) should be checked in the original.
- Zwaan (1994), 06.
- Zwaan & Radvansky (1998), 01.

### A.3 Record located (19)

- Bjork (1994), 03. Cited for the origin of the term "desirable difficulties" only.
- Bradshaw & Anderson (1982), 03. Characterised only through Reder et al. (1986); other descriptions conflict, and the conflict is noted in the text.
- Bransford, Barclay & Franks (1972), 01. No figures given.
- Daneman & Carpenter (1980), 01. Correlation values not verified; none given.
- Diemand-Yauman, Oppenheimer & Vaughan (2011), 03, 04. Named as the journal version; its figures are cited to Oppenheimer et al. (2010).
- Flesch (1948), 04. Existence of the formula only.
- Grice (1975), 04. Quantity maxim paraphrased as widely reported, not quoted.
- Jarvella (1971), 01. No figures given.
- Kintsch (1998), 01. Framework only.
- Kintsch & Keenan (1973), 01. The regression equation, seen only in lecture slides, is deliberately not reported; the finding is cited only as "widely described".
- Knight & Marcu (2002), 05. Cited for the work; figures are from the 2000 precursor.
- Paas, Renkl & Sweller (2003), 02. Cited only as quoted in de Jong (2010).
- Rachev (2025), 01. Named in note 01 as the replication of Bransford et al. (1972) listed in the FORRT replication atlas, with its DOI; the study itself was not read. The title and author's full name were confirmed by the second writer from the OSF registration record, which is dated 24 November 2023; the year 2025 follows the atlas listing and should be confirmed against the OSF project before submission.
- Rey (2012), 02. All figures only as cited in Tislar & Steelman (2021).
- Reyna & Brainerd (1995), 01. Background only.
- Sachs (1967), 01. No figures given.
- Sperber & Wilson (1986), 04. First edition; the 1995 second edition was not checked.
- Xie, Zhou & Liu (2018), 03. Named as the meta-analysis reanalysed by Weissgerber et al. (2021); no Xie figures are used.
- Zipf (1949), 04.

### A.4 Secondary only (not in the reference list)

Following APA 7, works known only through another source are not given their own reference entries; the citing source is listed instead.

- Mandl et al. (1984), as cited in Reder et al. (1986), 03. The finding that elaborated texts helped only highly knowledgeable readers is Reder et al.'s characterisation.
- Pagnoni et al. (2021), as cited in Laban et al. (2022), 05. The figure of inconsistent summaries in more than 70% of cases is Laban et al.'s report.

Figures cited from secondary reports of works that do have entries are: Rey (2012) and Sundararajan & Adesope (2020), as cited in Tislar & Steelman (2021); Paas et al. (2003) and Kalyuga (2007, p. 515), as quoted in de Jong (2010); and the "up to 30%" inconsistency figure, as cited in Kryscinski et al. (2020).

### A.5 Sources deliberately not cited

The research notes record the following works but advise against citing them, or record them at a level that does not support the use an earlier draft made of them: Gernsbacher (1990); Keenan, MacWhinney & Mayhew (1977); Klare (1974, 1976); Kühl & Eitel (2016); Rello, Baeza-Yates, Bott & Saggion (2013); Reder (1982); Shardlow (2014). Several standard sources that a conventional treatment would cite, including reviews of reading rate and of short-term memory capacity, are not in the notes and are therefore not cited. In consequence, the reading-rate band of 238–260 words per minute used in Chapter 5 is presented as a sensitivity range around the typical rate given by Rayner et al. (2016), not as a verified range.

### A.6 Corpus records

The corpus figures in Chapters 1, 4 and 5 were computed by a measurement script from the project's records of the exported dialogue and its final shortened text. They are primary data, not citations, and are not listed in the references. Facts about the procedure (the number of passes, lines per pass, chunk sizes, rules, checks, the four chunks accepted above the length cap, and the resources used in the third pass) are taken from the project's records of the shortening runs. The game, its setting and its publisher are not named.

### A.7 Items to confirm before submission

- Read the full texts of the abstract-level sources on which the propositions of Chapter 3 lean most: McNamara et al. (1996), Britton & Gülgöz (1991), Enama et al. (2012), Green & Brock (2000) and Kensinger & Corkin (2003).
- Retrieve the pooled effect sizes of Rey (2012), Sundararajan & Adesope (2020) and Adesope & Nesbit (2012) from the originals.
- Confirm end pages for Kimble (1996–1997), McDonald & Cranor (2008) and Bjork & Bjork (2023), and the page range of Knight & Marcu (2000).
- Confirm the year of Rachev (2025) and read the study.
- Confirm the middle initial of the last author of Lan et al. (2025) and the full title of Duggan & Payne (2011).
- Read Brysbaert (2019) in full to confirm the 238 and 260 words-per-minute means and report the spread between readers.
