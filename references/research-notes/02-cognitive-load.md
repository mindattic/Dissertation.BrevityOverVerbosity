# Research notes 02: Cognitive load theory, redundancy and seductive details

Scope and access. This pass covers cognitive load theory (CLT) and the multimedia-learning evidence on extraneous, redundant and "seductive" (interesting but irrelevant) material: the strongest experimental case that cutting non-essential words helps comprehension and memory, and the main critiques and failures to replicate that limit it. Every DOI below was confirmed against the Crossref REST API (api.crossref.org/works) on 2026-12-11. Abstracts came from OpenAlex, Semantic Scholar, ERIC (api.ies.ed.gov) and Springer article pages. Four papers were read in full: de Jong (2010) and Leppink et al. (2013), both open-access PDFs from Springer, and Tislar & Steelman (2021) from PubMed Central. Taylor & Francis and ScienceDirect pages refused or returned no content, so Paas et al. (2003) and Rey (2012) are graded "Record located". Rey's and Sundararajan & Adesope's pooled numbers are given only as Tislar & Steelman (2021) report them, and are flagged as secondary.

### Chandler & Sweller (1991)
- Reference (APA 7): Chandler, P., & Sweller, J. (1991). Cognitive load theory and the format of instruction. *Cognition and Instruction, 8*(4), 293–332. https://doi.org/10.1207/s1532690xci0804_2
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1207/s1532690xci0804_2
- Establishes: Six experiments with electrical engineering and biology materials. Experiment 1 ran in an industrial training setting over 3 months, and integrated instructions beat split-source ones throughout. Integration did not help where the sources could be understood separately (Experiment 2). Experiments 3–5 found that "seemingly useful but nonessential explanatory material (e.g., a commentary on a diagram) could have deleterious effects even when presented in integrated format".
- Use in the paper: The founding evidence for the redundancy effect. Adding explanatory words that the learner does not need can harm learning, which directly supports "fewer words, same meaning". It also sets the first boundary: the harm depends on whether the extra material is actually needed.
- Caveats: No effect sizes in the abstract. The materials are technical diagram-plus-text instruction, not continuous prose or dialogue.

### Kalyuga, Ayres, Chandler & Sweller (2003)
- Reference (APA 7): Kalyuga, S., Ayres, P., Chandler, P., & Sweller, J. (2003). The expertise reversal effect. *Educational Psychologist, 38*(1), 23–31. https://doi.org/10.1207/S15326985EP3801_4
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1207/s15326985ep3801_4
- Establishes: A narrative review. Techniques "highly effective with inexperienced learners can lose their effectiveness and even have negative consequences when used with more experienced learners". The authors name this the expertise reversal effect.
- Use in the paper: The central moderator for the question "when does shorter text stop serving?" Explanatory elaboration that helps novices becomes redundant, and harmful, for experts. So the best length depends on the reader, and the same cut can help one reader and hurt another.
- Caveats: A review, not a meta-analysis, so the abstract gives no pooled effect. Crossref gives pp. 23–31. de Jong's reference list gives 23–32, but Crossref is the authority.

### Kalyuga (2007)
- Reference (APA 7): Kalyuga, S. (2007). Expertise reversal effect and its implications for learner-tailored instruction. *Educational Psychology Review, 19*(4), 509–539. https://doi.org/10.1007/s10648-007-9054-3
- Level: Abstract or publisher page read
- Read from: https://api.semanticscholar.org/graph/v1/paper/DOI:10.1007/s10648-007-9054-3
- Establishes: Reviews the empirical findings on interactions between prior knowledge and instructional technique since the mid-1990s. It links them to the older Aptitude-Treatment Interaction (ATI) literature and describes attempts at adaptive, learner-tailored systems.
- Use in the paper: Supports the argument that brevity should be calibrated to the reader, not maximised. de Jong (2010, full text read) quotes Kalyuga (2007, p. 515): methods that enhance germane load "may produce cognitive overload for less experienced learners, thus effectively converting germane load for experts into extraneous load for novice learners".
- Caveats: Review, abstract only. No pooled numbers were read.

