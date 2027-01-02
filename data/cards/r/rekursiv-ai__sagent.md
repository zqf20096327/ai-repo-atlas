# rekursiv-ai/sagent

⭐ 171 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rekursiv-ai/sagent) · [官网](https://rekursiv.ai) · 组织维护

**给开发者用的多 Provider 编码 Agent TUI/CLI 与类型化 Python 库**

sagent 提供编码 agent 的 TUI、CLI 与强类型 Python 库三种形态，基于 v0.2 重写的异步运行时：工具调用、后台任务与干预并行执行。支持会话中切换模型/服务商的热自变异、子 agent 成本汇总与预算上限、递归 agent 派生与对等消息（AgentSend 构成树状协调）、MCP 服务器管理，以及 stdin/stdout/JSON 输出等 Unix 管道用法。通过 uv/Docker 安装，Apache-2.0 许可；目前不含 LSP、原生沙箱与桌面 UI。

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

- 一个二进制接入 Anthropic/OpenAI/Google/Moonshot/DashScope/MiniMax、OpenAI 兼容端点、自托管 HuggingFace 模型与受管 llama.cpp 服务器
- 异步运行时支持命令自动后台化、任务停止与脱离运行
- 递归 agent 派生与任意对等 AgentSend 消息，成本按树汇总并可用 --max-budget-usd 封顶
- 同一 Agent 类驱动 CLI、应用代码与子 agent，类型化对象可导入与单元测试

## 适用场景

- 在终端里运行可自动切换模型与上下文的编码 agent
- 用 Python 库在自己应用中嵌入并组合 agent 运行时
- 搭建多 agent 协调树并统一追踪各 agent 的花费
- 通过 sagent mcp 管理本地/远程 MCP 工具服务器

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: A coding-agent TUI, CLI, and strongly-typed Python library -- self-mutating, hot-swapping, multi-provider, with asyn
> L48: 3. Every Provider, every auth.
> L92:  - `Agent`, `Tool`, `Model`, `Provider`, and the session records are protocols and dataclasses you import, compose,

## 星数曲线

```mermaid
xychart-beta
    title "rekursiv-ai/sagent 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 77 --> 179
    line [85, 149, 154, 157, 158, 160, 161, 165, 166, 168, 169, 170, 171, 171]
```

2026-12-04 85 → 2027-01-02 171（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2fef38b63d11` · [字段定义](../../DATASET.md)*
