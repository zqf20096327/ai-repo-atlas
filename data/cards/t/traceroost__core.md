# traceroost/core

⭐ 18 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/traceroost/core) · [官网](https://marketplace.visualstudio.com/items?itemName=agentlens.agentlens-dashboard) · 组织维护

**给 AI 编码 agent 做本地监控与可观测性的仪表盘**

面向 agentic 编码工具的本地监控与可观测性应用：实时接收 Claude Code、Codex、GitHub Copilot 的 OpenTelemetry 遥测，并读取各 agent 自动写入的本地日志文件（含 OpenCode 的 SQLite 数据库）作为零配置回填来源。提供 span 时序、首 token 时间、工具延迟、token 用量与成本估算、13 种异常信号（如重复工具调用、振荡编辑）及针对 CLAUDE.md/AGENTS.md 的改进建议。支持桌面应用、VS Code 扩展、npx/brew 终端与 Docker 四种运行方式，另提供 TraceRoost Cloud 团队版（2 人以内免费）。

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

- 实时接收 OTel 遥测并读取本地日志回填历史，双来源合并展示
- 13 种命名信号检测卡住的 agent，附可直接粘贴的纠正提示词
- 成本、一次性通过率、效率分析及 agent 间对比
- 内置 MCP server，允许 agent 查询自身 trace 历史

## 适用场景

- 监控本地运行的编码 agent 每次任务的耗时、成本与工具调用
- 发现陷入重复调用或循环编辑的 agent 并注入纠正提示
- 根据 Advisor 建议改进 CLAUDE.md/AGENTS.md 指令文件
- 团队按开发者、agent、模型统计编码 agent 成本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: **Are you flying blind with your AI coding agents?** If you aren't collecting telemetry from them, you are. TraceRo
> L13: TraceRoost supports **Claude Code, Codex, GitHub Copilot, OpenCode, Cursor CLI**, and, as best effort, **Antigravit
> L48: - **OpenTelemetry collection:** a built-in receiver for live traces from Copilot, Claude Code and Codex, set up for

## 星数曲线

```mermaid
xychart-beta
    title "traceroost/core 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-07", "2026-12-29"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-11-30 15 → 2026-12-29 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8c40531ad7c0` · [字段定义](../../DATASET.md)*
