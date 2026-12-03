---
name: discussion-writing
description: 写论文的讨论章（Discussion）：核心发现、结果与文献对话（支持/冲突）、理论贡献、实践启示、局限与未来研究。触发词：讨论、讨论章、讨论部分、结果讨论、理论贡献、研究局限、与文献对话。Use when writing or revising the Discussion section of an empirical paper.
---

# Discussion Section: A Writing Framework

> **什么时候用**：用户说「写讨论章 / 讨论部分 / 结果怎么和文献对话 / 理论贡献怎么写 / 局限和展望」，或提到「老师（导师、审稿人）说讨论不行」。
> **When to use**: the user asks for a Discussion chapter, comparison with prior work, theoretical or practical implications, limitations, or future research.

Turn "results" into "a dialogue with the literature". The job is not to restate the findings. It is to answer one question: **which existing claim does your finding force someone to revise?**

## 0. Eleven hard rules (these override everything below)

1. Delete any sentence that only pre-empts criticism. Test: remove it — does the argument weaken? If not, cut it.
2. Conclusion first: the first sentence of a paragraph states the claim; reasons and examples follow.
3. Never use "it is worth noting", "it should be noted", "this is not to say", "to be clear", or their Chinese equivalents; and avoid AI-favourite words (赋能, 抓手, 闭环, 痛点, paradigm, robust, leverage, delve). 核心 / 生态 / 系统 / 协同 are real terms and are fine.
4. Replace hedges (possibly, to some extent) with a concrete condition; if no condition can be stated, delete.
5. Do not answer objections nobody raised. State sample, period and context boundaries once.
6. Add no new facts, data or citations. Mark missing content `[to supply]`.
7. No antithesis. Not "not X but Y", and not its variants: "no A, no B, what changed is C", "what really matters is", "looks like X, actually Y", "surface vs substance". Judge by meaning: two clauses saying what something is not, with the verdict last.
8. No colons in body prose (captions and front-matter fields excepted).
9. Avoid negation-as-defence ("we do not / cannot / not identified"). State what the evidence shows.
10. Methods serve the argument: every method states which claim it supports; no procedural inventory.
11. No spaces in body text: 10.7℃ not 10.7 ℃, 63mm not 63 mm, pH8.3 not pH 8.3. Only figure/table captions and headings keep typesetting spaces.

---

## 0.1 Three hard rules (violate any one and the draft goes back)

1. **Use exactly two kinds of material**: the paper's own results, and the literature the author supplied. No outside citations, no "as is well known", no invented facts.
2. **Every claim must point somewhere**: to a figure, table or statistic in this paper, or to a specific conclusion in a specific supplied source. If a sentence cannot point anywhere, delete it or mark it `[verify]`.
3. **Never upgrade the author's claim.** Correlation is not causation, one site is not a population, one system is not an industry law. Evidence strength sets verb strength (§5).

If you cannot meet a rule, leave a gap and flag it. Do not fill the hole with "studies have shown" — that is the highest-risk sentence in academic writing.

## 1. Before writing: build the evidence ledger

Produce this table before drafting a single sentence. Deliver it with the chapter. No ledger, no draft.

| # | Result in this paper (figure/table + value + direction) | Source (Author, Year) | Relation | One-line reading |
|---|---|---|---|---|
| R1 | Fig. 3A: treatment X raised Y by 18.4% (P<0.05) | Zhang et al., 2021 | support | Same direction, comparable magnitude |
| R2 | Table 2: Z unchanged | Li et al., 2019 | conflict | Their site was a greenhouse; ours is field |
| R3 | Fig. 5: Z rises monotonically with W | — | no counterpart | Describe only; do not force a dialogue |

`Relation` has exactly four values: **support / conflict / complement (adds a condition or dimension to their claim) / no counterpart**.
Results with no counterpart do not get a literature partner. Put them in the restatement and move on.

## 2. Five-part framework

Suggested length for an 8,000-word paper: restatement 8%, dialogue 45%, theory 20%, practice 15%, limitations & future 12%.

### 2.1 Restatement of key findings

**Purpose**: a reader who reads only the Discussion must know what was established — without re-reading the Results.

