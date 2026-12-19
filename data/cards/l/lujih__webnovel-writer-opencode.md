# lujih/webnovel-writer-opencode

⭐ 232 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**面向网文作者的 OpenCode 长篇连载 AI 写作系统**

基于 lingfengQAQ/webnovel-writer 重构的 OpenCode 插件系统，通过分层 RAG 上下文、故事合约引擎、SSOT 事件溯源与 Graph-RAG 实体图谱，应对长篇连载中的遗忘、幻觉与风格漂移问题，支持 200 万字量级创作。功能覆盖大纲规划、单章/批量写作、6 维度审查、章节修复、导出与番茄小说发布（Playwright 自动化），提供 v3.0 的一致性错误密度、叙事预报与门禁分层。运行需 Node.js ≥22、Python 3.10+ 与 OpenCode 2.x（V1 已不支持），Embedding 依赖外部 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 RAG 上下文 + SSOT 事件溯源 + 故事合约引擎维持长篇一致性
- Graph-RAG 实体图谱与 Code Checker 硬约束阻断幻觉
- 6 维度审查管线、CED 质量指标与叙事预报分支
- 12 个斜杠命令覆盖初始化到番茄小说发布的全流程

## 适用场景

- 连载百万字级网文时保持前文设定与伏笔一致
- 批量赶稿并自动审查章节的设定/时间线/角色一致性
- 写完后一键发布到番茄小说平台

## 场景标签

`AI 写作` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L63: **系统要求**：Node.js ≥ 22、Python 3.10+、**OpenCode 2.x**（本项目已放弃 V1 兼容，V1 请用 v3.1.x 及更早版本）。

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-19", "2026-11-25", "2026-11-28", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 225 --> 233
    line [226, 227, 228, 229, 230, 231, 232, 232]
```

2026-11-08 226 → 2026-12-19 232（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1cbf9d0de727` · [字段定义](../../DATASET.md)*
