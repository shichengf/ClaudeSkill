# Reference corpus and synthesis

The author supplied local PDFs of six of their papers: four empirical papers and two theory-plus-method papers. These notes record writing observations about those versions, not independent verification or endorsement of their scientific claims. Page numbers are PDF page numbers. Local filenames identify sources, and the folder that holds them differs between projects (`ref/`, `reference/`); the guides remain usable without the PDFs. Keep the PDFs out of version control.

## Two groups, two uses

The four empirical papers below show how to build a paper around a discovery, and their section orders differ. The two theory-plus-method papers share one section order and one paragraph habit, described in [theory-method-papers.md](theory-method-papers.md). Pick the group that matches the paper being written; do not force an empirical paper into the theory layout or the reverse.

## Theory-plus-method exemplars

| Supplied source | Distinctive narrative | Useful places to inspect |
| --- | --- | --- |
| `2601.21135v2.pdf`, *TRACE: Trajectory Recovery for Continuous Mechanism Evolution in Causal Representation Learning* | An assumption of prior work (discrete, fixed mechanisms) fails in real systems; identifiability results motivate a two-stage method | Abstract and introduction from p. 1; problem formulation and identifiability theory from p. 3; experimental setup and synthetic experiments from p. 6; ablation p. 8; appendix from p. 11 |
| `2605.05524v2.pdf`, *MOSAIC: Module Discovery via Sparse Additive Identifiable Causal Learning for Scientific Time Series* | A complementary setting of prior work; identifiable targets are defined before the architecture | Introduction p. 1; related work and problem formulation p. 3; identifiability theory pp. 4-5; method p. 5; experiments pp. 6-9; conclusion and limitations p. 10; appendix from p. 14 |

Shared habits of these two: the contribution paragraph is inline and numbered; the research question appears once in bold; every theorem is followed by a short reading and by named remarks that point to the experiments; method components are bold run-in paragraphs tied to the result they realise; each experiment subsection states what is evaluated, then the setup, then the results; limitations are counted. Every paragraph states its point in its first sentence.

## Empirical exemplars: what each paper contributes

| Supplied source | Distinctive narrative | Useful places to inspect |
| --- | --- | --- |
| `2605.02168v1.pdf`, *Planner Matters! An Efficient and Unbalanced Multi-agent Collaboration Framework for Long-horizon Planning* | Allocation analysis motivates focused training | Abstract p. 1; problem/insight p. 2; roles pp. 3–4; scaling pp. 4–5; RL pp. 5–6; results/ablation pp. 7–9; conclusion pp. 9–10 |
| `2607.09185v1.pdf`, *Causally Debiased Latent Action Model for Embodied Action Conditioned World Models* | Concrete failures expose a representation problem; objectives and evaluation follow the diagnosis | Abstract/introduction pp. 1–2; preliminary/analysis pp. 3–4; objectives pp. 4–5; setup/staged evaluation pp. 5–8; efficiency/ablation pp. 8–9; related work/conclusion pp. 9–10 |
| `2607.11388v1.pdf`, *StructAgent: Harness Long-horizon Digital Agents with Unified Causal Structure* | A growing-history problem organized around state and workflow | Abstract p. 1; introduction pp. 1–3; method pp. 4–5; main/extension results pp. 6–8; diagnostics/failures pp. 8–10; related work/conclusion pp. 10–12 |
| `ExRSI.pdf`, *RSIAgent: Autonomous Exploration for Recursive Self-improvement in New Environments* | Unfamiliar environments motivate exploration and reusable memory | Abstract p. 1; introduction pp. 2–3; roles/stages pp. 4–6; results/rounds/ablation pp. 8–9; failures pp. 9–11; related work/conclusion pp. 12–13 |

## Positioning is part of the lesson

The papers connect their concrete systems to large research topics: long-horizon planning, controllable world models, structured agents, and recursive self-improvement. Their titles and introductions make the intended significance visible. Learn this ambition alongside their explanatory clarity. Removing a supported hook in the name of caution loses an important part of the reference style.

Confidence should follow the demonstrated contribution; it need not await proof of a universal claim. Positioning decisions that belong to one paper are kept in [project-notes.md](project-notes.md).

## Shared habits

**An identifiable problem before a component inventory.** Each introduction makes a difficulty concrete before presenting named pieces. Readers understand why the method might help before learning the full implementation.

**A few organizing distinctions.** Planner versus actor versus memory; action-related versus context-related variation; state versus workflow; broad versus deep exploration. Returning to these distinctions gives each detail a place. Another paper needs its own distinctions, not these nouns.

**Stable objects connect sentences.** Plans move to actors, evidence updates state, memories enter the next attempt, and latent actions enter a world model. A sentence operates on something the previous sentence made familiar.

**Design and evaluation use the same language.** Capacity allocation is tested by changing component capacity. State-based mechanisms are examined through verification and recovery. Conditioning representations are examined through action following. Exploration stages are compared as stages. This correspondence explains why each experiment is present.

**Results are decomposed into observations.** The papers distinguish aggregate gains, subgroup behavior, another environment, and remaining failures. Representative values support observations rather than substitute for them.

**Concrete failures support a next question.** The agent papers trace decisions and evidence through a failure. CD-LAM distinguishes plausible appearance from action following. A limitation is understandable when its consequence is visible.

## Differences that prevent a rigid template

Planner Matters places motivating empirical analysis before its final RL method. StructAgent leads with a system abstraction and analyzes behavior after results. CD-LAM uses a diagnostic section and evaluates successive stages. RSIAgent uses roles, stages, and examples to explain an iterative process. No single section order is common to all four.

Titles include a finding-led slogan, named frameworks, and a direct technical description. Abstracts differ in space devoted to diagnosis and components. Some sections use questions, others declarative headings. Contribution counts, lists, equations, and placement of related work vary. Choose according to the current idea and venue.

The papers also contain dense passages, repeated qualifiers, strong causal language, long inventories, and occasional grammatical awkwardness. Do not reproduce these merely because the author likes the papers overall. The current preference is fluent discovery-led prose with limited defensive language. A reference's confident interpretation is not evidence for the current manuscript.
