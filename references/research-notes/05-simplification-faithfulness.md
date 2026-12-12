# Research notes 05: Text simplification, sentence compression, summarization faithfulness and meaning-preservation evaluation

Scope and access. This pass covers whether automatic shortening (sentence compression, simplification, abstractive and LLM summarization) keeps the meaning of the source, and how meaning retention is measured (n-gram metrics such as ROUGE, BLEU and SARI; pyramid content units; entailment- and NLI-based consistency checks; human faithfulness ratings; reader comprehension tests). Full PDFs were downloaded from the ACL Anthology, arXiv, AAAI and Springer and converted to text with pdftotext. The "Level" line names the sections actually read; numbers below are only those seen in those sections. DOIs were confirmed on Crossref (api.crossref.org) or on the ACL Anthology landing page. Where a table came out garbled in text extraction, I quote only values whose row and column could be identified without doubt. The ScienceDirect (Knight & Marcu 2002) and ACM (Rello et al., W4A 2013) full texts were paywalled or returned 403. For those two, only the record is graded, and readable stand-ins are listed separately.

### Knight & Marcu (2000; journal version 2002)
- Reference (APA 7): Knight, K., & Marcu, D. (2002). Summarization beyond sentence extraction: A probabilistic approach to sentence compression. *Artificial Intelligence, 139*(1), 91–107. https://doi.org/10.1016/S0004-3702(02)00222-9. Conference precursor: Knight, K., & Marcu, D. (2000). Statistics-based summarization — step one: Sentence compression. In *Proceedings of the Seventeenth National Conference on Artificial Intelligence (AAAI-00)*. AAAI Press. [Page range not confirmed, so none is given.]
- Level: 2002 journal article: Record located (Crossref metadata confirmed; ScienceDirect returned 403; no abstract on Crossref, Semantic Scholar or OpenAlex). 2000 AAAI precursor: Full text read (abstract, decision-based model, Evaluation section, Figure 5, Table 1 compression row).
- Read from: https://api.crossref.org/works/10.1016/S0004-3702(02)00222-9 ; https://cdn.aaai.org/AAAI/2000/AAAI00-108.pdf
- Establishes: (From the AAAI 2000 version.) The paper proposes two learned sentence-compression models, a noisy-channel model and a decision-based shift-reduce-drop model, trained on 1,067 long/short sentence pairs. Four judges rated outputs on 1–5 scales for grammaticality and "importance" (keeping the most important words). On 32 test sentences (average 21 words), the compression rates were 63.70% for the baseline, 70.37% for the noisy-channel model, 57.19% for the decision-based model and 53.33% for humans. Both models beat the bigram baseline at p < 0.01. Figure 5 shows the more aggressive decision-based model producing output that "is grammatical, but the semantics is negatively affected" ("Many debugging features."). The more conservative noisy-channel model kept more of the meaning.
- Use in the paper: The founding statement of compression as deletion under grammatical and content constraints. It gives an early concrete example that greater shortening (decision-based, about half the length) trades away meaning, while humans compressed hardest and still kept the important content.
- Caveats: Very small test set (32 sentences, four judges). Deletion-only compression, not rewriting. Cite the 2002 journal version for the record and the 2000 version for numbers, or check the 2002 text before attributing numbers to it.

### Siddharthan (2014)
- Reference (APA 7): Siddharthan, A. (2014). A survey of research on text simplification. *ITL – International Journal of Applied Linguistics, 165*(2), 259–298. https://doi.org/10.1075/itl.165.2.06sid
- Level: Abstract or publisher page read (Crossref abstract).
- Read from: https://api.crossref.org/works/10.1075/itl.165.2.06sid
- Establishes: Defines text simplification narrowly as "reducing the linguistic complexity of a text, while still retaining the original information and meaning". It also notes broader operations: conceptual simplification, elaborative modification (adding redundancy and explicitness to emphasise key points) and summarisation (omitting peripheral information). The abstract states there is "substantial evidence that manual text simplification is an effective intervention for many readers", while automatic simplification is a young field.
- Use in the paper: Definitional anchor: simplification must keep meaning by definition. Elaborative modification, which lengthens text to help comprehension, is a recognised strategy, and so is counter-evidence to "shorter is always better".
- Caveats: Only the abstract was read. The claimed evidence for manual simplification is not itemised here and must be traced in the body before being relied on.

