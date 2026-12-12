# Research notes 06: narrative engagement, emotion, style, and on-screen reading

Scope and access. This is pass 6 of 6 for "Brevity over Verbosity". It covers where brevity may cost something in narrative dialogue read on screen: narrative transportation, inference in stories, emotion and memory, literary style (foregrounding, genre mode), fiction and social cognition, skim and screen reading, subtitle speed, and reading text in games. Every DOI below was confirmed on the Crossref REST API (api.crossref.org/works/<DOI>), which gave the title, journal, volume, issue, pages and authors. Abstracts were read from OpenAlex (api.openalex.org/works/doi:<DOI>, abstract_inverted_index rebuilt into text) or Europe PMC (REST search, resultType=core). Full texts were read where an open copy could be fetched: Szarkowska & Gerber-Morón (PLOS ONE), Miall & Kuiken (author's HTML copy at the University of Alberta), Lan et al. 2025 (MDPI), Lan et al. 2026 (Cambridge Core reader), and the Pernice NN/g article. Several open copies could not be fetched (they returned 403 errors or bot challenges): PMC and Europe PMC for Kensinger (2009), the City University repository PDF of van Laer et al. (2014), ScienceDirect for Delgado et al. (2018), and the Bath repository for Duggan & Payne (2011). Those entries are graded at abstract level, and none of the numbers below comes from their bodies. Levels: "Full text read" means the article body was read, with the sections named. "Abstract or publisher page read" means only the abstract or landing page was read.

### Green & Brock (2000)
- Reference (APA 7): Green, M. C., & Brock, T. C. (2000). The role of transportation in the persuasiveness of public narratives. *Journal of Personality and Social Psychology, 79*(5), 701–721. https://doi.org/10.1037/0022-3514.79.5.701
- Level: Abstract or publisher page read (DOI and pages confirmed on Crossref).
- Read from: https://api.openalex.org/works/doi:10.1037/0022-3514.79.5.701
- Establishes: The paper defines transportation as absorption into a story, made up of imagery, affect and attentional focus, and it builds and validates a transportation scale. In Experiment 1 (N = 97), more transportation went with more story-consistent beliefs and more favourable views of the protagonists. In Experiment 2 (N = 69), highly transported readers found fewer "false notes". Experiments 3 (N = 274) and 4 (N = 258) replicated these effects, and in Experiment 4 transportation was manipulated through processing instructions: less transportation meant fewer story-consistent beliefs. Labelling a story as fact or as fiction generally made no difference.
- Use in the paper: This is the base construct for what shortening may cost. If cutting removes imagery or affect cues, transportation and its effects on belief and evaluation could fall. Transportation is a state of the reader, so it can be measured: a shortened-versus-original comparison could use this scale.
- Caveats: The stimuli were short prose narratives, not interactive dialogue. The study varied the reader's processing mode, not the length of the text, so it does not show that shorter text lowers transportation.

### van Laer, de Ruyter, Visconti & Wetzels (2014)
- Reference (APA 7): van Laer, T., de Ruyter, K., Visconti, L. M., & Wetzels, M. (2014). The extended transportation-imagery model: A meta-analysis of the antecedents and consequences of consumers' narrative transportation. *Journal of Consumer Research, 40*(5), 797–817. https://doi.org/10.1086/673383
- Level: Abstract or publisher page read. The open-access PDF at openaccess.city.ac.uk was blocked by an access-denied page.
- Read from: https://api.openalex.org/works/doi:10.1086/673383
- Establishes: The paper reviews two decades of research on narrative transportation and proposes the extended transportation-imagery model, which covers what drives transportation and what follows from it. It tests the model with a meta-analysis of 132 effect sizes from 76 published and unpublished articles.
- Use in the paper: This is the main synthesis for transportation as a robust mediator of narrative effects. The paper should cite it for the model, not for specific coefficients.
- Caveats: The pooled effect sizes and the list of storyteller antecedents (for example identifiable characters, an imaginable plot, verisimilitude) were not read and must not be quoted until the full text is opened. The field is consumer research, and many of the stimuli are adverts.

### Graesser, Singer & Trabasso (1994)
- Reference (APA 7): Graesser, A. C., Singer, M., & Trabasso, T. (1994). Constructing inferences during narrative text comprehension. *Psychological Review, 101*(3), 371–395. https://doi.org/10.1037/0033-295X.101.3.371
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0033-295X.101.3.371
- Establishes: This is the constructionist theory of knowledge-based inference in narrative. Readers build a referential situation model, and they generate some but not all possible inferences, driven by a "search (or effort) after meaning". That search is guided by the reader's goals, by coherence at local and global levels, and by explaining why actions, events and states are mentioned. The paper reviews the empirical evidence and sets the theory against alternatives.
- Use in the paper: This is the theoretical warrant for when cutting is safe. Readers fill in causal and goal links themselves, so text that only restates what can be inferred can go. Text that is the only source of a causal or motivational link cannot go, or global coherence breaks. It supports a shortening rule that keeps causal antecedents and character goals.
- Caveats: It is a theory and review paper, not a test of shortening. Inference generation depends on the reader's knowledge and goals, and game players skimming under action pressure may build fewer inferences.

### Kensinger & Corkin (2003)
- Reference (APA 7): Kensinger, E. A., & Corkin, S. (2003). Memory enhancement for emotional words: Are emotional words more vividly remembered than neutral words? *Memory & Cognition, 31*(8), 1169–1180. https://doi.org/10.3758/BF03195800
- Level: Abstract or publisher page read. The Springer page redirected to a login, so the abstract was read from Europe PMC.
- Read from: https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=DOI:%2210.3758/BF03195800%22&resultType=core&format=json
- Establishes: In Experiment 1, a remember-know procedure, "remember" responses were given more often to negative words than to neutral words. In Experiment 2, a source-memory paradigm, memories of negative words were also more detailed. Experiments 3 to 6 found that valence alone and arousal both increased vividness, with a larger effect for arousing words. The authors conclude that emotional words have both a qualitative and a quantitative memory advantage over neutral words.
- Use in the paper: Emotionally charged wording is remembered better and more vividly. If shortening flattens emotive vocabulary into neutral paraphrase, memory for those lines may suffer even when the propositions survive. The rules should keep emotionally loaded words.
- Caveats: The stimuli were single words in list-learning tasks, not connected narrative. Effect sizes were not read.

### Kensinger (2009)
- Reference (APA 7): Kensinger, E. A. (2009). Remembering the details: Effects of emotion. *Emotion Review, 1*(2), 99–113. https://doi.org/10.1177/1754073908100432
- Level: Abstract or publisher page read. The PMC (PMC2676782) and Europe PMC full texts were blocked by a bot check, a 500 error or a 403 error.
- Read from: https://api.openalex.org/works/doi:10.1177/1754073908100432
- Establishes: This review says emotion does not enhance memory equally for every part of an experience. Arousal gives focal enhancements, which occur more often for negative experiences than for positive ones. The author links negative affect to more engagement of sensory processes and positive affect to more recruitment of conceptual processes.
- Use in the paper: Emotional enhancement is selective. It helps central, affect-laden elements, not everything, which fits a rule that keeps emotional cores and trims peripheral detail.
- Caveats: Only the abstract was read. The central-versus-peripheral trade-off literature it reviews was not checked first-hand.

### McGaugh (2004)
- Reference (APA 7): McGaugh, J. L. (2004). The amygdala modulates the consolidation of memories of emotionally arousing experiences. *Annual Review of Neuroscience, 27*, 1–28. https://doi.org/10.1146/annurev.neuro.27.070203.144157
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1146/annurev.neuro.27.070203.144157
- Establishes: Animal and human evidence shows that the basolateral amygdala mediates the memory-modulating effects of stress hormones and neurotransmitters on consolidation. In human imaging, how strongly the amygdala is activated by arousing material at encoding, whether pleasant or unpleasant, "correlates highly with subsequent recall".
- Use in the paper: This is the mechanism behind emotional enhancement of memory: arousal at encoding strengthens consolidation. Cite it as background only.
- Caveats: It is neurobiological, and most of the evidence is from animals. It says nothing about wording.

### Zwaan (1994)
- Reference (APA 7): Zwaan, R. A. (1994). Effect of genre expectations on text comprehension. *Journal of Experimental Psychology: Learning, Memory, and Cognition, 20*(4), 920–933. https://doi.org/10.1037/0278-7393.20.4.920
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0278-7393.20.4.920
- Establishes: Participants read the same texts framed either as a literary story or as a news story. In two experiments, the literary framing produced longer reading times, better memory for surface information and poorer memory for situational information than the news framing. Regression analyses of reading times agreed with the memory data. Readers allocate processing according to the genre they expect.
- Use in the paper: This is the key evidence that the reading mode changes what is kept. A literary mode keeps exact wording at some cost to the situation model, and a news-like mode does the reverse. Shortened, plain dialogue may push players toward the news mode: better situation models, less verbatim and stylistic memory. That is a trade, not a pure gain.
- Caveats: Only the framing was manipulated, not the text. The original paper's sample sizes and effect sizes were not read.

### Miall & Kuiken (1994)
- Reference (APA 7): Miall, D. S., & Kuiken, D. (1994). Foregrounding, defamiliarization, and affect: Response to literary stories. *Poetics, 22*(5), 389–407. https://doi.org/10.1016/0304-422X(94)00011-5
- Level: Full text read: Abstract; 1 Introduction (1.1–1.2.4); 2 The Studies (2.1 General Methods, 2.2–2.5 Studies 1–4, 2.6 Related Analyses); 3 Conclusions. Read from the authors' HTML copy.
- Read from: https://sites.ualberta.ca/~dmiall/reading/foregrd.htm
- Establishes: There were four studies of short stories read segment by segment on screen: *The Trout*, *The Wrong House* (twice) and *A Summing Up*, with 77–86 segments each. The readers were 60, 60, 48 and 30 students. Foregrounding (phonetic, grammatical and semantic stylistic deviation) correlated with reading time (r = .394, .338, .267, .281), strikingness (r = .220, .362, .452, .300) and affect ratings (r = .229, .334, .289, .278). These links mostly held after controlling for segment position, syllables and stress. Grammatical foregrounding was generally not reliable except in Study 4. Psychology students rated strikingness and affect lower than English students, but they showed the same reading times and the same foregrounding effects. The authors conclude that the response is "independent of literary competence or experience".
- Use in the paper: This is the clearest direct evidence of a cost of cutting style. Stylistically marked passages slow reading and raise feeling. Rewriting them into plain wording would remove a source of affect, so it is a genuine counterweight to brevity. It supports keeping foregrounded lines, such as a character's signature phrasing, word for word.
- Caveats: The data are correlational, from natural variation within stories, not from manipulated rewrites. A web summary says later replications have been mixed, but that was not checked here. The readers were students reading literary short stories, not players of game dialogue.

### Mar & Oatley (2008)
- Reference (APA 7): Mar, R. A., & Oatley, K. (2008). The function of fiction is the abstraction and simulation of social experience. *Perspectives on Psychological Science, 3*(3), 173–192. https://doi.org/10.1111/j.1745-6924.2008.00073.x
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1111/j.1745-6924.2008.00073.x
- Establishes: This theory paper argues that literary narratives offer models or simulations of the social world "via abstraction, simplification, and compression". It says fiction gives an immersive simulated experience that can make social information more compelling and can strengthen empathy and social inference.
- Use in the paper: Fiction is already a compressed form, so brevity in itself is not hostile to narrative function. The risk is losing the simulative and immersive detail that drives social inference.
- Caveats: It is a theoretical argument, and the empirical support it cites was not checked here.

### Mar (2011)
- Reference (APA 7): Mar, R. A. (2011). The neural bases of social cognition and story comprehension. *Annual Review of Psychology, 62*, 103–134. https://doi.org/10.1146/annurev-psych-120709-145406
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1146/annurev-psych-120709-145406
- Establishes: Activation-likelihood-estimation meta-analyses of theory-of-mind imaging studies, run separately for story-based and non-story tasks, reveal a core mentalizing network. A third meta-analysis, on story comprehension, overlaps with much of that network.
- Use in the paper: This is supporting background: understanding a story recruits mentalizing. Dialogue that carries characters' intentions is doing social-cognitive work, and the shortening rules should keep it.
- Caveats: It is neuroimaging and says nothing about text length.

### Kidd & Castano (2013)
- Reference (APA 7): Kidd, D. C., & Castano, E. (2013). Reading literary fiction improves theory of mind. *Science, 342*(6156), 377–380. https://doi.org/10.1126/science.1239918
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1126/science.1239918
- Establishes: In five experiments, reading literary fiction improved affective theory of mind (experiments 1–5) and cognitive theory of mind (experiments 4–5), compared with nonfiction, popular fiction or no reading. The authors say this shows that literary fiction "temporarily enhances ToM".
- Use in the paper: This is the strongest claim that style, meaning literary rather than popular writing, has cognitive effects. If it were true, flattening style would carry a social-cognitive cost. It has to be read together with Panero et al. (2016).
- Caveats: See the replication failure below. Effect sizes and sample sizes were not read.

### Panero, Weisberg, Black, Goldstein, Barnes, Brownell & Winner (2016)
- Reference (APA 7): Panero, M. E., Weisberg, D. S., Black, J., Goldstein, T. R., Barnes, J. L., Brownell, H., & Winner, E. (2016). Does reading a single passage of literary fiction really improve theory of mind? An attempt at replication. *Journal of Personality and Social Psychology, 111*(5), e46–e54. https://doi.org/10.1037/pspa0000064
- Level: Abstract or publisher page read (it includes the correction notice).
- Read from: https://api.openalex.org/works/doi:10.1037/pspa0000064
- Establishes: Three independent groups randomly assigned 792 participants to literary fiction, popular fiction, nonfiction or no reading. They found no significant advantage in Reading the Mind in the Eyes Test (RMET) scores for literary fiction over any other condition. Lifetime fiction exposure, measured by the Author Recognition Test, predicted RMET scores in every condition. A published erratum corrects the stimulus and table details but leaves the primary analyses unchanged.
- Use in the paper: The style-specific, single-session benefit is fragile. Brevity critics cannot simply cite Kidd & Castano to claim that plain text costs social cognition.
- Caveats: It used the RMET only. It does not rule out long-term effects of exposure.

### Dodell-Feder & Tamir (2018) (added)
- Reference (APA 7): Dodell-Feder, D., & Tamir, D. I. (2018). Fiction reading has a small positive impact on social cognition: A meta-analysis. *Journal of Experimental Psychology: General, 147*(11), 1713–1727. https://doi.org/10.1037/xge0000395
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/xge0000395
- Establishes: A multilevel random-effects meta-analysis of 53 effect sizes from 14 studies found that fiction reading, compared with nonfiction or no reading, gives a small, significant improvement in social-cognitive performance (g = .15–.16). The effect was robust in sensitivity analyses and showed no sign of publication bias.
- Use in the paper: It gives a calibrated middle ground between Kidd & Castano and Panero et al.: there is a small effect of fiction as fiction. The contrast is fiction versus nonfiction, not literary versus plain style, so it does not show that cutting style costs social cognition.
- Caveats: It pools only 14 studies, and the abstract does not separate the literary versus popular contrast.

### Duggan & Payne (2009)
- Reference (APA 7): Duggan, G. B., & Payne, S. J. (2009). Text skimming: The process and effectiveness of foraging through text under time pressure. *Journal of Experimental Psychology: Applied, 15*(3), 228–242. https://doi.org/10.1037/a0016995
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/a0016995
- Establishes: There were three experiments with expository texts, where readers had only enough time to read half of each document. In Experiment 1, skimming improved memory for important ideas compared with reading half the text, but it did not improve memory for less important details or for inferences. In Experiment 2, skimming had no advantage over reading the first or second half of every paragraph. In the hierarchical, website-like layouts, the skimming advantage depended on how easy the text was to navigate. Eye tracking showed attention weighted toward early text in the paragraph, the page and the document, which the authors read as "satisficing".
- Use in the paper: Readers under time pressure already compress text themselves and keep the gist, but they lose detail and inference. Pre-shortened dialogue does deliberately and evenly what skimmers do haphazardly, and it puts the important content where skimmers look: early in the line.
- Caveats: The texts were expository, not narrative. Skimming did not help inferences, which suggests that compression of any kind threatens inference-dependent content.

### Duggan & Payne (2011)
- Reference (APA 7): Duggan, G. B., & Payne, S. J. (2011). Skim reading by satisficing: Evidence from eye tracking. In *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems* (pp. 1141–1150). ACM. https://doi.org/10.1145/1978942.1979114
- Level: Abstract or publisher page read. The repository PDF redirected to a portal that returned 403.
- Read from: https://api.openalex.org/works/doi:10.1145/1978942.1979114
- Establishes: New analyses of the 2009 eye-movement data showed that skimmers deliberately directed attention to the most important information, and that this improved a later memory test of the text's meaning. The authors propose that readers keep reading until the rate of information gain drops below a threshold, then skip to the next section.
- Use in the paper: It gives the mechanism, an information-gain threshold, that explains why padded dialogue gets skipped. Lines with low information density per word invite abandonment, which is a case for cutting.
- Caveats: Same dataset and expository texts as the 2009 paper. Crossref has no subtitle for the title, so check the full title against the ACM record.

### Delgado, Vargas, Ackerman & Salmerón (2018)
- Reference (APA 7): Delgado, P., Vargas, C., Ackerman, R., & Salmerón, L. (2018). Don't throw away your printed books: A meta-analysis on the effects of reading media on reading comprehension. *Educational Research Review, 25*, 23–38. https://doi.org/10.1016/j.edurev.2018.09.003
- Level: Abstract or publisher page read. ScienceDirect returned 403.
- Read from: https://api.openalex.org/works/doi:10.1016/j.edurev.2018.09.003
- Establishes: The meta-analysis covers studies from 2000 to 2017: 38 between-participants and 16 within-participants designs, with 171,055 participants. Paper beat digital reading by the same amount in both designs (g = −0.21; d_c = −0.21). The paper advantage was larger under time constraints than in self-paced reading. It held for informational or mixed texts but not for studies that used only narrative texts. It grew with publication year.
- Use in the paper: Screen reading has a small comprehension cost, and the cost is larger under time pressure, which game dialogue often imposes. The moderator analyses found no screen inferiority for narrative-only texts, which softens the concern for a dialogue corpus. Shorter text reduces exposure to the time-pressure moderator.
- Caveats: Moderator-level effect sizes were not read, and the comprehension measures were mostly educational.

### Clinton (2019)
- Reference (APA 7): Clinton, V. (2019). Reading from paper compared to screens: A systematic review and meta-analysis. *Journal of Research in Reading, 42*(2), 288–325. https://doi.org/10.1111/1467-9817.12269
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1111/1467-9817.12269
- Establishes: The review included randomized experiments from 2008 to 2018: 33 studies of reading performance (n = 2,799), 14 of reading time (n = 1,233) and 11 of calibration (n = 698). Screens lowered performance compared with paper (g = −.25). That may be limited to expository texts (g = −.32), since narrative texts showed no difference (g = −.04). The cost was similar for literal (g = −.33) and inferential (g = −.26) performance. There was no reliable difference in reading time (g = .08). Calibration was better on paper (g = .20).
- Use in the paper: It independently confirms Delgado et al., including the null result for narrative. It also shows that readers misjudge their own comprehension more on screens, which matters because players decide for themselves whether to read or skip.
- Caveats: The publication was online in 2019 (Crossref date-parts 2019-01-13). The texts were not dialogue.

### Ackerman & Goldsmith (2011)
- Reference (APA 7): Ackerman, R., & Goldsmith, M. (2011). Metacognitive regulation of text learning: On screen versus on paper. *Journal of Experimental Psychology: Applied, 17*(1), 18–32. https://doi.org/10.1037/a0022086
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/a0022086
- Establishes: Participants studied expository texts of 1,000–1,200 words on screen or on paper and predicted their performance on a multiple-choice test. With fixed study time (Experiment 1), the two media did not differ. With self-regulated study time (Experiment 2), performance was worse on screen. The authors attribute the difference to metacognition: less accurate prediction and more erratic regulation of study time on screen.
- Use in the paper: The screen penalty comes from self-regulation, not from perception. On screen, readers are overconfident and stop early. Shortening helps directly here, because a shorter line needs less sustained self-regulated effort to finish.
- Caveats: The material was a study task with expository texts, not leisure narrative.

### Mangen, Olivier & Velay (2019) (added)
- Reference (APA 7): Mangen, A., Olivier, G., & Velay, J.-L. (2019). Comparing comprehension of a long text read in print book and on Kindle: Where in the text and when in the story? *Frontiers in Psychology, 10*, Article 38. https://doi.org/10.3389/fpsyg.2019.00038
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.3389/fpsyg.2019.00038
- Establishes: Fifty participants read a 28-page mystery story, about an hour of reading, on a Kindle DX or in print. Most measures were the same across media, including engagement and recall. Print readers did better on chronology and temporality, which the authors attribute to the kinesthetic cues of a physical book.
- Use in the paper: For narrative on screens, most comprehension survives, but the temporal ordering of long stories is the weak point. In a long game, shorter dialogue may make plot order easier to track.
- Caveats: The sample was small, the device was an e-reader rather than a game UI, and there was a single story.

### Szarkowska & Gerber-Morón (2018)
- Reference (APA 7): Szarkowska, A., & Gerber-Morón, O. (2018). Viewers can keep up with fast subtitles: Evidence from eye movements. *PLOS ONE, 13*(6), Article e0199331. https://doi.org/10.1371/journal.pone.0199331
- Level: Full text read: Abstract; Methods and Results of Experiments 1 and 2; General discussion. Only the first ~100,000 of ~132,000 characters were read, so the end matter was not reached.
- Read from: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0199331
- Establishes: Seventy-four English, Polish and Spanish viewers watched clips subtitled at 12, 16 and 20 characters per second. Experiment 1 used Hungarian soundtracks, a language the viewers did not know, and all three speeds. Experiment 2 used English soundtracks and 12 and 20 cps. Comprehension did not differ by speed (Experiment 1: F(2,140) = 0.114, p = .892; Experiment 2: F(1,66) = .012, p = .913). Slow subtitles were re-read far more: about two in three versus about one in five in Experiment 1. In the English clips, slow subtitles caused more frustration and less enjoyment for English and Spanish viewers. For English clips, more viewers preferred faster subtitles with unreduced text; for Hungarian clips, most preferred slower subtitles with the text edited down.
- Use in the paper: This is evidence that cuts both ways on timed text. Editing text down does not by itself make it easier: when viewers understand the audio, they prefer full, verbatim text and are irritated by a mismatch with the spoken dialogue. Reduced text was preferred when the soundtrack was unintelligible. In a voiced game, shortened subtitles that diverge from the voice line may annoy players. For unvoiced lines, reduction fits the preference shown.
- Caveats: The proportion of time spent on subtitles is reported inconsistently across sections. The clips were film and TV, not games. The rate at which the slow subtitles were cut is not stated in the parts read.

### Kruger & Steyn (2014)
- Reference (APA 7): Kruger, J.-L., & Steyn, F. (2014). Subtitles and eye tracking: Reading and performance. *Reading Research Quarterly, 49*(1), 105–120. https://doi.org/10.1002/rrq.59
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1002/rrq.59
- Establishes: The paper builds and validates an eye-tracking index of subtitle reading, with fixations and saccades normalised by standard words and word length. Across English-subtitled academic lectures, the degree of subtitle reading correlated significantly and positively with comprehension test performance. The authors say the number of words and lines matters less than previously thought, and that attention spread across redundant sources leads to partial processing of subtitles.
- Use in the paper: When text duplicates another channel, such as a voice line, viewers process it only partly. Text length is not the main driver of how much of it they read.
- Caveats: The data are correlational, the setting is lectures, and Crossref dates the online version to 2013-10-17 (issue 2014).

### Lan, Liao, Kruger & Richardson (2025) (added)
- Reference (APA 7): Lan, H., Liao, S., Kruger, J.-L., & Richardson, M. J. (2025). Processing written language in video games: An eye-tracking study on subtitled instructions. *Journal of Eye Movement Research, 18*(5), Article 44. https://doi.org/10.3390/jemr18050044
- Level: Full text read (MDPI HTML): Abstract, Methods, Results (subtitle level and word level, performance) and Discussion. Only the first ~100,000 of ~123,000 characters were read.
- Read from: https://www.mdpi.com/1995-8692/18/5/44
- Establishes: Sixty-four native English speakers played a Unity herding game in which an AI drone operator gave instructions every 5 s at 12 cps. Instructions came as visual-only, auditory-only or visual plus auditory, and some were addressed to the player (relevant) and some to AI teammates (irrelevant). Relevant subtitles got more fixations and dwell time. Subtitle skipping was about 73–87% overall, with no significant effect of modality or relevance. Action-related words were skipped 84–92% of the time. The authors say players extracted text cues "sporadically". Game performance did not differ across modalities.
- Use in the paper: This is direct evidence that players skip most in-game text even when it is the only source of information, so verbosity is spent on players who do not read it. That supports brevity, and it supports putting key content in a few salient words.
- Caveats: The text was instructions, not narrative dialogue, and the game was custom-built for action. The authors say high skipping in the visual-only condition is unexplained, and parafoveal uptake may play a part. Crossref lists the author as "Richardson" without an initial. The initial "M. J." was not confirmed, so check it before citing.

### Lan, Kruger & Richardson (2026) (added)
- Reference (APA 7): Lan, H., Kruger, J.-L., & Richardson, M. (2026). The impact of task demand on subtitle reading in video games: An eye-tracking study. *Applied Psycholinguistics, 47*, Article e10. https://doi.org/10.1017/S0142716426100605
- Level: Full text read (Cambridge Core reader): design, sample, results and interpretation. Only the first ~100,000 of ~193,000 characters were read.
- Read from: https://www.cambridge.org/core/product/E17AAA747C2D7087F75C9BEAB2B40C51/core-reader
- Establishes: Ninety-eight analysed native English speakers (56 with an English soundtrack, 42 with an unintelligible Polish soundtrack) played the opening chapter of *Detroit: Become Human*, a narrative dialogue game, with English subtitles. Eye tracking was at 1000 Hz. When the audio was unintelligible, players fixated subtitles more, dwelt longer and regressed more. Subtitle skipping fell, but not significantly (OR = 0.730, p = .057). Players skipped fewer words (estimate −0.30, p < .001). Word skipping was about 64–69%, compared with about 30% typical in sentence reading. Subtitle regression rates were about 30–37%.
- Use in the paper: This is the closest empirical analogue to the case study: narrative game dialogue read on screen. Even in a story-driven game, most words in subtitles are skipped, and reading effort rises when the text is the only channel. That supports keeping lines short and frequency-friendly, especially for voiced lines where the text is redundant with the audio.
- Caveats: It covers one game, one chapter and campus-recruited young adults. The game is fully voiced, so the text is a secondary channel. Comprehension and enjoyment results were not read in the part examined.

### Pernice (2017) (practitioner source)
- Reference (APA 7): Pernice, K. (2017, November 12). *F-shaped pattern of reading on the web: Misunderstood, but still relevant (even on mobile)*. Nielsen Norman Group. https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/
- Level: Full text read (the web article in full).
- Read from: https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/
- Establishes: The F-shaped scanning pattern was first reported by NN/g in 2006. The article says it appears when text has little formatting, the user wants to be efficient, and the user is not committed to reading every word. The evidence shown is heatmaps (one with "more than 45 people", another with 47 participants) and single-participant gaze plots. No statistics, protocols or total sample sizes are reported.
- Use in the paper: It may be cited only as a practitioner description, not as empirical evidence. The peer-reviewed support for the same idea is Duggan & Payne (2009, 2011).
- Caveats: It is not peer-reviewed, its methods are not reported, and it is a commercial source. The 1997 and 2006 Nielsen originals were not verified.

## Not verified or dropped

- Nielsen (1997) "How users read on the Web" and Nielsen (2006) "F-shaped pattern": not opened, so not cited as evidence. Only Pernice (2017) was read, and it is downgraded to a practitioner source with no reported methods.
- A study of players skipping game dialogue (self-report or telemetry): no peer-reviewed study was found that measures dialogue-skip behaviour directly. Item 13 is met instead by the two eye-tracking studies by Lan et al. (2025, 2026), which measure word and subtitle skipping during play.
- van Laer et al. (2014): pooled effect sizes and antecedent coefficients were not read because the open PDF was blocked. Cite it for the model and the corpus size (132 effect sizes, 76 articles) only.
- Kensinger (2009): the full text was blocked on PMC and Europe PMC, and the claimed central-versus-peripheral trade-off details were not verified beyond the abstract.
- Miall & Kuiken replication failures (attributed to Kuijpers and Hakemulder in a Wikipedia summary): not opened, so not cited.
- Kensinger & Corkin (2003b), *Emotion*, 3(4), 378–393, https://doi.org/10.1037/1528-3542.3.4.378: the abstract was read (negative content had no robust effect on working-memory accuracy). It is not central, so it was not given an entry.
- Mangen, Walgermo & Brønnick (2013), *International Journal of Educational Research*, 58, 61–68, https://doi.org/10.1016/j.ijer.2012.12.002: only the record was located (Crossref) and its contents were not read, so it is not cited.
- Szarkowska & Gerber-Morón (2018): the rate at which the slow subtitles were edited down was not found in the sections read.
