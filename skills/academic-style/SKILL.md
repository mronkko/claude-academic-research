---
name: academic-style
description: Use when drafting or editing academic prose — topic sentences, paragraph structure, APA-style citations, voice, tense, hedging, term definitions — in a .qmd / .Rmd / .md / .tex file of an academic-research project. Trigger phrases "write this section", "edit this paragraph", "tighten the prose", "APA style". Do NOT use to revise a finished draft — use `critic-loop`. Do NOT use for citation or number accuracy — use `grounded-citations` / `empirical-integrity` / `fact-check`.
---

# Academic style

> **No pre-flight, no bootstrap by design.** This is a doctrine
> skill — pure prose conventions. It does not call MCPs, does not
> install project scaffolds, and does not need `/setup` to have run.
> The procedural skills (`zotero-operations`, `systematic-review`,
> `fact-check`, `critic-loop`) gate themselves on
> `check_configured.py`; this one stays out of the way.

## Core rule

Academic prose follows a small set of conventions that the agent applies
**during drafting**, not only at revision time. These are the rules the
`critic-loop` argument critic checks later — but writing them in
correctly the first time reduces how much the critic loop has to
fix.

This skill governs *style and conventions only*. It does not govern:

- Citation sourcing (Zotero-backed, consulted, claim-supporting) →
  `grounded-citations` rule-book.
- Quantitative claims (numbers from pipeline files) →
  `empirical-integrity` rule-book.
- When and how to revise a draft → `manuscript-revision` + the `critic-loop` skill.

**Precedence.** A journal's author guidelines, a project's own style guide
and a personal style skill the user has installed all override the
defaults below. Where they are silent, these defaults apply.

## Citations (APA-style)

Formatting only; sourcing is governed by `grounded-citations` — follow
both. Format conventions:

- Inline: `[@key]` produces "(Smith, 2019)".
- Parenthetical with multiple: `[@key1; @key2]` produces
  "(Jones, 2020; Smith, 2019)".
- Narrative: `@key [-@key]` produces "Smith (2019)" / "Smith's (2019)".
- Three or more authors: render as `et al.` automatically via the
  CSL; do not hand-type "et al.".
- Cite the most specific pinpointable source. When a claim could come
  from a review or from the primary paper, cite the primary.

## Voice and tense

