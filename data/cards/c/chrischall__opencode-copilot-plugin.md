# chrischall/opencode-copilot-plugin

⭐ 16 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chrischall/opencode-copilot-plugin) · 个人维护

**把组织的 M365 Copilot 作为 opencode 模型后端的插件**

无官方开发者 API 的 M365 Copilot 走未公开的 SignalR-over-WebSocket 协议（substrate.office.com），该包实现该协议，封装为 OpenAI 兼容代理，并以 opencode 插件形式在进程内启动代理、注册为 provider。核心工作是裁剪 opencode 发给 M365 的工具与提示（默认开启 lean），将工具调用以 fenced 块契约实现，自动配置 Copilot Studio 声明式 agent，支持 MCP 工具代理搜索。需要 opencode 2 与组织内 M365 Copilot 授权。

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

- 实现未公开的 SignalR/WS 协议并封装为 OpenAI 兼容代理
- 默认裁剪工具集与系统提示以避开 M365 Disengaged 过滤
- 基于 fenced 块的容错工具调用解析与一次性重试提示
- 可选 mcpProxy 模式以单一 mcp 工具代理全部 MCP 工具

## 适用场景

- 让团队在 opencode 中使用组织已付费的 M365 Copilot 作为编码模型
- 在无原生 tool_calls 的模型上运行编码 agent 工具调用
- 在 opencode 中通过代理访问 MCP 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: package implements that protocol, wraps it in an OpenAI-compatible proxy, and ships an
> L14: opencode plugin that starts the proxy in-process and registers it as a provider.

## 星数曲线

```mermaid
xychart-beta
    title "chrischall/opencode-copilot-plugin 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-19", "2026-12-20", "2027-01-01"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-03 13 → 2027-01-01 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7f1b56e9e392` · [字段定义](../../DATASET.md)*
