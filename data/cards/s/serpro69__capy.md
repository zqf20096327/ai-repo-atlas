# serpro69/capy

⭐ 17 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/serpro69/capy) · 个人维护

**本地 MCP 服务器：帮编码 agent 处理大输出而不撑爆上下文窗口**

以 Go 二进制分发的本地 MCP 服务器，与 Claude Code 和 Codex CLI 集成，提供 12 个工具：在子进程中处理日志、API 响应、网页与大型文件，只向 agent 返回摘要或搜索结果；索引项目文档与笔记并按需检索；以加密会话保险库存档、搜索与恢复两个 CLI 的对话。存储与搜索均在本地运行，数据库强制加密，无遥测、无账户、无托管服务。需要自行管理加密密钥（知识库与保险库各一把）；捕获执行支持 Linux 与 Apple Silicon 上的 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 MCP 工具：子进程执行、知识索引/搜索、会话存档、URL 抓取与统计
- 加密会话保险库可搜索并恢复 Claude Code 与 Codex 对话
- 执行支持 JavaScript/Python/Go/Rust 等 11 种语言，使用本机已装运行时
- 本地存储、强制数据库加密、无遥测与托管服务

## 适用场景

- 让 agent 分析应用日志等大文件时只取回相关摘要
- 跨会话保存并检索项目文档与笔记
- 在源文件被删除后搜索或恢复历史编码会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: capy helps coding agents work with large outputs without filling their context window. It is a local MCP server with
> L104: Your agent receives the argument schemas when it connects. The twelve tools are:
> L15: Storage and search run locally, with mandatory database encryption and no telemetry, account, or hosted service. Fe

## 星数曲线

```mermaid
xychart-beta
    title "serpro69/capy 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 14 --> 18
    line [15, 17, 17]
```

2026-12-02 15 → 2026-12-31 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0d7c90aadd89` · [字段定义](../../DATASET.md)*
