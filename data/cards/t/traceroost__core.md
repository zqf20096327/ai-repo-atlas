# traceroost/core

⭐ 18 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/traceroost/core) · [官网](https://marketplace.visualstudio.com/items?itemName=agentlens.agentlens-dashboard) · 组织维护

**AI 编程 agent 的本地监控看板：聚合 OTel 追踪与日志**

面向 agentic AI 编码工具的本地监控与可观测性面板：实时接收 Claude Code、Codex、GitHub Copilot 的 OpenTelemetry 追踪（span 时序、首 token 时延、逐工具延迟、文件 diff），并读取各 agent 本地写入的日志文件/SQLite 数据库作为零配置回填来源。提供 13 项异常信号检测（卡住的 agent、缓存浪费等）与 Advisor 指令文件修改建议，输出 token 用量、成本估算与 agent 间效率对比。提供桌面应用、VS Code 扩展、npx 终端与 Docker 四种运行方式；TraceRoost Cloud 支持团队汇总（2 人内免费）。数据默认留在本机。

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

- 实时接收 OTel 追踪 + 本地日志/SQLite 零配置回填，双源合并展示
- 13 项命名信号检测卡住的 agent，附可直接粘贴的纠正提示词
- Advisor 读取跨 trace 生成 CLAUDE.md/AGENTS.md 修改建议
- 内置 MCP server，允许 Claude Code 查询自身 trace 历史

## 适用场景

- 监控本地 AI 编程 agent 的每次运行，发现卡住或空转的会话
- 按开发者、agent、模型统计 token 成本与效率
- 根据 Advisor 建议优化 agent 的指令文件
- 团队通过 Cloud 汇总各成员的 agent 用量与成本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: **Are you flying blind with your AI coding agents?** If you aren't collecting telemetry from them, you are. TraceRo
> L13: TraceRoost supports **Claude Code, Codex, GitHub Copilot, OpenCode, Cursor CLI**, and, as best effort, **Antigravit

## 星数曲线

```mermaid
xychart-beta
    title "traceroost/core 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-07", "2026-12-27"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-11-28 15 → 2026-12-27 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4d88d96b551d` · [字段定义](../../DATASET.md)*
