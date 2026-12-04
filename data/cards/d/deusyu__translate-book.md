# deusyu/translate-book

⭐ 2,524 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**整本书并行翻译的 Agent Skill：PDF/DOCX/EPUB 译成任意语言**

一个可安装到 Claude Code、Codex、Cursor、OpenClaw 等 Agent Skills 兼容 agent 的技能，将整本书按约 6000 字符分块，由 8 个并行子 agent 翻译，经 manifest SHA-256 校验后合并，输出 HTML/DOCX/EPUB/PDF 与 Markdown。支持块级断点续译、邻近块上下文消解指代、术语表敏感的重译。依赖 Calibre 与 Pandoc 做格式转换，仅支持 macOS/Linux（Windows 需 WSL）。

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

- 8 个并行子 agent 翻译，每个块独立上下文窗口
- 块级断点续译与 run_state.json 重译追踪
- SHA-256 manifest 校验防止陈旧/损坏输出合并
- 多格式输出：HTML（浮动目录）、DOCX、EPUB、PDF

## 适用场景

- 把整本 PDF/EPUB 书籍翻译成中文或其他语言
- 翻译中断后从断点续译，只重译个别块
- 为公式/表格较多的 PDF 先做布局感知预提取再翻译

## 场景标签

`AI 写作` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L20: Each chunk gets its own independent subagent with a fresh context window. This prevents context accumulation and ou

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2450 --> 2530
    line [2456, 2461, 2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524]
```

2026-11-23 2,456 → 2026-12-04 2,524（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5d3d09209992` · [字段定义](../../DATASET.md)*
