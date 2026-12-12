# Chapter 4: Method: The Corpus and the Shortening Procedure

This chapter describes how the corpus analysed in Chapter 5 was produced and measured. It is written to the standard of a method section: it states what was done, by whom or by what, under which rules, with which checks, and what was not done. The last two sections set out the provenance of the figures and the threats to the validity of any inference drawn from them.

## 4.1 Design

The study is a descriptive analysis of a parallel corpus. Each unit is a pair (*o*, *s*) as defined in Section 3.1.1: one line of dialogue in its original English form and the same line after shortening. The analysis measures the quantities that can be computed exactly from text (Section 3.2.4, group 1): word counts before and after, the kept ratio of each line, the corpus reduction, their distributions across kinds of line and parts of the corpus, and the preservation of markup tokens. It does not estimate retained meaning, and it involves no readers. There is no manipulation, no comparison group and no sampling: every line meeting the inclusion criterion is included.

## 4.2 Source corpus

The source is the English dialogue of a commercial role-playing game and four expansions. The game presents conversations as text on screen, with a minority of lines also voiced. A conversation proceeds as an alternation between two kinds of line:

- **Cue lines**: lines shown to the player from non-player characters, including scene narration and descriptions of gesture or action. In the terms of the analysis, a cue is any line the player reads but does not choose.
- **Answer lines**: the replies from which the player chooses. Many begin with a bracketed action label that tells the player what choosing the line will do.

Lines contain markup tokens enclosed in braces, which the game replaces at run time with, for example, the player character's name, gendered word forms, or links to glossary entries. A token may wrap a span of words. These tokens must reach the game unchanged, or the substitution fails.

Dialogue was exported from the game's English string tables together with, for each line, its kind (cue or answer), its speaker, the conversation it belongs to, the line that precedes it in the conversation, whether it is voiced, and the conversation's location in the game's content hierarchy, from which the part of the corpus (the base game or one of the four expansions) was derived. The export contained 48,932 lines, carrying 48,000 distinct texts; some texts recur in more than one conversation.

The game and its setting are not named in this thesis. Nothing in the analysis depends on them, and the measures reported are properties of the text, not of the fiction it describes.

## 4.3 Shortening procedure

### 4.3.1 Who wrote the shortened lines

Every shortened line in the corpus was written by a large language model of the Claude family. No person rewrote a line. People wrote the rules (Section 4.4), designed and ran the automatic checks (Section 4.5), reviewed the exceptions those checks raised, and approved each release of the shortened text.

This division of labour matters for interpretation. The corpus is a record of what one model family produced under one set of rules and checks. It is not a record of skilled human editing, and the literature on human shortening, in which authors and experimenters could be expected to keep the meaning they intended to keep (Section 2.6), does not transfer to it without the audit described in Section 6.5.1.

### 4.3.2 Unit of work and context

The model worked conversation by conversation. Each conversation was divided into chunks of at most 120 lines or 4,000 words, whichever limit was reached first. For each line, the model received the original text, its kind, its speaker and the preceding line, and returned a shortened text for the same line identifier. Lines were therefore shortened with local context: the model could see who was speaking and what had just been said, but not, in general, the whole conversation at once if it exceeded a chunk, nor the rest of the game.

### 4.3.3 Three passes

The final corpus is the product of three passes.

**Pass 1 (initial).** The first pass processed 39,650 lines and brought cue lines, in aggregate, to about 32% of their original words.

**Pass 2 (polish).** After release, a player reported that the shortened dialogue was over-shortened and stilted. On inspection, the reported problems fell into five kinds: broken grammar; fragments glued together without the connective that related them; flattened character voices; lost meaning; and swaps of one word for another of the same length that saved nothing. A second pass rewrote 5,633 lines showing these problems into fluent and still short English, under revised rules that are those described in Section 4.4. The aggregate reduction for cue lines moved from 71% to 70%; the pass therefore restored a small number of words, about one percentage point of the cue total, in exchange for fluency. The player report that prompted the pass is a single anecdotal signal. It identified a problem worth correcting; it is not data on how readers in general respond to the shortened text, and it is not used as such anywhere in this thesis.

