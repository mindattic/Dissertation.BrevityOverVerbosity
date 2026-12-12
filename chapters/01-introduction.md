# Chapter 1: Introduction

## 1.1 The question

Most writing could be shorter. Style manuals, plain-language guidance and the conversational norm of saying no more than the exchange requires all recommend it. The recommendation rests on an assumption that is rarely tested directly: that a reader who meets the same meaning in fewer words loses nothing by it, and may gain. This thesis treats that assumption as an empirical question:

> When the same meaning can be carried in fewer words, does shorter text serve comprehension and memory as well as or better than verbose text, and under what conditions does it stop doing so?

The question has two parts, and the second is not an afterthought. Brevity has well-described ways of failing. A summary can drop the one fact the reader needed. A terse explanation can leave out a causal link that a newcomer cannot supply. A plain paraphrase of a vivid line can keep its proposition and lose its effect. A machine asked to shorten can add something that was never in the source. A useful answer therefore has to say not only whether shorter text helps on average, but for which readers, which kinds of content, which measures of comprehension or memory, and at which delays.

The phrase "the same meaning" also needs care. If meaning is identified with wording, no shorter text can have the same meaning, and the question is empty. Comprehension research offers a more useful definition. Readers represent a text at several levels, and the level that governs later recall and use is the propositions the text expresses and the situation those propositions describe, not the words in which they arrive (Kintsch, 1988; Kintsch & van Dijk, 1978; Zwaan & Radvansky, 1998). On that account, two texts can carry the same meaning when they express the same propositions and support the same situation model, even if one uses far fewer words. Whether a particular shortening achieves that is itself an empirical matter, and the literature on automatic summarisation shows that it often does not (Maynez et al., 2020).

## 1.2 Why it matters

### 1.2.1 Reading time

Reading takes time in proportion to what there is to read, and that time cannot simply be compressed by reading faster. A review of the evidence on reading speed concluded that readers are unlikely to double or triple their normal rate (around 250 words per minute, to 500–750) without losing comprehension, that skimming yields only moderate comprehension, and that the route to faster reading without loss is to become a more skilled language user, not to adopt a speed-reading technique (Rayner et al., 2016). If that is right, the only general way to spend less time reading a given message is for the message to contain fewer words. Whether that saving comes at a cost to understanding is the question this thesis addresses.

The scale of the potential saving depends on the text. For the corpus analysed in later chapters, the difference between the original and shortened versions is roughly 939,000 words. At an assumed 250 words per minute, the rate used by Rayner et al. (2016) as a typical value, that is the difference between about 94 hours and about 32 hours of reading. Such figures measure exposure, not comprehension. They show what is at stake; they do not show that anything is gained.

### 1.2.2 A documented case: consent and terms of service

One domain in which the cost of length has been measured is the mandatory text people are asked to accept: privacy policies, terms of service and research consent forms. Using the 75 most popular websites and an assumed rate of 250 words per minute, McDonald and Cranor (2008) estimated that a single privacy policy takes about 8 to 12 minutes to read. Their Table 7 gives a point estimate of 244 hours a year per person to read the policies of the sites a typical user visits (range 181–304), although their Section 4 states the figure as approximately 201 hours; the paper is inconsistent on this point, and the estimate is model-based and specific to the United States in 2008. In an experimental survey, Obar and Oeldorf-Hirsch (2020) had 543 participants join a fictitious social network. Seventy-four per cent skipped the privacy policy by choosing a "quick join" option; among those who opened it, mean reading time was 73 seconds for a policy that should have taken about half an hour, and 98% missed deliberately planted clauses in the terms of service.

These studies show that long mandatory text is frequently not read, which means its additional words reach few readers. They do not show that shorter text would be read or understood. The consent-form literature comes closer. In a randomized comparison within two vaccine trials, readers of consent forms with an average of 63% fewer words scored as well on comprehension as readers of the standard forms (Enama et al., 2012), and a systematic review of randomized trials found that enhanced consent forms, which often but not always were shorter, improved understanding (Nishimura et al., 2013). Section 2.4 examines this evidence and its limits, including an earlier review in which form changes alone were often ineffective (Flory & Emanuel, 2004).

