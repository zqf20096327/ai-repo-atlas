# yusong652/itasca-mcp

⭐ 248 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/yusong652/itasca-mcp) · [官网](https://pypi.org/project/itasca-mcp/) · 个人维护 · 中文 README

**让 AI agent 通过对话运行 ITASCA 岩土仿真软件的 MCP 服务器**

通过 Model Context Protocol 将 AI agent 接入 ITASCA 的岩土/地质力学仿真引擎（PFC、FLAC、3DEC、MPoint、MassFlow）。提供 7 个工具：2 个文档浏览与检索工具（无需引擎运行）、5 个执行工具（交互式 REPL、任务提交、进度监控、中断、历史），执行工具依赖安装在引擎 Python 环境内的 bridge 包。架构上 agent 与引擎分进程运行，引擎保留完整 GUI，人在 GUI 中可实时观察 agent 操作；长仿真可作为后台任务运行并被中断续做。使用前提是已安装 ITASCA 引擎及 uv，通过 Claude Code 等 MCP 客户端注册使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个工具：2 个文档检索工具 + 5 个执行工具（REPL/任务/监控/中断/历史）
- agent 与引擎分进程，引擎保留 GUI，人机可在同一引擎并行操作
- 内置各引擎各版本的命令/Python API/FISH 文档检索，减少 agent 写出无效命令
- 后台任务模式下引擎状态保留，可中断后调整续跑

## 适用场景

- 在 Claude Code 里用自然语言下发并跟踪 PFC/FLAC 仿真任务
- 让 agent 先查引擎文档再写 FISH/Python 代码
- 长时运行的离散元仿真交给 agent 后台托管，随时查看中间结果

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L16: **itasca-mcp** connects AI agents to ITASCA's geomechanics simulation software — PFC, FLAC, 3DEC, MPoint, and MassF
> L29: - **Multi-client compatible** — works with Claude Code, Codex CLI, Antigravity CLI, GitHub Copilot CLI, OpenCode, t
> L41: - **An ITASCA engine installed** — PFC, FLAC, 3DEC, MPoint, or MassFlow. The Subscription release (9.0+) is recomme

## 星数曲线

```mermaid
xychart-beta
    title "yusong652/itasca-mcp 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 226 --> 250
    line [228, 229, 230, 231, 232, 233, 234, 235, 238, 239, 240, 242, 243, 244, 247, 248, 248]
```

2026-11-12 228 → 2026-12-11 248（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fc91178bf41a` · [字段定义](../../DATASET.md)*
