# Chapter 3: A Formal Model of Brevity and Retained Meaning

Chapter 2 ended with a conditional statement: removing material that carries nothing the reader needs has been found to help or to make no measurable difference, and removing material that carries orienting context, causal links the reader cannot supply, procedural detail or, plausibly, affect, has been found or is predicted to hurt (Section 2.8.1). This chapter makes that statement precise enough to test. It defines the quantities the later chapters use, separates the quantities a corpus can measure from those only readers can supply, and restates the conditions of Table 2.1 as numbered propositions, each tied to the evidence for and against it.

The model is an organising device, not a fitted theory. None of its parameters has been estimated for the corpus in Chapter 5, and several have not been estimated for any text. Its purpose is to make clear which claims about brevity are claims about word counts, which are claims about meaning, and which are claims about readers, because the three are easily confused and only the first is measured in this thesis.

## 3.1 Texts, words and idea units

### 3.1.1 Text and length

Let a *text* *T* be a finite sequence of word tokens together with any non-verbal tokens it contains, such as formatting or substitution markers. Its *length* |*T*| is the number of word tokens, with non-verbal tokens excluded. In the corpus of Chapter 4, the excluded tokens are the markup tokens described in Section 4.4; they are counted separately because they must survive shortening unchanged and carry no words of their own.

The unit of analysis is a *pair* (*o*, *s*), where *o* is an original text and *s* is a shortened version of it intended to carry the same meaning. In the corpus, *o* and *s* are single lines of dialogue. In the experimental literature they have been whole chapters and their summaries (Reder & Anderson, 1980), passages and reduced passages (Newsom & Gaite, 1971), consent forms (Enama et al., 2012) or single sentences (Knight & Marcu, 2000). The definitions below apply to any of these, but the scale matters for interpretation, because a cut that removes one sentence of a chapter is not comparable with a cut that removes one clause of a line.

### 3.1.2 Idea units and the three levels

Following the comprehension theories reviewed in Section 2.1, the meaning of a text is represented not by its words but by the propositions it expresses and the situation those propositions describe (Kintsch, 1988; Kintsch & van Dijk, 1978; Zwaan & Radvansky, 1998). Let *P*(*T*) be the set of *idea units* of *T*: the propositions a competent reader would extract from it, each a predicate with its arguments (see Terms). The same notion appears in summary evaluation as the summary content unit, a unit of meaning no larger than a clause (Nenkova & Passonneau, 2004).

Three representational levels are distinguished (Kintsch, 1998):

- the *surface code* *S*(*T*), the exact words and syntax;
- the *textbase* *B*(*T*), which for present purposes is *P*(*T*) together with the links that connect its units; and
- the *situation model* *M*(*T*, *K*), the state of affairs the text describes as integrated with the reader's knowledge *K*.

The situation model is written as a function of *K* because it is not a property of the text alone. Two readers given the same *P*(*T*) may build different situation models, and a reader with more knowledge may build the same situation model from fewer idea units, because knowledge supplies inferences the text leaves out (Kintsch, 1988; Ericsson & Kintsch, 1995). This dependence is the formal source of the reader-knowledge moderation in Proposition 4.

Idea units are not given by the text. Identifying them requires judgment, and studies that score recall in idea units, or summaries in content units, rely on trained annotators and report their agreement (Nenkova & Passonneau, 2004). For that reason every quantity below that depends on *P* is, for the corpus, unmeasured. It can be estimated for a sample by human annotation or approximated by an automatic entailment check, but it cannot be read off word counts (Section 3.2.4).

### 3.1.3 Functional classes of material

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

## 3.2 Measures of length and meaning

### 3.2.1 Kept ratio and compression ratio

For a pair (*o*, *s*), the *kept ratio* is

> *k* = |*s*| / |*o*|,

the proportion of the original's words that the shortened version contains. A kept ratio of 0.25 means that a quarter of the word count remains. The *compression ratio* is used in the literature in both directions (see Terms). In this thesis, when an inverse figure is needed, it is written explicitly as the input-to-output ratio |*o*| / |*s*| = 1/*k*, so that a kept ratio of 0.25 corresponds to an input-to-output compression of 4:1. When the literature reports output length as a percentage of input, as Knight and Marcu (2000) do, that percentage is a kept ratio multiplied by 100.

### 3.2.2 Two aggregate measures that differ

For a corpus of *n* pairs, two summaries of compression are possible, and they answer different questions.

The *corpus reduction* is

> *R* = 1 − (Σ|*s*ᵢ|) / (Σ|*o*ᵢ|),