### 1.2.3 Machine shortening is now cheap

Until recently, rewriting a long text to carry the same meaning in fewer words required a skilled human editor, and doing it at the scale of a book or a large body of documentation was expensive. Instruction-tuned large language models have changed that. In a human evaluation of news summarisation, zero-shot summaries from an instruction-tuned model were judged faithful to their source in nearly all cases and were preferred about as often as summaries written by freelance writers (Zhang et al., 2024). In a randomized study with 4,563 participants, text rewritten by a language model under explicit meaning-preservation constraints raised multiple-choice comprehension accuracy by 3.9 percentage points over the originals (Guidroz et al., 2025). Earlier systems, by contrast, frequently introduced content not supported by the source (Maynez et al., 2020), and pushing a simplification model toward shorter output traded away completeness and increased invented content (Devaraj et al., 2021).

Cheap shortening makes the research question practical. If shorter text serves readers as well, large bodies of text could be offered in shortened form at little cost. If it serves them worse in specific conditions, those conditions need to be known before the practice spreads. In either case, the faithfulness of the shortening and the comprehension of the shortened text are separate questions, and both need evidence.

## 1.3 What is and is not claimed

The thesis frames a question rather than defending a position. Chapter 2 sets out evidence for and against the benefit of shorter text at comparable weight, reports design, sample and effect sizes where the sources give them, and states the level at which each source was read. Conclusions are limited to what the cited research supports. Statements that go further are labelled as hypotheses or open questions.

Three distinctions recur throughout.

**Brevity is not simplification or summarisation, although it overlaps with both.** Text simplification is usually defined as reducing linguistic complexity while retaining the original information and meaning, and it can include *elaborative* modification, which adds words (Siddharthan, 2014). Summarisation omits peripheral information. The question here concerns texts that express the same central content in fewer words; much of the relevant evidence, however, comes from studies of summaries or simplifications in which length was changed together with other properties. Where a study confounds length with layout, vocabulary, structure or medium, that is noted.

**Being read is not being understood, and being understood is not being remembered.** Some evidence concerns whether text is read at all (Obar & Oeldorf-Hirsch, 2020), some concerns comprehension measured immediately, and some concerns memory after a delay. A finding at one of these levels does not establish the others.

**Text measures are not reader measures.** Readability formulas, overlap metrics and the corpus statistics reported in this thesis describe text. Comprehension and memory are properties of readers, and can be established only by testing readers.

## 1.4 Scope and exclusions

The thesis concerns continuous text read silently by adults for comprehension: expository prose, instructions, legal and consent documents, and narrative, including dialogue read on screen. Some of the evidence comes from school students and from listening rather than reading; where it does, that is stated.

The following are outside its scope:

- **Speed reading and reading-rate training.** They are discussed only as evidence that time cannot be saved by reading the same text faster (Rayner et al., 2016).
- **Typography and legibility.** Font manipulations appear only as evidence on processing fluency and "desirable difficulty" (Section 2.3.7 and Section 2.5.4).
- **Writing summaries as a study strategy.** The evidence that learner-generated summarisation is of limited utility (Dunlosky et al., 2013) concerns producing summaries, not reading them, and is not evidence about shorter text as such.
- **Texts whose wording is the object**, such as poetry, liturgy or quotation read for its form. Section 2.7 considers what is lost when style is removed, but the thesis does not ask whether such texts should be shortened.
- **Persuasion and preference** as ends in themselves. They enter only where they bear on comprehension or memory, for example the finding that easily processed statements are judged more likely to be true (Reber & Schwarz, 1999).
- **Translation and learning to read.** Studies of readers with specific difficulties are included where they bound a claim (Rello et al., 2013), but the thesis does not review reading development or second-language reading.

## 1.5 The corpus analysis