- **Active voice** by default, with the actor first: *"We coded 1,243
  papers"* over *"1,243 papers were coded"*. Keep a passive only when
  the actor is unknown or irrelevant (*"the article was published in
  1995"*). Do not write "I" or "we" for work a script or model did:
  *"the script sorted the records"*.
- **Person follows authorship.** A single author writes "I" for what
  they did, decided or argue; co-authors write "we". Never "the
  researcher" or "this study" as the subject of an action the authors
  took.
- **Methods** in past tense (this study's actions): *"We ran a pilot
  search against Scopus"*.
- **Theory and established findings** in present (ongoing truth):
  *"Self-efficacy predicts persistence"*.
- **Discussion** is present when interpreting (*"Our findings
  suggest"*) and past when describing what this study did (*"We
  found"*).

## Hedging calibration

Strong claims require strong evidence. Match hedging to design:

- **Cross-sectional** data warrants "associated with", "is correlated
  with", "differs across" — never "predicts", "causes", or "leads to".
- **Observational longitudinal** data without identification strategy
  warrants "is longitudinally associated with" or "precedes" — still
  not "causes".
- **RCT / natural experiment / well-identified quasi-experiment**
  warrants causal language.
- Don't hedge findings the field considers well-established (this
  signals false novelty). Don't over-claim findings that are novel.

(The `critic-loop` method critic flags violations at revision time —
writing to this standard up-front means the critic has less to catch.)

## Structure

- **Empirical papers**: IMRAD (Introduction, Methods, Results,
  Discussion). Each section scope-checked against Introduction's
  stated research question.
- **Review papers**: **synthesis over enumeration**. The text must
  analyse *across* cited studies, not march through them one at a
  time. Long stretches of "Smith (2019) found X. Jones (2020) found
  Y. Kim (2021) found Z." are a red flag — replace with thematic
  prose that names patterns, tensions, or cumulative findings and
  cites multiple papers per claim.
- **Prose carries the argument.** Use bullets for genuinely list-like
  material, never for reasoning, recommendations or findings.
- **Topic sentences** open paragraphs (see "Paragraphs and sentences").
  **Signposting** is an announced count followed by the items (*"The
  models failed in two ways. First, … Second, …"*) and a short
  transition at a section turn. Do not write roadmaps ("This section
  first …, then …") or meta-text about the document ("This section
  answers both questions"); say the thing itself.

## Paragraphs and sentences

**Paragraph.** One claim per paragraph, claim first, then the support.
Aim for 4 to 6 sentences and roughly 100 to 180 words. A paragraph over
200 words is usually two claims or one claim with its detail left in:
split it or condense it. The test: read the first sentence alone (does it
say what the paragraph shows?), then read the paragraph without its last
sentence (is anything lost? if not, cut it).

**Topic sentence.** A claim, short, and without a subordinate clause
where possible (*"Nonlinear models are common in organizational
research."*). Make it shorter still, 5 to 12 words, where the text turns:
a new subsection, a result, a contrast.

**Body sentences.** Aim for about 20 to 25 words, mixing in short ones.
Split any sentence of about 45 words or more. One subordinate clause per
sentence is usually enough. A semicolon, colon or chain of "and" that
joins two full claims is a sentence boundary: make two sentences.

**Announce a count, then enumerate.** "There are two reasons. First, …
Second, …" Use *First/Second/Third* only for genuinely parallel points,
preferably when the topic sentence announces the count, and finish the
series in the same form rather than switching to *Finally*. Do not open
consecutive paragraphs with numbered openers. Inside a sentence, parallel
items are "(a) …, (b) …, (c) …", not a bullet list.

**Illustrate.** Follow an abstract claim with one concrete case (*"For
example, the model excluded …"*, *"Consider …"*). Keep the case short and
use it to carry the claim, not to decorate it.

**Connectives.** Plain logical words: *However*, *Because*, *Instead*,
*Thus*, *Yet*, *But*. Avoid stacked additive connectives (*Moreover*,
*Furthermore*, *Additionally*); when two sentences really are additive,
the order and the topic sentence show it.

**Direct refutation.** Call an incorrect claim incorrect and name its
source: *"Claims that X are incorrect"*, not *"Some scholars suggest X,
but …"*. Attribute disagreement to a citation, not to a vague group.

**Hedge the cause, not the result.** State what the study measured with
the certainty the data support. Hedge explanations of why (*"a possible
reason"*, *"probably"*). This works alongside the design-based hedging
above, not in place of it.

## Line editing

- **Cut clutter.** *In order to* → *to*; *the fact that* → drop; *a
  number of* → the number or *several*; *it is important to note that* →
  drop. No throat-clearing openers.
- **Verbs, not nominalizations.** *conducted an evaluation of* →
  *evaluated*; *made a comparison* → *compared*; *my argument is* → *I
  argue*.
- **Qualifiers.** Remove *very*, *quite*, *somewhat*, *rather* unless
  they carry precise meaning. At most one qualifier per claim, and only on
  a speculative one.
- **The short word.** *use*, not *utilize*; *about*, not *approximately*.
- **Say it once.** A number, a definition or a finding has one home in the
  text. Point back to it instead of restating it.
- **Do not cut load-bearing context:** the setup of an example, a
  transition that orients the reader, a definition at first use, a
  sentence that sets the scope of a claim. If removing a sentence forces
  the reader to supply the reasoning, keep it.
- **Detail triage.** Keep what the reader needs to follow or trust the
  claim, in the shortest form. A caveat on a number or an exception to a
  rule can go in a footnote. Provenance, per-case detail and a second
  estimator that agrees with the first can go in a supplement, with a
  pointer.

## Terms and acronyms

- **Define terms** on first substantive use, not first mention.
- **Expand acronyms** on first occurrence: *"better BibTeX (BBT)"*,
  then `BBT` thereafter.
- **Consistent terminology** throughout. Don't switch between "growth
  aspirations", "growth intentions", and "growth motivation" for the
  same construct without explaining the distinction. Define once, then
  repeat the term rather than varying it for elegance.
- **Exact terms.** Use the precise statistical or technical word
  (*expected value*, not *average*, where that is what is meant) and the
  actual tool name, not a generic category.

## Red flags

- You are writing "Smith (2019) found X. Jones (2020) found Y." chains
  in a review paper — replace with thematic synthesis citing multiple
  papers per claim.
- You are hedging a finding the field considers well-established —
  drop the hedge.
- You are over-claiming from cross-sectional data ("predicts",
  "causes") — switch to associational language.
- You introduced an acronym without expanding it.
- Terminology drift between sections — same construct, different
  names.
- You are using passive voice where the actor matters and is known.
- A paragraph runs past 200 words, or its topic sentence only announces a
  topic instead of making a claim.
- A semicolon is joining two full claims.
- *Moreover* / *Furthermore* / *Additionally* are doing the work that
  paragraph order should do.
- An abstract claim stands with no concrete case.
- A sentence opens "It is important to note that …" or describes the
  document instead of the subject.
- You are adding an `et al.` by hand instead of relying on CSL
  rendering from the BBT key.