### Shardlow (2014)
- Reference (APA 7): Shardlow, M. (2014). A survey of automated text simplification. *International Journal of Advanced Computer Science and Applications, Special Issue on Natural Language Processing 2014*, *4*(1). https://doi.org/10.14569/SpecialIssue.2014.040109
- Level: Abstract or publisher page read.
- Read from: https://thesai.org/Publications/ViewPaper?Volume=4&Issue=1&Code=SpecialIssue&SerialNo=9 ; Crossref record
- Establishes: Surveys automated simplification research from 1998 to 2013 (lexical, syntactic, statistical-machine-translation and hybrid approaches). It frames simplification as rewriting structure and vocabulary for end users such as second-language learners, and as preprocessing and assistive technology.
- Use in the paper: Background taxonomy of simplification operations, for comparison with the rules the case-study LLM follows.
- Caveats: Abstract level only. No page range was listed on the publisher page or Crossref.

### Xu, Callison-Burch & Napoles (2015)
- Reference (APA 7): Xu, W., Callison-Burch, C., & Napoles, C. (2015). Problems in current text simplification research: New data can help. *Transactions of the Association for Computational Linguistics, 3*, 283–297. https://doi.org/10.1162/tacl_a_00139
- Level: Full text read (abstract, Section 1 Introduction, Table 1 categories).
- Read from: https://aclanthology.org/Q15-1021.pdf
- Establishes: An opinion paper with corpus analysis. It argues that the Simple Wikipedia (PWKP) corpus is a poor basis for simplification research. Manual inspection found "about 50% of the sentence pairs in the PWKP corpus are not simplifications": 17% were not aligned and 33% were "not simpler". The authors introduce the Newsela corpus of news articles rewritten by professional editors at several reading levels.
- Use in the paper: Shows that what counts as a "simplified" or "shortened" parallel version is often not simpler and sometimes not even the same content. So the gold standard itself needs auditing, which is relevant to how the case study's reference judgments are built.
- Caveats: Concerns data for training and evaluation, not reader outcomes. The category percentages come from a manual sample (sample size not re-read here).

### Xu, Napoles, Pavlick, Chen & Callison-Burch (2016)
- Reference (APA 7): Xu, W., Napoles, C., Pavlick, E., Chen, Q., & Callison-Burch, C. (2016). Optimizing statistical machine translation for text simplification. *Transactions of the Association for Computational Linguistics, 4*, 401–415. https://doi.org/10.1162/tacl_a_00107
- Level: Full text read (abstract, Section 2 SARI definition, Sections 4.2–4.4, Tables 4–7).
- Read from: https://aclanthology.org/Q16-1029.pdf
- Establishes: Introduces SARI, which scores the words a system adds, keeps and deletes against both the input and multiple references, and FKBLEU. In sentence-level Spearman correlations with human ratings (Table 7, eight references), existing metrics (FK, BLEU, iBLEU) "fail to measure the most important aspect of simplification — simplicity". Tuning towards BLEU with all eight references produced no change at all (output identical to input), which scores a near-perfect 99.05 BLEU. The paper also states that "SARI has highest correlation with human judgments of simplicity, but BLEU exhibits higher correlations on grammaticality and meaning preservation". As read from Table 7: multi-reference BLEU correlates about 0.70 with Meaning and about 0.11 with Simplicity, and SARI about 0.40 with Meaning and about 0.34 with Simplicity.
- Use in the paper: Central to measurement. No single automatic metric captures both "simpler" and "same meaning". Overlap metrics reward copying the input, so a system that changes nothing looks faithful. Simplicity and meaning retention have to be measured separately.
- Caveats: The task here is paraphrase-only simplification (no deletion or splitting), which the authors say makes automatic evaluation easier. The Table 7 values were reconstructed from text extraction that broke the row layout, so check them against the PDF before quoting.

