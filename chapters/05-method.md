# Chapter 5: A Method for Meaning-Preserving Brevity at Scale

## 5.1 The corpus

The case study is a commercial narrative role-playing video game whose story is told almost entirely in written dialogue: lines spoken by non-player characters, narration describing scenes and gestures, and the answers the player chooses between. Across a base campaign and four story expansions, the lines the method shortened total 1,416,557 words. At 250 words a minute, a rate between Brysbaert's (2019) averages for non-fiction and fiction, that is about 94 hours of reading.

The text is player-facing narrative. Players read it to follow a story and to make choices that change it. It therefore falls squarely in the scope of Chapter 1: continuous text read for understanding, by many readers, with real costs in time and attention. It also contains the exceptions the definition names: prayers, poems and quoted scripture, whose wording is the point.

## 5.2 Requirements from the definition

The method was built to satisfy the definition in Section 4.6 under four constraints of its own: the text had to be rewritten, not merely truncated; the work had to be done at a scale no human editor could afford; nothing could change the game's behaviour, its choices or its structure; and the reader had to be able to return to the original at any moment.

## 5.3 Context in

Each line was exported with what a human editor would need to judge it: whether it is spoken by a character or chosen by the player, who speaks it, the line shown just before it, and the conversation it belongs to. Lines were rewritten a conversation at a time (split only above 120 lines or 4,000 words), never in isolation. This addresses Section 4.1 directly. A line can only be judged decorative or load-bearing in context, and a fact a later line depends on can only be kept by a writer who can see the later line.

## 5.4 Rules written down

The rewriting was done by language models under a single written instruction. Its rules translate the definition into decisions a writer can apply.

**Keep.** The meaning; every name, place, task-relevant fact and number; each speaker's voice and the setting's tone; anything that tells the player what a choice leads to (stances, threats, promises, and labels such as "[Lie]" at the start of an answer); and every embedded formatting element.

**Length.** Character lines: 20 to 40% of the original, near 20% for most, with more words only for explanation (lore, instructions, how something works) or emotional weight (a confession, a death, a turning point), and spent there. Description of gestures and scenery: a few words. Player answers: about 50%, so that options remain distinguishable. Lines already short: unchanged rather than damaged.

**Fluency.** Every line must read as natural English in the speaker's voice: no telegraphic fragments, no clauses glued with semicolons or colons, no swapping a word for a flatter synonym of the same length, no plainer substitute for the setting's own terms. Cut whole flourishes and restated context rather than squeezing every sentence. Keep prayers, poems and quoted scripture close to whole.

**Coherence.** The conversation must still follow: keep any fact, name or answer a later line relies on.

The length targets are the only place where the method sets a number. Everything else is judgement, bounded by the keep and coherence rules. The fluency rules were not in the first version. They were added after readers reported that the first release had cut too far (Section 6.4).

## 5.5 Gates that check form

Some properties can be checked by a machine, and every rewrite was checked for all of them, whoever wrote it. Every line must come back, none empty, and every embedded formatting element (a name placeholder, a gender-dependent word, a hover link, a narration marker) must survive exactly, the same number of times. A rewrite that failed was rejected and the original kept. A separate check, run by the writer, reported the share of words kept and failed any chunk whose character lines kept more than 30% overall, so that the writer had to tighten its longest lines. The length check is applied to a whole chunk, not a line, so that one line can keep its explanation while another is cut to a few words.

These gates check form. They cannot check meaning. Section 6.5 shows what that costs.

## 5.6 A ledger and a way back

Every accepted rewrite was appended to a cache keyed by a hash of the original text and the version of the rules. Three things follow. Only new or changed lines are ever rewritten. A change to the rules cannot silently mix old and new rewrites. And because entries are appended, never overwritten, every release can be rebuilt and compared with the one before it, line by line, before and after. Each release publishes that comparison.

The shortened text is applied while the game runs, in memory, over the original. One key switches it off and restores the original text immediately, even mid-conversation. The reader keeps the final judgement: any line can be checked against its original in place.

## 5.7 Production

Two production paths fed the same gates. The earlier releases sent conversations to a language model through a batch interface. The latest release exported the 5,446 new or changed lines (157,058 words, in 257 conversation chunks) and had them rewritten by 24 language-model agents working one after another, each on ten or eleven chunks, each instructed to write every line by hand, never by script or truncation. Each agent ran the length check on its own output, and the coordinating process re-ran it independently on every chunk. The run took about 3.1 hours of agent time.

Four chunks finished above their length cap, all for the same reason: they contained passages wrapped in a formatting element whose contents must survive verbatim, and in one case those protected passages alone held more words than the cap allowed for the whole chunk. In each, the unprotected text was cut to about the target. They were accepted, because meeting the cap would have meant breaking a rule that matters more.
