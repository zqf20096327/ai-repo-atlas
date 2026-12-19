# deusyu/translate-book

⭐ 2,598 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**面向 Agent Skills 兼容代理的整本书并行翻译技能**

以 Agent Skill 形式发布的整本书翻译流水线：读取 PDF/DOCX/EPUB/Markdown 输入，经 Calibre 转换、分块后由 8 个并行子代理各以独立上下文翻译，再经 SHA-256 清单校验、合并并生成 HTML/DOCX/EPUB/PDF 及可选双语对照页。支持断点续译与词表敏感的按块重译，相邻块提供只读上下文用于代词与实体解析。需要 macOS/Linux（Windows 走 WSL）、Calibre、Pandoc 与支持子代理的 Agent 运行时；Claude Code、Codex、Cursor 标记为已验证。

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

- 8 个并行子代理分块翻译，每块独立上下文避免截断
- chunk 级断点续译与 run_state.json 状态跟踪
- SHA-256 清单校验防止过期或损坏输出被合并
- 输出 HTML/DOCX/EPUB/PDF 及可选逐段双语对照页

## 适用场景

- 把整本 PDF/EPUB 书籍翻译成中文或其他语言
- 为长文档生成逐段双语对照版本
- 在 Claude Code/Codex/Cursor 中以斜杠命令触发整书翻译流水线

## 场景标签

 · 领域:翻译/文档处理工具

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L126: The skill handles the full pipeline automatically — convert, chunk, translate in parallel, validate, merge, and bu

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2442 --> 2612
    line [2456, 2461, 2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2536, 2552, 2558, 2569, 2573, 2574, 2581, 2584, 2592, 2598]
```

2026-11-23 2,456 → 2026-12-19 2,598（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `a2633b6b3ef2` · [字段定义](../../DATASET.md)*
