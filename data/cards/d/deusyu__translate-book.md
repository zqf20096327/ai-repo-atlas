# deusyu/translate-book

⭐ 2,552 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**供各 Agent 运行时装载的整本书并行翻译技能**

一个 Agent Skill：由支持 Agent Skills 的代理（Claude Code、Codex、Cursor、OpenClaw 等）装载后，将 PDF/DOCX/EPUB 整本书拆块，由 8 个并行子代理分别翻译，再经 SHA-256 清单校验、断点续翻与合并，输出 HTML/DOCX/EPUB/PDF 及可选双语对照页。转换依赖 Calibre 与 Pandoc，仅支持 macOS/Linux（Windows 需 WSL），要求代理能从技能启动子代理，否则直接停止。灵感来自 claude_translater，但重构为独立项目。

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

- 8 个并行子代理翻译分块，各自独立上下文窗口
- run_state.json 支持块级断点续翻与选择性重翻
- SHA-256 清单校验防止过期或损坏输出被合并
- 多格式输出：HTML/DOCX/EPUB/PDF 及可选双语对照页

## 适用场景

- 把整本 PDF/EPUB 电子书翻译成任意语言
- 生成段落对照的双语版本阅读材料
- 长书翻译中断后从已完成分块处继续

## 场景标签

`AI 写作` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L24: - **Parallel subagents** — 8 concurrent translators per batch, each with isolated context

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2447 --> 2561
    line [2456, 2461, 2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552]
```

2026-11-23 2,456 → 2026-12-10 2,552（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `448077030197` · [字段定义](../../DATASET.md)*
