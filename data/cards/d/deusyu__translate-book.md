# deusyu/translate-book

⭐ 2,537 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**整本书翻译 Agent Skill：分块并行子 agent 翻译 PDF/DOCX/EPUB**

以 Agent Skill 形式运行的整本书翻译流水线：将 PDF/DOCX/EPUB/Markdown 输入经 Calibre 转换、切分为约 6000 字符的块，由 8 个并行子 agent 在独立上下文中翻译，配合 SHA-256 manifest 校验、chunk 级断点续跑与邻近块上下文消解，最后合并输出 HTML/DOCX/EPUB/PDF 多格式。安装方式为 npx skills add、git clone 或插件市场。面向使用 Claude Code、Codex、Cursor、OpenClaw 等 Agent Skills 兼容 agent 的用户。仅支持 macOS/Linux（Windows 需 WSL），依赖 Calibre 与 Pandoc。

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

- 8 个并行子 agent 独立上下文翻译，避免单会话上下文累积
- SHA-256 manifest 校验与 chunk 级断点续跑、选择性重译
- 输出 HTML（浮动目录）/DOCX/EPUB/PDF 多格式
- 兼容 Cursor、Codex 等多 agent，并提供 Verified 最小验证测试

## 适用场景

- 把整本 PDF/EPUB 书籍翻译成任意语言
- 需要断点续跑与完整性校验的长文档翻译
- 在 Claude Code/Codex/Cursor 中以技能形式扩展整本书翻译能力

## 场景标签

 · 领域:翻译/文档处理工具

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L24: - **Parallel subagents** — 8 concurrent translators per batch, each with isolated context

## 星数曲线

```mermaid
xychart-beta
    title "deusyu/translate-book 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2448 --> 2545
    line [2456, 2461, 2473, 2474, 2487, 2486, 2498, 2505, 2515, 2524, 2529, 2532, 2537, 2537]
```

2026-11-23 2,456 → 2026-12-08 2,537（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `57babdfe8716` · [字段定义](../../DATASET.md)*