- 3–5 sentences, one finding each, most important first.
- Give direction, condition and boundary only. No numbers; the Results already carry them.
- Every sentence must survive the test "…and therefore". If it does not, it is not a finding.

Patterns:
- `We show that under {condition}, {object} {direction}, and that this holds only within {boundary}.`
- `Contrary to the existing account, the effect of {factor} does not depend on {condition A} but on {factor B}.` (use only where a conflict actually exists)

Do not write:
- `The paper first analyses …, then …, and finally …` (that is a table of contents, not a finding)
- `The results are consistent with expectations and carry important implications.` (no content)

### 2.2 Dialogue with existing literature

This is the body of the chapter. Write **one source, one conversation** — not a second literature review.

#### a. Findings in support

Four moves per supporting source (3–4 sentences):

1. **Their claim**: `{Author} found {claim} in {sample/context} (Author, Year).`
2. **Your result**: `We observe the same direction in {different context} (Fig./Table).`
3. **Comparability**: say what is actually shared — mechanism, direction, magnitude.
4. **Increment**: `This paper further shows …` (an added condition, scale, mechanism step, or counter-case).

The increment must be specific. If you cannot name one, the sentence is a duplicate — merge it into step 2 and move on.

#### b. Findings in conflict

Conflict is worth more than agreement and is the easiest place to lose the argument. Three moves:

1. **State the difference plainly**: `{Author} report {direction/magnitude}; we obtain {the opposite or a different result}.` No hedging adverbs.
2. **Offer candidate explanations, then say which is more likely.** Only four families are admissible:
   - **Sample / context**: species, region, time scale, institutional setting, climate, soil, sample size.
   - **Measurement / operationalisation**: indicator definition, assay, treatment intensity, control design.
   - **Model / identification**: controls, functional form, identifying assumptions, time window.
   - **Theoretical boundary condition**: the premise their claim needs does not hold here.
3. **Land it**: either "the conflict holds under our conditions, so their claim's scope should be narrowed", or "the difference comes from method, not mechanism, and distinguishing them requires {specific design}".

**Forbidden**: implying the other authors were wrong; closing with "this may be due to a combination of factors"; asserting one explanation is true when the data cannot distinguish it. Give 2–3 candidates, then commit to one or say explicitly that the data cannot separate them.

Patterns:
- `The discrepancy is more likely to come from {factor}: {their} sample was {…}, ours is {…}, and {mechanism} behaves differently in the two settings (Author, Year).`
- `Our data cannot separate {explanation 1} from {explanation 2}; distinguishing them requires {design}.`

### 2.3 Theoretical implications

Answer one question: **which theory must now be rewritten?** Three admissible forms — pick one and do it thoroughly rather than touching all three:

| Form | Test | Pattern |
|---|---|---|
| Revision | One of the theory's conditions is falsified or needs a qualifier | `{Theory} predicts {…}; we show the prediction holds only under {condition}.` |
| Extension | The theory's scope is pushed to a new setting or scale | `We extend {theory} from {context A} to {context B}.` |
| Challenge | The theory's core mechanism contradicts the evidence | `Our results are inconsistent with the core assumption of {theory}; {evidence} points to {alternative}.` |

Requirements:
- Name the theory (author + year, or the named framework). Never "enriches the relevant theory".
- State the before/after in one sentence: `It was thought that X depends on A; we show that under C it depends on B.`
- Propose a new construct or relation **only** when the data directly support it, with a definition and a testable implication. Otherwise label it a proposition awaiting test.

Do not write: `enriches the literature`, `broadens the research perspective`, `has theoretical significance` — all zero-information.

### 2.4 Practical implications

Only recommendations that follow directly from the results, and each must be executable by a named actor.

Format: `{Actor}, in {setting}, should {action}, because {result}.`

- Split by actor: producers/operators, policymakers, extension services, platform operators. Include only actors the results actually speak to.
- Attach a condition: "under {condition}", not "should pay attention to".
- One recommendation, one result. Do not bundle three findings into a slogan.

Do not write: `management should be strengthened`, `awareness should be raised`, `mechanisms should be improved` — none of these can be executed.
If the results carry no policy implication, say so. That is more honest than inventing one.

### 2.5 Limitations and future research

#### a. Limitations — 3–4, one sentence each, no apology

