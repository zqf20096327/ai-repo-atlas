# talirezun/the-curator

⭐ 109 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**把文档编译成可持续积累的 Markdown 知识库，供个人、团队与 AI agent 共用**

The Curator 是一个本地优先的知识管理应用：用户投入 PDF/Markdown/文本源，由 AI 编译成互链的 Markdown wiki，文件存储在用户自己的 GitHub 仓库，可用 Obsidian 阅读。分三层场景：个人知识库（Ask 问答带出处引用、3D 地图展示引用页面、Key Facts 保留数字）、团队共享脑（成员按域选择性同步到团队 GitHub 仓库）、agent 上下文（通过 MCP 服务器与 agent harness 连接，agent 以 handoff 文档跨会话/跨机器续接工作）。需接入 AI 供应商密钥；文档承认 agent 保存行为无强制保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源文档由 AI 编译为互链 wiki（每源约 18-20 页），纯 Markdown 存储
- Ask 问答带出处引用，3D Map 展示回答读取的页面
- 通过 MCP 服务器连接 agent harness，跨会话/模型/机器传递 handoff
- 团队共享脑运行在团队自有的 GitHub 仓库

## 适用场景

- 把读过的论文和文档积累成个人互链知识库
- 研究组/小团队共同维护一个共享 wiki
- 让多个 coding agent 通过 handoff 在项目上接力工作

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: A second brain that compiles what you read into a wiki that compounds, shares it with your team, and gives every AI
> L31: switch tool, model or computer. The Curator's answer is structural: **compiled knowledge, not retrieval**, kept as
> L47: |**Agents' brain** *(the newest)*|Anyone who builds with AI agents|Per **project**: your brief, its foundations (ar

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-19", "2026-12-22"]
    y-axis "stars" 104 --> 110
    line [105, 107, 108, 109, 109]
```

2026-11-23 105 → 2026-12-22 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c2169980e8f5` · [字段定义](../../DATASET.md)*
