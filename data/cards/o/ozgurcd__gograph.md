# ozgurcd/gograph

⭐ 234 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ozgurcd/gograph) · [官网](https://gograph.identuum.ai) · 个人维护

**Go 代码静态分析与调用图 CLI，内置 MCP 服务器供编码 agent 使用**

本地 Go 静态分析工具：将仓库索引为 AST 与可选 CHA/SSA 类型检查图，支持追踪传递调用者与爆炸半径、按未提交变更选择测试、渲染 Mermaid 依赖图、执行包边界与复杂度门禁。内置 stdio MCP 服务器，将 66 项查询能力以 70 个项目工具暴露给编码 agent；另提供本地会话审计记录 agent 是否执行 plan/review。不执行目标代码、不上传源码，运行时调用已安装的 go 工具链。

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

- 调用图/爆炸半径分析，支持 text/JSON/Mermaid 导出
- 按未提交变更筛选可运行的 go test 命令并记录已通过结果
- CI 架构门禁：包分层、复杂度/不稳定性限制、API 漂移检测
- 内置 MCP 服务器（70 个项目工具）与 4 工具 workspace 服务器

## 适用场景

- 给 Claude Code/Cursor 等编码 agent 提供仓库结构化查询工具
- 在 CI 中强制执行包边界与架构策略
- 按变更范围挑选需要运行的测试并报告覆盖缺口
- 追踪 HTTP 输入到 SQL/进程/文件系统 sink 的安全流

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L9: **Local Go static analysis, call-graph, blast-radius, and CI architecture-gate CLI—with a built-in stdio MCP server 
> L87: **Built-In Native MCP Server** — all 66 repository query, analysis, and workflow capabilities have project-MCP equi
> L60: > **Local-only analysis:** `gograph` does not execute target code or transmit source or telemetry to external servi

## 星数曲线

```mermaid
xychart-beta
    title "ozgurcd/gograph 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-27", "2026-11-29"]
    y-axis "stars" 229 --> 235
    line [230, 231, 230, 231, 232, 233, 234]
```

2026-10-27 230 → 2026-11-29 234（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `197b3a756172` · [字段定义](../../DATASET.md)*