### Oksa, Kalyuga & Chandler (2010) [added]
- Reference (APA 7): Oksa, A., Kalyuga, S., & Chandler, P. (2010). Expertise reversal effect in using explanatory notes for readers of Shakespearean text. *Instructional Science, 38*(3), 217–236. https://doi.org/10.1007/s11251-009-9109-6
- Level: Abstract or publisher page read
- Read from: https://api.ies.ed.gov/eric/?search=title:(learner%20expertise%20explanatory%20notes) (ERIC record EJ880290)
- Establishes: Line-by-line Modern English explanations were integrated into Elizabethan text. Novices given the notes reported lower cognitive load and comprehended better (Experiment 1, replicated with a different play in Experiment 3). For Shakespearean experts the effect reversed (Experiment 2), and retrospective protocols "indicated that the explanations were redundant for expert readers".
- Use in the paper: The closest CLT study to the dissertation's material: added words in literary dialogue text. Added explanation helps readers who lack the knowledge and hurts readers who have it. This cuts both ways for brevity: removing words that novices rely on would hurt them.
- Caveats: Crossref dates online publication to 2009 (issue 2010). The abstract gives no Ns or effect sizes. Comprehension was tested immediately, not later.

### Sweller (2010)
- Reference (APA 7): Sweller, J. (2010). Element interactivity and intrinsic, extraneous, and germane cognitive loads. *Educational Psychology Review, 22*(2), 123–138. https://doi.org/10.1007/s10648-010-9128-5
- Level: Abstract or publisher page read
- Read from: https://api.semanticscholar.org/graph/v1/paper/DOI:10.1007/s10648-010-9128-5
- Establishes: A theoretical paper. Element interactivity defines intrinsic load and is proposed to underlie extraneous load as well. Interactivity is intrinsic when it is essential to the task and extraneous when instructional procedures create it. Germane load is redefined in terms of intrinsic load.
- Use in the paper: Gives the conceptual test for "same meaning in fewer words". Words that add elements the reader must relate, without being essential to the content, are extraneous. The reformulation also partly answers the critiques below.
- Caveats: The Crossref title reads "Load" in the singular. Theoretical, with no data.

### Paas, Renkl & Sweller (2003)
- Reference (APA 7): Paas, F., Renkl, A., & Sweller, J. (2003). Cognitive load theory and instructional design: Recent developments. *Educational Psychologist, 38*(1), 1–4. https://doi.org/10.1207/S15326985EP3801_1
- Level: Record located
- Read from: https://api.crossref.org/works?query.bibliographic=Paas%20Renkl%20Sweller%202003 (metadata only; the publisher elides the abstract)
- Establishes: Not read directly. It is the editorial introduction to the 2003 *Educational Psychologist* special issue that contains Kalyuga et al. (2003) and Mayer & Moreno (2003). de Jong (2010, full text read) quotes it (p. 1): "Different materials differ in their levels of element interactivity and thus intrinsic cognitive load, and they cannot be altered by instructional manipulations". de Jong also cites it for the claim that the load types are additive.
- Use in the paper: A standard citation for the three-load framework as it stood in 2003, the version de Jong criticises.
- Caveats: Cite it for content only through de Jong's quotation, or read it first.

### Mayer, Heiser & Lonn (2001)
- Reference (APA 7): Mayer, R. E., Heiser, J., & Lonn, S. (2001). Cognitive constraints on multimedia learning: When presenting more material results in less understanding. *Journal of Educational Psychology, 93*(1), 187–198. https://doi.org/10.1037/0022-0663.93.1.187
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1037/0022-0663.93.1.187 (abstract plus the opening paragraph)
- Establishes: Four experiments in which college students watched a narrated animation on lightning formation (about 140 s). On-screen text that summarised (Experiment 1) or duplicated (Experiment 2) the narration lowered retention and transfer, a redundancy effect. Adding interesting but irrelevant details to the narration (Experiment 1), or irrelevant video clips within or before the lesson (Experiments 3–4), lowered transfer, a coherence or seductive-details effect.
- Use in the paper: The clearest single demonstration that "more material results in less understanding" when the extra material duplicates or decorates the core content. Strong support for cutting.
- Caveats: The lessons are very short and system-paced, and learners are undergraduates. de Jong (2010) argues that exactly these conditions create artificial time pressure. The abstract gives no effect sizes.

