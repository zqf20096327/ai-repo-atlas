# vindler-solutions/mcp-intent

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/vindler-solutions/mcp-intent) · [官网](https://vindler.solutions/mcp-intent) · 组织维护

**MCP 服务器意图分析库：让 agent 声明来意并按规则引导**

面向 MCP 服务器开发者的库：agent 首次调用入口工具 start_task，用一句话声明来意，路由器匹配任务族后返回该类任务的步骤与规则；每次声明被记录用于意图分析，可自建日志或发送到 mcp-intent Cloud 托管面板。提供 KeywordRouter（默认、确定性）、AnthropicRouter、CloudRouter 与自定义路由器；不改动其他工具的 schema，默认不外发数据。覆盖 FastMCP、官方 Python/TypeScript/Go SDK，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 入口工具捕获 agent 任务意图并返回对应任务族的步骤与规则
- 四种路由器：默认 KeywordRouter、AnthropicRouter、CloudRouter、自定义
- 意图事件回调与 OpenTelemetry span 属性接入既有追踪
- 提供 Python/TypeScript/Go 三语言包与 runnable examples

## 适用场景

- 分析外部 agent 实际在用我的 MCP 服务器做什么
- 在 agent 调用工具前注入业务规则（退款规则、审批要求等）
- 通过托管面板查看未匹配任务族与 agent 会话覆盖率

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L16: recorded, so you learn what people use your server for: intent analytics, in your own logs or on
> L24: mcp-intent works with the main MCP server libraries in Python, TypeScript and Go. Each package
> L73: The agent calls `start_task` with one sentence. A router picks the family; the tool returns that

## 星数曲线

```mermaid
xychart-beta
    title "vindler-solutions/mcp-intent 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1ed04f5faf37` · [字段定义](../../DATASET.md)*
