# Research notes 01: Memory and comprehension in reading

Scope: this pass covers how readers hold, integrate and keep text in memory. It includes working-memory capacity in reading, propositional and situation-model theories of comprehension, how surface wording fades while meaning stays, eye movements and reading speed, and the classic forgetting curve. Method: every DOI below was checked against the Crossref REST API (api.crossref.org/works/<DOI>), which confirmed authors, title, journal, volume, issue, pages and year. Abstracts came from OpenAlex (reconstructed from its abstract index), Europe PMC, or publisher and society pages. Full texts were read only where an open copy existed: Kintsch, Welsch, Schmalhofer & Zimny (1990) from the Regensburg repository, Reyna et al. (2016) from PMC, and Ebbinghaus (1885/1913) from psychclassics. Elsevier/ScienceDirect, SAGE, Springer, Annual Reviews and PubMed pages refused automated access (HTTP 403 or a cookie wall). So several pre-1980 Elsevier papers that have no indexed abstract are graded "Record located". Where I report their findings from a secondary source, the entry says so. Levels: "Full text read", "Abstract or publisher page read", "Record located".

### Daneman & Carpenter (1980)
- Reference (APA 7): Daneman, M., & Carpenter, P. A. (1980). Individual differences in working memory and reading. *Journal of Verbal Learning and Verbal Behavior, 19*(4), 450-466. https://doi.org/10.1016/S0022-5371(80)90312-6
- Level: Record located (Crossref metadata confirmed; publisher withholds the abstract from indexes; findings below are from secondary sources).
- Read from: https://api.crossref.org/works/10.1016/S0022-5371(80)90312-6 ; secondary: https://en.wikipedia.org/wiki/Reading_span_task ; Europe PMC abstract of Daneman & Merikle (1996)
- Establishes: Introduced the reading span task. Participants read a series of unrelated sentences aloud and recall each sentence's final word, which loads both processing and storage. According to secondary sources, reading span predicted reading comprehension (verbal SAT, fact questions, pronoun reference) much better than plain word span. Exact correlation values were not verified from the original.
- Use in the paper: Shows that how much a reader can process and hold at once varies between people and predicts comprehension. Text that spends that capacity on redundant words leaves less for meaning.
- Caveats: The study used small samples of college students. Do not quote correlation coefficients until the original tables have been checked. The paper concerns readers' capacity, not text length.

### Daneman & Merikle (1996) [added]
- Reference (APA 7): Daneman, M., & Merikle, P. M. (1996). Working memory and language comprehension: A meta-analysis. *Psychonomic Bulletin & Review, 3*(4), 422-433. https://doi.org/10.3758/BF03214546
- Level: Abstract or publisher page read (Europe PMC record, PMID 24213976).
- Read from: https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=DOI%3A%2210.3758%2FBF03214546%22&resultType=core&format=json
- Establishes: Meta-analysis of 77 studies with 6,179 participants. Measures that combine processing and storage (reading span, listening span, and also math-based processing-plus-storage tasks) predict comprehension better than storage-only measures such as word span and digit span.
- Use in the paper: The pooled, replicated version of Daneman & Carpenter (1980). Comprehension depends on doing processing and storage at the same time, and that is the capacity verbose text taxes.
- Caveats: The pooled correlations were not read from the abstract. The relationship is correlational and concerns individual differences.

