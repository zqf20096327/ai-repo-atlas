# MiladNalbandi/keel-v2

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MiladNalbandi/keel-v2) · 个人维护

**为编码 agent 提供项目知识共享上下文的 MCP 服务与仪表盘**

keel 以 MCP 服务器的形式向编码 agent（Claude Code、Codex、Cursor 等 MCP 客户端）提供项目知识：架构与领域说明、代码与提交风格、规则约束、Wiki 规格文档、代码依赖图谱，并让多个 agent 共享同一份上下文。同时内置 spec、test、code、review 等工作流（关键步骤需用户批准）、PR 代码审查辅助、token/成本预算面板、插件体系。安装主路径需 Docker，另提供 Linux/macOS 桌面版预览；终端应用与 Android 应用已标记为 parked。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 为 agent 提供项目知识、规则、Wiki 与代码图谱等共享上下文
- 内置 quick/implement/fix/ship 等 13 种工作流，关键步骤由用户批准
- 支持 Claude、Codex、GitHub Copilot、Vertex AI 或本地模型（Ollama、LM Studio、vLLM）
- 插件化核心架构，含代码审查（逐条核查评审意见是否成立）

## 适用场景

- 让编码 agent 了解本项目的架构、规范与提交风格后再动手
- 多个 agent 在同一项目上共享上下文、减少重复工作
- 在仪表盘或手机上批准工作流的关键步骤并查看 token 花费
- 对 pull request 的评审意见逐条核验并起草回复

## 场景标签

`代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Your agent connects to keel over MCP and gets what it needs to know about your project. keel does not control or ma
> L50: **keel connects, it does not take over.** Your agent stays yours: Claude Code, Codex, OpenCode, Cursor or any MCP
> L82: **3. Log in:** **Connections › Set up login**, then pick Claude, Codex, GitHub Copilot, Vertex AI or a local model

## 星数曲线

```mermaid
xychart-beta
    title "MiladNalbandi/keel-v2 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e944889ebe01` · [字段定义](../../DATASET.md)*
