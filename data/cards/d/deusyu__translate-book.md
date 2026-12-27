# deusyu/translate-book

⭐ 2,633 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**用 AI agent 整本翻译书籍的技能与 CLI 工具集**

translate-book 以 Agent Skill 和 CLI 两种形式提供整本书的 AI 翻译流程：导入 EPUB、MOBI、AZW3、PDF、DOCX、TXT、Markdown 等格式，用 convert.py 切分文本块，agent 逐块翻译并保存元数据与术语表，最后用 merge_and_build.py 校验并导出为 EPUB、Word 或 PDF。支持逐段对照的双语 HTML 输出、按块保存进度以便断点续译、共享术语表跨章节统一人名术语，并可指定版权页等章节保留原文。要求 agent 支持并行子代理，需自装 Python 3.9+、Pandoc 与 Calibre；翻译费用由所用模型提供商收取。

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

- 导入 EPUB/MOBI/AZW3/PDF/DOCX/TXT/Markdown 等格式
- 逐段对照的双语 HTML 与 EPUB/Word/PDF 导出
- 按块保存进度，可复用有效翻译断点续译
- 共享术语表统一人名术语并定位受影响文本块

## 适用场景

- 把英文原版书整本翻译成中文并生成双语对照页面
- 长书翻译中断后从上次进度继续
- 统一多章节中的人名与术语翻译
- 翻译时保留版权页和索引为原文

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L14: `translate-book` is an open-source Agent Skill and CLI toolkit for translating entire books with AI.
> L27: Install the skill in Claude Code, Codex, Cursor, OpenClaw or another compatible agent. You can also use the CLI wit
> L44: Your agent must be able to run subagents in parallel. Install Python 3.9 or later, Pandoc and Calibre on macOS, Lin

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2472 --> 2647
    line [2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613, 2618, 2621, 2623, 2626, 2629, 2633]
```

2026-11-28 2,487 → 2026-12-27 2,633（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `274229bcd6dc` · [字段定义](../../DATASET.md)*
