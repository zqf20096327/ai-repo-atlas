# PsChina/deepseek-as-subagent

⭐ 70 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/PsChina/deepseek-as-subagent) · 个人维护

**把 DeepSeek 作为子代理接入 Claude Code/Codex CLI 的 MCP 服务器**

以 MCP 服务器形式为 Claude Code、Codex CLI、Antigravity 等宿主提供 DeepSeek 委派能力：被委派模型拥有自己的 7 工具代理循环（Read/Write/Edit/Bash/Glob/Grep/NotebookEdit），在 workspace 路径边界内执行编码任务；另有只读分析通道（Read/Glob/Grep）。支持 Task Contract 权限与预算约束、Flash/Pro 双槽路由与成本核算、Git worktree 并行、SSE 流式进度、可恢复会话与变更日志。需 Python 3.10–3.13，git clone 后运行 install.sh，托管 API 需配置 DeepSeek key，本地 OpenAI 兼容服务器无需 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 被委派模型拥有独立 7 工具代理循环，端到端节省 token
- Task Contract 提供逐委派工具权限、文件范围与调用预算约束
- Flash/Pro 双槽多提供方路由与 DeepSeek 成本台账
- Git worktree 隔离支持同仓库多代理并行

## 适用场景

- 让主代理把批量编码任务委派给 DeepSeek 执行以降低主对话 token 消耗
- 在沙箱与契约约束下让子代理安全地修改工作区文件
- 用只读通道让子代理做纯文件分析而不执行命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > Run DeepSeek — or your own OpenAI-compatible local model — as a **real sub-agent** inside Claude Code / Codex CLI
> L89: This project gives the configured model **its own agent loop**: tool dispatch,
> L96: - **MCP server** (Python, stdio transport)

## 星数曲线

```mermaid
xychart-beta
    title "PsChina/deepseek-as-subagent 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 59 --> 71
    line [60, 61, 62, 63, 64, 65, 66, 67, 70, 70]
```

2026-11-28 60 → 2026-12-27 70（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `705d1b04b81e` · [字段定义](../../DATASET.md)*