### Mayer & Moreno (2003)
- Reference (APA 7): Mayer, R. E., & Moreno, R. (2003). Nine ways to reduce cognitive load in multimedia learning. *Educational Psychologist, 38*(1), 43–52. https://doi.org/10.1207/S15326985EP3801_6
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1207/s15326985ep3801_6
- Establishes: Rests the cognitive theory of multimedia learning on three assumptions: dual channels, limited capacity and active processing. It defines overload as intended processing exceeding available capacity, analyses five overload scenarios, and pairs each with one or two load-reducing remedies tested in the authors' research.
- Use in the paper: Summarises the design principles: weeding out extraneous material, removing redundancy, signalling. Brevity is presented as one remedy for overload, not as an end in itself.
- Caveats: A synthesis of the authors' own lab work. The individual techniques (weeding, signalling and so on) were not confirmed here beyond what the abstract says.

### Mayer & Johnson (2008) [added]
- Reference (APA 7): Mayer, R. E., & Johnson, C. I. (2008). Revising the redundancy principle in multimedia learning. *Journal of Educational Psychology, 100*(2), 380–386. https://doi.org/10.1037/0022-0663.100.2.380
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1037/0022-0663.100.2.380
- Establishes: Narrated slides on lightning (16 slides, Experiment 1) and car brakes (8 slides, Experiment 2). Adding 2–3 printed words per slide, identical to the narration and placed next to the relevant part of the diagram, improved retention (d = 0.47 and 0.70) but not transfer.
- Use in the paper: A boundary on the redundancy principle and a concrete model for good brevity. Short, well-placed redundant cues can help, where full redundant text hurts. What matters is the amount and placement of the redundancy, not whether any exists.
- Caveats: Benefit on retention only, not transfer. Lab study with very short lessons.

### Adesope & Nesbit (2012)
- Reference (APA 7): Adesope, O. O., & Nesbit, J. C. (2012). Verbal redundancy in multimedia learning environments: A meta-analysis. *Journal of Educational Psychology, 104*(1), 250–263. https://doi.org/10.1037/a0026147
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1037/a0026147
- Establishes: 57 independent studies, mostly with postsecondary participants. Spoken–written presentations did not differ from written-only ones, but outperformed spoken-only ones. That advantage held for low-prior-knowledge learners, system-paced materials and picture-free materials. Presentations that displayed key terms extracted from the narration beat verbatim spoken–written presentations, and "accounted for much of the advantage" over spoken-only.
- Use in the paper: Important counter-weight. Verbatim verbal redundancy is not uniformly harmful and can help, especially for novices and without pictures. The abstract does support a brevity-friendly reading: condensed key terms beat full duplication.
- Caveats: The pooled effect sizes are not stated in the abstract and were not read. Redundancy here means the same words in two modalities, which is a different thing from verbose versus concise wording.

### Garner, Gillingham & White (1989)
- Reference (APA 7): Garner, R., Gillingham, M. G., & White, C. S. (1989). Effects of "seductive details" on macroprocessing and microprocessing in adults and children. *Cognition and Instruction, 6*(1), 41–57. https://doi.org/10.1207/s1532690xci0601_2
- Level: Abstract or publisher page read
- Read from: https://api.openalex.org/works/doi:10.1207/s1532690xci0601_2
- Establishes: Study 1: 20 adults read a three-paragraph expository text on insects, with or without seductive details. Those given the details were significantly worse at including the three main ideas in recall, while microprocessing and interest ratings were unaffected. Study 2: 36 seventh graders. Seductive details lowered macroprocessing relative to a version without them that had redundant signalling of main ideas, and also lowered microprocessing.
- Use in the paper: The origin of the seductive-details effect in plain prose, not multimedia, so it applies directly to dialogue. Interesting but inessential sentences crowd out the main ideas in recall.
- Caveats: Very small samples (20 and 36). The child comparison mixes removing details with adding signals. No effect sizes in the abstract.