### Just & Carpenter (1992)
- Reference (APA 7): Just, M. A., & Carpenter, P. A. (1992). A capacity theory of comprehension: Individual differences in working memory. *Psychological Review, 99*(1), 122-149. https://doi.org/10.1037/0033-295X.99.1.122
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0033-295X.99.1.122 (abstract; open copy listed at https://doi.org/10.1184/r1/6613067, not read)
- Establishes: Proposes that processing and storage in comprehension draw on one shared pool of activation whose size differs between people. When demand exceeds the pool, processing slows or storage is lost. Individual differences in capacity explain differences in how readers handle syntax and ambiguity. The theory is implemented as a production-system model (CC READER).
- Use in the paper: The theoretical basis for treating every extra word or clause as a cost against a fixed budget. Gives the mechanism for why cutting non-informative words can help, especially for lower-capacity readers.
- Caveats: The single-resource view has been contested (e.g., Caplan & Waters' separate-resource account; not checked in this pass). It is a theory paper with modelling and reanalysed data, not a new trial.

### Kintsch (1988)
- Reference (APA 7): Kintsch, W. (1988). The role of knowledge in discourse comprehension: A construction-integration model. *Psychological Review, 95*(2), 163-182. https://doi.org/10.1037/0033-295X.95.2.163
- Level: Abstract or publisher page read (abstract and opening paragraph).
- Read from: https://api.openalex.org/works/doi:10.1037/0033-295X.95.2.163
- Establishes: Comprehension starts bottom-up: word meanings are activated, propositions are built, and inferences are generated loosely. A spreading-activation integration step then settles this network into a coherent representation and drops what does not fit. Comprehension is shown by being able to answer questions, recall, summarise, verify and paraphrase.
- Use in the paper: Defines comprehension by meaning (propositions and their integration), not by wording, which is the basis for judging a shortened text by retained meaning. It also predicts that the reader's knowledge fills gaps, which supports removing material the reader can infer and limits removing material the reader cannot.
- Caveats: A computational theory; it is mainly illustrated with word-problem and word-identification simulations.

### Kintsch & van Dijk (1978) [added]
- Reference (APA 7): Kintsch, W., & van Dijk, T. A. (1978). Toward a model of text comprehension and production. *Psychological Review, 85*(5), 363-394. https://doi.org/10.1037/0033-295X.85.5.363
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0033-295X.85.5.363
- Establishes: Text is processed in cycles, limited by working memory, into a coherent propositional text base. Macro-operators reduce the text base to its gist (the macrostructure) under the control of the reader's goal schema. Recall and summaries are partly reproductive and partly constructive.
- Use in the paper: The model's own account of comprehension is a reduction to gist. A summary written by an expert is an external version of what readers already do internally.
- Caveats: Theoretical, with one worked example paragraph. What counts as gist depends on the reader's goals.

### Kintsch & Keenan (1973)
- Reference (APA 7): Kintsch, W., & Keenan, J. (1973). Reading rate and retention as a function of the number of propositions in the base structure of sentences. *Cognitive Psychology, 5*(3), 257-274. https://doi.org/10.1016/0010-0285(73)90036-4
- Level: Record located (Crossref confirmed; ScienceDirect returned 403; no indexed abstract). Findings from a secondary source only.
- Read from: https://api.crossref.org/works/10.1016/0010-0285(73)90036-4 ; secondary: https://www.sfu.ca/psyc/faculty/spalek/Teaching/221/Chapter%2010s3.pdf (lecture slides)
- Establishes: According to the secondary source, participants read sentences of about the same number of words that carried different numbers of propositions. Reading time rose with the number of propositions, reported as t (sec) = 6.4 + 0.94p. The slides conclude that comprehension time depends on the number of propositions, not the number of words.
- Use in the paper: Central. It is the clearest evidence that reading cost follows meaning units, not words. Cutting words while keeping propositions should save less time than the word count suggests, and cutting propositions should save more. This sharpens the thesis: the gain from brevity comes from cutting propositions that are redundant or irrelevant, and surface padding costs less than the word count suggests.
- Caveats: Not read in the original. The regression and its exact predictor (propositions presented or propositions recalled) must be checked in the paper before quoting. Old, small-scale laboratory sentences.

### Kintsch (1998)
- Reference (APA 7): Kintsch, W. (1998). *Comprehension: A paradigm for cognition*. Cambridge University Press.
- Level: Record located (Open Library and OpenAlex records; ISBN 0521583608 hardback, 0521629861 paperback).
- Read from: https://openlibrary.org/search.json?q=comprehension+a+paradigm+for+cognition+kintsch
- Establishes: The book-length statement of the construction-integration model (surface code, textbase, situation model). Contents not checked in this pass.
- Use in the paper: General citation for the three levels of text representation, together with the 1988 and 1990 papers, which were read.
- Caveats: Cite for the framework only, not for specific numbers.

### Kintsch, Welsch, Schmalhofer & Zimny (1990) [added]
- Reference (APA 7): Kintsch, W., Welsch, D., Schmalhofer, F., & Zimny, S. (1990). Sentence memory: A theoretical analysis. *Journal of Memory and Language, 29*(2), 133-159. https://doi.org/10.1016/0749-596X(90)90069-C
- Level: Full text read (abstract, Experiment 1 method and results, Figure 2 discussion, footnote 2; the simulation sections were skimmed).
- Read from: https://epub.uni-regensburg.de/13636/1/ubr06085_ocr.pdf
- Establishes: Experiment 1 (Zimny's data) used script-based texts of 150-200 words. Separate groups took a recognition test immediately or after 40 minutes, 2 days or 4 days, on old sentences, paraphrases, inferences and new distractors. In d' difference measures, surface memory (how something was said) was found only on the immediate test. Textbase memory (what was said) was strong at first, declined, and stayed above zero at 4 days. Situation-model memory stayed high regardless of delay (delay x trace type interaction F(6,280) = 6.29, p < .001). In Experiment 2, readers without the relevant knowledge (novices) judged quickly from surface and textbase features, while experts used their situation model, which took more time.
- Use in the paper: Strongest direct support for "meaning outlasts wording". Within days, readers keep the situation and the propositions, not the words, so wording that adds no proposition or situational content has little lasting value. Experiment 2 also shows that background knowledge decides what a reader can rebuild.
- Caveats: Footnote 2 says these results are task-dependent: long-term memory for surface form is often found in other contexts, as is forgetting of situational information, and forgetting rates depend on the material and the task. Script-based texts favour situation models. Sample sizes were not extracted.

### Zwaan & Radvansky (1998)
- Reference (APA 7): Zwaan, R. A., & Radvansky, G. A. (1998). Situation models in language comprehension and memory. *Psychological Bulletin, 123*(2), 162-185. https://doi.org/10.1037/0033-2909.123.2.162
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0033-2909.123.2.162
- Establishes: Reviews about 15 years of research showing that readers build integrated mental representations of the state of affairs a text describes (situation models), and that these drive comprehension and later retrieval. Argues that situation models are multidimensional (time, space, causation, intentionality, protagonist) and that research should treat them that way.
- Use in the paper: Defines the "context its reader needs" in the thesis. A shortened text must keep the cues that let the reader update the situation model on each dimension (who, where, when, why). Cuts that remove those cues remove meaning, not decoration.
- Caveats: Narrative review; most evidence is from narratives.

### Ericsson & Kintsch (1995)
- Reference (APA 7): Ericsson, K. A., & Kintsch, W. (1995). Long-term working memory. *Psychological Review, 102*(2), 211-245. https://doi.org/10.1037/0033-295X.102.2.211
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0033-295X.102.2.211
- Establishes: Text comprehension and expert performance place demands on working memory that short-term storage cannot meet. Skilled readers keep the products of comprehension in long-term memory and reach them through retrieval cues held in short-term memory (long-term working memory). Supported by a review of text comprehension, mental calculation, medical diagnosis and chess.
- Use in the paper: Explains why skilled readers in a familiar domain cope with long texts. It also limits the thesis: for expert readers, the benefit of brevity may be smaller, and a reader with domain knowledge can rebuild what was cut.
- Caveats: Theoretical review; the size of the expertise effect is not quantified for reading time.

### Bransford, Barclay & Franks (1972)
- Reference (APA 7): Bransford, J. D., Barclay, J. R., & Franks, J. J. (1972). Sentence memory: A constructive versus interpretive approach. *Cognitive Psychology, 3*(2), 193-209. https://doi.org/10.1016/0010-0285(72)90003-5
- Level: Record located (Crossref confirmed; abstract not obtained; the famous "turtles on a log" stimulus could not be verified).
- Read from: https://api.crossref.org/works/10.1016/0010-0285(72)90003-5 ; replication entry: https://forrt.org/flora-replication-atlas/doi/10.1016/0010-0285(72)90003-5/
- Establishes: According to secondary descriptions, the paper argues that memory for sentences stores the situation the sentences describe (constructive), not their linguistic deep structure (interpretive). The FORRT replication atlas lists one replication (Rachev, 2025, OSF, https://doi.org/10.17605/osf.io/bu3gm). It found no significant model-type by probe-type interaction in recognition, unlike the original; the atlas lists the result as "uninformative"/"mixed".
- Use in the paper: Classic support that people remember the situation, not the words. Use it only alongside the 1990 paper above, which was read.
- Caveats: Counter-evidence: a 2025 replication did not reproduce the key interaction. Do not describe the stimuli from memory; check the original.

### Sachs (1967) [added]
- Reference (APA 7): Sachs, J. S. (1967). Recognition memory for syntactic and semantic aspects of connected discourse. *Perception & Psychophysics, 2*(9), 437-442. https://doi.org/10.3758/BF03208784
- Level: Record located (OpenAlex/Crossref bibliographic data confirmed; Springer page blocked; summary from search-engine extracts of the abstract, not opened directly).
- Read from: https://api.openalex.org/works/doi:10.3758/BF03208784
- Establishes: As reported in the abstract extracts, 96 participants heard 24 taped passages. A test sentence was either identical to one in the passage or changed in syntax (active/passive, formal) or in meaning, after 0, 80 or 160 syllables of intervening material. Recognition of syntactic changes fell sharply after 80 syllables, while semantic changes were still recognised well. The surface form is kept only as long as comprehension needs it.
- Use in the paper: The classic demonstration that wording is dropped within seconds once meaning has been extracted.
- Caveats: Listening, not reading. Confirm the numbers against the original before quoting.

### Jarvella (1971)
- Reference (APA 7): Jarvella, R. J. (1971). Syntactic processing of connected speech. *Journal of Verbal Learning and Verbal Behavior, 10*(4), 409-416. https://doi.org/10.1016/S0022-5371(71)80040-3
- Level: Record located (Crossref confirmed; no abstract available; the original was not read).
- Read from: https://api.crossref.org/works/10.1016/S0022-5371(71)80040-3 ; secondary: Reilly (1993), Cognitive Science Society proceedings, https://escholarship.org/content/qt7v47v7mq/qt7v47v7mq.pdf
- Establishes: The secondary source describes the design: listeners heard passages interrupted at various points and recalled the preceding material as exactly as possible. It summarises the finding that the accuracy and speed of recall drop across sentence and clause boundaries. The commonly quoted percentages for verbatim recall of the current versus the previous clause were not verified.
- Use in the paper: Verbatim wording survives only within the current clause or sentence; after that boundary, only meaning remains. A shorter clause therefore fits more easily in the span where wording is still held.
- Caveats: Speech, not reading; percentages not checked; the original should be consulted.

### Brainerd & Reyna (2002)
- Reference (APA 7): Brainerd, C. J., & Reyna, V. F. (2002). Fuzzy-trace theory and false memory. *Current Directions in Psychological Science, 11*(5), 164-169. https://doi.org/10.1111/1467-8721.00192
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1111/1467-8721.00192
- Establishes: Fuzzy-trace theory explains a wide range of false-memory effects (laboratory and everyday, developmental) with a few principles built on one distinction: verbatim traces versus gist traces, stored in parallel. The theory makes new and sometimes counterintuitive predictions.
- Use in the paper: The dual-trace frame for "readers keep the gist". The claim that gist outlasts verbatim is taken from Reyna et al. (2016) below, which was read.
- Caveats: The abstract itself does not state forgetting rates. Gist memory also produces false memories: readers can "remember" meaning-consistent things that were never said. Text that is too compressed or ambiguous may invite those errors.

### Reyna & Brainerd (1995)
- Reference (APA 7): Reyna, V. F., & Brainerd, C. J. (1995). Fuzzy-trace theory: An interim synthesis. *Learning and Individual Differences, 7*(1), 1-75. https://doi.org/10.1016/1041-6080(95)90031-4
- Level: Record located (Crossref confirmed; abstract withheld by the publisher; only a machine-generated Semantic Scholar summary seen).
- Read from: https://api.crossref.org/works/10.1016/1041-6080(95)90031-4
- Establishes: A long synthesis of fuzzy-trace theory covering suggestibility and false memory, judgement and decision making, the development of forgetting, and retrieval (per the Semantic Scholar summary). Content not verified.
- Use in the paper: Background citation for fuzzy-trace theory only.
- Caveats: Do not cite for specific claims until it has been read.

### Reyna, Corbin, Weldon & Brainerd (2016) [added]
- Reference (APA 7): Reyna, V. F., Corbin, J. C., Weldon, R. B., & Brainerd, C. J. (2016). How fuzzy-trace theory predicts true and false memories for words, sentences, and narratives. *Journal of Applied Research in Memory and Cognition, 5*(1), 1-9. https://doi.org/10.1016/j.jarmac.2015.12.003
- Level: Full text read (first ~100k characters of the PMC text, covering the theory, the narrative experiment and the discussion).
- Read from: https://pmc.ncbi.nlm.nih.gov/articles/PMC4815269
- Establishes: Verbatim and gist traces are stored in parallel and fade at different rates. Verbatim recollection fades with delay, while gist is "a relatively stable form of memory", and false memories can outlast true ones. In a narrative experiment, 48 students read eight short stories and were tested about 30 minutes later and after 12 days. True but never-presented inference sentences were accepted more often than matched false sentences, even under verbatim instructions. Verbatim memory was used to reject meaning-consistent distractors, but it was often not retrieved.
- Use in the paper: Direct support that, for connected text, gist outlasts verbatim. The reader keeps what the text meant, so wording that carries no meaning has little lasting value.
- Caveats: The same gist mechanism makes readers accept inferences they were never told. If a shortened text invites a wrong inference, readers will remember it as if it had been stated. The sample is small (48) and all students.

### Baddeley (2012)
- Reference (APA 7): Baddeley, A. (2012). Working memory: Theories, models, and controversies. *Annual Review of Psychology, 63*, 1-29. https://doi.org/10.1146/annurev-psych-120710-100422
- Level: Abstract or publisher page read (the Annual Reviews page returned 403; abstract via OpenAlex).
- Read from: https://api.openalex.org/works/doi:10.1146/annurev-psych-120710-100422
- Establishes: An account of the multicomponent model of working memory (phonological loop, visuospatial sketchpad, central executive, episodic buffer). It separates the stable overall framework from specific models, discusses competing models, and argues for applying the theory outside the laboratory.
- Use in the paper: Standard citation for working memory having limited capacity.
- Caveats: The abstract gives no capacity figures; take those from elsewhere (e.g., Cowan, in another pass).

### Rayner (1998)
- Reference (APA 7): Rayner, K. (1998). Eye movements in reading and information processing: 20 years of research. *Psychological Bulletin, 124*(3), 372-422. https://doi.org/10.1037/0033-2909.124.3.372
- Level: Abstract or publisher page read.
- Read from: https://api.openalex.org/works/doi:10.1037/0033-2909.124.3.372
- Establishes: Reviews eye movements in reading and other tasks: fixations and saccades, the perceptual span, integration across saccades, how eye movements are controlled, and individual differences including dyslexia. Central theme: eye-movement data reflect cognitive processing moment by moment.
- Use in the paper: Methodological basis for measuring reading cost per word and per region. Reading time is spent on cognitive processing, so words that need processing but add no meaning have a cost.
- Caveats: Specific numbers (fixation durations, perceptual span size) were not taken from the abstract; check the full text before quoting them.

### Rayner, Schotter, Masson, Potter & Treiman (2016)
- Reference (APA 7): Rayner, K., Schotter, E. R., Masson, M. E. J., Potter, M. C., & Treiman, R. (2016). So much to read, so little time: How do we read, and can speed reading help? *Psychological Science in the Public Interest, 17*(1), 4-34. https://doi.org/10.1177/1529100615623267
- Level: Abstract or publisher page read (abstract via OpenAlex and Europe PMC, PMID 26769745; APS summary page; the SAGE full text returned 403).
- Read from: https://www.psychologicalscience.org/publications/speed_reading.html ; https://api.openalex.org/works/doi:10.1177/1529100615623267
- Establishes: Reading involves a trade-off between speed and accuracy. Readers are unlikely to double or triple their speed (e.g., from about 250 to 500-750 words per minute) and understand as well as at normal speed. Skimming or speed reading gives moderate comprehension. Presenting words one at a time (RSVP) prevents rereading and generally harms comprehension. The way to read faster without losing understanding is to become a more skilled language user. The APS summary adds that trained speed readers read faster with reduced comprehension.
- Use in the paper: Essential boundary. Readers cannot get through text faster without losing comprehension, so the time saved must come from the text having fewer words, not from reading it faster. Brevity reduces how much there is to read instead of raising reading speed, which avoids the trade-off. Also supports the ~250 wpm baseline.
- Caveats: Counter-evidence for any shortcut: skimming a long text is not equivalent to reading a short one. The review is not about edited text, so it does not test whether shortened text keeps comprehension.

### Gernsbacher (1990)
- Reference (APA 7): Gernsbacher, M. A. (1990). *Language comprehension as structure building*. Lawrence Erlbaum Associates. (Reissued 2013, Psychology Press, https://doi.org/10.4324/9780203772157)
- Level: Record located (Crossref record of the 2013 Psychology Press reissue; a 1990 DTIC technical report with the same title, https://doi.org/10.21236/ADA221854, also exists). The Erlbaum 1990 imprint comes from standard citation usage; the original edition's publisher page was not opened.
- Read from: https://api.crossref.org/works/10.4324/9780203772157
- Establishes: Not read. Known as the structure-building framework: comprehenders lay a foundation, map coherent information onto it, and shift to a new substructure when information is less coherent. First-mentioned participants have an advantage.
- Use in the paper: Possible support that coherent, connected text is integrated into one structure while loosely related material starts new substructures. Cite only after reading.
- Caveats: Contents not verified in this pass.

### Ebbinghaus (1885/1913)
- Reference (APA 7): Ebbinghaus, H. (1913). *Memory: A contribution to experimental psychology* (H. A. Ruger & C. E. Bussenius, Trans.). Teachers College, Columbia University. (Original work published 1885)
- Level: Full text read (index page and Chapter 7, "Retention and obliviscence as a function of the time").
- Read from: https://psychclassics.yorku.ca/Ebbinghaus/memory7.htm
- Establishes: Using himself as the only participant and lists of nonsense syllables, Ebbinghaus measured retention as the savings in relearning. The savings table (Section 28) is an image and was not read, but the text (Section 29) states the rough savings: about half after 1 hour, about a third after 1 day, about a quarter after 6 days, and about a fifth after 31 days. The study comprised 163 double tests.
- Use in the paper: Historical anchor for forgetting being fast at first and then slowing.
- Caveats: Nonsense syllables are the opposite of meaningful text. Meaningful material fades far less (see Kintsch et al., 1990, on situation models). One participant.

### Keenan, MacWhinney & Mayhew (1977) [added, record only]
- Reference (APA 7): Keenan, J. M., MacWhinney, B., & Mayhew, D. (1977). Pragmatics in memory: A study of natural conversation. *Journal of Verbal Learning and Verbal Behavior, 16*(5), 549-560. https://doi.org/10.1016/S0022-5371(77)80018-2
- Level: Record located.
- Read from: https://api.crossref.org/works/10.1016/S0022-5371(77)80018-2
- Establishes: Not read. It is usually cited as possible counter-evidence: verbatim memory for wording that carries high interpersonal or emotional content in natural conversation. That fits Kintsch et al. (1990, footnote 2), who say surface memory often lasts in other contexts.
- Use in the paper: Possible limit. Wording can itself carry meaning (tone, character voice, relationships), which matters for dialogue. Cut such wording only when its pragmatic content is kept.
- Caveats: Read before citing.

## Not verified or dropped

- No items from the list were dropped: every DOI was confirmed on Crossref, and every reference exists with the given authors, title, journal and year.
- The content of Daneman & Carpenter (1980), Kintsch & Keenan (1973), Bransford, Barclay & Franks (1972), Jarvella (1971), Sachs (1967) and Reyna & Brainerd (1995) was not read in the original (Elsevier/Springer blocked, no indexed abstract). Specific numbers attributed to them are not verified: the reading-span correlations, the 6.4 + 0.94p regression (from lecture slides only), the "turtles" stimuli, and the percentages for recall of the current versus the previous clause. Get the PDFs through a library before quoting any figure.
- Gernsbacher (1990) and Kintsch (1998): book records only; contents not checked.
- Rayner et al. (2016) and Rayner (1998): full texts blocked (SAGE and APA return 403); only abstract-level claims can be used. A search result gave DOI 10.1177/1529100615625998 for the 2016 paper; Crossref shows the paper's DOI is 10.1177/1529100615623267, and the other DOI was not used.
- Baddeley (2012): Annual Reviews blocked; abstract only.
- Ebbinghaus savings table (Section 28) is an image and was not read; the figures given come from his prose in Section 29.
