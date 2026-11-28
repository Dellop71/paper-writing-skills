# 论文写作 skills

[English](README.md) · [中文](README.zh.md) · [Español](README.es.md)

两个实证论文的写作框架，按 agent skill 格式打包（`SKILL.md` + `manifest.yaml`）。每个 skill 提供英文版（`SKILL.md`）与中文版（`SKILL.zh.md`）：`SKILL.md` 是默认入口，任何读取该文件的 agent 都能直接用；也可以脱离工具，当写作规范阅读。

| skill | 解决什么 | 来源 |
|---|---|---|
| [`discussion-writing`](discussion-writing/SKILL.zh.md) | 讨论章怎么写：核心发现重申 → 与文献对话（支持 / 冲突）→ 理论贡献 → 实践启示 → 局限与未来 | 按"结果与文献系统性对话"的框架整理，补了证据台账与引用规范 |
| [`introduction-writing`](introduction-writing/SKILL.zh.md) | 引言怎么写：六段论（背景 / 文献述评 / 目标内容特点 / 发现 / 价值 / 安排）+ 5 个检查要点 + 6 种常见病 | 《实证论文写作八讲》第三讲《如何写引言》（12 页扫描件，逐页转录整理） |

## 两个 skill 共用的三条底线

1. 只用作者提供的结果与文献，不引入外部内容。
2. 每个判断都要能指回本文图表或指定文献；指不回去就标 `[verify]`。
3. 不替作者升级主张：相关不写成因果，单点不写成普适。

## 为什么讨论 skill 先要求建台账

讨论章写崩，通常只有一个原因：拿没细读过的文献来对话，缺的地方用"有研究表明"填。所以这个 skill 要求在动笔前先产出证据表——结果 → 文献 → 关系 → 一句话解释。`关系` 一栏只允许四个值：**支持 / 冲突 / 补充 / 无对照**。无对照的结果只作描述，不硬拉文献凑对话。

冲突段风险最高，因此被写成了固定动作：先如实陈述差异，再从四类允许的解释里给 2–3 个候选（样本、测量、识别策略、边界条件），最后必须指明哪个更可能——或者明说数据无法区分。

## 为什么引言 skill 用六段论

原讲义的核心判断是：引言是议论文，不是介绍。六段各有独立功能，其中两处接缝必须咬合——背景段末句与述评段首句、述评段末句与目标段首句。这个 skill 把两处接缝显式化，可以逐条检查。

## 安装到 DSH（可选）

```bash
cp -r discussion-writing introduction-writing ~/.dsh/skills/
```

不装也能用：直接把 `SKILL.md` 交给模型当规范，或自己照着检查清单改稿。

## 用法

- 写讨论：`用 discussion-writing 这个 skill，帮我写第 4 章讨论`（附结果表格 + 文献）
- 写引言：`按 introduction-writing 的六段论，帮我改引言`
- 自查：把现有章节贴进去，让它逐条对检查清单

## 想默认加载中文版？

`SKILL.md` 是默认入口，所以 agent 默认读到的是英文版。希望它直接读中文版，在 skill 目录里换个文件名就行：

```bash
cd ~/.dsh/skills/discussion-writing
mv SKILL.md SKILL.en.md      # 先把英文版改名留档
mv SKILL.zh.md SKILL.md      # 中文版接管默认入口
```

**顺序不能反**：先 `mv SKILL.zh.md SKILL.md` 会直接覆盖英文版，英文版就没了。想彻底删掉英文版，用 `rm SKILL.md && mv SKILL.zh.md SKILL.md`。

`manifest.yaml` 不用改——它只声明 name 和 description，不绑定文件名。两个 skill 目录（`discussion-writing`、`introduction-writing`）各执行一次。

## 许可

MIT
