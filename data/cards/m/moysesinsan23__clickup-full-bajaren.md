# moysesinsan23/clickup-full-bajaren

⭐ 133 · HTML · 推送 2026-12-30 · [GitHub](https://github.com/moysesinsan23/clickup-full-bajaren) · 个人维护

**通过本地 MCP 服务器让 AI 助手调用 ClickUp API**

一个 Windows 10/11 桌面应用，内置本地 Model Context Protocol 服务器，将 AI 助手接入 ClickUp。覆盖 173 个 ClickUp v2/v3 API 操作（任务、文档、聊天、时间跟踪、工作区数据）；提供四工具元模式（按关键词检索操作、按需加载 schema、按名称调用）与每端点一工具的完整模式；支持只读过滤、工具集过滤以限制访问范围，并可压缩响应移除空字段以减少上下文占用。界面提供 38+ 种语言翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过一个 MCP 服务器暴露 173 个 ClickUp v2/v3 操作
- 四工具元模式：检索操作名、按需加载 schema、按名调用
- 只读与工具集过滤器可限制助手仅查看数据
- 紧凑响应默认移除 null/空字段以降低上下文占用

## 适用场景

- 让 AI 助手代为管理 ClickUp 任务与文档
- 以只读模式让助手检查工作区数据而不做修改
- 为需要独立工具名的 MCP 客户端暴露 ClickUp 各端点

## 场景标签

 · 领域:开发者工具/AI 工具接入

## 证据(README 行号)

> L28: With clickup-full-mcp, you can connect an AI assistant to ClickUp through a local Model Context Protocol server. Th
> L34: |Complete ClickUp API coverage|Exposes 173 ClickUp v2 and v3 operations for tasks, docs, chat, time tracking, and w

## 星数曲线

```mermaid
xychart-beta
    title "moysesinsan23/clickup-full-bajaren 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 131 --> 134
    line [132, 133, 133]
```

2026-12-27 132 → 2026-12-31 133（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fd0603f21469` · [字段定义](../../DATASET.md)*