### Rey (2012)
- Reference (APA 7): Rey, G. D. (2012). A review of research and a meta-analysis of the seductive detail effect. *Educational Research Review, 7*(3), 216–237. https://doi.org/10.1016/j.edurev.2012.05.003
- Level: Record located (numbers secondary)
- Read from: https://api.crossref.org/works/10.1016/j.edurev.2012.05.003 (metadata). The numbers come from Tislar & Steelman (2021), full text at https://pmc.ncbi.nlm.nih.gov/articles/PMC8442593/
- Establishes: As reported by Tislar & Steelman, the meta-analysis covers 39 studies. Retention: 34 studies, 3,535 participants, weighted mean d = 0.30 (99% CI 0.20–0.39). Transfer: 21 studies, 1,634 participants, d = 0.48 (99% CI 0.34–0.61). Of the 39 studies, 11 supported the effect, 13 were mixed and 15 did not support it. By type, seductive text gave d = 0.27 (retention) and 0.65 (transfer), seductive illustrations 0.95 and 0.83, and other details 0.10 and 0.18. A 2023 *Instructional Science* article, seen only as a search snippet and not read, attributes to Rey the finding that effects were stronger under limited study time.
- Use in the paper: Pooled support that irrelevant additions cost retention and especially transfer. The vote count (15 of 39 studies not supporting the effect) is itself evidence of inconsistency.
- Caveats: All numbers are secondary. Verify them in the original before quoting. The ScienceDirect page refused automated access.

### Sundararajan & Adesope (2020)
- Reference (APA 7): Sundararajan, N., & Adesope, O. (2020). Keep it coherent: A meta-analysis of the seductive details effect. *Educational Psychology Review, 32*(3), 707–734. https://doi.org/10.1007/s10648-020-09522-4
- Level: Abstract or publisher page read (numbers secondary)
- Read from: https://link.springer.com/article/10.1007/s10648-020-09522-4 (abstract) and ERIC EJ1263249. The numbers come from Tislar & Steelman (2021), PMC8442593.
- Establishes: The abstract says seductive details "can hinder learning". Mean effects were moderated by the presence of seductive details, image type used in comparison, delivery format, language, subject, learner pacing, recall question type and manipulation-check approach. As reported by Tislar & Steelman: 58 papers, 68 effect sizes, 7,521 participants. Retention-only g = −0.37 (19 results, 2,147 participants, 95% CI −0.60 to −0.13). Retention and transfer combined g = −0.41 (43 results, 4,576 participants, 95% CI −0.55 to −0.28). Transfer-only, six results with 798 participants, is reported as g = 0.46 with a CI that appears to be a typo.
- Use in the paper: The most current pooled estimate that interesting but irrelevant content harms learning, with a small-to-moderate effect. Pacing and format moderate it.
- Caveats: An overall g = −0.33 appears only in a tertiary summary (inspire.acu.edu.au, read), which also garbles Rey's numbers. Do not cite −0.33 without the original. Crossref lists the first author's given name as "NarayanKripa". The abstract itself gives no numbers.

### Tislar & Steelman (2021)
- Reference (APA 7): Tislar, K. L., & Steelman, K. S. (2021). Inconsistent seduction: Addressing confounds and methodological issues in the study of the seductive detail effect. *Brain and Behavior, 11*(9), Article e2322. https://doi.org/10.1002/brb3.2322
- Level: Full text read (all body sections: Introduction 1.1–1.6, Methods, Results 3.1–3.8, Discussion, Conclusions. The reference list was cut off after item 41.)
- Read from: https://pmc.ncbi.nlm.nih.gov/articles/PMC8442593/
- Establishes: A 3 × 2 between-subjects design: detail type (none, low-interest, high-interest) × learning objectives (given or not). 132 undergraduates were recruited and 110 analysed after excluding those with a geology background. The lesson was a 10-screen plate-tectonics text of 987 core words, with about 460 words of details matched on length and reading level. The main effect of detail type was not significant for recall, F(2,103) = 1.19, p = .31, or transfer, F(2,103) = 2.11, p = .13. A seductive-detail effect appeared only when objectives were given: recall F(2,52) = 4.82, p = .01, ηp² = .16; no-details vs. high-interest d = 0.67. Without objectives, no-details learners scored lower on transfer than low-interest learners (d = 0.71). Mental effort did not differ.
- Use in the paper: The key verified counter-evidence. Once length, reading level and interest are controlled, adding interesting material did not reliably harm learning. The authors suggest educators need not overly fear interesting but irrelevant material, and they flag publication bias and confounds such as longer seductive passages.
- Caveats: Modest cells (16–22 per group). One topic. Immediate testing only.