the proportion of all words removed. It is a word-weighted quantity: a line of 100 words contributes ten times as much to it as a line of 10 words. *R* is the quantity that bears on total reading time.

The *line-level distribution* of *k*, summarised by its median and quartiles, is an unweighted quantity: each line counts once, whatever its length. It describes what a reader meets line by line.

The two measures diverge whenever *k* varies with |*o*|. If long lines are cut more deeply than short lines, *R* will exceed 1 minus the median *k*, because the long lines that dominate the word total also have the lowest kept ratios. Chapter 5 shows that this is the case in the corpus, and the distinction is the reason both measures are reported.

### 3.2.3 Retained-meaning ratio and added content

Let *w*ᵢ ≥ 0 be a weight on idea unit *i* of the original, reflecting its importance. In the pyramid method, the weight of a content unit is the number of independent human summaries that express it (Nenkova & Passonneau, 2004); in the simplest case all weights are equal. The *retained-meaning ratio* is

> ρ = Σ_{i ∈ *P*(*o*) ∩ *P*(*s*)} *w*ᵢ / Σ_{i ∈ *P*(*o*)} *w*ᵢ,

the weighted proportion of the original's idea units that the shortened version still expresses. A unit counts as retained if the shortened text entails it, not if it repeats its words. Ratio ρ = 1 means nothing of weight was lost; ρ < 1 means something was.

Omission is only one failure. The shortened text may also express units the original did not, which in the terminology of the faithfulness literature are hallucinations: *intrinsic* if they contradict the source and *extrinsic* if they cannot be verified from it (Ji et al., 2023). Let the *added-content ratio* be

> α = |*P*(*s*) \ *P*(*o*)| / |*P*(*s*)|,

with the subset of contradicting units, α_int, distinguished from the merely unsupported. A shortening is *faithful* in the sense used here when α_int = 0 and α is small, and *complete* to the degree that ρ is close to 1. The two are separate properties. A shortened line can be entirely faithful and still incomplete, which is the trade-off Devaraj et al. (2021) reported when they pushed a simplification model toward shorter output.

These definitions are idealisations in one important respect. Whether a unit is "retained" depends on the reader. A shortened line that leaves a causal link implicit retains it for a reader who will infer it and loses it for one who will not. Strictly, therefore, ρ should be written ρ(*K*). A text-only audit, by human annotators or by an entailment model, estimates ρ for a competent reader with the knowledge the annotators bring to the task, which may differ from that of the intended audience.

### 3.2.4 What each measure can be estimated from

The quantities divide into three groups by what is needed to estimate them:

1. **From text alone, exactly:** |*o*|, |*s*|, *k*, *R*, and the preservation of non-verbal tokens. These are the quantities reported in Chapter 5.
2. **From text plus judgment:** *P*(*T*), ρ, α and the functional classes of Section 3.1.3. These can be estimated on a sample by trained annotators (Nenkova & Passonneau, 2004) and approximated at scale by entailment-based consistency checks, whose best reported balanced accuracy on summary benchmarks is 74.4% (Laban et al., 2022). Overlap measures such as ROUGE estimate resemblance to a reference rather than entailment by the source (Lin, 2004) and correlated weakly with human faithfulness judgments in the one study that compared them directly (Maynez et al., 2020). None of these quantities has been estimated for the corpus.
3. **From readers only:** comprehension, memory at each level and delay, reading time, engagement, affect and preference. None of these has been measured for the corpus.

The model below states propositions about group 3 in terms of groups 1 and 2. A finding in group 1 cannot by itself support a proposition about group 3.

### 3.2.5 Density

Define the *idea density* of a text as δ(*T*) = |*P*(*T*)| / |*T*|, idea units per word. For a pair with no added content (α = 0) and equal weights, the shortened text's density relative to the original is

> δ(*s*) / δ(*o*) = ρ / *k*.

A shortening that keeps every idea unit (ρ = 1) while keeping a third of the words (*k* = 1/3) triples density. This identity is trivial, but it makes one point unavoidable: at a fixed meaning, brevity *is* density, and any limit on how much density readers can absorb is a limit on brevity. Whether such a limit exists for reading, and where it lies, is the subject of Proposition 3.

## 3.3 Reader and context parameters

The outcome of interest is the probability that a reader remembers idea unit *i* of the original, at level λ ∈ {surface, textbase, situation}, after delay *t*, having read version *v* ∈ {*o*, *s*}. The literature identifies the following parameters on which that probability depends:

- **Knowledge** *K*: what the reader brings to the domain, which determines what they can infer (Kintsch, 1988; McNamara et al., 1996) and what they find redundant (Kalyuga et al., 2003).
- **Capacity** *W*: individual working-memory capacity, which is correlated with comprehension (Daneman & Merikle, 1996) and, on one account, limits how much processing and storage can proceed together (Just & Carpenter, 1992).
- **Pacing** π: whether the reader controls the rate of presentation. Learner pacing moderated the seductive-details effect (Sundararajan & Adesope, 2020), and critics of the load literature argue that several of its effects shrink under self-pacing (de Jong, 2010). In the corpus setting the reader controls pace.
- **Delay** *t*: the interval between reading and test, across which surface memory declines fastest, textbase memory more slowly, and situation memory least in at least one well-studied paradigm (Kintsch et al., 1990, Experiment 1).
- **Test** τ: recognition, recall, inference or transfer, and whether items test main points or details. The best-known summary advantage was obtained on items written to be answerable from the summary alone (Reder & Anderson, 1980).
- **Channel** χ: whether the text is the only source of the content or duplicates a voice track, which changed how much of game text players fixated (Lan et al., 2026).
- **Genre and purpose**: whether the reader processes the text as literary or informational, which shifted memory between surface and situation levels (Zwaan, 1994).

None of these parameters is recorded in the corpus. They enter the reader experiment of Section 6.5 either as manipulated factors (version, delay, test level) or as measured covariates (knowledge, prior exposure, channel).

## 3.4 The trade-off as propositions

The propositions below restate the conditions of Table 2.1 in the notation of this chapter. Each is stated so that it could be false, each lists the evidence for and against it, and each notes what kind of evidence would test it. Their status is summarised in Table 3.1. A proposition labelled *supported* has direct experimental support in the conditions stated; *partly supported* means the support is indirect or contested; *hypothesis* means it is an inference from evidence on a different material, task or population, or a theoretical prediction not yet tested.

### Proposition 1: The extraneous-material cost

*If a shortened text removes elaboration and seductive material (E, D) while retaining the core (ρ_C = 1, α = 0), memory for the core at delays up to one week will be equal to or better than after reading the original.*

**For.** A summary about one-fifth the length of a textbook chapter produced higher accuracy on main-point items immediately and at one week (Reder & Anderson, 1980, Experiments 1–2), and the advantage survived tripled study time for the text (Experiment 3) and open-book testing (Experiment 4). Removing embellishments improved main-point memory even when the embellished condition received extra study time for the details (Reder & Anderson, 1982, Experiment 3). Interesting but irrelevant additions lowered transfer in narrated multimedia lessons (Mayer et al., 2001), and Mayer and Moreno (2003) summarised a median effect of .90 for concise over embellished lessons in their own studies. Pooled analyses, available here only as secondary figures, show a small-to-moderate average cost of seductive details (Rey, 2012, as cited in Tislar & Steelman, 2021).

**Against.** A study that controlled seductive passages for length and reading level found no main effect on recall or transfer (Tislar & Steelman, 2021), and two others found that added interesting material helped transfer (Towler et al., 2008; Wang et al., 2021). The cleanest isolation of length in an applied setting found equivalence, not improvement (Enama et al., 2012). Reder and Anderson's (1980) test favoured the summary by construction, because its items were answerable from the summary alone.

**Status and test.** Supported for main-point memory of expository text, immediate to one week, with an inconsistent effect size. Untested for narrative dialogue. The proposition predicts a non-negative difference (shortened minus original) on core items; an equivalence test with a pre-stated margin is the appropriate analysis (Section 6.5.3).

**Corollary 1a (pacing).** *The benefit in Proposition 1 is smaller when the reader controls pace than when presentation is system-paced.* This is a hypothesis drawn from the moderator analysis of Sundararajan and Adesope (2020) and the critique of de Jong (2010). It matters for the corpus, whose readers control pace.

### Proposition 2: Delay and the gist–verbatim asymmetry

*Differences between readers of o and s at the surface level are confined to short delays; differences at the textbase and situation levels, if any, are governed by ρ and α rather than by k; and at long delays both versions converge toward the same floor.*

**For.** Surface memory for script-based texts was detected only on an immediate test, textbase memory declined but remained above zero at four days, and situation memory stayed high (Kintsch et al., 1990, Experiment 1). In fuzzy-trace theory, verbatim and gist traces are stored in parallel and verbatim traces fade faster (Brainerd & Reyna, 2002; Reyna et al., 2016). Sachs (1967) and Jarvella (1971) are widely cited for related findings, available here only as records. The longest-delay comparison of texts with summaries found an advantage at immediate test and one week, and no significant difference at six to twelve months, .595 against .575, with performance near the 50% chance floor (Reder & Anderson, 1980, Experiment 7).

