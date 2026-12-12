# Brevity over Verbosity

*Fewer Words, Retained Meaning, and the Limits of Human Memory*

**Author:** MindAttic.
**Status:** Version 2: a full rewrite on six verified research passes (about 34,000 words in Chapters 1-7, 123 references, each with its verification level in Appendix A) (RTB-T305).

## Research question

When the same meaning can be carried in fewer words, does the shorter text serve the reader's comprehension and memory as well as or better than the verbose original, and under what conditions does it stop doing so? The paper reviews the evidence on working-memory capacity, gist and verbatim memory, extraneous load, coherence and seductive details, and the comparison of texts with their summaries; sets out the counter-evidence on context, elaboration and expertise; defines meaning-preserving brevity; reports a corpus analysis of 1.42 million words of narrative dialogue shortened under explicit rules; and specifies the reader experiment that would test it.

## Read it

| File | Contents |
|---|---|
| `00-front-matter.md` | Abstract; statement on sources and method; terms; chapter list |
| `01-introduction.md` | Chapter 1: Introduction |
| `02-literature.md` | Chapter 2: Literature Review |
| `03-model.md` | Chapter 3: A Formal Model of Brevity and Retained Meaning |
| `04-method.md` | Chapter 4: Method: The Corpus and the Shortening Procedure |
| `05-results.md` | Chapter 5: Corpus Analysis: Results |
| `06-discussion.md` | Chapter 6: Discussion, Limitations and a Design for Testing Readers |
| `07-conclusion.md` | Chapter 7: Conclusion and Open Questions |
| `80-references.md` | References |
| `90-appendix-verification-ledger.md` | Appendix A: Source Verification Ledger |

The current exports are in `exports/` (PDF, Word, Markdown); every versioned bundle is in `exports/bundles/`.

## Export

`powershell -File scripts\export.ps1 -Publish` (the shim finds `Dissertation.Tools` beside this repo). Settings: `export.json`; word counts and publishing: `academic.json`.
