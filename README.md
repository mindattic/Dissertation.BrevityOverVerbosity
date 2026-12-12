# Brevity over Verbosity

*Fewer Words, Retained Meaning, and the Limits of Human Memory*

**Author:** MindAttic.
**Status:** First draft (V1, about 7,300 words, 20 sources) under revision to full scale (RTB-T305): six verified research passes are under way (memory and comprehension; cognitive load; summaries and elaboration; readability and fluency; automatic simplification and faithfulness; narrative reading), after which every chapter is rewritten.

## Research question

When the same meaning can be carried in fewer words, does the shorter text serve the reader's comprehension and memory as well as or better than the verbose original, and under what conditions does it stop doing so? The paper reviews the evidence on working-memory capacity, gist and verbatim memory, extraneous load, coherence and seductive details, and the comparison of texts with their summaries; sets out the counter-evidence on context, elaboration and expertise; defines meaning-preserving brevity; reports a corpus analysis of 1.42 million words of narrative dialogue shortened under explicit rules; and specifies the reader experiment that would test it.

## Read it

| File | Contents |
|---|---|
| `00-front-matter.md` | Abstract; statement on authorship and method |
| `01-introduction.md` | Chapter 1: Introduction |
| `02-memory.md` | Chapter 2: The Memory Constraints on Reading |
| `03-evidence.md` | Chapter 3: Evidence That Fewer Words Can Carry Meaning Better |
| `04-limits.md` | Chapter 4: Limits and Counter-Evidence |
| `05-method.md` | Chapter 5: A Method for Meaning-Preserving Brevity at Scale |
| `06-results.md` | Chapter 6: Case Study Results |
| `07-discussion.md` | Chapter 7: Discussion and Proposed Experiment |
| `08-conclusion.md` | Chapter 8: Conclusion |
| `80-references.md` | References |
| `90-appendix-verification-ledger.md` | Appendix A: Source Verification Ledger |

The current exports are in `exports/` (PDF, Word, Markdown); every versioned bundle is in `exports/bundles/`.

## Export

`powershell -File scripts\export.ps1 -Publish` (the shim finds `Dissertation.Tools` beside this repo). Settings: `export.json`; word counts and publishing: `academic.json`.
