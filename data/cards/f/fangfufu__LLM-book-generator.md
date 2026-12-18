# fangfufu/LLM-book-generator

⭐ 44 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/fangfufu/LLM-book-generator) · 个人维护

**用多 Agent 流水线从主题自动生成整本书的工具**

围绕统一领域无关流水线构建的 agentic 图书生成器：由 Architect、Editorial Director、Writer/Reviser、Critic、Publishing Planner 组成的自适应 Agent 团队，从 main_topic 与 book_instructions 动态推导分类、文风、章节结构与版权姿态。支持小说、学术专著、含 LaTeX 公式与表格的教科书等。通过 MCP 上的 Basic Memory 维护跨书共享宇宙的知识图谱，含 Temporal Firewall 与三层实体去重。支持崩溃后按章节/分节边界恢复，并可零 LLM 重新组装文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一流水线支持小说、专著、教科书、传记等体裁
- 基于 Basic Memory (MCP) 的持久知识图谱与跨书共享宇宙
- Critic 与 LaTeX 自修复循环，含确定性渲染检查
- 崩溃恢复检查点与零 LLM 文档重组（--assemble-only）

## 适用场景

- 从主题指令自动生成完整初稿书籍
- 创作有续集/前传的共享宇宙系列作品
- 生成含 LaTeX 公式与表格、可直接印刷排版的教学材料

## 场景标签

`AI 写作` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: An agentic book generator built around a unified, domain-agnostic pipeline.
> L12: - **Unified Agentic Pipeline**: Single pipeline supporting novels, scholarly

## 星数曲线

```mermaid
xychart-beta
    title "fangfufu/LLM-book-generator 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-19 44 → 2026-12-18 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ae79d3f84154` · [字段定义](../../DATASET.md)*
