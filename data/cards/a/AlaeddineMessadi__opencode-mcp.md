# AlaeddineMessadi/opencode-mcp

⭐ 190 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/AlaeddineMessadi/opencode-mcp) · [官网](https://www.npmjs.com/package/opencode-mcp) · 个人维护

**让 MCP 客户端通过 70 个工具调用 OpenCode 执行编码任务**

opencode-mcp 是一个 MCP 服务器，将 Claude、Cursor、VS Code 等 MCP 客户端连接到 OpenCode 2.x 的 headless API。提供 70 个工具、10 个资源与 5 个 prompt，覆盖提问、实现功能、后台任务监控、权限/问题应答与变更评审等编码工作流。支持同步与异步任务（accepted/running/completed 等状态）、多项目目录操作与按会话切换模型。要求预运行 OpenCode 2.x 服务器与 Node.js 22+，通过 HTTP Basic 认证连接；1.x 服务器会被检测并拒绝。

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

- 70 个工具、10 个资源、5 个 prompt 对接 OpenCode headless API
- 异步任务生命周期管理（fire/check/wait/job 系列）与权限/输入应答工具
- 多项目支持：POSIX/Windows/UNC 路径，建议 Git worktree 隔离并行任务
- MCP Tasks 扩展支持与 essential/full 工具集配置

## 适用场景

- 在 Claude Code 或 Cursor 里把编码任务委派给 OpenCode 执行
- 后台发起重构/测试任务并轮询进度、处理输入请求
- 多项目环境下集中评审 OpenCode 产生的代码变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Delegate coding work to OpenCode from your MCP client.**
> L9: opencode-mcp connects Claude, Cursor, VS Code, and other MCP clients to OpenCode's headless API (OpenCode 2.x). Ask 
> L11: > Version 4.x requires an **OpenCode 2.x server** (tested with 2.4.6) and **Node.js 22 or newer**. OpenCode 1.x ser

## 星数曲线

```mermaid
xychart-beta
    title "AlaeddineMessadi/opencode-mcp 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 166 --> 192
    line [168, 169, 171, 172, 176, 177, 178, 179, 183, 184, 187, 189, 190, 190]
```

2026-12-04 168 → 2027-01-02 190（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `380e1c4418ab` · [字段定义](../../DATASET.md)*