### Maynez, Narayan, Bohnet & McDonald (2020)
- Reference (APA 7): Maynez, J., Narayan, S., Bohnet, B., & McDonald, R. (2020). On faithfulness and factuality in abstractive summarization. In *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics* (pp. 1906–1919). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.acl-main.173
- Level: Full text read (abstract, Introduction, Section 5 human evaluation incl. 5.1–5.5, Tables 2 and 4).
- Read from: https://aclanthology.org/2020.acl-main.173.pdf
- Establishes: Human evaluation of 500 XSum articles × 5 summaries (2,500 pairs), each judged by three trained annotators. The share of summaries with at least one hallucinated span (intrinsic or extrinsic) was 75.3% for PTGEN, 78.5% for TCONVS2S, 79.3% for TRANS2S, 73.1% for BERTS2S and 76.9% for the human GOLD references. Only 20.7–26.9% of system summaries were fully faithful. Intrinsic hallucination (misrepresenting the document's own information) was 16.9–19.9% for systems against 7.4% for gold. Spearman correlations with faithfulness were weak for ROUGE-1/2/L (0.197/0.162/0.162) and BERTScore (0.190), and moderate for textual entailment (0.431).
- Use in the paper: Core evidence that single-sentence abstractive compression often adds or distorts content, and that ROUGE barely tracks faithfulness. Supports the paper's use of a separate meaning-preservation check rather than overlap scores.
- Caveats: Extreme single-sentence summarisation (XSum), whose gold references are themselves often unfaithful, so the very high extrinsic rates partly reflect the dataset. Models predate instruction-tuned LLMs.

### Kryscinski, McCann, Xiong & Socher (2020)
- Reference (APA 7): Kryscinski, W., McCann, B., Xiong, C., & Socher, R. (2020). Evaluating the factual consistency of abstractive text summarization. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)* (pp. 9332–9346). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.750
- Level: Full text read (abstract, Introduction, results tables and human-study passages, located by keyword search).
- Read from: https://aclanthology.org/2020.emnlp-main.750.pdf
- Establishes: Proposes FactCC, a weakly supervised consistency classifier trained on rule-transformed source sentences. It predicts whether each summary sentence is consistent, extracts supporting source spans and marks inconsistent spans. The Introduction states that "up to 30% of summaries generated by abstractive models contain factual inconsistencies", citing prior studies, and that the most common metrics do not check consistency. In a human study, model-highlighted spans made annotators 21% faster and raised inter-annotator agreement (Fleiss' kappa) by 38%.
- Use in the paper: An example of an automatic meaning-preservation check, and evidence that showing the source evidence next to the shortened text helps humans verify it, which bears on disclosure design.
- Caveats: The 30% figure is a secondary citation. FactCC was developed on CNN/DailyMail news and transferred less well to more abstractive XSum.

### Laban, Schnabel, Bennett & Hearst (2022)
- Reference (APA 7): Laban, P., Schnabel, T., Bennett, P. N., & Hearst, M. A. (2022). SummaC: Re-visiting NLI-based models for inconsistency detection in summarization. *Transactions of the Association for Computational Linguistics, 10*, 163–177. https://doi.org/10.1162/tacl_a_00453
- Level: Full text read (abstract, Introduction, Section 5 Results).
- Read from: https://aclanthology.org/2022.tacl-1.10.pdf
- Establishes: Natural language inference (NLI) models looked weak at inconsistency detection only because they were applied at the wrong granularity. Segmenting into sentences and aggregating sentence-pair entailment scores (SummaC-ZS, SummaC-Conv) fixes this. SummaC-Conv reaches 74.4% balanced accuracy on a six-dataset benchmark, 5 points above prior work (QuestEval). The Introduction cites Pagnoni et al. (2021) that state-of-the-art pre-trained models "can generate inconsistent summaries in more than 70% of all cases".
- Use in the paper: Supports a sentence-level entailment check as a practical, scalable meaning-retention test for a large shortened dialogue corpus, since each line can be compared with its original.
- Caveats: About 74% balanced accuracy means roughly one in four judgments is wrong. Developed on news summaries, not dialogue or narrative. The 70% figure is secondary.

### Fabbri, Kryściński, McCann, Xiong, Socher & Radev (2021)
- Reference (APA 7): Fabbri, A. R., Kryściński, W., McCann, B., Xiong, C., Socher, R., & Radev, D. (2021). SummEval: Re-evaluating summarization evaluation. *Transactions of the Association for Computational Linguistics, 9*, 391–409. https://doi.org/10.1162/tacl_a_00373
- Level: Full text read (abstract, Section 4.3 Human Annotations, Section 5 metric correlations incl. Table 2, start of Section 6).
- Read from: https://aclanthology.org/2021.tacl-1.24.pdf
- Establishes: Benchmarks 23 summarisation models and 14 or more metrics against expert and crowd judgments. Each summary was scored by 5 crowd and 3 expert workers, 12,800 summary-level annotations in all. The correlation between crowd and expert scores was "close to 0". In Table 2 (system-level Kendall's tau with expert consistency ratings), compression ratio correlates −0.4265 with consistency, and novel bigrams and trigrams −0.5441 and −0.5735. The authors attribute surprisingly strong metric–consistency correlations to "the low abstractiveness of most neural models". Reference summaries scored poorly on consistency because they contained extraneous material.
- Use in the paper: Directly relevant to brevity. At system level, systems that compress more and write more new wording are rated less consistent with the source. It also shows that non-expert judgments of summary quality can disagree with experts, so who judges meaning retention matters.
- Caveats: System-level correlation over a small number of systems on CNN/DailyMail news. It does not show that compression causes inconsistency within a text.

### Nenkova & Passonneau (2004)
- Reference (APA 7): Nenkova, A., & Passonneau, R. (2004). Evaluating content selection in summarization: The pyramid method. In *Proceedings of the Human Language Technology Conference of the North American Chapter of the Association for Computational Linguistics: HLT-NAACL 2004* (pp. 145–152). Association for Computational Linguistics. https://aclanthology.org/N04-1019/
- Level: Full text read (abstract, Introduction, Sections 2–3 on DUC and SCUs).
- Read from: https://aclanthology.org/N04-1019.pdf
- Establishes: Proposes evaluating content through Summary Content Units (SCUs), units of meaning no larger than a clause, identified across several human summaries. Each SCU is weighted by how many model summaries express it (for example, an SCU with weight 4). The method takes as its foundation that "no single best model summary exists". The authors argue it is reliable, predictive and diagnostic, unlike the then-current DUC human evaluation.
- Use in the paper: The template for measuring meaning retention as propositions kept rather than words matched. It suits checking whether shortened dialogue still carries each content unit of the original.
- Caveats: Labour-intensive manual annotation. No DOI on the ACL Anthology page.

### Lin (2004)
- Reference (APA 7): Lin, C.-Y. (2004). ROUGE: A package for automatic evaluation of summaries. In *Text Summarization Branches Out* (pp. 74–81). Association for Computational Linguistics. https://aclanthology.org/W04-1013/
- Level: Full text read (abstract, Introduction, Section 6 summary, Section 7 Conclusions).
- Read from: https://aclanthology.org/W04-1013.pdf
- Establishes: Defines ROUGE-N, -L, -W and -S as n-gram, longest-common-subsequence and skip-bigram overlap with human reference summaries. It validates them by correlation with DUC 2001–2003 human judgments. Several variants correlated above 0.70 in some settings, and multiple references and stopword removal generally helped.
- Use in the paper: The standard overlap metric whose validity for faithfulness is critiqued below. It measures resemblance to references, not entailment of the source.
- Caveats: The validation was against DUC content-coverage judgments for mostly extractive systems, not faithfulness. Critiques that ROUGE poorly tracks faithfulness (verified here): Maynez et al. (2020), Table 4, ROUGE |rs| 0.16–0.20 with faithfulness; Zhang et al. (2024), Figure 6, ROUGE-L vs faithfulness "weak" with XSum references; Xu et al. (2016) on the analogous BLEU problem.

### Goyal, Li & Durrett (2022)
- Reference (APA 7): Goyal, T., Li, J. J., & Durrett, G. (2022). *News summarization and evaluation in the era of GPT-3* (arXiv:2209.12356v2). arXiv. https://doi.org/10.48550/arXiv.2209.12356
- Level: Full text read (abstract, Introduction, Section 3 human study incl. Table 3 and Figure 5).
- Read from: https://arxiv.org/abs/2209.12356 ; https://arxiv.org/pdf/2209.12356
- Establishes: Annotators chose zero-shot GPT-3 (text-davinci-002) summaries as best for 58% (CNN) and 57% (BBC) of articles, against 36%/20% for fine-tuned BRIO and 8%/30% for T0, beating the next model by at least 20 points (paired bootstrap, p = 2×10⁻³ and 6×10⁻⁴). Annotators often gave "misleading or incorrect information" as the reason for rejecting BRIO. Agreement was low: the best-summary choice was unanimous for fewer than 30% of articles. The abstract reports that both reference-based and reference-free automatic metrics cannot reliably evaluate GPT-3 summaries.
- Use in the paper: Evidence that instruction-following LLM shortening can be preferred by readers over earlier systems. It also shows that the metrics the field used cannot be trusted to validate LLM output, which argues for human or entailment-based checks of the case-study corpus.
- Caveats: Preference is not faithfulness or comprehension. Small annotator pool (three per item). arXiv preprint; I did not confirm any later peer-reviewed venue. The arXiv DOI follows arXiv's standard 10.48550 pattern and was not checked on Crossref.

### Zhang, Ladhak, Durmus, Liang, McKeown & Hashimoto (2024)
- Reference (APA 7): Zhang, T., Ladhak, F., Durmus, E., Liang, P., McKeown, K., & Hashimoto, T. B. (2024). Benchmarking large language models for news summarization. *Transactions of the Association for Computational Linguistics, 12*, 39–57. https://doi.org/10.1162/tacl_a_00632
- Level: Full text read (abstract, Introduction, Section 3 Table 2, Section 4.2 freelance-writer comparison, 4.3, Figures 5–6 captions).
- Read from: https://aclanthology.org/2024.tacl-1.3.pdf
- Establishes: Human evaluation of ten LLMs found that instruction tuning, not model size, drives zero-shot summarisation quality. Zero-shot Instruct Davinci scored 0.99 (CNN/DM) and 0.97 (XSum) on binary faithfulness, against 0.84 and 0.37 for the existing reference summaries. Freelance writers from Upwork re-summarised 100 articles. Annotators "equally prefer" freelance and Instruct Davinci summaries (average lengths 53.2 vs 52.0 words), but individual preferences varied widely (Krippendorff's alpha 0.07). More abstractive human summaries were judged more informative only 51.1% of the time (alpha 0.32).
- Use in the paper: The strongest evidence that modern instruction-tuned LLMs can shorten text with high faithfulness and at human-comparable quality. It also shows that "quality" judgments vary by reader.
- Caveats: News, short summaries, OpenAI models of 2022–23. Faithfulness was a binary human judgment, and readers' comprehension was not tested.

### Ji, Lee, Frieske, Yu, Su, Xu, Ishii, Bang, Madotto & Fung (2023)
- Reference (APA 7): Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y. J., Madotto, A., & Fung, P. (2023). Survey of hallucination in natural language generation. *ACM Computing Surveys, 55*(12), 1–38. https://doi.org/10.1145/3571730
- Level: Full text read (abstract and Section 2 definitions, arXiv version); Crossref abstract.
- Read from: https://arxiv.org/pdf/2202.03629 ; https://api.crossref.org/works/10.1145/3571730
- Establishes: Defines intrinsic hallucination (output that contradicts the source) and extrinsic hallucination (output that cannot be verified from the source, and not always wrong). It defines faithfulness as "staying consistent and truthful to the provided source", the antonym of hallucination. It surveys metrics and mitigation across summarisation, dialogue generation, generative question answering, data-to-text and machine translation.
- Use in the paper: The vocabulary for classifying meaning errors in the shortened corpus: contradiction vs unsupported addition, separate from omission.
- Caveats: Survey. The reading was the arXiv preprint, not the final ACM version.

### Devaraj, Marshall, Wallace & Li (2021)
- Reference (APA 7): Devaraj, A., Marshall, I., Wallace, B., & Li, J. J. (2021). Paragraph-level simplification of medical texts. In *Proceedings of the 2021 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies* (pp. 4972–4984). Association for Computational Linguistics. https://doi.org/10.18653/v1/2021.naacl-main.395
- Level: Full text read (abstract, Section 5.3 automatic metrics, Section 5.4 manual examination, Table 8).
- Read from: https://aclanthology.org/2021.naacl-main.395.pdf
- Establishes: Builds a Cochrane corpus of technical abstracts paired with plain-language summaries and trains BART with an unlikelihood penalty on jargon. Manual examination of 40 outputs found the generated texts "all significantly shorter" than both the abstracts and the human plain-language summaries. Higher penalty weights gave "shorter, more readable summaries at the expense of information completeness" and raised the likelihood of hallucination. The authors conclude there is "a tradeoff between completeness of information and conciseness". Hallucinated evidence dates (e.g. "up-to-date as of February 2016") were the most common error. SARI and ROUGE/BLEU moved in opposite directions.
- Use in the paper: Direct evidence for where shortening stops serving meaning: pushing for shorter, simpler output loses information and invents content in a high-stakes domain.
- Caveats: Author inspection of 40 samples, not a blinded rating or a reader study. Pre-LLM BART models. Note the author order on the ACL Anthology (Devaraj, Marshall, Wallace, Li), which differs from the order in the brief.

### Guidroz, Ardila, Li, et al. (2025) [added]
- Reference (APA 7): Guidroz, T., Ardila, D., Li, J., Mansour, A., Jhun, P., Gonzalez, N., Ji, X., Sanchez, M., Kakarmath, S., Bellaiche, M. M. J., Garrido, M. Á., Ahmed, F., Choudhary, D., Hartford, J., Xu, C., Serrano Echeverria, H. J., Wang, Y., Shaffer, J., Cao, E., … Duong, Q. (2025). *LLM-based text simplification and its effect on user comprehension and cognitive load* (arXiv:2505.01980). arXiv. https://doi.org/10.48550/arXiv.2505.01980 [Full list has 26 authors; in APA 7 list the first 19, an ellipsis, then the last.]
- Level: Full text read (abstract, Methods on the error rubric, Results, Limitations).
- Read from: https://arxiv.org/abs/2505.01980 ; https://arxiv.org/pdf/2505.01980
- Establishes: A Gemini-based "minimally lossy" simplifier was tuned by automated prompt refinement against a score of readability minus weighted completeness and entailment errors. In a randomized study, 4,563 participants (49,582 MCQ answers, 31 texts, 6 domains) read the original or the simplified text. MCQ accuracy rose 3.9 points (44.3% to 48.2%, 95% CI 1.6–6.3, p < 0.05), with the largest gain for PubMed (14.6 points) and smaller gains for finance (5.5), aerospace/CS (3.8) and law (3.5). Without look-back, accuracy dropped by up to about 9% in both arms, but the roughly 4-point gain persisted. Perceived ease rose 0.33 on a 5-point scale. The authors concede that "errors in the simplification process could have introduced inaccuracies or ambiguities". Some texts showed lower accuracy after simplification, which they could not attribute to noise or distortion.
- Use in the paper: The largest verified human-subject evidence that LLM rewriting under explicit meaning-preservation rules can improve measured comprehension, including without the text present. This is the design closest to the case study.
- Caveats: Industry preprint by the system's developers, not peer reviewed. Simplification here is not necessarily shortening: I did not find a reported length change, so it does not isolate brevity. Crowd-platform participants, low base accuracy, and MCQs the authors call possibly too easy.

### Rello, Baeza-Yates, Dempere-Marco & Saggion (2013) [added]
- Reference (APA 7): Rello, L., Baeza-Yates, R., Dempere-Marco, L., & Saggion, H. (2013). Frequent words improve readability and short words improve understandability for people with dyslexia. In *Human-Computer Interaction – INTERACT 2013* (Lecture Notes in Computer Science, Vol. 8120, pp. 203–219). Springer. https://doi.org/10.1007/978-3-642-40498-6_15
- Level: Full text read (abstract, Introduction, Method sections on measures and participants).
- Read from: https://rd.springer.com/content/pdf/10.1007/978-3-642-40498-6_15.pdf ; Crossref record
- Establishes: An eye-tracking experiment with 46 Spanish readers (23 with dyslexia, 23 controls). It compared texts with words substituted by shorter/longer and more/less frequent synonyms, measuring reading time, fixation duration and an inferential comprehension score. More frequent words made readers with dyslexia read significantly faster, and shorter words made them understand better. No significant effects appeared in the control group.
- Use in the paper: Human-subject evidence that word-level simplification, including shorter words, can improve comprehension, but only for a reader group with a specific difficulty. Fluent readers showed no effect, which bounds the claim.
- Caveats: The substitutions were controlled by the experimenters, not produced by a machine. Lexical, not text-length, shortening. Small sample, Spanish. Editors not listed on Crossref, so none are given.

### Rello, Baeza-Yates, Bott & Saggion (2013)
- Reference (APA 7): Rello, L., Baeza-Yates, R., Bott, S., & Saggion, H. (2013). Simplify or help? Text simplification strategies for people with dyslexia. In *Proceedings of the 10th International Cross-Disciplinary Conference on Web Accessibility (W4A '13)* (pp. 1–10). Association for Computing Machinery. https://doi.org/10.1145/2461121.2461126
- Level: Record located (Crossref and Semantic Scholar metadata; no abstract available; ACM full text not accessed).
- Read from: https://api.crossref.org/works/10.1145%2F2461121.2461126 ; Semantic Scholar API record
- Establishes: Not verified beyond the bibliographic record. Do not attribute findings to it until the paper is read.
- Use in the paper: Possible support once read. The INTERACT 2013 paper above is the verified stand-in.
- Caveats: Record only.

## Not verified or dropped

- Knight & Marcu (2002), journal text: only the record was located (ScienceDirect 403, no abstract on any index). Numbers in these notes come from the 2000 AAAI precursor, which was read in full. Use the 2002 citation for the work and attribute numbers to the 2000 paper unless the journal version is checked.
- Rello et al. (2013), "Simplify or help?" (W4A): record only. The brief's suggested study was replaced by the verified INTERACT 2013 eye-tracking study by the same group.
- Angrosh et al. (suggested in the brief): not searched for or verified. Dropped for lack of a confirmed human-comprehension result.
- Devaraj et al. (2021): verified, but the author order differs from the brief (Marshall precedes Wallace on the ACL Anthology).
- Goyal et al. (2022): verified as an arXiv preprint. Any later peer-reviewed venue was not confirmed, and the arXiv DOI was not checked on Crossref.
- Secondary figures not checked at source: "up to 30%" inconsistent summaries (quoted in Kryscinski et al., 2020, from Cao et al., Goodrich et al., Falke et al., Kryscinski et al. 2019); "more than 70%" (quoted in Laban et al., 2022, from Pagnoni et al., 2021). Cite them as reported in the reading, not as checked.
- The AAAI 2000 page range was not confirmed, so the reference gives none.
- Xu et al. (2016) Table 7 coefficients were read from a text extraction that broke the row layout. Check them against the PDF before quoting exact values.