### Towler et al. (2008) [added]
- Reference (APA 7): Towler, A., Kraiger, K., Sitzmann, T., Van Overberghe, C., Cruz, J., Ronen, E., & Stewart, D. (2008). The seductive details effect in technology-delivered instruction. *Performance Improvement Quarterly, 21*(2), 65–86. https://doi.org/10.1002/piq.20023
- Level: Abstract or publisher page read
- Read from: ERIC record EJ823850 via https://api.ies.ed.gov/eric/
- Establishes: Two computer-based training studies with college students learning Excel or Word mail merge. "Contrary to most prior results, we found no negative effect for seductive details on recognition tests, and we found a facilitative effect on transfer performance."
- Use in the paper: A reverse finding: interesting extra material helped transfer in procedural software training. It limits any blanket claim that cutting non-essential content always helps.
- Caveats: Ns and effect sizes not in the abstract. Procedural skill, not comprehension of narrative text.

### Wang, Ardasheva, Carbonneau & Liu (2021) [added]
- Reference (APA 7): Wang, Z., Ardasheva, Y., Carbonneau, K., & Liu, Q. (2021). Testing the seductive details effect: Does the format or the amount of seductive details matter? *Applied Cognitive Psychology, 35*(3), 761–774. https://doi.org/10.1002/acp.3801
- Level: Abstract or publisher page read
- Read from: ERIC record EJ1294188 via https://api.ies.ed.gov/eric/
- Establishes: Experiment 1 tested seductive images with 88 students (no image n = 30, one per screen n = 30, several per screen n = 28). Experiment 2 tested seductive text with 93 students (none n = 33, short n = 33, long n = 30). Students given longer seductive text "significantly outperformed" those with shorter or no seductive details on transfer. Multiple images showed no such benefit.
- Use in the paper: A direct reverse finding on length. More irrelevant but interesting text improved transfer, so the cost of added text is not monotonic.
- Caveats: The abstract calls the participants "middle school students" with a mean age of about 17.3–17.5. Check this in the original. Effect sizes not in the abstract.

### de Jong (2010)
- Reference (APA 7): de Jong, T. (2010). Cognitive load theory, educational research, and instructional design: Some food for thought. *Instructional Science, 38*(2), 105–134. https://doi.org/10.1007/s11251-009-9110-0
- Level: Full text read (all sections: Introduction; The three types of cognitive load revisited; Conceptual issues; Research issues, including measurement; Individual differences; External validity; Conclusions)
- Read from: https://link.springer.com/content/pdf/10.1007/s11251-009-9110-0.pdf (open access)
- Establishes: The review is built on the 35 most-cited "cognitive load" articles in Web of Science education categories. It argues that CLT is "hard or even impossible to falsify" because outcomes are explained post hoc as germane or extraneous load. The dominant measure, Paas's (1992) one-item mental-effort scale, is used in inconsistent forms, is not concurrent, and cannot detect overload. Many studies show performance differences without load differences. On external validity, most CLT studies use psychology students, very short study times (Mayer & Johnson, 2008: about 2.5 min) and system pacing that blocks rereading and note-taking. The modality effect often disappears under learner pacing.
- Use in the paper: The main critique bounding the CLT case for brevity. Benefits shown in fast, system-paced lab lessons may shrink when readers control their own pace. That is relevant to game dialogue, which players advance themselves. de Jong also notes that redundant representations can support deep learning (Ainsworth, 2006), and cites Mayer & Johnson (2008): short, adjacent redundancy helps.
- Caveats: Published online in 2009, issue 2010. A critique, not new data.

