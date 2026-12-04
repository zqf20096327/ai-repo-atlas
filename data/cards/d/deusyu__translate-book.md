# deusyu/translate-book

⭐ 2,524 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/deusyu/translate-book) · [官网](https://translate.dyu.sh/en/) · 个人维护 · 中文 README

**供 Claude Code 等 Agent 使用的整书并行翻译技能**

以 Agent Skill 形式分发的整书翻译流水线：将 PDF/DOCX/EPUB/Markdown 输入经 Calibre 转为 Markdown 并切块（约 6000 字符/块），由 8 个并行子代理分别翻译，配合 SHA-256 清单校验、run_state.json 断点续译、相邻块上下文指代消解，最终合并输出 HTML/DOCX/EPUB/PDF 多格式。需 macOS/Linux（Windows 走 WSL）、Calibre、Pandoc 与支持子代理的 Agent 运行时。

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

- 8 个并行子代理分块翻译，各持独立上下文窗口
- manifest.json 哈希校验与块级断点续译、选择性重译
- 输出 HTML（浮动目录）、DOCX、EPUB、PDF 多格式
- 路径与书名经文件传递的 shell 安全设计

## 适用场景

- 把整本外文书翻译成中文并生成 EPUB 阅读文件
- 批量翻译 DOCX/PDF 文档并输出 Word/PDF 版本
- 中断后续译已翻译到一半的书

## 场景标签

 · 领域:翻译/文档处理工具

## 证据(README 行号)

> L5: An Agent Skill for Claude Code, Codex, Cursor, OpenClaw and other Agent Skills–compatible agents that translates ent
> L7:  translate-book — a whole book, translated in parallel: split into chunks, translated by 8 parallel sub-agents, veri
> L125: The skill handles the full pipeline automatically — convert, chunk, translate in parallel, validate, merge, and bu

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8a079fb4e089` · [字段定义](../../DATASET.md)*