**Against and limits.** Kintsch et al. (1990, footnote 2) state that their pattern is task-dependent and that long-term memory for surface form is often found elsewhere. A literary reading mode improved surface memory (Zwaan, 1994), so dialogue read for its voice may retain more surface information than script-based prose. The Bransford, Barclay and Franks (1972) finding that sentence memory stores the described situation was not reproduced in its key recognition interaction by a replication listed in a replication atlas, where the result is classed as uninformative or mixed (Rachev, 2025).

**Status and test.** Partly supported. The proposition predicts a version × level × delay interaction: on verbatim recognition of the *original* wording, readers of *o* should outperform readers of *s* immediately (trivially, since *s* readers never saw most of the words), with the gap shrinking with delay; on propositional and situation items the gap should depend on ρ. It also predicts, from Reder and Anderson (1980, Experiment 7), that any difference on core items will not be detectable at very long delays because both groups approach floor. Note that the delayed convergence is a prediction about forgetting, not evidence that brevity has a lasting benefit.

**Corollary 2a (false memory).** *If s invites an inference that o did not license, readers of s will later accept that inference as having been stated, and will do so at a higher rate than readers of o.* Gist memory accepts meaning-consistent statements that were never presented (Reyna et al., 2016), and processing ease raises judged truth (Reber & Schwarz, 1999). The corollary is untested for shortened text (Section 2.8.2, question 6).

### Proposition 3: The density limit

*For a fixed meaning, there is a kept ratio k\* below which further removal either deletes idea units (ρ < 1) or removes density buffers (U), and below which comprehension falls. Above k\*, reading time per idea unit falls as k falls; below it, the time saved is offset by slower processing or by lost meaning.*

**For.** In conversational speech, speakers inserted an optional complementizer more often where information density at a clause onset was high (Jaeger, 2010), which supports the hypothesis that producers spread information evenly. Word length tracks predictability in context across languages (Piantadosi et al., 2011), and a review concludes that a pervasive pressure for efficiency shapes language (Gibson et al., 2019). Kintsch and Keenan (1973) is widely described as showing that reading time rises with the number of propositions at a fixed number of words; if so, removing words that carry no proposition saves less time than the word count implies.

**Against and limits.** Jaeger's (2010) evidence concerns production of one construction, not comprehension; the comprehension cost of density peaks is an inference. Kintsch and Keenan (1973) was available only as a record. Grice's (1975) Quantity maxim, as widely reported, sets the norm in both directions but does not say where *k\** lies. Readers skip many words in game text even at the original length (Lan et al., 2025, 2026), which suggests that at least some original words are not processed at all and that the reading-time cost of density may differ from that of laboratory sentences.

**Status and test.** Hypothesis. The proposition predicts that reading time per line falls less than proportionally to *k* (Section 2.8.2, question 8), and that comprehension declines among the most heavily compressed lines if any of them crossed *k\**. Both are testable with eye tracking and line-level comprehension items stratified by kept ratio (Section 6.5.2).

### Proposition 4: Reader-knowledge moderation

*The effect of removing links (L) and frame (F) depends on reader knowledge K: removal lowers textbase and situation memory for readers with low K and may leave unchanged or raise situation-model performance for readers with high K.*

**For.** Making implicit inferential links explicit raised free recall of an expository text for undergraduates and recruits (Britton & Gülgöz, 1991). Low-knowledge readers benefited from a coherent text and high-knowledge readers from a minimally coherent one, on situation-model measures (McNamara et al., 1996). Explanations integrated into dramatic text helped novices and became redundant for experts (Oksa et al., 2010), an instance of the expertise reversal effect (Kalyuga et al., 2003). Experts used their situation model where novices relied on surface and textbase features (Kintsch et al., 1990, Experiment 2).

**Against and limits.** These studies were read at abstract level, the populations were students and recruits, and the materials were expository or dramatic, not interactive dialogue. The crossover for knowledgeable readers appeared on situation-model measures only (McNamara et al., 1996).

**Status and test.** Supported as a moderator for expository text; untested for dialogue. In the corpus setting, knowledge varies within a single reader over time, because a player who has read the earlier story knows more at later points. The proposition predicts a version × knowledge interaction, and it is the theoretical reason for including a reader-chosen condition in the experiment of Section 6.5.