### Schnotz & Kürschner (2007)
- Reference (APA 7): Schnotz, W., & Kürschner, C. (2007). A reconsideration of cognitive load theory. *Educational Psychology Review, 19*(4), 469–508. https://doi.org/10.1007/s10648-007-9053-4
- Level: Abstract or publisher page read
- Read from: https://link.springer.com/article/10.1007/s10648-007-9053-4 (abstract; also ERIC EJ785062)
- Establishes: Identifies "fundamental conceptual problems". The theory allows "different and contradicting possibilities to explain some empirical results". The authors stress that "reduction of cognitive load can sometimes impair learning rather than enhancing it". They reconsider CLT through Vygotsky's zone of proximal development and implicit learning, and separate task performance from learning.
- Use in the paper: The direct theoretical warning against equating less load (or fewer words) with more learning. Material that is too easy may under-engage the reader, which limits the claim that brevity is always better.
- Caveats: Abstract only. The specific arguments were seen only through de Jong's citations of them.

### Leppink, Paas, Van der Vleuten, Van Gog & Van Merriënboer (2013)
- Reference (APA 7): Leppink, J., Paas, F., Van der Vleuten, C. P. M., Van Gog, T., & Van Merriënboer, J. J. G. (2013). Development of an instrument for measuring different types of cognitive load. *Behavior Research Methods, 45*(4), 1058–1072. https://doi.org/10.3758/s13428-013-0334-1
- Level: Full text read (introduction and measurement review; Studies I–IV methods and results tables; Discussion, including "Question wording effects")
- Read from: https://link.springer.com/content/pdf/10.3758/s13428-013-0334-1.pdf
- Establishes: A 10-item instrument: 3 items for intrinsic load, 3 for extraneous and 4 for germane. Principal component analysis in statistics lectures for PhD students (n = 56) gave three components, with Cronbach's α of .81, .75 and .82. Confirmatory factor analysis on three bachelor cohorts (ns = 171, 136, 148) supported the three-factor model. A randomized experiment with 58 freshmen found that prior knowledge predicted lower intrinsic load, and that an unfamiliar formula format raised extraneous load, though no harm to posttest scores was detected. The authors note that earlier scales vary in format, are often unvalidated single Likert items, and that "how difficult it is to learn with particular material" could mean extraneous load to one learner and intrinsic load to another.
- Use in the paper: Shows how load is measured, and how weakly. Claims that a shorter text "reduces extraneous load" usually rest on one-item self-reports or are inferred from test scores. A multi-item instrument exists, but it was validated in statistics teaching.
- Caveats: Domain-specific wording ("statistics"). Small experimental N. The authors themselves call for larger samples and qualitative checks of how learners read the items.

## Not verified or dropped

- Tislar & Steelman "(2021?)": confirmed as 2021, *Brain and Behavior* 11(9), e2322. It says what was expected (an inconsistent or null effect) and was read in full.
- Rey (2012): could not open the abstract or full text. ScienceDirect refused automated access. All of its numbers are secondary (via Tislar & Steelman) and must be checked before quoting.
- Sundararajan & Adesope (2020): the abstract was read but the full text was not. The overall pooled g is unconfirmed: −0.33 appears only in a tertiary summary that also misreports Rey. Subgroup g values are secondary.
- Paas, Renkl & Sweller (2003): record located only. It is a 4-page editorial with no abstract. Content is known only through de Jong's quotations.
- Adesope & Nesbit (2012): pooled effect sizes not obtained. Only the direction of the findings is verified.
- Yeung, Jin & Sweller (1998), *Contemporary Educational Psychology, 23*(1), 1–21, https://doi.org/10.1006/ceps.1997.0951: DOI confirmed, but no abstract was retrievable. Dropped as a source here. Oksa et al. (2010) covers the same text-based expertise-reversal point.
- Search snippets, not counted as read: a 2023 *Instructional Science* article (https://doi.org/10.1007/s11251-023-09632-w) saying Rey found stronger effects under limited study time, and a reported 2026 *Educational Psychology Review* meta-analysis of 50 studies (20,883 students). Neither was opened. Pass 3 or later should try to locate and read the 2026 meta-analysis.
- None of the 15 assigned sources was found to contradict its expected content. The only qualification is that Schnotz & Kürschner (2007) and de Jong (2010) are critiques that explicitly argue reducing load can impair learning, which is the reason they are included.
