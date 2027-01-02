# stigmer/stigmer

⭐ 164 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/stigmer/stigmer) · [官网](https://stigmer.ai) · 组织维护

**给产品内 AI agent 提供自托管后端：每客户独立沙箱环境**

以后端服务形式嵌入用户产品：应用调用 Stigmer，Stigmer 在用户自己的模型密钥上运行 agent，每个客户获得独立的沙箱计算机环境，支持多小时的作业执行、行动前审批与客户数据隔离。核心概念包括 YAML 定义的 Agent、Environment、Session、密钥保管库等；通过 CLI、API、React/Ink SDK UI 组件接入，支持 Claude Code/Cursor/Codex 插件与内置 MCP server。提供开源版（Apache 2.0）、按年授权的 Enterprise 版与托管 Cloud 版三种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个客户独立沙箱环境，数据相互隔离
- YAML 定义 agent 作业，CLI stigmer up/apply/run 运行
- Go/TypeScript/Python/Java/React/Ink 六种 SDK 与可嵌入聊天组件
- 自带 MCP server，兼容 Claude Code、Cursor、Codex 插件体系

## 适用场景

- 在我的 SaaS 产品中为每个客户提供自动化 agent 功能
- 自托管 agent 基础设施并保持客户数据隔离
- 在应用 UI 中嵌入 agent 会话与审批界面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source backend for the agents in your product.** It runs behind
> L62: Your app calls Stigmer, and Stigmer runs the agent on your model provider. Each
> L142: Stigmer runs no model of its own: every edition runs your agents on your own provider key. Stigmer Enterprise is l

## 星数曲线

```mermaid
xychart-beta
    title "stigmer/stigmer 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 173
    line [46, 59, 60, 64, 110, 115, 116, 130, 132, 133, 134, 142, 147, 150, 151, 154, 155, 157, 158, 161, 162, 161, 161]
```

2026-12-04 46 → 2027-01-02 161（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `40d68e92993c` · [字段定义](../../DATASET.md)*
