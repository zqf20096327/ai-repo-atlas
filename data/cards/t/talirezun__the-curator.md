# talirezun/the-curator

⭐ 109 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/talirezun/the-curator) · 个人维护

**把阅读资料编译成自持 wiki，供个人、团队与 AI 代理共享**

本地优先的桌面应用，读取 PDF/Markdown/文本等来源，由 AI 编译为相互链接的 markdown wiki 页面（摘要、人物、工具、概念页），存储在用户自己的 GitHub 仓库，可在 Obsidian 中阅读。提供三种形态：个人知识库、团队共享 brain、面向 agent 的项目上下文与交接（handoff），支持 Ask 问答（带引用）、3D 关系地图、Health 链接检查，以及通过 MCP 服务器供 agent 读取。按连接的 AI provider 计费，应用本身免费开源；13 个共享 brain 后端文件为 source-available 许可。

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

- 来源编译为约 18–20 个相互链接的实体/概念页，而非检索
- Ask 问答引用来源页面，并在 3D 地图上高亮所读页面
- agent 跨会话、跨模型、跨机器通过 handoff 与 Tasks 续接工作
- 数据为自有 GitHub 仓库中的纯 markdown，可用 Obsidian 阅读

## 适用场景

- 把长期阅读的论文与文档沉淀为可积累的个人知识库
- 研究小组共建共享 wiki 并按域选择性同步
- 让多个 coding agent 在同一项目上通过 handoff 接力工作
- 通过 Claude/ChatGPT 在手机上只读访问自己的 wiki

## 场景标签

`知识库管理` `Agent 记忆` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L19: A second brain that compiles what you read into a wiki that compounds, shares it with your team, and gives every AI
> L36:     S["What you read<br/>PDF · Markdown · text"] -->|"an AI compiles it"| YB
> L53: - **Add a source and watch the wiki grow.** An AI reads it once and writes a summary plus entity and concept pages,

## 星数曲线

```mermaid
xychart-beta
    title "talirezun/the-curator 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-19", "2026-12-24"]
    y-axis "stars" 104 --> 110
    line [105, 107, 108, 109, 109]
```

2026-11-25 105 → 2026-12-24 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3de9cc15d72f` · [字段定义](../../DATASET.md)*
