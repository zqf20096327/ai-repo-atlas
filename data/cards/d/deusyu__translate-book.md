# deusyu/translate-book

⭐ 3,083 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**用 AI agent 整本翻译书籍的 Skill 与 CLI 工具包**

以 Agent Skill 和 CLI 两种形态提供整本书翻译流程：导入 EPUB/MOBI/AZW3/PDF/DOCX/TXT/Markdown 等格式，按段落切块分发给 agent 翻译，输出逐段对照的双语 HTML，或导出为 EPUB/Word/PDF。关键机制包括按 chunk 保存进度以续译、共享术语表跨章统一译名、每批次更新元数据，CLI 提供 convert.py 切书、run_state.py 规划、merge_and_build.py 校验导出。要求 agent 支持并行子代理，需安装 Python 3.9+、Pandoc 与 Calibre，翻译费用由所用模型服务商收取。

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

- 支持 EPUB/MOBI/AZW3/PDF/DOCX/TXT/Markdown 输入与双语 HTML 对照
- 按 chunk 保存进度，可复用有效译文续译
- 共享术语表机制，改动译名可查看受影响 chunk
- 支持漫画/单行本翻译（Pillow + 可读图子代理，CBZ 输入）

## 适用场景

- 把整本 EPUB 电子书翻译成另一语言并逐段校对
- 统一全书人名与术语的译法
- 翻译日文漫画气泡并保留原文对照

## 场景标签

 · 领域:翻译/文档处理工具

## 证据(README 行号)

> L14: `translate-book` is an open-source Agent Skill and CLI toolkit for translating entire books with AI.
> L27: Install the skill in Claude Code, Codex, Cursor, OpenClaw or another compatible agent. You can also use the CLI wit
> L49: Your agent must be able to run subagents in parallel. Install Python 3.9 or later, Pandoc and Calibre on macOS, Lin

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2459 --> 3139
    line [2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613, 2618, 2621, 2623, 2626, 2629, 2633, 2637, 2657, 2931, 3083]
```

2026-12-03 2,515 → 2027-01-01 3,083（+568）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7fcfd63b22af` · [字段定义](../../DATASET.md)*
