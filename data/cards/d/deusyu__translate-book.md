# deusyu/translate-book

⭐ 2,637 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**用 AI agent 整本翻译书籍的技能与 CLI 工具包**

提供 Agent Skill 与 CLI 两种使用方式：安装到 Claude Code、Codex、Cursor、OpenClaw 等 agent 后即可发起翻译请求，也可用自带 CLI 把书拆成 chunk、跟踪进度并合并导出。支持 EPUB、MOBI、AZW3、PDF、DOCX、TXT、Markdown 输入，产出双语对照 HTML 或导出 EPUB/Word/PDF。内置术语表管理、按 chunk 断点续译、指定章节保留原文等机制；依赖 agent 能并行运行 subagent，且翻译费用由所用模型的 provider 收取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 EPUB/MOBI/AZW3/PDF/DOCX/TXT/Markdown 输入，导出双语 HTML、EPUB、Word、PDF
- 按 chunk 保存进度，可复用仍有效的译文断点续译
- 共享术语表跨章节统一译名，改动前可查看受影响的 chunk
- npx 一条命令安装为 agent 技能，另提供 convert.py/merge_and_build.py 等 CLI 工具

## 适用场景

- 用 Claude Code 或 Codex 把整本外文书翻译成中文并导出 EPUB
- 生成原译逐段对照的双语 HTML 便于校对
- 翻译长书时中断后从中断处继续
- 统一书名人名术语后批量重新翻译受影响章节

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: `translate-book` is an open-source Agent Skill and CLI toolkit for translating entire books with AI.
> L27: Install the skill in Claude Code, Codex, Cursor, OpenClaw or another compatible agent. You can also use the CLI wit
> L45: Your agent must be able to run subagents in parallel. Install Python 3.9 or later, Pandoc and Calibre on macOS, Lin

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2485 --> 2650
    line [2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613, 2618, 2621, 2623, 2626, 2629, 2633, 2637, 2637]
```

2026-11-30 2,498 → 2026-12-29 2,637（+139）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1adeea39fe39` · [字段定义](../../DATASET.md)*
