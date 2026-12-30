# deusyu/translate-book

⭐ 2,657 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**用 AI agent 翻译整本书的技能与 CLI 工具包**

以 Agent Skill 和 CLI 两种形式提供的书籍翻译工具包：导入 EPUB、MOBI、PDF、DOCX、Markdown 等格式，由用户指定的 agent（Claude Code、Codex、Cursor、OpenClaw 或自带 agent）执行分块翻译。convert.py 拆分书籍、run_state.py 生成翻译计划、merge_and_build.py 校验并导出。输出双语对照 HTML 或导出为 EPUB/Word/PDF。按 chunk 保存进度可续翻，维护共享术语表以统一人名译名。依赖 Python 3.9+、Pandoc、Calibre；漫画翻译需 Pillow；模型费用由用户的 provider 收取。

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

- 双语 HTML 逐段对照原文与译文，可导出 EPUB/Word/PDF
- 分块翻译并保存进度，新运行可复用有效译文
- 共享术语表管理译名，修改条目可查看受影响 chunk
- 支持漫画/漫画 CBZ 翻译，气泡内对照显示译文

## 适用场景

- 把整本 EPUB 电子书翻译成另一种语言
- 逐段对照检查译本质量后再导出
- 跨章节统一人名和术语的译法
- 翻译日文漫画并保留气泡交互阅读

## 场景标签

 · 领域:翻译/文档处理工具

## 证据(README 行号)

> L14: `translate-book` is an open-source Agent Skill and CLI toolkit for translating entire books with AI.
> L27: Install the skill in Claude Code, Codex, Cursor, OpenClaw or another compatible agent. You can also use the CLI wit
> L45: Your agent must be able to run subagents in parallel. Install Python 3.9 or later, Pandoc and Calibre on macOS, Lin

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2483 --> 2672
    line [2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613, 2618, 2621, 2623, 2626, 2629, 2633, 2637, 2657]
```

2026-12-01 2,498 → 2026-12-30 2,657（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a3394e08f331` · [字段定义](../../DATASET.md)*
