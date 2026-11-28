# Paper-Writing Skills

[English](README.md) · [中文](README.zh.md) · [Español](README.es.md)

Two writing frameworks for empirical papers, packaged as agent skills (`SKILL.md` + `manifest.yaml`). Each skill ships in English (`SKILL.md`) and Chinese (`SKILL.zh.md`). They work standalone as writing specifications — no tooling required — and can be dropped into any agent that reads `SKILL.md`.

| Skill | What it solves | Source |
|---|---|---|
| [`discussion-writing`](discussion-writing/SKILL.md) | How to write the Discussion: restatement → dialogue with the literature (support / conflict) → theoretical implications → practical implications → limitations and future research | Built from a "results-in-dialogue-with-literature" framework, plus an evidence ledger and citation rules |
| [`introduction-writing`](introduction-writing/SKILL.md) | How to write the Introduction: six argumentative paragraphs (background / literature review / objectives, content and features / findings / value / organisation) + 5 checkpoints + 6 common failures | *Eight Lectures on Empirical Paper Writing*, Lecture 3 "How to Write an Introduction" (12-page scan, transcribed page by page) |

## Three rules shared by both skills

1. Use only the results and the literature the author supplies. No outside material.
2. Every claim must point to a figure, table or statistic in the paper, or to a specific supplied source. If it cannot, mark it `[verify]`.
3. Never upgrade the author's claim: correlation is not causation, one site is not a population.

## Why the Discussion skill starts with a ledger

Most discussions fail for one reason: the paper compares itself with literature it has not actually read closely, and fills the gaps with "studies have shown". The skill therefore requires an evidence table — result → source → relation → one-line reading — before any prose is written. The `relation` column accepts exactly four values: **support / conflict / complement / no counterpart**. Results with no counterpart are described, not forced into a dialogue.

The conflict section is the highest-risk part, so it is scripted: state the difference plainly, offer two or three candidate explanations from four admissible families (sample, measurement, identification, boundary condition), then commit to one — or say explicitly that the data cannot separate them.

## Why the Introduction skill is organised as six paragraphs

The source lecture's central claim is that an introduction is an argument, not a description. The six paragraphs each carry a distinct function, and two seams must interlock: the last sentence of the background with the first of the literature review, and the last of the literature review with the first of the objectives. The skill makes those seams explicit and checkable.

## Install (optional)

Any agent that loads `SKILL.md` will pick these up. For DeepSeek Harness:

```bash
cp -r discussion-writing introduction-writing ~/.dsh/skills/
```

Not installing is also fine — hand `SKILL.md` to a model as a specification, or use the checklists yourself.

## Usage

- Discussion: *"Use the discussion-writing skill to draft Section 4. Here are my result tables and the references."*
- Introduction: *"Rewrite my introduction following the six-paragraph structure in introduction-writing."*
- Audit: paste an existing section and ask it to run the checklist line by line.

## Loading the Chinese version by default

`SKILL.md` is the default entry point, so agents load the English text. To make the Chinese version the default, swap the filenames inside the skill folder:

```bash
cd ~/.dsh/skills/discussion-writing
mv SKILL.md SKILL.en.md      # keep the English file under a new name
mv SKILL.zh.md SKILL.md      # the Chinese file takes over the default entry
```

**Order matters.** Running `mv SKILL.zh.md SKILL.md` first overwrites the English file and it is gone. To delete the English version instead: `rm SKILL.md && mv SKILL.zh.md SKILL.md`.

`manifest.yaml` needs no change — it declares name and description, not filenames. Repeat for each skill folder (`discussion-writing`, `introduction-writing`).

## Licence

MIT
