# Chapter 6: Case Study Results

## 6.1 Words and reading time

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

## 6.2 By kind of line

| Kind of line | Words before | Words after | Cut |
|---|---|---|---|
| Character lines and narration | 1,231,762 | 372,800 | 69.7% |
| Player answers | 184,795 | 104,399 | 43.5% |

The asymmetry is by design (Section 5.4). Answers are choices, and a reader who cannot tell two choices apart has lost more than time.

## 6.3 Consistency across writers

The five parts were rewritten at different times, by different production paths and, for the newest, by 24 different agents. Their reductions fall within about one and a half points of each other (65.1% to 66.6%). The newest part, rewritten entirely by agents that had never seen the earlier work, landed at 66.0%. Under the same written rules, different writers produced the same density. That is evidence that the rules, not the writer, set the standard. It is not evidence that the standard is right.

## 6.4 The first release cut too far

The method's history is itself evidence about the definition. Its first release used length targets with few qualitative rules. Within a day it had to restore prayers and poems in full, and plot points that later scenes depended on. A month later a reader reported that characters had been left "barely able to speak English". A review pass then rewrote 5,633 lines and classified each fix:

| Problem found | Lines |
|---|---|
| Broken or telegraphic grammar | 2,844 |
| Fragments glued with a semicolon or colon | 1,219 |
| Meaning lost or unclear | 743 |
| Speaker's voice flattened | 592 |
| Word swapped for a flatter one | 326 |

The fixes cost about three words per line, and moved the overall reduction from 66.8% to 65.5%. The fluency rules of Section 5.4 are this table turned into instructions. Two lessons follow. Length targets alone invite a writer, human or model, to meet them by any means, including broken grammar, which costs the reader more processing, not less. And 743 lines, 1.9% of the corpus at the time, had lost or blurred their meaning without any check noticing.

## 6.5 Examples, including losses

The following are drawn at random, with a fixed seed, from lines of the newest expansion within a length band and without formatting elements. They were not chosen for quality. Proper nouns that would identify the game are replaced in brackets.

A companion on honesty (80 words to 12):

> "Hmm, it is not simply that I do not know how to make polite conversation. I have not been taught to lie. I find it difficult even to understand how people do it. First, one must imagine what to say instead of the truth, then decide whether what one has invented is better. And all this before the other person has time to ask another question. I think it would be easier for me to keep my mouth shut altogether."
>
> "I was never taught to lie. It is easier to stay silent."

Two player answers (27 words to 12; 20 to 7). The action label is kept:

> [Gently draw back] "I have waited too long for this moment to settle for a phantom kiss. When we get out of here, it will be real."
>
> [Gently draw back] "When we get out, our kiss will be real."

> "They are nothing but feeble rabble. There is no reason to fear them. Burn them, then follow me without hesitation."
>
> "Burn that feeble rabble and follow me."

A character recounting her people's history (95 words to 25):

> "Our leaders, [Seer] and [Warlord], survived. The [Seer] foresaw that the [enemy] had not encountered us by chance. Their true target was [homeworld]. The [Seer] foresaw [homeworld]'s destruction at their fangs, and all these years has tried to warn everyone who remained there, calling to them across eternity. [Warlord], meanwhile, rallied us around her, helping us defend ourselves against your treacherous kin. Ones like you have destroyed many of us. [Seer] suffered at their hands as well. Now he is confined to the Sanctum. His mind remains sharp, but his strength is failing."
>
> "Our leaders were [Seer] and [Warlord]. [Seer] warns [homeworld], the [enemy]'s true target. Wounded by your kin, he is confined to the Sanctum."

The first three keep their meaning and voice in a third of the words or less. The fourth keeps the names, the threat and the seer's confinement, but drops that both leaders *survived*, drops the warlord's role in rallying the survivors, and reduces years of warnings "across eternity" to a present-tense "warns". A eulogy drawn in the same sample, 72 words cut to 17, dropped the sentence that tells the player that they killed its subject. Neither loss was caught by any gate. Both would be caught by a reader comparing the lines, which is what the in-game switch allows, and neither was.
