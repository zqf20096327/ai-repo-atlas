# traceroost/core

⭐ 18 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/traceroost/core) · [官网](https://marketplace.visualstudio.com/items?itemName=agentlens.agentlens-dashboard) · 组织维护

**本地监控 AI 编码 agent 的 trace、成本与效率仪表盘**

TraceRoost 是面向 agentic AI 编码工具的本地监控与可观测性应用：通过内置 OpenTelemetry 接收器实时采集 Claude Code、Codex、Copilot 等 agent 的 trace，并以读取本地日志文件/SQLite 数据库作为零配置回填来源。提供 span 计时、token 用量与成本估算、16 种低效信号检测、指令文件改进建议（Advisor）、可配置告警与 MCP 服务器。数据保留在本机，仅在链接 TraceRoost Cloud 时上传计数类信息。提供 VS Code 扩展、桌面应用、npx/brew/Docker 等多种运行方式。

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

- 内置 OTel 接收器实时采集 agent trace，本地日志文件作零配置回填
- 16 种卡滞/低效信号检测，附可直接粘贴的纠正提示词
- 成本估算与效率分析（按 agent/模型/语言/仓库），热文件与一次性成功率统计
- MCP 服务器暴露 trace 历史供 agent 查询自身过往工作

## 适用场景

- 监控团队使用 AI 编码 agent 的成本与效率
- 发现并纠正卡住或低效的 agent 运行
- 依据 Advisor 建议优化 CLAUDE.md 等指令文件

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: **Are you flying blind with your AI coding agents?** If you aren't collecting telemetry from them, you are. TraceRo
> L46: - **OpenTelemetry collection:** Built-in OTel receiver captures real-time traces and logs from Copilot, Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "traceroost/core 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-07", "2026-12-26"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-11-27 15 → 2026-12-26 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bd8f2300c32a` · [字段定义](../../DATASET.md)*
