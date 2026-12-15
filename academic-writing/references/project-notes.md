# Per-paper notes

Positioning decisions the author made for one specific paper. Read the entry for the paper being edited and ignore the others: an entry is not general writing guidance and must not be applied to another manuscript. Add an entry only when the author states a decision that should survive across sessions, and never record unpublished results of a paper under review here.

## CorVer

**Positioning.** The connection to a larger agenda is process supervision beyond math and code, together with the cost of repeated neural verification. Retain *Beyond Math and Code*, the reward-cost bottleneck, and corpus-grounded process supervision. Preserve this positioning while explaining exactly what corpus feedback replaces. Confidence should follow the demonstrated contribution; it need not await proof of a universal claim.

**Claims to keep exact.** Keep full-run timing distinct from isolated verifier timing. Do not invent shared neural-verifier/policy blind spots or circularity as an established motivation. Keep First/Min/RelCheck within its tested setting, and keep single-run and metric scope where relevant. Do not turn the article into a theoretical guarantee that weak verification is always sufficient, and do not import agent-specific causal claims.

**Narrative route.** The transferable structure is signal, assignment, and observed learning behavior. The closest prior methods provide the starting point: counts used at inference and sentence-level learning with neural verification. CorVer explores using the counts during training and assigning feedback locally. A coherent route is: factual QA needs affordable local feedback; entity co-occurrence provides an incomplete signal; the method maps counts to sentence and token feedback; task results establish utility; calibration and ablations clarify the signal and assignment; efficiency and subgroup results describe practical behavior; the appendix holds configurations, scoring checks, and bounded diagnostics.

The four empirical reference papers are prose and organization exemplars for CorVer, not factual-QA baselines or citations required in it.
