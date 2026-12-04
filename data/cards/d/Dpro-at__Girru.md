# Dpro-at/Girru

⭐ 1,492 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Dpro-at/Girru) · [官网](https://girru.dev) · 个人维护

**本地优先的 AI agent 桌面操作系统：统一管理多 agent 与共享记忆**

面向开发者与专业用户的开源桌面工作区，将多个 AI agent、模型、工具与项目组织为一个可协作的团队：本地协调 agent 接收指令、按权限过滤上下文并分派任务，重要步骤等待用户批准。核心机制是本地运行的统一记忆系统（基于 qwen3-embedding:0.6b 的混合检索、知识图谱、版本化与审批流），跨机器共享并可通过 MCP 提供 AGENTS.md 供编码工具读取。支持本地模型或连接外部 provider，GDPR/EU AI Act 为设计目标而非认证。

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

- 本地记忆检索：100 万条记忆 36ms，混合搜索支持英/德/阿拉伯语及方言
- 统一记忆通过 AGENTS.md 与 MCP 供 Claude Code、Cursor、Copilot 等编码工具共用
- 多 agent 部门化组织、权限分级、任务审批与跨机器交接笔记
- 夜间自动整理项目变更、隐藏密钥，新事实需用户批准

## 适用场景

- 让多个 agent 分工协作处理后端运维、支付系统等日常工作
- 为多个 AI 编码工具提供同一份项目知识与记忆
- 在本地离线运行 agent 团队以保护敏感数据

## 场景标签

`多智能体` `Agent 记忆` `知识图谱` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source operating system for AI agents—bringing your agents, models, tools, and projects into one workspace.
> L63: > **Memory is the core of Girru.** Our memory is new, and we improve it every week. Here is where it stands today:
> L122: Memory is the core of Girru. Every agent, chat and coding tool works from the same organised, versioned knowledge 

## 星数曲线

```mermaid
xychart-beta
    title "Dpro-at/Girru 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 1634
    line [96, 100, 102, 105, 71, 77, 78, 79, 92, 100, 107, 108, 110, 112, 113, 114, 115, 119, 120, 122, 124, 943, 1491, 1492]
```

2026-10-30 96 → 2026-12-04 1,492（+1,396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ec5893f6384e` · [字段定义](../../DATASET.md)*