The empirical part of the thesis is descriptive. It analyses a corpus of interactive narrative dialogue from a commercial role-playing game and four expansions: lines spoken by non-player characters, narration of scenes and gestures, and the answers a player chooses between. Every line in scope was shortened by a large language model, working conversation by conversation under written rules that required the meaning, names, facts and the content of each player choice to be kept and that set target lengths by kind of line; people wrote the rules, ran the automatic checks, reviewed exceptions and approved releases, but did not rewrite lines. The corpus comprises 44,526 lines, reduced from 1,415,558 words to 476,575, a reduction of 66.3%.

The corpus suits the question in two ways. It is large, so the distribution of cuts across kinds of line can be described with some precision. And it is narrative dialogue read on screen at the reader's own pace, which is the setting in which several of the boundary conditions identified in Chapter 2 apply: readers control their pace (de Jong, 2010), on-screen reading carries a small comprehension cost for expository text but not, on current evidence, for narrative (Clinton, 2019; Delgado et al., 2018), players skip a large share of the words in game text (Lan et al., 2025, 2026), and dialogue carries character voice and emotion that propositional measures do not capture (Kensinger & Corkin, 2003; Miall & Kuiken, 1994).

What the corpus analysis can show is limited and should be stated at the outset. It can show how much text was removed, how the removal was distributed across kinds of line and parts of the corpus, and whether structural elements survived. It cannot show that the shortened lines carry the same meaning as the originals, and it cannot show that readers of the shortened text understand or remember as much. Those are claims about meaning and about readers, and the corpus contains neither a meaning-preservation audit of every line nor any reader data. Chapter 2 identifies the evidence that bears on those claims; Chapters 6 and 7 state what would be needed to test them.

## 1.6 A note on sources

The literature review is built on a defined set of sources, each checked in a separate research pass that recorded how far it was read (see the Statement on Sources and Method). Many sources were available only as abstracts, because the publisher's full text could not be retrieved; several older papers were available only as bibliographic records. The review cites each source only for what the level of reading supports. For example, several classic studies of verbatim memory are cited for findings that are widely documented, with no figures attributed to them, while studies read in full are reported with their designs, samples and statistics. Where a figure is known only from another paper's report, it is attributed to that report. This makes some passages more cautious than a conventional review would be. The caution is intended: a review of whether fewer words can carry the same meaning should not itself attribute to its sources more than they were seen to say.

## 1.7 Structure of the thesis

**Chapter 2** reviews the literature in seven parts. Section 2.1 describes the levels at which text is held in memory and how fast each fades. Section 2.2 covers the capacity limits of working memory and cognitive load theory, including the evidence on redundant and seductive material and the main critiques of that evidence. Section 2.3 examines direct comparisons of texts with their summaries, the effects of added detail and elaboration, the value of orienting context, the interaction between text coherence and reader knowledge, and the literature on effortful processing. Section 2.4 reviews readability formulas, plain-language rewriting and consent-form trials. Section 2.5 considers accounts of efficiency in language and the effects of processing fluency on judgment. Section 2.6 reviews automatic shortening and the measurement of faithfulness. Section 2.7 covers narrative engagement, style, emotion and reading on screen, including eye-tracking studies of text in games. Section 2.8 synthesises the review in a table of conditions under which fewer words help, make no measurable difference, or hurt, and lists the questions the literature leaves open.

**Chapter 3** states a formal model of the question. It defines a text, its idea units, the kept ratio, the compression ratio and a retained-meaning ratio, and restates the conditions of Table 2.1 as testable propositions, each tied to its sources.

**Chapter 4** describes the method of the corpus analysis: the source text, the shortening procedure and its rules, the automatic checks, the measures, the provenance of the data and the threats to validity.

**Chapter 5** reports the corpus analysis: the overall reduction, its distribution across kinds of line, voicing and parts of the corpus, the relation between original length and amount cut, reading-time estimates and the preservation of markup.

**Chapter 6** discusses the corpus results against the propositions of Chapter 3 and the conditions of Chapter 2, distinguishing what the evidence supports from what remains hypothesis, sets out the limitations, and specifies an audit of meaning and a preregistrable reader experiment that would test the remaining hypotheses.

**Chapter 7** concludes, states the answer to the research question that the evidence permits, and lists the questions that remain open.
