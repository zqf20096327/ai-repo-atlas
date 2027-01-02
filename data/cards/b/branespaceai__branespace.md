# branespaceai/branespace

⭐ 73 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/branespaceai/branespace) · [官网](https://branespace.ai) · 组织维护

**本地运行的模块化 AI 工作空间：应用与 agent 插件协同**

开源的个人 AI 工作空间，以小型内核加插件架构运行在用户电脑上，通过浏览器访问。内核负责权限、审批、身份与历史，agent 引擎、记忆、上下文压缩、任务路由、模型与工具均为可替换插件；应用（CRM/ERP/3D 工作室/视频编辑器）同样是插件，可与 agent 共享上下文。通过 MCP 集成外部服务，通过 Slack/邮件等通道触达 agent。版本 0.1 面向个人本地运行，团队场景通过 connections API 共享记录。限制：多数服务类插件未经线上账户验证，集成功能需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模块化到 agent 层：引擎/记忆/上下文压缩/任务路由/模型/工具全部可替换插件
- 每个工具调用经内核权限与审批系统，记录可检查且失败不自动重试
- 模型插件覆盖本地（Ollama、llama.cpp、LM Studio、vLLM）与云端 17+ 提供商
- 支持 MCP 集成外部服务，Markdown 即可编写最小技能插件

## 适用场景

- 在自有基础设施上让 agent 操作企业内已有的 CRM/ERP 等系统
- 逐流程引入 AI，使用现有权限与审批体系
- 通过 Slack/邮件/Telegram 等通道远程使用个人 agent
- 替换模型或引擎组件，保留对话与文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L109: Branespace itself is a small kernel with a browser interface. It has no agent loop of its own: an engine plugin pl
> L12:  Modular down to the agent harness. The agent's engine, memory, context compaction, task router, models and tools a
> L123: |**Agent stack**|Agentic Engine, context compaction, memory, task router, scheduler, web search, commands on your 

## 星数曲线

```mermaid
xychart-beta
    title "branespaceai/branespace 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 79
    line [12, 45, 47, 70, 71, 72, 73, 73]
```

2026-12-21 12 → 2027-01-02 73（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b5cd5c25a93f` · [字段定义](../../DATASET.md)*
