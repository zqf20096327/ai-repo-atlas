# microsoft/FreeHand

⭐ 13,823 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**给前沿模型的极简 agent harness：一个 bash 工具加自管上下文**

微软研究院 AgentOpt 系列下的编码/终端 agent 运行外壳：只给模型约 200 词描述性提示、单个 bash 工具、模型自行管理的上下文与显示 context/cost/time 的仪表。提供终端 CLI、浏览器界面与桌面应用（beta），支持会话恢复、流式输出、逐轮 undo、模型切换与 ACP 协议暴露。无沙箱与审批提示，命令以用户权限执行；仅支持 macOS/Linux（WSL2 可用），README 自述对较弱模型表现不及传统 harness。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 bash 工具与约 200 词提示，上下文由模型运行时自行裁剪
- 每轮展示 context、token、cost 与耗时仪表
- 终端/浏览器/桌面三端界面，支持会话恢复与逐轮 undo
- 通过 ACP v1 向编辑器等本地客户端暴露同一 agent

## 适用场景

- 配合前沿模型在终端完成编码与修复测试任务
- 用 freehand -p 做无头自动化与基准评测
- 在浏览器或桌面应用中继续同一线程的 agent 会话

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L228: Freehand is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 15110
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332, 13619, 13823]
```

2026-12-04 950 → 2026-12-21 13,823（+12,873）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `146861d846fc` · [字段定义](../../DATASET.md)*
