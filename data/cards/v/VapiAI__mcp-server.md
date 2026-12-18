# VapiAI/mcp-server

⭐ 58 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/VapiAI/mcp-server) · [官网](https://vapi.ai/) · 组织维护

**让任意 MCP 客户端通过 Vapi 构建与管理语音助手**

Vapi 官方提供的 Model Context Protocol 服务器，将 Vapi 平台能力以工具形式暴露给支持 MCP 的 agent 与应用：可管理助手、发起/查询电话、管理号码与自定义工具、运行呼叫模拟，并提供 Vapi 文档查阅工具。默认使用 Vapi 托管的远程服务器（仅需 API key），也支持本地 stdio 运行（npx 安装）。文档查阅类旧工具已标记弃用，最早移除日期为 2027 年 4 月 9 日。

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

- 托管远程服务器 https://mcp.vapi.ai/mcp，无需安装运行
- 工具覆盖助手、呼叫、电话号码、自定义工具、模拟测试全流程
- 支持本地 stdio 服务器（npx @vapi-ai/mcp-server）
- 提供 Agent Skills 格式的可复用指令目录

## 适用场景

- 在 Claude Code/Cursor 等客户端中用自然语言管理 Vapi 语音助手
- 通过对话发起预约提醒等外呼电话
- 用模拟场景批量测试语音助手表现

## 场景标签

 · 领域:AI 基础设施/MCP 工具服务器

## 证据(README 行号)

> L3: Build AI voice assistants and phone agents with Vapi from any agent or app that speaks the Model Context Protocol.
> L86: npx -y @vapi-ai/mcp-server
> L114: |Tool|Description|Details|

## 星数曲线

```mermaid
xychart-beta
    title "VapiAI/mcp-server 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-19 58 → 2026-12-18 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `daec9c739c6d` · [字段定义](../../DATASET.md)*