**Pass 3 (new content).** A later expansion added new dialogue, and game patches changed the wording of some existing lines. A third pass shortened 5,446 such lines under the same rules as pass 2. It was run as 24 sequential agent sessions, which used about 2.89 million model tokens in total and took about 3.1 hours of running time.

The passes overlap: pass 2 rewrote lines first produced in pass 1, and pass 3 covered both new lines and lines whose originals had changed. The pass counts therefore do not sum to the size of the analysed corpus, and the analysis does not attribute each final line to a pass. All figures in Chapter 5 describe the final state of the corpus, in which each line has exactly one shortened text.

### 4.3.4 Lines returned unchanged

Lines judged already short were returned unchanged, as the rules required. Of the 48,000 distinct texts exported, 3,692 were returned unchanged and 44,308 were shortened. The 44,308 shortened texts occur on 44,526 lines, which form the analysed corpus. The remaining 4,406 exported lines carry the unchanged texts. The records used here identify which texts were returned unchanged but not a word threshold for doing so, and none is assumed.

The analysed corpus therefore excludes, by construction, every line the procedure left alone. This has a consequence for the results: kept ratios are reported for shortened lines only, and no line in the analysed corpus has a kept ratio of 1. Corpus-level figures that included the unchanged lines would show a slightly smaller reduction.

## 4.4 Rules

The rules given to the model are paraphrased here, without reference to the game or its setting. They had four parts.

**Meaning.** Keep the meaning of the line. Keep every name, every place, every fact relevant to a quest or task, and every number. Keep each speaker's voice and the tone of the setting, expressed in plainer and shorter sentences.

**Choices.** Keep anything that tells the player what a choice will lead to. In answer lines, keep the bracketed action label at the start exactly.

**Markup.** Keep every markup token exactly, and the same number of times as in the original.

**Length.** For cue lines, aim for 20–40% of the original's words, near 20% for most lines. Keep more only for explanation (background information about the world, instructions, game mechanics) or for emotional weight (a confession, a death, a turning point). Cut repetition, rhetorical flourishes and restated context first. Reduce non-verbal narration to a few words. For answer lines, aim for about 50% of the original, so that the options remain distinguishable from one another. Leave already-short lines unchanged.

In the terms of Section 3.1.3, the rules instruct the model to remove elaboration (*E*) and, by extension, seductive material (*D*) first; to keep core propositions (*C*), procedural and consequential material (*Q*) and some affective material (*A*, in lines of emotional weight); and to set a different kept ratio for answers, whose function is to be discriminable. They say nothing explicit about frame (*F*), links (*L*) or density buffers (*U*), beyond the instruction to cut restated context first. The polish pass of Section 4.3.3 restored links and grammatical function words where their removal had produced glued fragments, which can be read as a correction toward keeping *L* and *U*.

## 4.5 Automatic checks

Each chunk returned by the model was checked automatically before it was accepted. Three checks applied.

1. **Identity.** The set of line identifiers returned had to equal the set sent. No line could be dropped, duplicated or invented.
2. **Markup.** For every line, the multiset of markup tokens in the shortened text had to equal that in the original: the same tokens, each the same number of times. Order could change, because shorter sentences may reorder a substitution.
3. **Length cap.** For cue lines in a chunk, the total words kept had to fall under a cap that depended on the conversation's length: at most 30% of the original cue words for conversations of 200 or more cue words, at most 40% for conversations of 60 to 199 cue words, and no cap for shorter conversations. The cap was applied in aggregate, not per line, so individual lines could exceed it if others fell below.

A chunk that failed a check was sent back to the model. Four chunks were accepted above the length cap after human review, with kept ratios of 53%, 52%, 39% and 36% against their caps, because their excess consisted of name tokens that the rules required to be kept verbatim and that could not be shortened.

