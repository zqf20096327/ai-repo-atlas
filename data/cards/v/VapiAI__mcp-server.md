# VapiAI/mcp-server

⭐ 58 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/VapiAI/mcp-server) · [官网](https://vapi.ai/) · 组织维护

**让任意 MCP 客户端管理 Vapi 语音助手与电话呼叫的服务器**

将 Vapi 平台暴露为 Model Context Protocol 服务器的网关：宿主（Claude Code、Codex、Cursor、VS Code、Claude Desktop 等）接入后可通过 31 个工具执行助手增删改查、发起/查询出站呼叫、管理电话号码、自定义 function calling 工具、检索 Vapi 文档、浏览公开技能库以及运行模拟测试。默认使用 Vapi 官方托管端点，无需本地安装；也提供本地 stdio 服务器（npx 运行）和 Node.js 源码开发路径。需持有 Vapi API key；Goals/Call Health 工具默认关闭且 Goals 仅限美国区域。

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

- 托管端点 https://mcp.vapi.ai/mcp 无需克隆/安装即可接入
- 31 个工具覆盖 assistants、calls、phone numbers、tools、skills、simulations 六类操作
- create_call 支持通过 {{variable}} 占位符注入动态变量
- 支持 Claude Code、Codex 等宿主的一键配置命令

## 适用场景

- 在编码 agent 里用自然语言创建和管理 Vapi 语音助手
- 通过对话直接发起预约提醒等出站电话
- 对语音助手批量运行模拟通话测试并查看转写结果

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Build AI voice assistants and phone agents with Vapi from any agent or app that speaks the Model Context Protocol.
> L105: Run the server on your own machine if your client only supports local stdio servers or you want to try unreleased 
> L228: The catalog contains 31 tools. Simulation lists default to 50 results.

## 星数曲线

```mermaid
xychart-beta
    title "VapiAI/mcp-server 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-13 58 → 2026-12-12 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `141ded4d100e` · [字段定义](../../DATASET.md)*
