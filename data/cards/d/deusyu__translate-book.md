# deusyu/translate-book

⭐ 2,613 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**供 Agent Skills 兼容代理使用的整本书并行翻译技能**

一个面向 Claude Code、Codex、Cursor、OpenClaw 等 Agent Skills 兼容代理的翻译技能：将 PDF/DOCX/EPUB 图书分块后由 8 个并行子代理翻译，每个子代理使用独立上下文窗口，配合 SHA-256 manifest 校验、chunk 级断点续跑与相邻上下文引用，最后合并并输出 HTML、DOCX、EPUB、PDF 及可选双语对照页。运行依赖 macOS/Linux、Calibre、Pandoc 与 Python 3.9+，通过 npx、git clone 或插件市场安装。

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

- 8 个并行子代理分块翻译，各自隔离上下文窗口
- SHA-256 manifest 校验与 chunk 级断点续跑（run_state.json）
- 多格式输出：HTML/DOCX/EPUB/PDF，可选双语对照页
- 命令仅含固定文本，书名等外部内容经文件传递以防注入

## 适用场景

- 把整本 PDF 或 EPUB 书籍翻译成中文等其他语言
- 为翻译结果生成带目录的网页版和双语对照版
- 在多个 Agent Skills 兼容代理之间复用同一套翻译流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L37: - **macOS or Linux** — native Windows is not supported, and the scripts stop as soon as they start there. On Window

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2441 --> 2628
    line [2456, 2461, 2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598, 2603, 2613]
```

2026-11-23 2,456 → 2026-12-21 2,613（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4bf7135ada63` · [字段定义](../../DATASET.md)*
