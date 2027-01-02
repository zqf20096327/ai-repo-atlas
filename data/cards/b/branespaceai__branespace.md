# branespaceai/branespace

⭐ 73 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/branespaceai/branespace) · [官网](https://branespace.ai) · 组织维护

**本地运行的开源 AI 工作空间：应用插件与 agent 协作**

在个人电脑上运行、浏览器中打开的开源工作空间，内核以插件方式接入 agent 引擎、记忆、上下文压缩、任务路由、模型与工具；应用（CRM、ERP、3D、视频编辑）同为插件，可与 agent 共享上下文。工具调用经内核权限与审批系统并留有可查历史，数据默认存 SQLite，可换 PostgreSQL/MySQL 等。企业场景经 MCP 接入既有系统，0.1 版以单人本机运行为主，集成与自定义代码插件暂需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模块化到 agent harness：引擎、记忆、压缩、路由、模型、工具均为可替换插件
- 内核统一处理权限、审批、身份与历史，每次工具调用可审计
- 经 MCP 接入 Cloudflare、Jira、Stripe 等外部服务
- 支持 Ollama/llama.cpp/LM Studio/vLLM 本地模型与 15+ 云端模型插件

## 适用场景

- 在自有基础设施上让 agent 操作 CRM/ERP 等业务应用
- 企业逐个流程接入 AI，保留权限与数据控制
- 用本地模型运行带工具调用的 agent
- 用 Markdown 编写 skill 插件扩展 agent 能力

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9:  An open-source workspace where business apps and AI agents work&nbsp;together.
> L109: Branespace itself is a small kernel with a browser interface. It has no agent loop of its own: an engine plugin pl
> L12:  Modular down to the agent harness. The agent's engine, memory, context compaction, task router, models and tools a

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `942cc4dec907` · [字段定义](../../DATASET.md)*
