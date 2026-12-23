# rekursiv-ai/sagent

⭐ 168 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rekursiv-ai/sagent) · [官网](https://rekursiv.ai) · 组织维护

**给开发者的编码 Agent 运行时：多提供商 CLI/TUI/Python 库**

sagent 提供 TUI、CLI 与强类型 Python 库三种形态的编码 Agent 运行时。核心机制包括：异步运行时（工具调用、后台任务与人工干预并行）、会话中热切换模型/提供商、代理自编辑会话、递归 spawn 与代理间双向消息（协调树状结构）、跨提供商统一美元成本追踪与预算上限、MCP 服务器管理。支持订阅与 API key 两种鉴权。限制：无 LSP、无原生沙箱、无桌面 UI、无托管服务；作为 Agent 运行时而非沙箱运行，安全边界需自行用 OS/容器实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步运行时：工具调用、后台任务、steering 并行执行
- 递归代理 spawn 与任意节点间 AgentSend 消息
- 统一成本追踪，--max-budget-usd 限制整棵代理树
- 同一 Agent 类驱动 CLI、应用代码与子代理

## 适用场景

- 在终端用 CLI 驱动多提供商编码代理完成任务
- 在 Python 应用中以类型化 API 嵌入代理运行时
- 搭建多代理协作树并按预算控制成本
- 管理 MCP 工具服务器并按需加载以节省 token

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: A coding-agent TUI, CLI, and strongly-typed Python library -- self-mutating, hot-swapping, multi-provider, with asyn
> L48: 3. Every Provider, every auth.
> L86: ## Uniquely also an API

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/sagent 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 176
    line [84, 85, 149, 154, 157, 158, 160, 161, 165, 166, 168, 168]
```

2026-11-24 84 → 2026-12-23 168（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c6a03f2b0590` · [字段定义](../../DATASET.md)*
