# noahnan-max/reading-pipeline

⭐ 11 · MIT · 推送 2026-05-14 · [GitHub](https://github.com/noahnan-max/reading-pipeline) · 个人维护 · 中文 README

**供 AI agent 使用的五层书籍蒸馏技能：把书沉淀为可复用知识库**

一个以 SKILL.md 形式分发的读书蒸馏技能，教 AI agent 按五层流水线处理书籍：L0 提取原文与章节大纲，L1 按研究问题过滤章节，后续层产出阅读笔记与跨书综合页。每层带质量门禁，不达标的输出（空综合、抽象赞誉、缺引用）会被拒绝。通过 5 标签合并协议（SUPPORTS/REFINES/CONTRADICTS 等）让第 N 本书强化此前积累。通过 symlink 接入 Codex/Hermes/Claude Code，输出纯 Markdown+YAML，兼容 Obsidian 等笔记工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层流水线，每层有显式质量门禁，agent 拒绝交付不合规输出
- 求同存异：多源概念页必须含 Divergence 表，禁止抹平冲突
- 5 标签合并协议使新书与既有知识库增量整合
- 通过 symlink 可接入 Codex / Hermes / Claude Code 等运行时

## 适用场景

- 把下载的 PDF/EPUB 蒸馏进个人知识库
- 围绕研究问题构建某主题的跨书综合笔记
- 在 Obsidian/Logseq 等 PKM 工具中维护可持续累积的读书体系

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4: > A 5-layer book-distillation skill for AI agents (Codex / Hermes / Claude Code / generic). MIT licensed.
> L14: This skill teaches your AI agent a disciplined pipeline so that every book ingested **compounds with every prior bo
> L59: The agent reads `SKILL.md`, consults `references/`, and walks the pipeline. Each step's output goes to your vault p

## 星数曲线

```mermaid
xychart-beta
    title "noahnan-max/reading-pipeline 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-17", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-05 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f371dc5effd9` · [字段定义](../../DATASET.md)*