Cover theory, method and data, picking the most consequential item in each. Write **fact + consequence**.

Pattern: `Our {scope} is limited to {…}, so {claim} does not extend to {…}.`
- ✗ `Due to time and resource constraints, this study has some shortcomings.`
- ✓ `The design is a single cross-section with no baseline and no exogenous shock, so we report conditional associations, not causal effects.`

Never use a limitation as a springboard for a compliment (`Although the sample is small, …`). Admit it and stop.

#### b. Future research — 3–5 items, each actionable

Each item needs: **what to do + why it matters + how to do it**.

Pattern: `{Question} remains open. {Design/data/method} could test {hypothesis} and would separate {explanation 1} from {explanation 2}.`

Three sources, in priority order:
1. Explanations the paper could not separate → design something that separates them.
2. The paper's boundary conditions → repeat in another setting, scale or window.
3. An anomaly the paper found → chase it as its own line.

Do not write: `future work will investigate further`, `extend to more fields` — no information.

## 3. Citation practice

- **Identify every substantive citation**: author + year (or a numbered reference), consistent with the journal's style.
- **Name the source for support and conflict.** "Studies have shown" without a source is not a citation.
- **One source, one function.** Do not use the same paper to support both sides of a contradiction.
- **Do not inflate the source.** If they reported a correlation, do not write "proved". If their claim was conditional, do not present it as general.
- **Do not cite what you have not been given**, and do not cite conclusions the supplied sources do not contain.
- **Mark self-citation**: refer to the author's earlier work as "our previous study", never merged with the present results.
- **Placement**: put the citation after the claim, not stacked at the head of a sentence (`Zhang (2021), Li (2022) and Wang (2023) all argue …` → split it and attribute each claim).

## 4. Division of labour with Results

| Results | Discussion |
|---|---|
| Values, statistics, figures | Direction, conditions, boundaries |
| "What happened" | "Why, and how it differs from others" |
| No citations | Every paragraph engages the literature |
| Neutral reporting | Judgement allowed, but evidence strength must be marked |

A number may reappear in the Discussion only when the number itself is the point of contention, and no more than twice per chapter.

## 5. Verb strength (choose by evidence, never upgrade)

| Evidence | Verb |
|---|---|
| Blocking / knockout / randomised experiment | demonstrate, establish |
| Significant difference between treatments | indicate, show |
| Correlation | be associated with, correlate with |
| Single time point | suggest, may reflect |
| Model output | predict, estimate |
| Agreement with prior work | be consistent with, support |

Banned: "prove" for correlational data; "significantly affects" for an uncontrolled description; "first to show" without a search record.

## 6. Pre-delivery checklist

1. No numbers in the restatement?
2. Every "support" case states an increment, not just agreement?
3. Every "conflict" case gives 2–3 candidate explanations and commits to one (or says the data cannot separate them)?
4. Theoretical implications name a specific theory and state the before/after?
5. Every practical recommendation is executable by a named actor and carries a condition?
6. Limitations are factual, with no "although … but"?
7. 3–5 future directions, each with what + why + how?
8. Every substantive claim traceable to a figure or a supplied source?
9. No "studies have shown" without a subject?
10. No "enriches the theory", "important significance", "further strengthen"?
11. Correlation never written as causation?
12. No paragraph that duplicates the Results?
13. Vary the method frame: never open a sentence with "用 X" / "由 X 量化". Use 采用 X 法 or make the indicator the subject. Four lines of the same frame read as an inventory, not an argument.
14. No rhetorical questions in body text: no sentence ending in 能否 / 如何 / 是否, no question marks, no self-answered questions. Headings are noun phrases.
15. No paired negation: never "not A, and not B either". Split into two sentences.
16. No rhetorical devices: no simile, no tricolon, no personification, no hyperbole.

## 7. Output shape

```
## 4 Discussion
### 4.1 Key findings
### 4.2 Dialogue with existing research
  4.2.1 Where our results agree
  4.2.2 Where our results diverge
### 4.3 Theoretical implications
### 4.4 Practical implications
### 4.5 Limitations and future research
```

Append the **evidence ledger** (§1) and a `[verify]` list of every citation and figure the author must confirm.

---

*中文版见 [SKILL.zh.md](SKILL.zh.md)。*
