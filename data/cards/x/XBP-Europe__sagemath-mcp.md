# XBP-Europe/sagemath-mcp

⭐ 23 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/XBP-Europe/sagemath-mcp) · [官网](https://pypi.org/project/sagemath-mcp/) · 组织维护

**给 LLM 客户端提供沙箱化 SageMath 数学能力的 MCP 服务器**

基于 FastMCP 的 Model Context Protocol 服务器，将 SageMath 的符号计算、数论、线性代数、ODE、绘图、图论等能力以 40 个工具暴露给 MCP 客户端；每个会话有独立 Sage worker 进程，变量与假设跨调用持久。调用代码默认拒绝（deny-by-default），以 AST 策略限制导入与文件/进程原语，并对照 SageMath 自身 43.8 万条 doctest 校验策略覆盖。安装途径包括 pip（passagemath 运行时）、conda-forge、Docker 镜像与 .mcpb 桌面包；Windows 原生支持为部分支持。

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

- 40 个 MCP 工具覆盖符号微积分、代数、数论、图论、绘图等
- verify_claim 工具通过证明阶梯给出 proved/refuted/supported/undecided 判定
- 每客户端独立 Sage worker 进程，状态跨工具调用持久
- deny-by-default AST 策略，按 438,124 条 doctest 校验并在 CI 中复测

## 适用场景

- 让 Claude Desktop、VS Code 等客户端执行符号数学计算
- 多步数学工作流中保持变量与假设的会话状态
- 对 LLM 产出的数学断言做机械化验证
- 以容器隔离方式在共享主机上运行数学工具服务

## 场景标签

 · 领域:LLM 基础设施/数学计算工具

## 证据(README 行号)

> L31: A Model Context Protocol server that gives an
> L36: calls**. It ships **40 MCP tools**, one of which — `verify_claim` — re-checks a
> L270: │  MCP Client (Claude Desktop, Gemini CLI, Codex CLI, ...)    │

## 星数曲线

```mermaid
xychart-beta
    title "XBP-Europe/sagemath-mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ce265bd8e50b` · [字段定义](../../DATASET.md)*
