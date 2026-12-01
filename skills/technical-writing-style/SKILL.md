---
name: technical-writing-style
description: House style and voice for writing and revising technical documents in robotics, control, ML, and applied math (research papers, proposals, reports, and technical notes in any format), with special cases for LaTeX manuscripts edited locally or in Overleaf. Covers LaTeX source formatting (one sentence per line, semantic macros, \Cref, numbered displays), choosing the story (one message, contributions mapped to evidence, experiments ordered by the reader's questions, fair baselines, claims that match results), section architecture (summary openings, topic sentences, Related Work, minimal Problem Statement, question-driven Experiments, Limitations), mathematical exposition, honest claims and empirical reporting, coauthor review-comment etiquette (figures are covered by the figure-making skill), and the author's own voice (described positively: sentence rhythm, a claim followed by its reason, named subjects, glosses after definitions, counts-first results), with tone profiles for theory and systems papers and a script that measures a draft against them. Use this skill whenever drafting, editing, restructuring, polishing, or reviewing any section of an academic paper or other technical document, applying coauthor or advisor comments, framing a paper's story or deciding which experiments and baselines to include, writing an abstract, introduction, contributions, related work, or limitations, matching a target paper's tone, auditing a draft's prose and structure, or checking that its citations and pinpoints are correct, even if the user only says "fix this paragraph", "make this sound better", or "clean up the intro".
---

# Technical Writing Style

These rules apply to all technical writing, whatever the format (LaTeX, Markdown, Word, Google Docs, plain text). Rules that concern LaTeX source apply only there and are marked as such; in other plain-text sources that coauthors diff (Markdown, for example), keep one sentence per line as well.

## The voice

Write the way the author's own published papers read: plain, direct technical English in which each sentence does one job and the next sentence gives its reason.
This section describes that voice. It is a description to write toward, not a set of quotas, and it comes before any list of things to avoid, because prose built only from prohibitions turns convoluted.
When a habit described under *Patterns to steer away from* would make an argument easier to follow in a particular place, use it there.

**Rhythm.** Sentences average about 20 words.
Short sentences (under about 10 words) appear regularly, roughly one in eight, and land a result or a limitation: "The drone never crashed."
Long sentences (over about 35 words) are the exception, roughly one in ten, and are kept for a concession with its reason, usually in the introduction or a discussion.
A run of short declaratives reads as clipped, and a run of long compound sentences reads as heavy, so mix them.

**A claim, then its reason.** State the claim, and give the reason, consequence, or restatement in the next sentence.
Typical openers are "In other words, …", "This means …", "This is because …", "To see why, …", and "For example, …".
Within a sentence, attach a consequence with ", so", "; so,", or "since".
This is the main way the voice carries logic, in place of chaining clauses with "; thus,", "; therefore,", or "Consequently,".

**A contrast in one sentence.** Join the two sides of a direct contrast with "while" or "whereas", and, if a consequence follows, attach it after a semicolon: *The zonotope bounds where material could be, while the density represents how it is distributed; so, we write constraints on zonotopes, and costs on densities.*
One such sentence per idea is enough; when every paragraph has one, vary the construction.

**Named subjects.** The method has a name, and the name is the subject of sentences about what the method does ("RTD begins …", "ARMTD intersects …").
"We" is the subject for what the authors did, chose, or observed.
Use the name the paper already has; do not coin names for the method's parts, and do not fall back on "our method" or "the proposed approach" more than about once every two pages.
Technical objects take technical verbs: a density *represents* or *describes* a distribution, a constraint is *specified* or *expressed*, a model *requires* data.
Prefer the field's term ("support", "extent", "failure data") over a plain-word paraphrase of it.

**Signposts.** Tell the reader where the argument is going with ordinary phrases: "We now …", "Recall …", "Next, we …", and "First, … Second, … Third, …".
A section may close with one sentence that hands off to the next.

**Definitions, assumptions, and results.** Lead in with one sentence that ends in a colon, give the definition, assumption, or theorem, and follow it at once with a one-sentence gloss, started with `\noindent` in LaTeX: "In other words, …", "Note that …", "For example, …", or "To build intuition, …".
The objects that are the paper's main contribution get displayed equations, so a reader can find them, even when space is tight; cut elsewhere.

**Ordinary academic connectives are welcome.** "However", "Furthermore", "Therefore", "Critically", "Note that", "(i.e., …)", "(e.g., …)", "enables", and a colon before a list or an elaboration all belong to this voice.
Each appears about once per page in the author's papers, some a little more; use them where the logic calls for them, not as decoration at the start of every sentence.

**Results.** Give the count or the number first, then the cause: "ARMTD reached 84/100 goals and had 0/100 crashes."
Report one condition per sentence when the conditions matter, instead of stacking values with "respectively".
Explain with "This is because …" when the cause is established and "We attribute this to …" when it is a hypothesis; "as expected" is fine when the result was predicted.
Say where a baseline does better.
State whether a hypothesis is supported in a sentence that also carries the finding, not as a formula repeated after every experiment.

**Limitations and hedges.** State a limitation plainly, with what it costs, once, beside the result it limits or in the Limitations section.
Do not repeat a disclaimer in the introduction, the method, and the conclusion; that undersells the work.
Qualify a claim about what a field or other methods do with one word ("typically", "to our knowledge"); do not hedge the paper's own measured results.

**Guarantees and performance.** When the paper delivers a property, name it once ("calibrated coverage", "a robust contact plan") and use the name afterward.
After a bound or a conservative design choice, say which steps are exact and where conservatism enters.
Compare a number to a reference the reader already trusts (a time step, a target rate, a standard's limit), not only to a baseline.

## Patterns to steer away from

Only one of these is a hard rule: **never use em-dashes** (no `---`, `\textemdash`, or literal `—`); set off an aside with commas or parentheses, or split the sentence. En-dashes (`--`) for ranges are fine.

The rest are tendencies of machine-written drafts.
None is banned.
Each is a sign that the prose has drifted from the voice above, so prefer the alternative unless the pattern helps the flow of ideas at that point.
Do not contort a sentence to avoid one; a convoluted workaround is worse than the pattern.

1. **Promotional and stock vocabulary.** "delve", "leverage", "utilize", "harness", "pivotal", "landscape", "seamless", "a testament to", "plays a crucial role"; openers such as "In the rapidly evolving field of …"; closers such as "paving the way for …". Use the plain word, or say what is computed, bounded, or measured.
2. **Significance tacked on.** A trailing ", highlighting the importance of …" or ", demonstrating its effectiveness", and a final "Overall, …" sentence that only repeats the paragraph. State the consequence as its own supported sentence. A closing sentence that says what a group of results establishes together is fine.
3. **Clipped plain-word prose.** Runs of short subject-verb-object sentences with the reasoning removed; everyday verbs for technical objects ("the density says how the material is spread", "the constraint is written down", "the model needs"); "which are A, B, and C" where a colon and a list would be clearer. This is what over-applying a list of bans produces.
4. **Chained formal connectives.** Clauses strung together with "; thus,", "; therefore,", "Consequently,", and "As a result,"; several values packed into one sentence with "respectively". Give the reason its own sentence (see *A claim, then its reason*).
5. **Formula sentences.** The same sentence frame repeated across a section: "H1 therefore holds", "These results support H2", "For a practitioner, …", "We first/next/then evaluate whether …", or "X is the Y that Z verbs" several times over.
6. **Rhetorical balance for its own sake.** "not only X but also Y", "It's not X; it's Y", quotable aphorisms ("Sets bound; Gaussians weigh."), reflexive triplets ("efficient, scalable, and robust" when the paper shows one), and paired clauses that mirror each other for symmetry. Name the specific contrast and list only the properties the paper supports.
7. **Announcing.** "It is worth noting that", "It is important to note", "Interestingly," at the start of a sentence that would stand without it. ("Note that …" after a display, and "Critically, …" for the one point a reader must not miss, are fine.)
8. **Stacked hedges.** "may potentially", "could possibly". One hedge, attached to the specific uncertainty.
9. **Metaphorical verbs for operations.** "the guarantee survives propagation", "the union bound charges every step", "we gauge the overlap". Say what is computed or checked ("holds through", "counts once for every step", "check").
10. **Long noun phrases.** A subject or object that packs a definition or a procedure into 10 to 20 words before the verb ("the error in the mass that each density places on one side of test lines through its support is …"), or a clause used as a noun ("we judge a predictor by how well a controller that uses it does"). Give the definition or procedure its own sentence, or turn the noun back into a verb.
11. **Author names as subjects** ("Althoff et al. propose …") and **vague attribution** ("studies have shown"). Make the method or result the subject and cite it.
12. **Question or vague headers** ("Why Our Method?", "How It Works", "Cost") and **bullets inside an argument** that should flow as paragraphs. Name the object or the answer in the header; keep lists for contributions, hypotheses, and limitations.

`scripts/tone_check.py` measures a draft against the voice (sentence rhythm, reason openers, chained connectives) and lists sentences with these patterns as hints. Every em-dash hit needs a rewrite; treat each other hit as worth a second look, not an automatic rewrite.

A general style for technical papers whose argument is a construction plus a guarantee plus evidence. The goal is a paper a reader can follow by skimming paragraph openings and figures, where every claim is exactly as strong as its support, written in a direct, mechanism-first voice.

## Before editing

1. **Look for project-specific rules.** Check the paper directory for a `STYLE_GUIDE*`, `CLAUDE.md`, `macros.tex`, or similar notes from coauthors. Apply them on top of this skill; when they conflict, the project's rules win. Advisor or coauthor instructions recorded there are standing requirements for every edit, not only for the passages where they left comments.
2. **Preserve meaning.** Restructuring and rewording must not change the mathematics, the stated assumptions, or the status of a result. Keep completed work and proposed work visibly distinct throughout.
3. **Pick the tone profile.** Decide whether the paper is a *theory* paper (the argument rests on a formulation, guarantee, or analysis that experiments validate) or a *systems* paper (the argument rests on a method, system, dataset, or study evaluated empirically), then read `references/tone-theory.md` or `references/tone-systems.md`. For a mixed paper, use the profile that matches the section: theory for the formulation and results sections, systems for the experiments. If the user or project names a venue or a model paper, that takes precedence.
4. **Use exemplar papers for structure and voice, not wording.** If the project names model papers, learn how they order ideas (task before construction, objects introduced when later steps need them, proofs that follow the same inclusions as the main text) and match their sentence rhythm and framing moves. Do not copy their phrases, and do not adopt promotional habits even if an exemplar has them.

## LaTeX source conventions (LaTeX only)

Treat the source as code that coauthors diff and review.

- **One prose sentence per source line**, including captions and appendix prose. Blank lines only for paragraph breaks. Line breaks must not change the typeset output. This makes diffs and review comments line-precise.
- **Semantic macros** in `macros.tex` for every reusable mathematical object, used consistently. Keep distinct objects in distinct macros even when their symbols currently coincide, so a later notation change touches one definition. Use a descriptive-subscript macro (e.g. `\lbl{goal}`) for word subscripts and keep mathematical indices distinct from them.
- **`\Cref`** for all cross-references, equations included; never `\ref`, `\eqref`, `\autoref`, or lowercase `\cref`. Configure correct cleveref names for each theorem-like environment, and do not type "Section" or "Theorem" before it.
- **Labels use spaces, not underscores**, especially in Overleaf: `\label{eq: my equation}`, not `\label{eq:my_equation}`. Keep a type prefix followed by a colon and one space (`eq: `, `sec: `, `thm: `, `fig: `, `tab: `), and reference the label exactly as written. The space after the colon is part of the label (`eq:my equation` is a different label), and a multi-label reference takes no space after its commas: `\Cref{eq: my equation,thm: main result}`, since `\Cref{eq: a, thm: b}` looks up a label that starts with a space. Spaced labels compile with amsmath, hyperref, and cleveref, and repeated internal spaces collapse to one. In an existing project whose labels use underscores, ask before renaming them, since every reference must change with its label.
- **Number every display.** Use `align` for every displayed equation, including single equations, and never `align*`, `equation*`, or `\[ \]`, so a reader can cite any equation when asking the authors a question. Use `split` inside `align` for one number across several lines. No blank source line immediately before or after a display, so the surrounding prose stays in its paragraph.
- **Introduce a display or a definition, lemma, or theorem block with a sentence that ends in a colon** (or that flows grammatically into the display). Follow the block with a one-sentence gloss (see *The voice*).
- **`\noindent` after a block when the thought continues.** When the sentence right after a definition, lemma, proposition, proof, or similar block continues that block's thought (a consequence, a remark on it), start it with `\noindent`, so it reads as a continuation rather than a new paragraph. Leave the indent when a new topic starts.
- **One empty source line between `\item` entries** of a list (research questions, contributions, limitations), so each item is easy to find in the source. This does not change the typeset output.
- Explicit spacing after `\forall` and similar quantifiers.
- **No Unicode in LaTeX source:** no curly quotes, literal `≤`, or `×` in prose; use ` `` '' ` and math mode.
- **One `\section` per source file**, appendix sections included. Keep all experiment subsections together in one experiments file.
- **Header levels.** Below a `\section` that has no `\subsection`s, use `\subsubsection*` headers, not `\paragraph`; reserve `\paragraph` for the level below a `\subsubsection` or `\subsection`.

## Choosing the story

Structure is how a paper tells its story; this section is about choosing the story to tell. Do it before drafting, and again before any round of cuts, since cuts decide the story by default if no one decides it on purpose.

1. **One message.** Write the paper's claim in one sentence a reader could repeat to a colleague: what the reader can now do or should now believe, and why the old way could not. Then write the spine in three to five sentences: the gap as a mechanism, the key insight, what it enables, the evidence, and what is left. Keep the spine in the project notes; it is the test for every later choice.
2. **The tension is a belief, not a topic.** Name what the community currently assumes or does (with citations and one qualifier), and say what that assumption costs. "Most methods for X learn Y from examples of failure" is a tension; "X is challenging" is not.
3. **Map contributions to evidence.** Each contribution names the hypotheses that test it, and each hypothesis serves at least one contribution. Narrow a contribution that no experiment supports; move an experiment that supports no contribution to the appendix, however good it is.
4. **Order experiments by the reader's next question.** Each experiment answers the question a reader has after the previous one (does the state describe the material? does the model predict it? can a controller use it? does that beat the alternatives?), and its subsection opens by asking that question in one sentence. The order of the system's pipeline is a fallback, not a reason.
5. **Baselines are part of the story.** For each claim, compare against the alternative a skeptical reviewer would name, run as its authors run it (their planner, their budget) or with the difference stated beside the result. Name each compared method (each row of a results table) by what it computes, and cite the method it follows rather than implying it reimplements one. Keep ablations of the method in their own block or table, so they are not read as alternatives. Sometimes no published method addresses the task, or the closest one does so poorly that the comparison looks unfair; then say so, compare against the nearest method that can be adapted and state what was adapted, and let ablations and checks against ground truth carry more of the claim.
6. **Claims and results must match before the paper is done.** This is a guideline for while the paper is being written. A result that cuts against the message means the work is not finished: refine the message so that the results support it, or improve the method until it achieves the result the message needs. Until then, keep the result in the draft beside the result it qualifies, so coauthors see the gap; do not hide it or cut it for length. Cutting for the story means cutting what is off-message, never what is against it.
7. **Spend space on the story first.** This extends the abstract's "Keep the key insight" to the whole paper. When the page limit binds, move implementation detail, seeds, counts, and per-baseline mechanics to the appendix before shortening the introduction, the key insight, or the evidence for the main claim. An equation or figure that replaces a paragraph is a cut, not an addition.
8. **Check the story survives a skim.** A coauthor who reads only the abstract, the front figure and its caption, the contribution list, and each experiment's first sentence should be able to state the one-sentence claim. If they state a different one, fix the story before the prose.

## Document architecture

**Every section and subsection opens with a brief summary paragraph** saying what follows and why the reader needs it (appendices too). An existing opening paragraph can serve; do not add redundant signposting or a paragraph that restates the heading. When the summary previews the headers that follow, it uses the headers' words verbatim, so the reader can match them. Prefer "we" as the subject of a section opener ("We now bound …", "In this section, we construct …") over the document as subject ("This section presents …"), which reads as soulless; this is a preference, not a ban. A subsection opener just says briefly what we do there, without "In this subsection"; an appendix may open with "This appendix …".

**Introduce before use.** Say briefly what each concept is before its name carries an argument (e.g. "a zonotope, which is a convex, centrally symmetric polytope given by an affine map of a hypercube" at its first appearance), and explain each piece of jargon ("template", "slack", "certificate") in plain words where it first appears. Forward references to sections and results are fine in roadmap sentences, where a limitation is lifted later, or where the reader may be curious about something answered later. A forward reference to an equation, especially one in the appendix where the reader would not naturally skip ahead, must say in words what the equation is and why it is cited here ("the volume of a polytope, computed in closed form in \Cref{…}"), since an equation is a detailed object, not a broad one like a section or theorem.

**Notation in the preliminaries.** The notation paragraph in the preliminaries states every typographic convention the paper uses (e.g. scalars, vectors, matrices, sets, random variables, events, index-set subscripts), and the whole paper follows it; after editing, check each symbol against it. State only conventions the paper actually keeps: if case is not used consistently (e.g. some scalar counts are capitals), describe typeface rather than case (italic for scalars, vectors, matrices, and sets; upright sans-serif for random variables; calligraphic for set-valued functions and distributions), and give one example of each. Notation used throughout the paper is defined there. Notation used in only one section or proof is defined both where it is used and in the notation paragraph, until the paragraph is cut for length.

**Restate known results briefly.** A result that follows directly from prior work or from a one-line check goes in a sentence with its citation, not in a new lemma with its own proof.

**Scope depends on the version.** An arXiv or other long version may keep every correct result and run as long as the ideas need, even combining material from companion papers. A journal or conference submission needs a tight story: keep a result, computation, or variant only if the method, a main guarantee, or an experiment uses it and it serves the paper's one message (see Choosing the story), and move the rest to a companion paper, the long version, or the appendix, leaving a one-sentence hint where a reader might wonder whether a refinement exists ("tighter bounds are possible by …"). In a theory paper, a result that is satisfying on its own can stay even if no experiment uses it; do not invent an experiment just to justify it. When the user has not said which version is being edited, ask.

**Paired terms keep one order.** When the paper names a pair (outer and inner, upper and lower, offline and online), pick the order once, outer before inner by default, and use it everywhere: prose, proposition statements, proofs, table columns, and captions.

**Introduction.** Follow the arc in *Framing moves and the introduction* below. Name the concrete task the system must perform and state the output precisely before introducing machinery. Explain why the chosen formulation (e.g. which variables are kept free) is useful before naming the tools that achieve it. Keep a few focused citations to establish the gap; the full survey goes in Related Work. Keep the introduction and abstract at the level of the idea. Define each object in one clause and state what the method does, not how; formulas, propagation steps, and the separate definitions of each variant belong in the method sections. The introduction may define a set of variants together in one sentence; the abstract names them as a group ("outer, inner, and free forms") or states what they guarantee together, rather than defining each.

**Abstract.** Lessons from comparing a drafted abstract with the author's own:
- **Open with the need.** Open with what the system must do and what is hard about it, ideally with one or two concrete examples of a constraint the system must respect. Name a gap in prior work only after that.
- **Keep the key insight.** If the authors have stated the paper's key insight, the abstract states it, in their framing. When the abstract must shrink, cut detail of results first, never the insight.
- **Tell the whole story.** Give each major part of the pipeline and the range of experiments, not a detailed summary of one experiment. In a staged or proposal-style submission, end with the next step.
- **Results in words across tasks.** When the paper has several tasks, one sentence that states the outcome across them in words serves better than several sentences of numbers from one task. The one-headline-number rule for systems papers still applies.
- **Shorten by cutting content, not connectives.** To meet a word limit, drop a whole point, not the words that carry the reasoning between sentences. Do not compress phrases into coined compounds ("image-encoding world models") or bare verbs ("give no bounds"); that trades a word count for jargon.
- **Introduce objects by role as well as shape.** Introduce a specialised object by the role it plays in a field the reader knows ("a polytope widely used in reachability analysis"), not only by its geometry.
- **Present tense means done.** Every present-tense claim must be true of the current results; planned work goes in the future-work sentence. Check each claim against the experiments before handing the abstract back.

**Contributions** go either under their own unnumbered heading or in an introduction paragraph led by an inline bold label (**Contributions.**), separate from the approach explanation. Open with a one-sentence summary that states how many there are ("We make three contributions."), then list them as items. Three is the soft target, usually two for the method and one for the experiments or validation against baselines; four is acceptable, and five usually reads as salami slicing, so merge related constructions into one item rather than listing each operation separately. Each item is one to two sentences, slightly more than a one-line gist, naming what is computed, proved, or measured; the detail belongs in the sections that develop it. In a short paper (about 6–8 pages in IEEE format), each item cites the section that develops it, and the organization paragraph covers only what the items do not (related work, preliminaries, conclusion, appendices). In a longer paper (more than about 8 pages), items need not cite sections, and a separate, complete organization paragraph closes the introduction. State contributions as outputs (what is computed, what is proved, what is measured). Distinguish proved correctness from unverified performance or priority claims.

**Novelty claims** appear in two places, each written in full so it can be edited down or cut for length or venue. First, the paragraph before the contributions, which summarizes the proposed method, contains a clear novelty statement: "To the best of our knowledge, this is the first work to …", or the scoped form "X is the only …". Second, Related Work opens with a very brief statement (often one sentence) of how the method relates to the prior work as a whole; it is often cut for space, but write it so the choice exists.

**Related Work** is its own section after the Introduction. Open with a paragraph naming the broad themes, then use thematic subsections organized by the question each line of work answers or the object it computes. Compare methods by the object they compute and the variables they retain: say what prior work already does before stating how this paper's output differs. Each subsection ends with how this paper differs from that specific line of work. Do not end Related Work with a "floating" comparison paragraph after the last subsection; the reader cannot tell whether it belongs to that subsection or summarizes the whole section, so put an overall comparison in the opening paragraph instead.

**Problem Statement** contains only the setup needed to pose the task: given information, uncertainty description, requirements, and requested output, in enough abstract notation to be precise. The chosen parameterization, specific error models, and the construction belong in the Method. Do not present the solution as part of the problem, and do not promise behavior whose model and guarantee are never established. When the method solves a restricted version of the generic problem, introduce the restriction in the method and explain how its answer relates to the generic task, including any loss of completeness.

**Method.** Go from general to specific: define the general object and its operations first (the theoretical formulation), then give the specific instance or implementation its own section with its instance-specific results, rather than introducing the instance first and generalizing afterward. Within each, describe the computation in execution order and introduce each object when a later step needs it. A subsection that grows longer than the rest of its parent section, or that later sections cite as a unit, becomes its own section. Keep the method general in dimensions and design parameters with assumptions explicit; evaluated settings go in an experiments table, and implementation-specific constants stay in the appendix without claiming they generalize. Give distinct components (e.g. separate constraints or losses) their own subsections. State what each stage computes, what it needs as input, and when it must be redone (e.g. offline vs. online work) instead of vague words like "reusable".

When the method is a construction with a correctness guarantee, additionally: present the theoretical objects before any computational representation of them, then prove the representation encloses or matches them; keep exact-arithmetic correctness separate from finite-precision guarantees (the latter usually in the appendix, with a short cross-reference from the main argument).

**Experiments.** Open with a summary paragraph that states what the experiments test as an explicit list of research questions (Q1, Q2, …) or hypotheses (H1, H2, …), not only in prose, and say which questions are validations and which are experiments. Label questions Q1, Q2, … rather than E1, E2, … ("E1" reads as "experiment 1", not as a question), and open each question's subsection by naming it ("We address Q3 by …"). If the shared setup (implementation, common parameters, ground truth, error metrics) runs longer than about 150 words, give it its own first subsection ("Common Experiment Setup") and point back to it instead of repeating it. Then give each question its own subsection with `\subsubsection` headers, even when each part is brief:
  - an **experiment**, which tests a hypothesis against ground truth, uses *Hypothesis*, *Experiment Design*, *Results*, *Discussion*;
  - a **validation**, which checks that an operation computes what it claims, uses *Validation Question*, *Test Design*, *Results*, *Discussion*.

  Results report observations and numbers; explanations ("We attribute this to …") and the verdict on the hypothesis go in Discussion. A Results subsubsection does not restate numbers that its table or figure already shows; it says what the table shows (which method meets the budget, how a quantity scales) and reports only numbers that are not in it. Each Discussion opens with the takeaway in plain words, i.e., what the result means for someone who would use the method, followed by its cause; it also says whether the hypothesis is supported, in a sentence that carries the finding (not a formula such as "H1 therefore holds" or "For a practitioner, …" repeated after every experiment). Keep experiments concise, since detail hides the takeaway. Put the settings a reader needs to interpret the result (grids, budgets, noise models) in the design subsubsection of the experiment that uses them, and leave details that live in the code (solver names, sample counts, time limits, timings, derivation steps) to the code or the appendix. Separate completed experiments from proposed studies and name missing evidence explicitly. If there is a requested experimental agenda, use it to organize evaluation and future work, but report only results that exist; keep the planned design visible when results are missing, and do not anticipate comparative outcomes. When comparing against baselines, state differences in setting (e.g. dynamics, inputs, uncertainty models, compute budgets), and distinguish baseline measurements from controlled ablations. Do not assume a design parameter helps monotonically (e.g. "higher order is better"); test it, and keep similarly named parameters distinct.

**Figures** are covered by the `figure-making` skill: panel layout and whitespace, size and fonts matching the paper, figure captions, figures for key constructions, front figures, renders, and photos under double-blind review. Load it whenever a figure or its caption is created, revised, or reviewed. Table captions stay here.

**Table captions** are at most two typeset lines: one noun phrase naming what the table shows (IEEE sets it in capitals above the table, with no period at the end and no leading "A", "An", or "The"). Drop any further explanation that the column headers, units, and row labels already make clear; put the rest in a short note set in footnote size directly under the tabular, inside the same table environment (e.g. a `\tablenote{}` macro). IEEE style allows explanatory notes under a table; mark a note that applies to one entry with a superscript lowercase letter, not an asterisk or dagger.

**Limitations** get a dedicated home: a standalone Limitations section before the Conclusion, a combined "Limitations and Conclusion" section, or a subsection under Conclusion. Write 2–4 concrete items, each naming an assumption, dependency, or untested regime, where it matters, and what would lift it. Essential qualifications still stay beside the claims they limit; the Limitations section is a summary, not a hiding place. Do not undersell a hard problem: leave out limitations that are obvious from the setting (e.g. "not tested on real water" beside a fluid-simulation study), and lead a hard experiment with why the problem is hard rather than with what was not done.

**Main text vs appendix.** Main text carries the construction, the argument, and the guarantee. Implementation details (storage orders, compiler flags, operation counts, acceleration tricks), long proofs, LLM prompts, and other long-form material go in the appendix, but keep enough numerical context in the body to state soundness. While drafting, the user may ask to park material in the appendix to see the story more clearly and decide later what to pull back; treat such moves as provisional, and leave a pointer in the main text so the material is easy to find.

## Paragraphs and sentences

- **Topic sentence first.** Each paragraph's first sentence states its main idea; definitions, reasoning, evidence, and qualifications follow. A reader skimming first sentences plus figures should get most of the paper.
- **Every paragraph has a technical job**: introduce an obstacle, define an object, prove a step, or interpret a result. Delete paragraphs that only announce importance or rigor.
- **Use the venue's vocabulary.** Choose general terms that fit the target community and the paper's content, as a guideline rather than a fixed mapping. For a controls venue, "system", "state", "input", "controller", and "avoid set" (or "unsafe set") usually fit; for a robotics venue, "robot", "obstacle", "action", and "policy" are fine. Use the specific term where the paper models that object (a robot in a robot experiment), and keep one term per object throughout. In the method, keep goal and avoid sets generic (reach-avoid language); robot-specific wording (robot, obstacle, collision) belongs in the experiments and, if needed, the introduction.
- **"Random sample", not "draw".** Write "random sample" or "sample" for the noun and "sample" for the verb ("$2 \times 10^5$ random samples", "we sample …"), not "draw". "Draw" is standard in some communities, but this is the house preference, and it also avoids ambiguity with plotting.
- **Concrete subjects and verbs.** "The row bounds a link projection," not "this provides a useful structure." Avoid "a useful structure", "makes the result useful", "provides a principled framework", and repeated "this ensures". Avoid vague back-references like "both certificates" when the reader may not know which two. A parenthetical list of the specific cases is a good way to make a general phrase concrete ("any square root of the covariance (the Cholesky factor, the symmetric square root, …)").
- **Results as subjects.** A lemma, proposition, or theorem may be the subject of a sentence when it is named ("\Cref{lem: truncation bound} bounds the shift of the mean"), but do not refer back to a result as "it" ("it bounds …", "we use it to …"); repeat its name, or make "we" or the bounded object the subject. More generally, replace any "it" that could point to more than one object with the object's name ("a set certifies a gap if the set misses …", not "the narrowest gap that it certifies" when "it" could be the set or the method).
- **No ", and" between unrelated thoughts.** When ", and" joins two independent clauses and the second does not build on the first, change the join. Use "whereas" or "while" when the clauses contrast, a semicolon when they are closely parallel, and two sentences otherwise. Keep ", and" when both clauses feed one conclusion ("…, and the kept mass is that of the returned set, so …") or describe the same setting.
- **Connected technical English.** Familiar words, one main claim per sentence, but keep a subordinate clause when it carries the reason. Simplification must not produce a string of disconnected short sentences.
- **Author voice for decisions.** Say what we choose, construct, bound, prove, or measure, and why the choice serves the task. Keep mathematical facts attached to their objects; do not mechanically prepend "we" to everything.
- **An author's voice, not a grader's.** A paper should not read like an audit log, a voice that creeps into drafts written alongside automated checkers, benchmarks, or agent evaluations. Replace grader verbs applied to plans, states, or results (a check "accepts", "rejects", or "passes" something; a "certifiable" state; "the plan under evaluation") with the mathematical relation ("the measured states lie outside the post-impact state set"). Name the quantity instead of a bookkeeping noun ("the number of certified throws falls", not "the certified totals fall"). Turn passive ledger sentences ("X is not certified", "Y is checked instead of enforced") into what we do or do not yet do ("we check the torque constraint after planning rather than enforce it"), and state a limit of the guarantee with the defined term ("these plans are not yet robust contact plans"). Keep every honest qualification; change only who says it and how. If a Limitations item repeats a qualification already stated beside the result, shorten it to a pointer.
- No "clearly", "obviously", meta-commentary about the document being an exposition, generic promises, or repeated summaries of a proof. No rhetorical questions whose answer is implied; a research question that the paper states and then answers is fine.

## Framing moves and the introduction

*The voice* at the top of this file describes the prose. This section covers how the argument is framed; the profile files add section-level templates and numeric targets.

1. **State the difficulty as a mechanism.** Say what goes wrong and what it costs: *[A] improves [B] at the cost of [C].* "X is challenging" on its own tells the reader nothing; "We address this issue by proposing …" is fine once the issue has been stated concretely.
2. **Ask the paper's question explicitly** in the introduction, and answer it: *We therefore ask whether …*, *This raises a question: …*
3. **Give the key insight its own sentence**, then two or three sentences on how it becomes the method.
4. **State assumptions as an access model**, in one plain sentence near the start: *We assume only [access]: [what is unknown], and [what is available].*
5. **Paraphrase before formalizing.** One informal sentence before a definition, theorem, or main equation (*Roughly speaking, …*, or a sentence saying what is about to be established and why the next step needs it), and the gloss after it (see *The voice*).
6. **Gloss each assumption.** After an assumption block, one sentence on what each item means or where it enters: *Item (a) holds for …, (b) is where [model] enters, and (c) says ….*
7. **Announce the main result and give the proof strategy.** "The following theorem is the main result." Open each nontrivial proof with one sentence on its strategy (*We bound [X] on each interval between events, and then across each event*). In a paper without theorems, the main result is the key insight or the main construction, announced the same way.
8. **Name the guarantee, say where conservatism enters, and compare to a threshold** (see *Guarantees and performance* in *The voice*). In a paper without theorems, the guarantee is the property the method is calibrated or designed to deliver; the conservatism remark follows the main design choice; and the threshold is whatever the reader already trusts, such as a control period or a target rate. Write *well under the 0.5 s replanning period*, not *fast enough for real time*.
9. **Point each contribution to its result:** the theorem or lemma that establishes it, or, for an empirical contribution, the section and the hypotheses that test it.
10. **Keep promotional words rare.** "Novel", "state-of-the-art", "crucial", "unprecedented", and "remarkable" at most once or twice per page combined, and never as the support for a claim. "Significantly" only with a significance test. "Provably", "guarantee", and "real-time" are fine when the paper establishes them.
11. **Voice.** Prefer active voice where the agent matters; passive is normal for procedures and setup where it does not (roughly one sentence in five or six).

Further moves that suit a theory paper: frame novelty as a classical property that fails in the new setting (*Without impacts, [property] holds for all time; an impact breaks this, because …*); state guarantees as a priority ordering (which requirements always hold, and which hold subject to them); teach the key tool with a scalar or 2-D toy example when space allows.

**Introduction arc** (about 5 paragraphs, about 600 words in a conference paper):

1. One or two opening sentences on what a class of robots or systems must do and the requirement that makes it hard, with the requirement defined as a term: *[Object] is increasingly [capable/used], yet [specific shortcoming].* A concrete task or scenario also works, as does one question that the paper then answers. Avoid openers that only assert importance ("X is crucial in robotics", "X has attracted significant attention").
2. What existing approaches compute, guarantee, or assume, and what they do not: *[Prior methods] recover [X], but they do not [Y].*
3. The question or the core difficulty, in one or two sentences.
4. The key insight, then what the method does, briefly.
5. Contributions, with results stated in words. Numbers first appear in the experiments. A theory paper's abstract and introduction carry no experimental numbers. A systems paper may give one headline number in the abstract and in its experiment contribution, with no separate results-preview paragraph; only a strongly results-driven systems paper carries more.

**Measuring a draft.** After drafting or revising a substantial section (at least ~1,500 words), run
`python3 -I <skill-dir>/scripts/tone_check.py <main.tex or paper dir> --profile theory|systems [--section intro|related|method|experiments|conclusion]`.
It reports the profile metrics with flags and lists sentences with the patterns above as hints. Use it as a sanity check: fix flagged sentences when the rewrite is also clearer, and ignore one or two flags otherwise. The bands are set so that the author's own pre-2023 papers raise few flags.

## Terminology

- Define each technical term once and use it unchanged throughout. Do not rotate synonyms for variety; readers assume a new word means a new object. This holds for verbs too: pick one verb per operation (e.g. "tighten" for sets made smaller by a known error, not "tighten" in one section and "shrink" in another), and keep the other verb for a different operation if the paper needs one.
- Do not use a term that implies structure you have not established (e.g. "chart/atlas" without a manifold, "optimal" without an optimization result). Pick the plainer term that is true.
- Watch for overloaded words that collide with field conventions (e.g. "control" meaning a curve control point vs. a feedback input) and disambiguate on first use.
- Match the claim to the computation: if the evaluated routine searches for feasible solutions, call it feasible-solution search and do not let feasibility data suggest cost minimization, even if the general problem is posed as optimization.
- Refer directly to a displayed constraint instead of coining an auxiliary set name the reader must remember.

## Mathematical exposition

- **Motivate before displaying.** Explain the geometric meaning and purpose of an object before its formula (e.g. describe a box's half-lengths, rotation, and translation before the occupied-set formula). Follow the display with its immediate consequence.
- Supply enough steps that a reader need not infer missing ones; redundancy can be trimmed later, gaps cannot be guessed.
- **State assumptions where they enter**, once, and refer back later. Be explicit about what is assumed versus derived (an assumed tracking bound is not a controller result; a commanded state is not a physical state).
- Keep bounds tied to what they bound (e.g. terminal bounds vs. whole-trajectory bounds).
- **Proofs**: short in the body, exposing the core argument (often a chain of inclusions); expanded in the appendix with each inequality and its domain stated. No appeals to implementation names. A notation change is not a new implementation or a new result.

## Claims and empirical reporting

- **Qualify sweeping claims.** Any universal claim about what a field does or what methods cannot do ("reachability analysis propagates …", "planners cannot …", "no method handles …") gets one qualifier ("typically", "usually", "most often", "to our knowledge") unless a citation supports the unqualified form or the paper proves it. Even a true unqualified claim can read as too strong to a reviewer; be a little humble and polite. One qualifier per claim, and none on the paper's own measured results.
- **Every citation supports its exact sentence**, not just its topic. A claim that is common knowledge in the field, or that the paper itself argues, needs no citation, and a wrong citation is worse than none. When unsure whether a cited work supports a claim, check it yourself first (the project's reference PDFs, the paper's abstract or text via Semantic Scholar or arXiv), rather than relying on its title; then fix the citation, or flag it for the user with what you found if it remains unclear.
- **Cite the specific result, never a whole book.** For a fact from a textbook, monograph, or long survey, give the section, theorem, or equation (`\cite[Sec.~2.2.1]{…}`, `\cite[Thm.~2]{…}`), and do the same for a paper whose result is not its headline. Check the number in a copy of the source, and note in a source comment which edition or version was checked (a free draft and the printed edition can number differently).
- **Audit citations against the sources themselves.** Before submission or posting, or when asked to check citations, follow `references/citation-audit.md`. For each sentence and cited work, find the statement in the source's text, check that it says at least what the sentence says (orders vs. explicit constants, special vs. general case), and confirm the pinpoint. When the paper's own construction or derivation is attributed to prior work, claim it and cite what it follows. Also fix the same attribution on the website, in code docstrings, and in other versions, and report each fix with a link to the supporting source.
- Every novelty claim needs a specific comparison, which Related Work supplies by saying how this paper's result differs; attribute established tools where used.
- **Report denominators.** Separate rates among filtered samples from rates among all samples, and per-query averages from pooled rates. Distinguish infrastructure failures (tool/API errors) from the method's own failures (e.g. detected safety violations).
- **Results sentences: finding, then number, then reason.** Report where the method does not win in the same paragraph as where it does. Mark explanations as explanations ("We hypothesize that …").
- Describe observations as observations. Keep each qualification beside the number it qualifies.
- **Public scholarly citations only.** No file paths, filenames, internal reports, or repository identifiers in the manuscript or bibliography; the paper must stand on its own.

## Collaborative review etiquette (Overleaf or shared source)

- After acting on a coauthor's inline suggestion, acknowledge it in a signed review comment and comment out every line of the original suggestion in the source.
- Keep pending requests visible until addressed.
- Never resolve a coauthor's review thread on their behalf.
- When a change alters meaning that is the author's call, leave a comment asking rather than editing silently.

For before/after rewrites illustrating the structural rules, read `references/revision-examples.md`; for voice-level rewrites, see the "Shape examples" at the end of each tone profile.

## Final pass checklist

Run this on any section or full draft before calling it done:

- [ ] The one-sentence claim and the spine are written down; the abstract, the last introduction paragraph, and the first sentence of the conclusion state the same claim, and every result supports it (Choosing the story).
- [ ] Every contribution names its hypotheses, every hypothesis serves a contribution, baselines are named by what they compute with differences in setting stated, and ablations are separate from baselines.
- [ ] Every displayed equation or bound has a stated purpose and an immediate consequence.
- [ ] Novelty is stated explicitly (e.g., "To the best of our knowledge, this is the first work to …") in the method-summary paragraph before the contributions; Related Work opens with a brief overall comparison, each Related Work subsection ends with its own comparison, and no floating comparison paragraph follows the last subsection.
- [ ] Every numerical qualification sits beside the claim it limits; denominators are explicit.
- [ ] Sentence-per-line source; no em-dashes; every display numbered (`align`, never `align*`) and introduced by a sentence ending in a colon, with no blank lines around it; `\noindent` where the text continues a definition or result block; `\Cref` throughout; labels use spaces (`eq: my equation`), not underscores; macros used for every reusable object.
- [ ] Every section and subsection opens with a summary paragraph.
- [ ] Every paragraph opens with a topic sentence; skim first sentences plus figures and check the argument comes through.
- [ ] The introduction follows the arc: tension, prior work by what it computes, question, insight, contributions with results in words (no experimental numbers in a theory paper's abstract or introduction; at most one headline number in a systems paper's).
- [ ] Related Work has an overview paragraph and thematic subsections, each saying how this paper's result differs.
- [ ] Problem Statement contains no solution; restrictions are introduced in the Method.
- [ ] Experiments open with an explicit list of research questions (Q1, Q2, …) or hypotheses (H1, H2, …), marked as validations or experiments; shared setup over ~150 words has its own first subsection; each experiment has Hypothesis/Experiment Design/Results/Discussion and each validation Validation Question/Test Design/Results/Discussion subsubsections; completed vs. proposed is explicit; Results interpret tables instead of restating them; each Discussion opens with a practitioner's takeaway; code-level details (solver names, sample counts, time limits, timings) are left to the code.
- [ ] No em-dashes. The discouraged patterns (*Patterns to steer away from*) appear only where they help the flow: no runs of clipped plain-word sentences, no chains of "; thus," and "Consequently,", no formula sentence repeated across a section, no metaphorical verbs for operations, no long noun phrases as subjects or objects, no author names as sentence subjects, no question or vague headers; also no result referred to as "it", no ambiguous "it", no ", and" joining unrelated thoughts, and no `\paragraph` directly under a `\section` without subsections.
- [ ] The prose matches *The voice*: sentences average about 20 words with short ones mixed in; reasons follow claims in their own sentences ("In other words, …", "This means …", "This is because …"); every definition, assumption, and main result has a gloss right after it; the main contribution's objects have displayed equations; results give the number first and then the cause; each limitation or disclaimer is stated once.
- [ ] Every citation of a book or long survey names its section, theorem, or equation, checked in a copy of the source; each cited sentence claims no more than its source states (`references/citation-audit.md`), and the paper's own constructions are not attributed to prior work.
- [ ] The notation paragraph claims only conventions the paper keeps; the method uses generic reach-avoid language, with robot-specific wording only in the experiments (and the introduction if needed).
- [ ] The abstract opens with the need, keeps the authors' key insight, covers the whole pipeline and the range of experiments, reads without coined compounds, and claims in the present tense only what is done.
- [ ] Each concept and piece of jargon is explained at first use; summary paragraphs use the following headers' words verbatim; the contributions sentence states their number; paired terms (outer/inner) keep one order everywhere.
- [ ] A Limitations section or subsection exists, with concrete items.
- [ ] Terms are used consistently; no synonym drift; no term implies unestablished structure.
- [ ] The method is named and is the subject of sentences about what it does, not "our method" (crediting it as ours by name is fine: "Our main contribution, probabilistic order reduction, …"); difficulties are stated as mechanisms, not as "challenges"; promotional words are rare.
- [ ] No meta-commentary, generic promises, "clearly/obviously", rhetorical questions, or repeated proof summaries.
- [ ] No internal paths, filenames, or repository identifiers.
- [ ] `scripts/tone_check.py` run with the right profile on drafts of ~1,500+ words; remaining flags are deliberate.
- [ ] The guarantee or delivered property is named once and the name is used afterward; the text says where conservatism enters; assumptions are glossed; contributions point to their theorems or hypotheses; speed and performance claims are compared to a reference the reader trusts; long sentences fall in narrative prose, not in definitions or lists of numbers.
- [ ] Read transitions aloud.

## After drafting: offer a proofread

When a draft or a substantial revision is done (a new section, a rewritten introduction, a full paper), ask the user whether to run the `proofreading` skill on it before calling it finished. Do not run it unasked: a full proofread reads the whole paper several times and can cost much more than the drafting did.

When asking, give a rough cost so the user can decide:
- **Size.** Measure the source in scope (e.g., `wc -w` over the `.tex` files the root inputs, excluding commented-out appendices; about 1.4 tokens per word of LaTeX).
- **Tokens.** A full eight-check report runs to roughly 10 to 15 times the source's tokens, since each check rereads the paper; run in parallel subagents, it costs about the same in total but finishes sooner. Say that the figure is an estimate.
- **Time.** Say how long a pass of that size took last time in the session or project, if one ran; otherwise give no time estimate.
- **Cheaper options.** Offer the targeted checks the draft most needs: for a rewritten section, only that section; for new prose, `--check intro`, `style`, and the jargon audit (Check 1.11) cost a fraction of the full report.

Skip the offer for small edits (a sentence or a paragraph), where the final pass checklist above is enough.