**Corollary 4a (frame priority).** *Per word, frame material has the highest value: removing a short orienting statement placed first lowers comprehension and recall by more than removing any equal number of words from E or D.* One sentence of context placed before a passage roughly doubled recall, while the same sentence placed after did not help (Bransford & Johnson, 1972, Experiments I–II). Status: supported for constructed ambiguous passages; untested for dialogue, where the preceding line may itself supply the frame.

### Proposition 5: Procedure and consequence

*Removing procedural or consequential material (Q) lowers performance on the action it supports even when memory for facts is unaffected.*

**For.** Elaborations about command syntax improved skill in learning a computer system for novices and experienced users, while elaborations added to declarative content did not improve memory for it (Reder et al., 1986). Short labels placed beside the relevant content improved retention where full redundant text had not (Mayer & Johnson, 2008).

**Status and test.** Supported for procedural skill; the extension to a player's understanding of what a choice will lead to is an inference. The corpus rules required such material to be kept (Section 4.4), so the proposition predicts no loss if the rule was followed and a loss on choice-consequence items wherever it was not.

### Proposition 6: Affect and style

*If s keeps the propositions of o but replaces emotionally charged or stylistically marked wording (A) with neutral paraphrase, ratings of affect, vividness and transportation, and memory for the affected lines, will be lower for s than for o, even when ρ = 1.*

**For.** Foregrounded passages were read more slowly and rated as more striking and more affecting (Miall & Kuiken, 1994). Negative and arousing words were more often remembered with vivid detail than neutral words (Kensinger & Corkin, 2003), and emotion enhances memory selectively for central aspects of an experience (Kensinger, 2009). Transportation, measurable with an established scale, was associated with story-consistent beliefs and evaluations of characters (Green & Brock, 2000).

**Against and limits.** None of these studies rewrote text to remove its style while keeping its content. The emotional-memory evidence concerns single words or reviews mixed materials. A plain, news-like framing shifted memory toward the situation level (Zwaan, 1994), which would partly offset a loss of surface vividness for propositional and situation measures.

**Status and test.** Hypothesis. It is the proposition on which narrative dialogue most clearly differs from the expository material behind Propositions 1 and 4, and it can be tested with transportation and affect measures and with line-level memory for high- and low-affect lines (Section 6.5.2).

### Proposition 7: The faithfulness constraint

*Propositions 1–6 compare o with an s that has the meaning of o. For a machine-shortened s, ρ < 1 and α > 0 occur at a rate that must be measured, and the rate is expected to rise as k falls.*

**For.** Neural summarisers that predate instruction tuning added unsupported content in a majority of single-sentence news summaries (Maynez et al., 2020). Across systems, more compression was associated with lower expert consistency ratings (Kendall's τ = −0.4265; Fabbri et al., 2021). The more aggressive of two sentence-compression models lost more meaning (Knight & Marcu, 2000), and penalising technical vocabulary shortened medical summaries at the expense of completeness and with more invented content (Devaraj et al., 2021).

**Against.** An instruction-tuned model's zero-shot news summaries were judged faithful in 0.99 and 0.97 of cases on two datasets (Zhang et al., 2024), and a model rewriting under explicit meaning-preservation constraints raised readers' comprehension accuracy by 3.9 percentage points (Guidroz et al., 2025, a preprint by the system's developers).

**Status and test.** Supported as a constraint: the association between compression and inconsistency is documented across systems, not within texts, and the rates for current models on line-by-line narrative rewriting are unknown (Section 2.8.2, question 7). The proposition predicts that, in an audit of the corpus, the estimated ρ will be lower and α higher in the length bins with the lowest kept ratios. It is the reason the audit of Section 6.5.1 must precede any reader study: a reader experiment on an unfaithful *s* tests the wrong comparison.

### Proposition 8: Exposure and time

*At a constant reading rate, the reading time saved by a shortening is proportional to the words removed; because readers cannot substantially raise their rate without losing comprehension, removing words is the only general way to reduce that time. The nominal saving is an upper bound on the realised saving wherever readers already skip part of the original.*

**For.** Readers are unlikely to double or triple a typical rate of around 250 words per minute without loss of comprehension (Rayner et al., 2016). Long mandatory texts are often not read at all (Obar & Oeldorf-Hirsch, 2020).

**Against and limits.** In game text, players skipped a large share of words even in the original (Lan et al., 2025, 2026), so the words removed by shortening may partly be words that would not have been read. If reading time follows propositions rather than words (Proposition 3), the time saved will also be smaller than the word count implies.

**Status and test.** The first part is arithmetic given a rate; the second is a hypothesis about realised time. Chapter 5 reports the nominal saving; the experiment of Section 6.5 would measure the realised one.

## 3.5 A combined statement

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
