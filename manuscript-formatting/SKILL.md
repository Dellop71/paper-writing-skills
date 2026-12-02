---
name: manuscript-formatting
description: 论文排版与格式规范化：按模板清单一次性核对六项（页眉页脚、题目标题、摘要与关键词、正文文字、正文图表、参考文献），全部查完再统一修改，避免边查边改反复读写。触发词：排版、格式、按模板改、统一格式、首行缩进、题注、页码、参考文献格式、投稿格式。Use for manuscript formatting against a template: headers/footers, headings, abstract, body text, figures and tables, references.
---

# Manuscript Formatting: Audit Everything, Then Fix Once

> **什么时候用**：用户说「按这个模板改格式」「统一一下排版」「首行缩进不对」「题注要自动编号」「页码/参考文献格式」，或直接上传一份模板。
> **When to use**: the user asks to reformat a manuscript against a template, or reports formatting problems (indent, captions, page numbers, references).

## 0. The rule: two passes, never fix-as-you-go

The expensive part of reformatting is not the edit. It is reading and writing the same file over and over. So:

| Pass | Do | Never |
|---|---|---|
| 1 · read only | Check all six items, produce one checklist | Touch the file |
| 2 · write only | Fix everything on the checklist, then re-check once | Go back and re-audit mid-edit |

**Test**: if the file is read and written more than twice in one task, the process is wrong.

Run a deterministic audit on docx first (§4). Without tooling, still check all six items before editing anything.

## 1. Where the template comes from

1. **Template supplied** → follow it; where it conflicts with the defaults below, the template wins, and say so in the report.
2. **No template** → look up the target journal's Guide for Authors and take the six corresponding rules.
3. **Nothing found** → use the defaults in §2 and state that they are defaults awaiting confirmation.

## 2. The six items

### 2.1 Headers and footers
- Header carries the required content (journal, title, authors); odd/even pages differentiated if required
- **Page numbers use the PAGE field**, never typed digits
- First page set separately if required; consistent across sections

### 2.2 Headings
- Use heading styles (Heading 1/2/3), never manual bold
- One numbering scheme throughout (1 / 1.1 / 1.1.1)
- Same size, weight, spacing before/after at the same level

### 2.3 Abstract and keywords
- Chinese abstract and English Abstract both present and aligned
- 3–8 keywords, consistent separator
- Smaller than body text; indentation per template

### 2.4 Body text
- **First-line indent 2 characters** via paragraph settings, never typed spaces
- Line spacing, font size, CJK/Latin fonts consistent throughout
- Justified
- No spaces between numbers and units, or between CJK and digits

### 2.5 Figures and tables
- Names generated with **Insert Caption** (SEQ field), never typed
- Figure captions below, table captions above
- **Captions not indented**; table content not indented
- Numbering continuous; cross-references updated; three-line tables

### 2.6 References
- Numbering complete and continuous, matching in-text citations
- Hanging indent applied uniformly
- Style matches the target journal (GB/T 7714 or the journal's own)

## 3. Report shape

Checklist first, results second:

```
## Formatting checklist
| # | Item | Current state | Matches template | Action |
|---|---|---|---|---|
| 1 | Header/footer | Page numbers typed | No | Convert to PAGE field |
...

## What changed
Item by item; explain anything deliberately left unchanged.
```

All six rows must appear. Reporting only the problems means the audit is incomplete.

## 4. With the auditor

If `dsh-paper-format` is installed:

```
/format-audit paper.docx
```

It reads the docx once and reports all six items: indent distribution (how many paragraphs at 2 characters, how many at 0), which captions are typed rather than SEQ fields, whether references have hanging indents. **Read-only.**

Without the plugin, a one-shot python-docx script is fine — but the same rule applies: read everything, then edit.

## 5. Division of labour

| | Covers |
|---|---|
| This skill | Format: indentation, captions, headers/footers, reference style |
| `paper-language` | Language: sentence patterns, claim verbs, banned expressions, AI tells |

Do not fix a formatting problem by rewriting sentences, and do not hide a language problem behind formatting. Two separate passes.
