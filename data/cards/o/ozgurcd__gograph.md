# ozgurcd/gograph

⭐ 234 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ozgurcd/gograph) · [官网](https://gograph.identuum.ai) · 个人维护

**Go 静态分析与调用图 CLI，内置 MCP server 供编码代理调用**

将 Go 仓库索引为本地 AST 及可选的 CHA/SSA 类型检查图，通过终端或 CI 使用：追踪传递调用者、为未提交变更选择测试、渲染 Mermaid 依赖图、强制包边界规则。内置 stdio MCP server，将 66 项查询/分析能力以 70 个项目工具暴露给编码代理。本地运行，不执行目标代码、不上传源码，需调用已安装的 go 工具链。支持 Homebrew 与 go install 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 调用图与爆炸半径分析，支持 CHA/SSA 接口实现解析
- 基于未提交变更选择可运行测试并报告覆盖缺口
- CI 架构门禁：导入分层、复杂度/不稳定性限制、API 漂移检测
- 内置 MCP server（70 个项目工具）与代理会话合规审计

## 适用场景

- 在 CI 中强制执行 Go 包导入分层与复杂度限制
- 为编码代理提供仓库调用图与影响分析工具
- 为本地代码变更挑选需要运行的测试
- 追踪 HTTP 请求到 SQL/进程执行等 sink 的跨过程路径

## 场景标签

 · 领域:开发工具/代码分析

## 证据(README 行号)

> L9: **Local Go static analysis, call-graph, blast-radius, and CI architecture-gate CLI—with a built-in stdio MCP server 
> L11: `gograph` indexes a Go repository into a local AST and optional type-checked (CHA/SSA) graph. Use it from the termi
> L87: **Built-In Native MCP Server** — all 66 repository query, analysis, and workflow capabilities have project-MCP equi

## 星数曲线

```mermaid
xychart-beta
    title "ozgurcd/gograph 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 229 --> 235
    line [230, 231, 230, 231, 232, 233, 234, 234]
```

2026-10-28 230 → 2026-11-30 234（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4f85443e5326` · [字段定义](../../DATASET.md)*
