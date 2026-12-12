# Brevity over Verbosity

**Download:** [PDF](https://raw.githubusercontent.com/mindattic/Dissertation.BrevityOverVerbosity/main/exports/Brevity%20over%20Verbosity.pdf) &middot; [Word](https://raw.githubusercontent.com/mindattic/Dissertation.BrevityOverVerbosity/main/exports/Brevity%20over%20Verbosity.docx)
### Fewer Words, Retained Meaning, and the Limits of Human Memory

_by MindAttic_

## Abstract

People read with a small working memory and remember the gist of what they read far better than its wording. This paper argues that, within limits it states, text that carries the same meaning in fewer words serves comprehension and memory better than verbose text, and that the saving in reading time is large enough to matter. It reviews the evidence on the capacity of short-term and working memory, on how readers reduce text to its gist, and on the costs of extraneous and irrelevant material. The most direct evidence comes from comparisons of full texts with summaries written to keep their main points, in which the summaries were remembered better, including at six to twelve months, and from work on the coherence principle and on seductive details. It then sets out the counter-evidence: context that a reader needs cannot be cut without harm, the coherence findings concern irrelevant material only, and deeper, more effortful processing can aid retention. From both it defines *meaning-preserving brevity*: removing words that are irrelevant, redundant or decorative while keeping every fact, every piece of needed context, and the voice of the text. The paper then reports a case study in which that definition was applied at scale: 44,526 lines of dialogue from a commercial narrative video game, 1.42 million words, were rewritten by language models under written rules and mechanical checks to 477 thousand words (66.3% fewer), cutting estimated reading time from about 94 hours to 32. The case study shows what such a method can guarantee (no line lost, no structural element broken, every change recorded and reversible by the reader) and what it cannot (that meaning survived every cut). It closes with a design for the experiment that would test the case study's central assumption: that readers of the shorter text remember what matters as well as or better than readers of the original.

## Statement on Authorship and Method

This paper was drafted by an AI model (Claude, working as a Claude Code agent) at the request of its author, MindAttic, who directed the case study it reports.

**Literature.** The review rests on a small, deliberately checked set of sources. Each was located by a separate research pass that recorded how far it was actually read. Most were read at the level of the abstract or publisher page, one in full, and several only as bibliographic records. Appendix A gives the level for every source, and the text confines each claim to what that level supports. Where a source was expected to support a claim and did not, or could not be checked, the paper says so or leaves the claim out. One intended source, on fuzzy-trace theory, is omitted for that reason.

**Case study.** The case study's figures were computed from the project's own records: the exported dialogue, the shortened text, the rules the rewriting followed, the checks applied, and the logs of the run that produced its latest release. The game is not named. Its proper nouns are replaced in quoted examples where they would identify it, which changes no word count.

**What this paper is not.** It is not an experiment on readers. The case study measures text, not memory. Its claims about memory are inferences from the literature, and Chapter 7 describes the experiment that would test them.

## Chapter 1 — Introduction

### 1.1 The cost of words

Every word a reader meets costs time, and it costs attention. A reader moving through English prose silently reads about 238 words a minute for non-fiction and about 260 for fiction, most adults falling between 175 and 300 (Brysbaert, 2019). At those rates a million words is roughly 65 hours of reading. Writers rarely count that cost. A paragraph that could be a sentence is paid for by every reader, every time it is read.

The cost in attention is less obvious and more important. Readers do not store text. They hold a few pieces of it at a time in a small working memory, build a representation of what it means, and keep the meaning while the wording fades (Kintsch & van Dijk, 1978; Sachs, 1967). Words that do not contribute to that meaning still pass through the same narrow channel. They compete for it.

### 1.2 The question

This paper asks a practical question with a psychological answer: *when the same meaning can be carried in fewer words, does the shorter text serve the reader better, and if so, when does it stop doing so?*

The intuition that it does is old. It underlies style manuals, plain-language rules and the conversational norm that one should not say more than is required (Grice, 1975). An intuition is not evidence, however, and brevity has well-known failure modes: the telegraphic note that only its writer can read, the summary that drops the one fact the reader needed, the instruction that assumes context the reader lacks.

### 1.3 Thesis

> Text that keeps its meaning and the context its reader needs, in fewer words, is read faster and, on the available evidence, understood and remembered as well or better than the verbose original. The benefit comes from removing what is irrelevant, redundant or decorative, not from cutting what carries meaning, and the line between the two has to be drawn deliberately and checked.
>
The paper calls this *meaning-preserving brevity*, and distinguishes it from compression for its own sake.

### 1.4 Approach

The paper has two parts.

**A review** (Chapters 2 to 4). Chapter 2 sets out the memory constraints under which reading happens. Chapter 3 gathers the evidence that fewer words can carry the same meaning better. Chapter 4 gathers the evidence against, and the limits, and from them draws the definition of meaning-preserving brevity.

**A case study** (Chapters 5 and 6). A narrative video game ships 1.42 million words of dialogue, about 94 hours of reading. Chapter 5 describes a method that rewrote 44,526 of its lines under explicit rules derived from the definition, with language models as the writers and mechanical checks as the gate. Chapter 6 reports what it achieved, and where it failed.

Chapter 7 discusses what the case study can and cannot show, and specifies the reader experiment it calls for. Chapter 8 concludes.

### 1.5 Scope

The paper concerns continuous text read for understanding: narrative, dialogue, explanation and instruction. It does not concern reference text that is searched rather than read (codes, specifications, legal instruments), where completeness and exact wording may matter more than ease of reading, or texts whose wording is itself the point (poetry, liturgy, quotation). The case study treated the last category as an exception, and Chapter 5 explains how.

## Chapter 2 — The Memory Constraints on Reading

### 2.1 A small store, measured in chunks

Miller (1956) collected evidence that people can make absolute judgements along one dimension with a span "in the neighborhood of seven" categories, and that immediate memory span is "about seven items". His more lasting point was that the limit is on *chunks*, not on raw information: by recoding material into larger meaningful units, people hold far more of it in the same span. Cowan (2001), controlling for rehearsal and chunking, argued that the true limit is lower, about four chunks within a range of three to five, and proposed that it is a limit on the focus of attention.

Neither figure is a limit on words. A familiar phrase can be one chunk; an unfamiliar technical term may be several. What the figures establish is that the store in which a reader assembles the meaning of a sentence is small, and that how much it holds depends on how efficiently the material can be grouped into meaningful units.

### 2.2 Working memory as a workspace

Baddeley and Hitch (1974) proposed that short-term memory is better understood as a *working* memory: a limited system that holds and manipulates information during tasks such as comprehension, made up of a controlling executive and specialised stores. Baddeley (2000) added an *episodic buffer*, a limited-capacity store that binds information from the other components and from long-term memory into integrated episodes. For reading, the model's relevance is that the same limited system must hold the words just read, retrieve what they refer to, and integrate them with what came before.

### 2.3 Readers keep the gist

Kintsch and van Dijk (1978) modelled text comprehension as a cycle constrained by working memory. In each cycle the reader processes a few propositions, keeps a few in a buffer to connect with the next, and builds a *text base*. Macro-operations then reduce that text base to its *macrostructure*, the gist. In their model, recall and summaries are partly reconstructed from that macrostructure rather than read back from a stored copy.

Sachs (1967) showed the same asymmetry experimentally. Listeners heard passages and were then tested on a sentence they had heard earlier. After 80 to 160 intervening syllables, their recognition of changes in the sentence's *form* (its syntax) fell to near chance, while their detection of changes in its *meaning* stayed high. The wording of a sentence is lost within seconds. Its meaning is kept. The materials in that study were spoken and the delays short, so it shows that meaning outlasts wording, not by itself that fewer words aid memory.

### 2.4 Load that does not serve learning

Cognitive load theory applies these limits to instruction. Sweller (1988) argued that conventional means-ends problem solving occupies so much working-memory capacity that little remains for acquiring the schemas that constitute learning. Sweller, van Merriënboer and Paas (1998), consulted here only at the level of the bibliographic record and a summary of its abstract, extended the argument to instructional design generally: instruction should be designed to reduce the working-memory load that does not contribute to schema construction. The theory's domain is instruction and problem solving rather than reading for pleasure, and it has been criticised as hard to falsify; this paper uses it only for its central and widely accepted claim.

### 2.5 What follows for text

Taken together, these results describe a reader who:

- assembles meaning a few chunks at a time in a small, shared workspace;
- keeps the meaning and lets the wording go; and
- can be slowed or diverted by material that occupies that workspace without contributing to the meaning being built.

None of this says that shorter is better. It says what any word costs: workspace and time, spent whether or not the word contributes. Chapter 3 asks what happens when the words that do not contribute are removed.

## Chapter 3 — Evidence That Fewer Words Can Carry Meaning Better

### 3.1 Summaries against full texts

The most direct test of the thesis compares a text with a shorter version written to keep its main points. Reder and Anderson (1980) made that comparison with college textbook chapters. Readers of the summaries did better than readers of the full chapters on questions about the main points and on inference questions. They also did better at learning related new material afterwards, and they answered faster. The advantage held at intervals of twenty minutes, one week and six to twelve months, and it held even when the main points of the full text were underlined for its readers. This account is taken from the paper's abstract; the test materials and samples were not checked. The summaries were written to convey the main points, and the advantage is on those points: the study does not show that summaries preserve everything a full text contains.

### 3.2 When less is more

Mayer, Bove, Bryman, Mars and Tapangco (1996) compared, in three experiments with 163 college students, a short summary of a science lesson with the full textbook lesson, with or without that summary attached. The summary, made of short captions with simple illustrations, produced recall of the steps of the process explained and transfer to new problems that were as good as or better than either version containing the full text. The comparison is not a pure test of shortened prose, because the summary was visual as well as verbal. It shows that the extra words of the full lesson did not add to what students learned and could subtract from it.

### 3.3 The coherence principle

Mayer's research programme generalised this into the *coherence principle*: people learn more deeply when extraneous material is excluded than when it is included. Mayer (2009) reports that excluding extraneous material improved performance on 13 of 14 transfer tests, with a median effect size of d = 0.97. Mayer and Fiorella (2014) report support in 23 of 23 tests, with a median d = 0.86. These are large effects. They come, however, from tallies the authors compiled, mostly of short multimedia lessons from the same laboratory, and they concern material that is *extraneous* to the lesson, not material that is relevant but long-winded. Mayer notes that the effect may be larger for learners with less prior knowledge or less working-memory capacity.

### 3.4 Seductive details

A particular kind of extraneous material is the interesting but irrelevant detail added to engage the reader. Harp and Mayer (1998), in four experiments with 357 undergraduates, found that science passages containing such *seductive details* led to fewer main ideas recalled and fewer solutions to transfer problems. They proposed that the details activate inappropriate schemas around which readers then organise the lesson. A later meta-analysis of 58 studies (Sundararajan & Adesope, 2020), located here only as a record, reports that seductive details lower learning outcomes, but the literature is not uniform, and this paper does not rely on effect sizes it could not retrieve.

### 3.5 Needless complexity is also judged

Oppenheimer (2006) studied the reader's judgement rather than the reader's memory. Across three experiments, needlessly complex texts led readers to judge their authors as *less* intelligent, an effect mediated by the fluency with which the text was processed. A fourth experiment found the same for a hard-to-read font, and a fifth showed the effect reversed when readers were given an obvious irrelevant cause for the difficulty. The study concerns complexity of vocabulary rather than length, and judgement rather than comprehension. It is relevant because verbose text is often defended on the grounds that it sounds more authoritative, and in these experiments it did not.

### 3.6 Time

The last piece of evidence is arithmetic. Silent reading of English runs at about 238 words a minute for non-fiction and 260 for fiction (Brysbaert, 2019). Reading time is therefore close to proportional to word count, and every word removed is time returned to every reader. Unlike the effects above, this one needs no experiment, and it compounds: a text read by many people, or a long text read once, multiplies even a small cut into hours.

### 3.7 What the evidence supports

The evidence supports a specific claim, not a general one. Removing material that does not carry the text's meaning (the extraneous, the decorative, the merely interesting) can improve recall of what matters and transfer to new problems, and it always saves time. A summary written to keep the main points can be remembered better than the full text, for months. The evidence does not show that removing *meaning-bearing* material is harmless. Chapter 4 shows that it is not.

## Chapter 4 — Limits and Counter-Evidence

### 4.1 Context cannot be cut

Bransford and Johnson (1972) gave readers passages that were hard to interpret without knowing what they were about. Context supplied *before* a passage raised both rated comprehension and recall. The same context supplied *after* it did not help. The study shows that some words, those that tell the reader what the text is about, are not overhead: they are what makes the rest intelligible. A shortening that removes them may save time and lose everything else.

### 4.2 Effort can help retention

Craik and Lockhart (1972) argued that how well material is retained depends on the depth at which it is processed: the more a reader analyses meaning, the better it is kept. Bjork and Bjork (2011), consulted only as a record, argue that some difficulties introduced into learning, such as spacing and retrieval practice, improve long-term retention, and call them *desirable difficulties*. Neither line of work tests shorter wording. Both warn against the inference that easier reading always means better memory. A text that is quick to read because it has been stripped of the material a reader needs to think with may be processed more shallowly, not more efficiently.

### 4.3 The other half of the maxim

Grice's (1975) maxim of quantity is often quoted for its second half: do not make a contribution more informative than is required. Its first half is the opposite instruction: make it as informative as is required. Brevity that breaks the first half is not a virtue. The maxim is a norm for cooperative conversation, not evidence, and it is cited here only because it states the balance this paper argues for.

### 4.4 Whose working memory

The coherence effects in Chapter 3 may be larger for readers with less prior knowledge or less working-memory capacity (Mayer & Fiorella, 2014). The same observation cuts the other way: an expert reader may lose little to extraneous material, and a summary pitched at a novice may omit links an expert would have used. The benefit of brevity is not uniform across readers.

### 4.5 Limits of the evidence

The supporting evidence has its own limits, set out in Chapter 3 and gathered here:

- The strongest direct comparison (Reder & Anderson, 1980) used summaries written by hand to keep main points, and was read here at the level of its abstract.
- The coherence effect sizes are author-compiled and drawn mostly from one laboratory's short multimedia lessons.
- The seductive-details literature is mixed, and its meta-analytic effect size was not retrieved.
- The "less is more" comparison (Mayer et al., 1996) used visual summaries.
- The memory-capacity results (Miller, 1956; Cowan, 2001) are about chunks, not words, and none of the memory studies cited tests narrative dialogue.

### 4.6 A working definition

Combining Chapters 3 and 4 gives the definition this paper uses.

> **Meaning-preserving brevity** removes words that are irrelevant to the text's purpose, redundant with what the reader already has, or decorative, while keeping every fact the reader needs (including any a later part of the text relies on), the context that makes the text intelligible, and the voice in which it is written. It applies least to text whose wording is itself the content.
>
The definition has an operational consequence. Whether a word is decorative or load-bearing cannot be decided by counting. It needs judgement, made one passage at a time, against explicit rules. And because judgement fails, the result needs checks, a record of what was changed, and a way back to the original. Chapter 5 describes a method built on exactly those requirements.

## Chapter 5 — A Method for Meaning-Preserving Brevity at Scale

### 5.1 The corpus

The case study is a commercial narrative role-playing video game whose story is told almost entirely in written dialogue: lines spoken by non-player characters, narration describing scenes and gestures, and the answers the player chooses between. Across a base campaign and four story expansions, the lines the method shortened total 1,416,557 words. At 250 words a minute, a rate between Brysbaert's (2019) averages for non-fiction and fiction, that is about 94 hours of reading.

The text is player-facing narrative. Players read it to follow a story and to make choices that change it. It therefore falls squarely in the scope of Chapter 1: continuous text read for understanding, by many readers, with real costs in time and attention. It also contains the exceptions the definition names: prayers, poems and quoted scripture, whose wording is the point.

### 5.2 Requirements from the definition

The method was built to satisfy the definition in Section 4.6 under four constraints of its own: the text had to be rewritten, not merely truncated; the work had to be done at a scale no human editor could afford; nothing could change the game's behaviour, its choices or its structure; and the reader had to be able to return to the original at any moment.

### 5.3 Context in

Each line was exported with what a human editor would need to judge it: whether it is spoken by a character or chosen by the player, who speaks it, the line shown just before it, and the conversation it belongs to. Lines were rewritten a conversation at a time (split only above 120 lines or 4,000 words), never in isolation. This addresses Section 4.1 directly. A line can only be judged decorative or load-bearing in context, and a fact a later line depends on can only be kept by a writer who can see the later line.

### 5.4 Rules written down

The rewriting was done by language models under a single written instruction. Its rules translate the definition into decisions a writer can apply.

**Keep.** The meaning; every name, place, task-relevant fact and number; each speaker's voice and the setting's tone; anything that tells the player what a choice leads to (stances, threats, promises, and labels such as "[Lie]" at the start of an answer); and every embedded formatting element.

**Length.** Character lines: 20 to 40% of the original, near 20% for most, with more words only for explanation (lore, instructions, how something works) or emotional weight (a confession, a death, a turning point), and spent there. Description of gestures and scenery: a few words. Player answers: about 50%, so that options remain distinguishable. Lines already short: unchanged rather than damaged.

**Fluency.** Every line must read as natural English in the speaker's voice: no telegraphic fragments, no clauses glued with semicolons or colons, no swapping a word for a flatter synonym of the same length, no plainer substitute for the setting's own terms. Cut whole flourishes and restated context rather than squeezing every sentence. Keep prayers, poems and quoted scripture close to whole.

**Coherence.** The conversation must still follow: keep any fact, name or answer a later line relies on.

The length targets are the only place where the method sets a number. Everything else is judgement, bounded by the keep and coherence rules. The fluency rules were not in the first version. They were added after readers reported that the first release had cut too far (Section 6.4).

### 5.5 Gates that check form

Some properties can be checked by a machine, and every rewrite was checked for all of them, whoever wrote it. Every line must come back, none empty, and every embedded formatting element (a name placeholder, a gender-dependent word, a hover link, a narration marker) must survive exactly, the same number of times. A rewrite that failed was rejected and the original kept. A separate check, run by the writer, reported the share of words kept and failed any chunk whose character lines kept more than 30% overall, so that the writer had to tighten its longest lines. The length check is applied to a whole chunk, not a line, so that one line can keep its explanation while another is cut to a few words.

These gates check form. They cannot check meaning. Section 6.5 shows what that costs.

### 5.6 A ledger and a way back

Every accepted rewrite was appended to a cache keyed by a hash of the original text and the version of the rules. Three things follow. Only new or changed lines are ever rewritten. A change to the rules cannot silently mix old and new rewrites. And because entries are appended, never overwritten, every release can be rebuilt and compared with the one before it, line by line, before and after. Each release publishes that comparison.

The shortened text is applied while the game runs, in memory, over the original. One key switches it off and restores the original text immediately, even mid-conversation. The reader keeps the final judgement: any line can be checked against its original in place.

### 5.7 Production

Two production paths fed the same gates. The earlier releases sent conversations to a language model through a batch interface. The latest release exported the 5,446 new or changed lines (157,058 words, in 257 conversation chunks) and had them rewritten by 24 language-model agents working one after another, each on ten or eleven chunks, each instructed to write every line by hand, never by script or truncation. Each agent ran the length check on its own output, and the coordinating process re-ran it independently on every chunk. The run took about 3.1 hours of agent time.

Four chunks finished above their length cap, all for the same reason: they contained passages wrapped in a formatting element whose contents must survive verbatim, and in one case those protected passages alone held more words than the cap allowed for the whole chunk. In each, the unprotected text was cut to about the target. They were accepted, because meeting the cap would have meant breaking a rule that matters more.

## Chapter 6 — Case Study Results

### 6.1 Words and reading time

The method shortened 44,526 lines. Word counts include only lines that came back shorter; lines left unchanged are excluded from every figure.

| Part of the game | Lines | Words before | Words after | Words cut |
|---|---|---|---|---|
| Base campaign | 26,731 | 871,482 | 291,209 | 66.6% |
| Expansion 1 | 5,034 | 151,359 | 51,523 | 66.0% |
| Expansion 2 | 3,638 | 106,906 | 37,321 | 65.1% |
| Expansion 3 | 4,384 | 138,765 | 46,783 | 66.3% |
| Expansion 4 | 4,739 | 148,045 | 50,363 | 66.0% |
| **All** | **44,526** | **1,416,557** | **477,199** | **66.3%** |

Reading time depends on the rate assumed. Across the range of Brysbaert's (2019) adult averages:

| Reading rate | Before | After | Saved |
|---|---|---|---|
| 238 words a minute (non-fiction average) | 99.2 h | 33.4 h | 65.8 h |
| 250 words a minute (used in this paper) | 94.4 h | 31.8 h | 62.6 h |
| 260 words a minute (fiction average) | 90.8 h | 30.6 h | 60.2 h |

These figures describe the corpus, not a player. A player reads only the lines their choices reach, some more than once, at their own speed.

### 6.2 By kind of line

| Kind of line | Words before | Words after | Cut |
|---|---|---|---|
| Character lines and narration | 1,231,762 | 372,800 | 69.7% |
| Player answers | 184,795 | 104,399 | 43.5% |

The asymmetry is by design (Section 5.4). Answers are choices, and a reader who cannot tell two choices apart has lost more than time.

### 6.3 Consistency across writers

The five parts were rewritten at different times, by different production paths and, for the newest, by 24 different agents. Their reductions fall within about one and a half points of each other (65.1% to 66.6%). The newest part, rewritten entirely by agents that had never seen the earlier work, landed at 66.0%. Under the same written rules, different writers produced the same density. That is evidence that the rules, not the writer, set the standard. It is not evidence that the standard is right.

### 6.4 The first release cut too far

The method's history is itself evidence about the definition. Its first release used length targets with few qualitative rules. Within a day it had to restore prayers and poems in full, and plot points that later scenes depended on. A month later a reader reported that characters had been left "barely able to speak English". A review pass then rewrote 5,633 lines and classified each fix:

| Problem found | Lines |
|---|---|
| Broken or telegraphic grammar | 2,844 |
| Fragments glued with a semicolon or colon | 1,219 |
| Meaning lost or unclear | 743 |
| Speaker's voice flattened | 592 |
| Word swapped for a flatter one | 326 |

The fixes cost about three words per line, and moved the overall reduction from 66.8% to 65.5%. The fluency rules of Section 5.4 are this table turned into instructions. Two lessons follow. Length targets alone invite a writer, human or model, to meet them by any means, including broken grammar, which costs the reader more processing, not less. And 743 lines, 1.9% of the corpus at the time, had lost or blurred their meaning without any check noticing.

### 6.5 Examples, including losses

The following are drawn at random, with a fixed seed, from lines of the newest expansion within a length band and without formatting elements. They were not chosen for quality. Proper nouns that would identify the game are replaced in brackets.

A companion on honesty (80 words to 12):

> "Hmm, it is not simply that I do not know how to make polite conversation. I have not been taught to lie. I find it difficult even to understand how people do it. First, one must imagine what to say instead of the truth, then decide whether what one has invented is better. And all this before the other person has time to ask another question. I think it would be easier for me to keep my mouth shut altogether."
>
> "I was never taught to lie. It is easier to stay silent."
>
Two player answers (27 words to 12; 20 to 7). The action label is kept:

> [Gently draw back] "I have waited too long for this moment to settle for a phantom kiss. When we get out of here, it will be real."
>
> [Gently draw back] "When we get out, our kiss will be real."
>
> "They are nothing but feeble rabble. There is no reason to fear them. Burn them, then follow me without hesitation."
>
> "Burn that feeble rabble and follow me."
>
A character recounting her people's history (95 words to 25):

> "Our leaders, [Seer] and [Warlord], survived. The [Seer] foresaw that the [enemy] had not encountered us by chance. Their true target was [homeworld]. The [Seer] foresaw [homeworld]'s destruction at their fangs, and all these years has tried to warn everyone who remained there, calling to them across eternity. [Warlord], meanwhile, rallied us around her, helping us defend ourselves against your treacherous kin. Ones like you have destroyed many of us. [Seer] suffered at their hands as well. Now he is confined to the Sanctum. His mind remains sharp, but his strength is failing."
>
> "Our leaders were [Seer] and [Warlord]. [Seer] warns [homeworld], the [enemy]'s true target. Wounded by your kin, he is confined to the Sanctum."
>
The first three keep their meaning and voice in a third of the words or less. The fourth keeps the names, the threat and the seer's confinement, but drops that both leaders *survived*, drops the warlord's role in rallying the survivors, and reduces years of warnings "across eternity" to a present-tense "warns". A eulogy drawn in the same sample, 72 words cut to 17, dropped the sentence that tells the player that they killed its subject. Neither loss was caught by any gate. Both would be caught by a reader comparing the lines, which is what the in-game switch allows, and neither was.

## Chapter 7 — Discussion

### 7.1 What the case study shows

The case study shows that meaning-preserving brevity can be applied at a scale of more than a million words, at a consistent density, with mechanical guarantees about form: no line lost, no structural element broken, every change recorded, every change reversible by the reader. It shows that about two thirds of the words in a narrative written for reading could be removed under rules that require every fact, every needed piece of context and the speaker's voice to be kept. And it shows the time at stake: about 60 to 66 hours of reading across the corpus.

### 7.2 What it does not show

It does not show that readers remember the shorter text as well as the original. The case study measured words, not memory. The link from one to the other runs through the literature of Chapters 2 to 4, and that literature supports the link only for material that is extraneous, redundant or decorative. The case study's own failures (Section 6.4, Section 6.5) show that a method aimed at removing only such material also removes some that carries meaning, at a rate its checks cannot see.

### 7.3 Why the method looks the way it does

Each part of the method answers a finding from the review.

| Finding | Part of the method |
|---|---|
| Meaning is built in context; context cannot be cut (Bransford & Johnson, 1972; Kintsch & van Dijk, 1978) | Lines rewritten a conversation at a time, with speaker and preceding line |
| Extraneous material harms learning; relevant material does not (Mayer & Fiorella, 2014; Harp & Mayer, 1998) | Rules that separate what to keep from what to cut, rather than a length target alone |
| Disfluent text costs processing and is judged worse (Oppenheimer, 2006) | Fluency rules: whole sentences, no telegraphic fragments |
| Wording that is itself the content cannot be paraphrased | Prayers, poems and scripture kept close to whole |
| Judgement fails, so checks and recourse are needed | Mechanical gates, an append-only ledger, and a reader-controlled switch |

### 7.4 The experiment the case study calls for

The case study's central assumption can be tested directly. A design follows.

**Participants.** Adult readers of English, recruited in two groups: those who have played games of the case study's genre and those who have not, to examine the prior-knowledge moderation suggested by Mayer and Fiorella (2014).

**Materials.** A set of complete conversations sampled at random from the corpus, each in its original and shortened form. The sample is stratified to include conversations with heavy exposition, conversations with emotional turning points, and conversations whose lines the method left above its cap.

**Design.** Between subjects for each conversation (no reader sees both versions of one conversation), with conversations counterbalanced across readers. Reading is self-paced and timed.

**Measures.** Reading time; free recall of the conversation's content, scored against a list of idea units drawn from the original; questions on facts and on inferences; recognition of the choices offered and of what each leads to; and, after one week, the same recall and question tests again, following Reder and Anderson's (1980) delayed testing.

**Hypotheses.**

1. Readers of the shortened text read each conversation in about a third of the time.
2. They recall a similar or greater share of the idea units the rules classify as meaning-bearing, at both intervals.
3. They recall a smaller share of the idea units the rules classify as decorative, and this costs them nothing on fact, inference or choice questions.
4. The advantage, if any, is larger for readers new to the genre.
5. On conversations where the method demonstrably lost a fact (Section 6.5), readers of the shortened text answer questions on that fact worse. This is the test of whether the method's failures matter to readers.

**Analysis.** Mixed-effects models with readers and conversations as random effects, and the analysis plan registered before data collection.

A secondary study, cheaper and immediately useful, would have independent readers compare original and shortened lines blind and flag any line whose meaning changed. It would estimate the method's rate of meaning loss directly, which Section 6.4 suggests is not negligible.

### 7.5 Generality

The case study is one corpus, one genre, one language and one family of models. Its numbers are not general constants. What may generalise is the structure: context supplied with every passage, explicit rules separating what must be kept from what may go, mechanical checks on what can be checked, a ledger of every change, and the reader's right to the original.

## Chapter 8 — Conclusion

Readers work with a small working memory and keep the meaning of what they read while its wording fades. Every word passes through that small store and costs time. The evidence reviewed here supports a specific claim about what follows. Removing words that are irrelevant, redundant or decorative can improve memory for what matters, and it always saves time. A summary that keeps the main points can be remembered better than the text it summarises, months later. The same evidence sets the limit: context a reader needs is not overhead, and cutting meaning is not brevity but loss.

The paper calls the practice that respects both *meaning-preserving brevity*, and reports one application of it at scale. In a narrative game of 1.42 million words, written rules and mechanical checks let language models remove two thirds of the words, about 62 hours of reading, while guaranteeing that no line was lost, no structure broken, and every change recorded and reversible. The same application shows the method's weak point. Its checks see form, not meaning. Its first release broke English until readers complained. And even its latest release drops facts in some lines that no check caught.

Brevity over verbosity is therefore not a rule about length. It is a discipline: decide what the reader needs, keep all of it, remove the rest, and check. When that discipline holds, fewer words are not a compromise between saving the reader's time and serving the reader's memory. On the evidence, they serve both. Whether they did so in this case is now an experimental question, and Chapter 7 sets out how to answer it.

## References

Baddeley, A. (2000). The episodic buffer: A new component of working memory? *Trends in Cognitive Sciences, 4*(11), 417–423. https://doi.org/10.1016/S1364-6613(00)01538-2

Baddeley, A. D., & Hitch, G. (1974). Working memory. In G. H. Bower (Ed.), *The psychology of learning and motivation* (Vol. 8, pp. 47–89). Academic Press.

Bjork, E. L., & Bjork, R. A. (2011). Making things hard on yourself, but in a good way: Creating desirable difficulties to enhance learning. In *Psychology and the real world: Essays illustrating fundamental contributions to society* (pp. 56–64). Worth.

Bransford, J. D., & Johnson, M. K. (1972). Contextual prerequisites for understanding: Some investigations of comprehension and recall. *Journal of Verbal Learning and Verbal Behavior, 11*(6), 717–726. https://doi.org/10.1016/S0022-5371(72)80006-9

Brysbaert, M. (2019). How many words do we read per minute? A review and meta-analysis of reading rate. *Journal of Memory and Language, 109*, Article 104047. https://doi.org/10.1016/j.jml.2019.104047

Cowan, N. (2001). The magical number 4 in short-term memory: A reconsideration of mental storage capacity. *Behavioral and Brain Sciences, 24*(1), 87–114. https://doi.org/10.1017/S0140525X01003922

Craik, F. I. M., & Lockhart, R. S. (1972). Levels of processing: A framework for memory research. *Journal of Verbal Learning and Verbal Behavior, 11*(6), 671–684. https://doi.org/10.1016/S0022-5371(72)80001-X

Grice, H. P. (1975). Logic and conversation. In P. Cole & J. L. Morgan (Eds.), *Syntax and semantics: Vol. 3. Speech acts* (pp. 41–58). Academic Press.

Harp, S. F., & Mayer, R. E. (1998). How seductive details do their damage: A theory of cognitive interest in science learning. *Journal of Educational Psychology, 90*(3), 414–434. https://doi.org/10.1037/0022-0663.90.3.414

Kintsch, W., & van Dijk, T. A. (1978). Toward a model of text comprehension and production. *Psychological Review, 85*(5), 363–394. https://doi.org/10.1037/0033-295X.85.5.363

Mayer, R. E. (2009). Coherence principle. In *Multimedia learning* (2nd ed., pp. 89–107). Cambridge University Press.

Mayer, R. E., Bove, W., Bryman, A., Mars, R., & Tapangco, L. (1996). When less is more: Meaningful learning from visual and verbal summaries of science textbook lessons. *Journal of Educational Psychology, 88*(1), 64–73. https://doi.org/10.1037/0022-0663.88.1.64

Mayer, R. E., & Fiorella, L. (2014). Principles for reducing extraneous processing in multimedia learning: Coherence, signaling, redundancy, spatial contiguity, and temporal contiguity principles. In R. E. Mayer (Ed.), *The Cambridge handbook of multimedia learning* (2nd ed.). Cambridge University Press.

Miller, G. A. (1956). The magical number seven, plus or minus two: Some limits on our capacity for processing information. *Psychological Review, 63*(2), 81–97. https://doi.org/10.1037/h0043158

Oppenheimer, D. M. (2006). Consequences of erudite vernacular utilized irrespective of necessity: Problems with using long words needlessly. *Applied Cognitive Psychology, 20*(2), 139–156. https://doi.org/10.1002/acp.1178

Reder, L. M., & Anderson, J. R. (1980). A comparison of texts and their summaries: Memorial consequences. *Journal of Verbal Learning and Verbal Behavior, 19*(2), 121–134. https://doi.org/10.1016/S0022-5371(80)90122-X

Sachs, J. S. (1967). Recognition memory for syntactic and semantic aspects of connected discourse. *Perception & Psychophysics, 2*(9), 437–442. https://doi.org/10.3758/BF03208784

Sundararajan, N., & Adesope, O. (2020). Keep it coherent: A meta-analysis of the seductive details effect. *Educational Psychology Review, 32*(3), 707–734. https://doi.org/10.1007/s10648-020-09522-4

Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. *Cognitive Science, 12*(2), 257–285. https://doi.org/10.1207/s15516709cog1202_4

Sweller, J., van Merriënboer, J. J. G., & Paas, F. G. W. C. (1998). Cognitive architecture and instructional design. *Educational Psychology Review, 10*(3), 251–296. https://doi.org/10.1023/A:1022193728205

## Appendix A — Source Verification Ledger

This manuscript follows a strict rule: no source is cited as if it had been checked unless it was. This appendix records the level at which each work in the reference list was verified, so that a reader or examiner can see how much weight each citation bears. All checks were made on 2026-12-11 by a research pass that could open web pages but not render most PDFs, and could not reach several publisher sites. The levels are therefore conservative.

**Levels.**

- **Full text read.** The work itself was opened and the cited content checked against it.
- **Abstract or publisher page read.** The abstract, publisher page or an index record carrying the abstract was read; the body was not. Claims attributed to these works are confined to what such pages establish.
- **Record located.** The bibliographic record was confirmed but the content was not read. Such works are cited only for central, widely documented claims and are flagged for a library check.

### A.1 Full text read

- Miller (1956), from a full-text reproduction (psychclassics.yorku.ca), with metadata checked against Crossref.

### A.2 Abstract or publisher page read

- Baddeley (2000), Europe PMC record.
- Brysbaert (2019), OpenAlex abstract; a press report of the preprint gave a different participant count (17,887), and the published figure is the one used.
- Cowan (2001), Europe PMC record.
- Harp & Mayer (1998), ERIC record. End page not independently confirmed.
- Kintsch & van Dijk (1978), OpenAlex abstract (truncated).
- Mayer (2009) and Mayer & Fiorella (2014), Cambridge Core chapter pages, which carry the effect-size tallies cited. Page range for the 2014 chapter not confirmed.
- Mayer, Bove, Bryman, Mars & Tapangco (1996), ERIC record. The publisher page was blocked.
- Oppenheimer (2006), OpenAlex abstract. Author name taken from the citation, not shown on the record opened.
- Reder & Anderson (1980), library catalogue record carrying the abstract. The scanned full text could not be read; test materials and samples are unverified.
- Sweller (1988), OpenAlex abstract.

### A.3 Record located

- Baddeley & Hitch (1974): book, volume and pages from a search record. No DOI is given because the one expected could not be confirmed.
- Bjork & Bjork (2011): editors and publisher details unconfirmed; cited only for the widely documented concept of desirable difficulties.
- Bransford & Johnson (1972): record, with the abstract's content seen only in a search snippet.
- Craik & Lockhart (1972): record, with the abstract's opening seen only in a search snippet.
- Grice (1975): citation confirmed only through secondary sources; the maxims are quoted as the Stanford Encyclopedia of Philosophy gives them. Cited as a norm, not as evidence.
- Sachs (1967): record, with the abstract's content seen only in a search snippet of the publisher page.
- Sundararajan & Adesope (2020): record and press coverage; effect sizes not retrieved and not cited.
- Sweller, van Merriënboer & Paas (1998): record, with the abstract seen only as a search paraphrase. Cited only for the central claim of cognitive load theory.

### A.4 Corrections made to the working draft

1. **Mayer et al. (1996).** The draft plan described this study as showing that a shortened text was remembered better than the full text. Its summary was visual (captions with illustrations), not shortened prose. Section 3.2 now says so.
2. **Fuzzy-trace theory.** The draft plan cited Reyna & Brainerd (1995) for the claim that gist traces outlast verbatim traces. The claim could not be verified from anything opened, and the citation was removed. The gist argument rests on Kintsch & van Dijk (1978) and Sachs (1967).
3. **Reading rate.** The case study's 250 words a minute is not a measured figure. It is now presented as a value within Brysbaert's (2019) range, with results given at both ends of that range (Section 6.1).

### A.5 Case-study records

The case study's figures were computed from the project's own files (the exported dialogue, the shortened text, the rewriting instruction, the checks and the release ledger) and from tool output during its latest run. They are primary data, not citations, and are not listed in the references. The game and its publisher are not named.

### A.6 Items still to confirm before submission

- Obtain and read the full texts of Reder & Anderson (1980), Mayer et al. (1996) and Harp & Mayer (1998), the three studies the argument leans on most.
- Retrieve the effect sizes of Sundararajan & Adesope (2020).
- Confirm the bibliographic details of Baddeley & Hitch (1974), Bjork & Bjork (2011) and Grice (1975) against the printed volumes.
