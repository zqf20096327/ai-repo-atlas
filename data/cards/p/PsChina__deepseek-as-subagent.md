# PsChina/deepseek-as-subagent

⭐ 70 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/PsChina/deepseek-as-subagent) · 个人维护 · 中文 README

**把 DeepSeek 作为 Claude Code/Codex CLI 内子代理运行的 MCP 服务器**

Python 实现的 MCP 服务器（stdio 传输），在 Claude Code 或 Codex CLI 等宿主代理中为 DeepSeek（或任意 OpenAI 兼容本地模型）提供独立 agent loop：7 个固定工具（Read/Write/Edit/Bash/Glob/Grep/NotebookEdit）、工作区限定文件访问与受限 Bash。提供 coding 与 read-only 两类委托入口、可选 Task Contracts 权限与预算约束、后台可引导任务、会话追踪与续跑，跨进程执行租约保证同一工作区单实例。宿主保留规划与验证，模型负责执行型工作以节省 token。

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

- 为模型提供独立 7 工具 agent loop，而非单次 LLM 调用
- coding 委托带工作区边界、受限 Bash 与变更日志；read-only 入口无需 Bash/Docker
- 可选 Task Contracts：工具权限、读写范围、调用预算，内置密钥路径拒绝
- 可引导后台任务与会话追踪/恢复，含 7 天 gzip 无损归档

## 适用场景

- 在 Claude Code 中把执行密集型编码任务委托给 DeepSeek
- 对工作区文件做纯只读分析而不允许命令执行
- 用本地 OpenAI 兼容模型替代托管 API 作为子代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > Run DeepSeek — or your own OpenAI-compatible local model — as a **real sub-agent** inside Claude Code / Codex CLI
> L84: This project gives the configured model **its own agent loop**: tool dispatch,
> L91: - **MCP server** (Python, stdio transport)

## 星数曲线

```mermaid
xychart-beta
    title "PsChina/deepseek-as-subagent 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 71
    line [60, 61, 62, 63, 64, 65, 66, 67, 70]
```

2026-11-27 60 → 2026-12-26 70（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ac94fb291679` · [字段定义](../../DATASET.md)*
