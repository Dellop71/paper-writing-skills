# 论文写作 skills

两个写作框架，按 DSH skill 格式写（`SKILL.md` + `manifest.yaml`），可以脱离 DSH 直接当文档读，也可以随时拷进 `$DSH_HOME/skills/` 使用。

| skill | 解决什么 | 来源 |
|---|---|---|
| [`discussion-writing`](discussion-writing/SKILL.md) | 讨论章怎么写：核心发现重申 → 与文献对话（支持/冲突）→ 理论贡献 → 实践启示 → 局限与未来 | 按"结果与文献系统性对话"的框架整理，补了证据台账与引用规范 |
| [`introduction-writing`](introduction-writing/SKILL.md) | 引言怎么写：六段论（背景/述评/目标内容特点/发现/价值/安排）+ 5 个检查要点 + 6 种常见病 | 《实证论文写作八讲》第三讲《如何写引言》，12 页扫描件逐页整理 |

## 两个 skill 共用的三条底线

1. 只用作者提供的结果与文献，不引入外部内容。
2. 每个判断都要能指回本文图表或指定文献；指不回去就标 `[待核]`。
3. 不替作者升级主张：相关不写成因果，单点不写成普适。

## 安装到 DSH（可选）

```bash
cp -r discussion-writing introduction-writing ~/.dsh/skills/
```

不装也能用：直接把 `SKILL.md` 当写作规范交给模型，或自己照着检查清单改稿。

## 用法

- 写讨论：`用 discussion-writing 这个 skill，帮我写第 4 章讨论`（附结果表格 + 文献）
- 写引言：`按 introduction-writing 的六段论，帮我改引言`
- 自查：把现有章节贴进去，让它逐条对检查清单
