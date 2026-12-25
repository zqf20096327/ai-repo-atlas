# XBP-Europe/sagemath-mcp

⭐ 23 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/XBP-Europe/sagemath-mcp) · [官网](https://pypi.org/project/sagemath-mcp/) · 组织维护

**给 LLM 客户端提供沙箱 SageMath 会话的 MCP 服务器**

一个 Model Context Protocol 服务器，向 MCP 客户端（LLM）开放 SageMath 的数学子集：符号微积分、数论、线性代数、ODE、绘图、图论、椭圆曲线等，共 40 个工具；每个会话有持久化 Sage worker 进程，变量与假设跨工具调用保留。调用代码默认拒绝（deny-by-default）AST 策略限制导入与文件/外部 CAS 接口，容器镜像提供操作系统级隔离。支持 pip/conda/uvx/Docker/mcpb 多种安装，官方适配 Claude Desktop、Claude Code、Gemini CLI、Codex CLI、VS Code、Cursor 等客户端；原生 Windows 支持不完整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个 MCP 工具覆盖微积分、代数、数论、图论、绘图等
- 会话状态持久化：变量、函数、假设跨工具调用保留
- verify_claim 工具通过证明阶梯输出 proved/refuted/supported/undecided
- deny-by-default AST 策略，策略覆盖 98.9% SageMath 官方 doctest

## 适用场景

- 在 Claude Desktop / Gemini CLI 中做符号计算与解方程
- 让 LLM 跨多步调用维护同一数学会话的变量与假设
- 在沙箱容器中运行不可信输入驱动的数学计算
- 用 verify_claim 核验 LLM 陈述的数学结论

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: A Model Context Protocol server that gives an
> L34: graphs, groups, elliptic curves, and more. Each MCP session gets a dedicated Sage
> L187: **Claude Code** — as a plugin from this repository's marketplace, inside a session:

## 星数曲线

```mermaid
xychart-beta
    title "XBP-Europe/sagemath-mcp 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-25"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-26 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `609e23917977` · [字段定义](../../DATASET.md)*
