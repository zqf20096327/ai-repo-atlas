# deusyu/translate-book

⭐ 2,621 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**为 Claude Code 等 Agent 提供整本书并行翻译的技能**

一个面向 Agent Skills 兼容代理（Claude Code、Codex、Cursor、OpenClaw 等）的翻译技能：将 PDF/DOCX/EPUB/Markdown 整本书切块后由 8 个并行子代理翻译，通过 run_state.json 支持断点续翻与选择性重译，用 SHA-256 清单校验防止合并过期或损坏输出，最终构建 HTML、DOCX、EPUB、PDF 多格式结果，可生成双语对照页。依赖 Calibre 与 Pandoc 做格式转换，仅支持 macOS/Linux（Windows 需 WSL）。提供 npx、git clone 与插件市场三种安装方式。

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

- 8 个并行子代理分块翻译，各自独立上下文窗口
- chunk 级断点续翻与术语敏感的选择性重译
- SHA-256 manifest 校验，多格式输出（HTML/DOCX/EPUB/PDF）与双语对照页
- 可选保留封面、版权页、目录等章节为原语言

## 适用场景

- 把整本 PDF 或 EPUB 电子书翻译成中文等目标语言
- 生成原文与译文对照的双语版本用于阅读
- 只翻译书籍正文，保留封面与版权页为原文

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L24: - **Parallel subagents** — 8 concurrent translators per batch, each with isolated context

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2440 --> 2637
    line [2456, 2461, 2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613, 2618, 2621]
```

2026-11-24 2,456 → 2026-12-23 2,621（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6428d87e45bd` · [字段定义](../../DATASET.md)*
