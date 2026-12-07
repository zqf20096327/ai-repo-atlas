# wso2/product-agent-builder

⭐ 42 · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/wso2/product-agent-builder) · 组织维护

**构建 AI agent 的开源 IDE：可视化设计、编码与 Copilot 辅助**

面向 agent 开发者的桌面 IDE，支持三种构建方式：可视化设计器（连接触发器、模型、记忆与工具）、Ballerina 代码编写，或通过 Copilot 描述需求自动生成，图与代码双向同步。内置离线评估、多 agent 系统、durable agent（暂停/恢复/故障恢复）、MCP server 生成与知识库工具，并可对接自托管 Agent Manager 部署。本仓库仅承载发布安装包与 issue 跟踪，源码位于其他仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化设计器与 Ballerina 代码双向同步
- durable agent：暂停恢复、等待外部事件、故障后不丢失进度
- 从 OpenAPI 规范生成 MCP server
- Copilot 可生成评估数据集并协助修复失败的评估

## 适用场景

- 通过可视化方式连接 WhatsApp/Slack 等触发器搭建 agent
- 构建需要人工介入和故障恢复的长流程 agent
- 为 agent 建立向量知识库并运行离线评估

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Choreo Agent Builder is an open source IDE for building AI agents in code, in a visual designer or with Copilot. Des
> L22: - **Agent Manager integration** – Connect to a self-hosted Agent Manager to use its LLM service providers and MCP p

## 星数曲线

```mermaid
xychart-beta
    title "wso2/product-agent-builder 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 1 --> 45
    line [4, 42, 42]
```

2026-11-07 4 → 2026-12-07 42（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8fc54b7b60e4` · [字段定义](../../DATASET.md)*
