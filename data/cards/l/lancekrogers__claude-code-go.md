# lancekrogers/claude-code-go

⭐ 59 · Go · MIT · 推送 2026-11-12 · [GitHub](https://github.com/lancekrogers/claude-code-go) · 个人维护

**Go 开发者用 SDK：以编程方式接入 Claude Code CLI 构建智能体**

面向 Go 开发者的非官方 SDK，封装 Claude Code CLI 的非交互式 `-p/--print` 接口，覆盖 text/json/stream-json 输出格式，提供流式响应、会话（resume/fork）、MCP 集成、子代理编排、插件系统、预算追踪、指数退避重试与工具权限控制。运行前提是本机安装 Claude Code CLI 并配置 Claude 订阅（Pro/Max）或 Anthropic API key；交互式会话与 auth/mcp 等管理子命令不在封装范围内。以 go get 安装，附 9 个交互式演示与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 封装 `claude -p` 非交互接口，支持 text/json/stream-json 输出与流式响应
- 会话管理：自定义 ID、resume/fork、持久化控制
- MCP 集成与细粒度工具权限（allowlist/blocklist/模式）
- 预算追踪、重试策略与子代理编排等生产化机制

## 适用场景

- 在 Go 应用中构建基于 Claude Code 的编程助手
- 用子代理编排安全审查、代码评审、测试等任务
- 通过预算追踪与重试策略控制自动化工作流成本

## 场景标签

`Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: A comprehensive Go library for programmatically integrating the Claude Code CLI into Go applications. Build AI-powe
> L14: This SDK intentionally wraps the prompt-oriented `claude -p` workflow. Interactive sessions and management subcomma
> L65: - **Claude Code CLI**: Installed and accessible in PATH

## 星数曲线

```mermaid
xychart-beta
    title "lancekrogers/claude-code-go 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-04"]
    y-axis "stars" 52 --> 60
    line [53, 55, 57, 58, 59, 58, 59, 59]
```

2026-11-01 53 → 2026-12-04 59（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `61aec0b71397` · [字段定义](../../DATASET.md)*
