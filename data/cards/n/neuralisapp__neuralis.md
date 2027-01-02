# neuralisapp/neuralis

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/neuralisapp/neuralis) · [官网](https://neuralisapp.com) · 组织维护

**自托管的多人与多 Agent 协作 AI 工作平台**

Neuralis 是一个自托管的多人、多 Agent 平台：人与 Agent 在共享项目中协作，Agent 在项目内持有席位并受相同角色权限约束。工作区包含 Chat、Calendar、Terminal、Files、Admin、Machine 等应用；Agent core 提供持久会话、技能、委派、审批与定时工作流，Brain core 提供统一 URI 文件系统与无需嵌入模型的索引检索，Machine core 提供容器化 Linux 虚拟桌面。平台双向支持 MCP，所有能力以统一的包协议交付；访问控制采用六层默认拒绝模型与按路径的读写执行策略。支持 Docker、npm、源码与桌面应用多种安装方式，许可为 FSL-1.1-ALv2（source-available），包契约采用 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人与 Agent 在同一项目内共享角色与权限体系
- 双向 MCP：既是 MCP server 供 Claude Desktop/Cursor 等客户端接入，Agent 也可外连 MCP server
- 统一包协议加载技能，兼容 agentskills.io SKILL.md 布局，可直接读取 .claude/.cursor/.github 目录
- 六层 deny-by-default 安全模型与按路径的读写执行策略

## 适用场景

- 团队在自有基础设施上搭建多人协作的 Agent 工作区
- 通过定时工作流让 Agent 按计划或 webhook 执行任务
- 用统一的权限与审计体系管理 Agent 对文件、工具与凭证的访问

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Neuralis — the self-hosted AI operating system for your team and agents.**
> L5: Build a campaign dashboard with an agent, then use it together in a shared project. Neuralis is a self-hosted, multi
> L87: - **Agent core** runs agents across multiple model providers, with durable conversations, skills, delegation, appro

## 星数曲线

```mermaid
xychart-beta
    title "neuralisapp/neuralis 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-31 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `630ea9bba7ea` · [字段定义](../../DATASET.md)*