These checks constrain form, not meaning. They guarantee that every line exists, that substitutions will work, and that aggregate length targets were met; they cannot detect a line that has lost a proposition, gained one, or changed a speaker's stance. There was no automatic check of meaning. No entailment model, overlap metric or human audit of meaning was applied systematically to the corpus. Section 6.5.1 describes the audit that would be needed.

The length cap also has a consequence for interpreting Chapter 5. Kept ratios for cue lines are not a free outcome of the model's judgment about what each line needed; they were bounded in aggregate by a rule. Where the distribution of kept ratios sits near the cap, that is partly a property of the procedure, and it cannot be read as evidence about how much a line "needed" to keep.

## 4.6 Reader control

In the game, the shortened text is applied at run time by an overlay that replaces the displayed strings. The original text is not deleted. The reader can switch between the original and the shortened text at any moment in play,. The shortened corpus is therefore offered as an option alongside the original, not as a replacement for it.

This design is relevant to Proposition 4 (Section 3.4). A reader who knows the setting well, or who wants the full wording of a particular scene, can return to the original; a reader who wants the gist can keep the shortened text. Whether readers use the option in this way is not known, because no usage was recorded. The design is, however, the basis of the reader-chosen condition in the experiment of Section 6.5.2.

## 4.7 Measures

All measures were computed by a single script from two inputs: the exported lines with their attributes, and the final mapping from line identifier to shortened text.

**Word count.** Markup tokens (any span enclosed in a single pair of braces) were replaced by a space, and the remaining text was split on white space. The number of resulting tokens is the line's word count. A word inside a token, such as the visible text of a glossary link, is therefore not counted in this procedure, and punctuation attached to a word is part of that word. A free-standing dash or bracketed label counts as a word. The same procedure was applied to originals and shortened lines, so these conventions affect absolute counts but not, to a first approximation, ratios.

**Per-line kept ratio** *k* = |*s*| / |*o*|, computed for lines with a non-zero original count; every line in the analysed corpus had at least one word.

**Corpus reduction** *R* = 1 − Σ|*s*| / Σ|*o*| within any group (Section 3.2.2), reported as a percentage.

**Distribution of** *k*: median and first and third quartiles within each group, using the exclusive quartile method of the Python standard library.

**Groups.** Kind of line (cue, answer); voicing (voiced, not voiced); part of the corpus (base game, Expansions 1–4); and original length in words, in six bins (1–5, 6–10, 11–20, 21–40, 41–80, 81 or more).

**Markup preservation.** The percentage of lines whose shortened text has the same multiset of markup tokens as the original.

**Reading time.** Total words before and after divided by an assumed rate, converted to hours. A rate of 250 words per minute is used as the central value because Rayner et al. (2016) give it as typical for skilled readers. Because rate varies between readers and texts, results are also reported at 238 and 260 words per minute. These are the mean adult silent-reading rates for English non-fiction (238 words per minute) and fiction (260 words per minute) estimated by Brysbaert (2019) from 190 studies with 18,573 participants. They describe averages, not the spread between readers, and no claim is made that they bound the rate of any particular population of readers. Reading time so computed is a measure of exposure, not of time actually spent (Proposition 8).

No inferential statistics are reported. The corpus is a population, not a sample, so differences between groups are differences in the population; whether they would recur in another corpus shortened under the same rules is a separate question that the data cannot answer.

## 4.8 Provenance and reproducibility

The figures in Chapter 5 are taken from a single output file of the measurement script, computed from the project's final records of the exported lines and their shortened texts. They are primary data, not citations. Nothing in Chapter 5 was estimated, imputed or smoothed. Where Chapter 5 reports a derived figure, such as a share of the words removed or a difference between groups, it is arithmetic on the reported totals and is labelled as derived.

Three features of the provenance limit reproducibility by others. The source text is commercial and cannot be redistributed. The model's outputs are not deterministic, so rerunning the procedure would produce different lines with, presumably, similar but not identical statistics. And the procedure's prompts were revised between passes, so the corpus is the product of a procedure that changed over time rather than of a single fixed specification. The measurement itself is reproducible exactly from the two input files.

## 4.9 Threats to validity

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
