# healkeiser/fxhoudinimcp

⭐ 510 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/healkeiser/fxhoudinimcp) · [官网](https://healkeiser.github.io/fxhoudinimcp/) · 个人维护

**让 AI 助手通过 MCP 操作 SideFX Houdini 的服务器**

面向 SideFX Houdini 的 MCP 服务器：插件运行在 Houdini 内置 hwebserver 上，通过 loopback HTTP 将工具调用中继到独立 MCP 服务器进程，让接入的 AI 客户端经 Houdini Python API 建网络、搭模拟、检查 USD 舞台并执行渲染。提供 215 个工具、8 个资源、9 个提示词和 31 篇工作流指南，覆盖节点、参数、DOPs、PDG、VEX、渲染等类别。安装需 Houdini 20.5+ 与外部 Python 3.10+；面向使用 Houdini 的艺术家与 TD。无认证机制，定位单机可信客户端场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 215 个工具覆盖 22 类 Houdini 操作（节点/参数/DOPs/PDG/VEX/渲染等）
- 插件经 hwebserver+loopback HTTP 与 MCP 服务器进程中继通信
- 一条命令向检测到的 Houdini 与 9 种 MCP 客户端注册配置
- 每次工具调用为一个 undo 步骤，不改变用户选区与视口

## 适用场景

- 用对话让 AI 在 Houdini 里搭 Pyro/RBD/FLIP 模拟网络
- 让 AI 检查 USD 舞台并配置渲染
- 调试场景 cooking 报错并分析节点错误

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: An MCP server for SideFX Houdini: it lets an AI assistant build networks, set up simulations, inspect USD stages an
> L61: The plugin runs on Houdini's built-in `hwebserver` and executes every `hou.*` call on the main thread through `hdef
> L65: Requires Houdini 20.5+ (tested on 20.5, 21.0 and 22.0) and Python 3.10+ outside Houdini.

## 星数曲线

```mermaid
xychart-beta
    title "healkeiser/fxhoudinimcp 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 430 --> 517
    line [437, 440, 442, 444, 451, 456, 460, 459, 461, 464, 468, 473, 475, 476, 479, 483, 486, 490, 495, 499, 503, 504, 506, 508, 510, 510]
```

2026-11-26 437 → 2026-12-25 510（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `483974351c96` · [字段定义](../../DATASET.md)*
