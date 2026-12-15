# Theory-plus-method papers

Use this guide for a paper whose contribution is an identifiability result or another formal result, a method built on it, and experiments that test both. The author's two exemplars are TRACE and MOSAIC (see [reference-corpus.md](reference-corpus.md)). They share one section order and one paragraph habit, and the author asks that both be reused: every unit states its point first and then supports it. Learn the organisation, not the wording, the theorem names, or the claims.

## Section order

Abstract, Introduction, Related Work, Problem Formulation, Theory, Method, Experiments, Conclusion with Limitations, then the unnumbered statements the venue requires. Theory precedes the method because the method is presented as the realisation of the results. Keep this order unless the author asks for another.

## State the point first at every level

- A section opens with one or two sentences that say what it establishes and in what order.
- A subsection opens with one sentence that says what the stage, result, or experiment does.
- A paragraph opens with its claim or purpose. Details, numbers, and conditions follow. An optional last sentence gives the consequence or points to the appendix.
- Bold run-in headings name components and experiment parts where a reader would otherwise have to infer the role of a paragraph.

A paragraph whose first sentence cannot be read alone as its summary should be reorganised. A list of facts with the conclusion at the end is the pattern to avoid.

## Abstract

One paragraph of about 150 to 200 words, in this order: what existing work assumes and where that fails; a concrete instance of the failure; "We formalize ..."; the theoretical results, one clause each; "We further propose NAME, ..."; the headline numbers with their setting.

## Introduction

1. Field context and the assumption existing methods share. Then "However" and the real-world situation that violates the assumption, with one or two concrete examples and the cost of the violation.
2. The key insight, with an intuition or analogy, and a pointer to Figure 1.
3. The research question, stated once in bold, followed by the two or three challenges it raises ("First, ... Second, ...").
4. A bold run-in **Our Approach.** paragraph: the method name with its expansion, the key idea, and one sentence per stage.
5. A bold run-in **Contributions.** paragraph written inline: (1) Problem, (2) Theory, (3) Method, (4) Experiments, one sentence each, in the order in which the paper presents them.

## Related Work

Three or four bold run-in paragraphs. Each names a line of work, cites its representative methods, states the assumption or limit that matters here, and ends with one sentence on how the present work differs. Complementary work need not be described as deficient.

## Problem Formulation

Open with one sentence ("We formalize the problem of ..."). Typical subsections are the generative model, the parameterisation with its assumptions, and the problem statement.

- Define every symbol in the sentence that follows its equation.
- Number the assumptions, or list them in one bold run-in paragraph when the formal versions are in the appendix. Do not keep two numbering schemes for the same assumptions.
- State the task as what is observed during training, what is available at inference, and the goal ("Our goal is twofold: first, ... second, ...").
- A short "Prior Work: ... / Our Formulation: ..." contrast helps when the formulation is itself a contribution.

## Theory

Open with an overview that lists the results in order with their theorem numbers, marks the main one ("as our main theoretical contribution"), and points to the appendix for complete proofs.

- One subsection per group of results, each introduced by one sentence.
- After every theorem, one short paragraph that reads the result: what it says, what each term means, and what it does not say.
- Named remarks carry verifiability conditions, consequences, and scope, and point forward to the experiment that examines them.
- The statement in the main text, the formal statement in the appendix, and the proof must agree in assumptions, inputs, and scope. If the proof covers a narrower case, narrow the statement. An estimator or rule "constructed for the proof" must list everything it needs to know.
- Say once, in one place, which parts of the implemented method the results cover and which they do not.

## Method

Open with the name, the number of stages, and a pointer to the architecture figure, then one sentence per stage. Use one subsection per stage, each starting with what the stage does. Inside, bold run-in paragraphs name the components, such as the model family, the objective, the solver, and the calibration. Tie a component to the theorem it realises where such a tie exists, and do not invent one. The algorithm box and the hyperparameters go to the appendix.

## Experiments

Open with two sentences: what is evaluated, and what the subsections test.

- **Experimental Setup** with bold run-ins: Evaluation Metrics, Datasets (synthetic before real), Baselines, and the protocol facts a reader needs to interpret the tables.
- One subsection per question. Open with "We evaluate whether ..." or a numbered list of the questions, then **Setup.** and **Results.**. The results paragraph starts from the table or figure ("Table 2 shows that ...") and states the finding before the numbers. Close with one sentence on what the result means, or with a **Takeaway.** paragraph when the subsection is long.
- Ablation, sensitivity, and scaling come last, each as its own subsection.
- A remark in the theory section that predicts an observable behaviour should have a matching result here.

## Conclusion and limitations

One short paragraph: the problem, what was shown, what was built, and the headline number. Then a bold run-in **Limitations.** paragraph that counts its items ("NAME has three scope conditions. First, ...") and points to the appendix for detail. Venue statements follow as unnumbered sections.

## Appendix

Mirror the main text: theory (assumptions, formal statements, proofs, counterexamples), method details and algorithm, experimental details, additional results. Each appendix section opens with a paragraph that says what it contains and in what order.

## What not to copy

The exemplars are written for their own claims. Do not import their theorem names, assumption lists, analogies, or figures, and do not add a theorem, remark, or stage to match their count. The general guidance of this skill still applies inside this structure: concrete subjects and verbs, findings before justification, and each material qualification stated once where it changes interpretation. When the author gives a structure instruction for the current paper, that instruction takes precedence over this guide.
