# rekursiv-ai/sagent

⭐ 154 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/rekursiv-ai/sagent) · [官网](https://rekursiv.ai) · 组织维护

**编码 agent 的 CLI/TUI 与类型化 Python 库：多提供商、递归多 agent**

提供编码 agent 运行时，含 TUI/CLI 与强类型 Python 库三种形态，同一 Agent 类驱动。核心机制：异步运行时（工具调用与后台任务并行）、会话中热切换模型/提供商、agent 双向递归 spawn 与点对点消息、跨提供商统一成本统计与预算上限、MCP 客户端接入工具服务器。支持订阅与 API key 两种鉴权。README 声明其为 agent 运行时而非沙箱，工具以当前进程权限执行；尚无 LSP、原生沙箱与桌面 UI。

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

- 同一 Agent 类驱动 CLI、应用代码与递归子 agent
- 多提供商接入（Anthropic/OpenAI/Google/Moonshot/DashScope/MiniMax/自托管 HuggingFace/llama.cpp）
- 递归 agent spawn 与点对点 AgentSend 消息形成树状协调
- 统一美元成本统计与 --max-budget-usd 树级预算上限

## 适用场景

- 在终端里以对话方式驱动 agent 完成编码任务
- 用 Python 库在自己的应用中组合 typed agent 对象并单元测试
- 编排多 agent 树并在任务中动态更换底层模型
- 通过 llama.cpp 或 HuggingFace 自托管模型运行本地编码 agent

## 场景标签

`Agent 框架` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: A coding-agent TUI, CLI, and strongly-typed Python library -- self-mutating, hot-swapping, multi-provider, with asyn
> L48: 3. Every Provider, every auth.
> L57: 5. Self-directing agent fleets.

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/sagent 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 76 --> 161
    line [83, 84, 83, 84, 85, 149, 154]
```

2026-11-06 83 → 2026-12-06 154（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bdf62b9eee36` · [字段定义](../../DATASET.md)*
