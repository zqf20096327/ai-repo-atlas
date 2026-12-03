# VapiAI/mcp-server

⭐ 58 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/VapiAI/mcp-server) · [官网](https://vapi.ai/) · 组织维护

**让任意 MCP 客户端接入 Vapi 构建语音助手与电话 Agent 的服务器**

Vapi 官方的 Model Context Protocol 服务器，将 Vapi 平台能力封装为 29 个工具供 MCP 客户端调用：助手 CRUD、发起/查询外呼电话、电话号码与自定义工具管理、公共技能检索、以及针对语音助手的模拟测试套件。支持官方托管端点（Bearer API key 认证）和本地 stdio 运行（npx 启动，需设置 VAPI_TOKEN）。提供 Codex、Claude Code、Claude Desktop、Cursor 等客户端的配置示例；工具输入校验基于 Vapi 公开 OpenAPI 规范的本地快照。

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

- 提供托管端点 mcp.vapi.ai/mcp，无需本地安装即可接入
- 29 个工具覆盖助手、外呼、电话号码、函数工具与模拟测试
- 支持动态变量注入（{{variableName}}）与默认日期时间变量
- 本地 stdio 服务器经 npx 运行，与托管端点使用同一套工具

## 适用场景

- 在 Claude Code/Cursor 等 MCP 客户端中创建和管理 Vapi 语音助手
- 通过对话发起外呼电话（如预约提醒）
- 为语音助手配置模拟来电测试脚本与评估

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Build AI voice assistants and phone agents with Vapi from any agent or app that speaks the Model Context Protocol.
> L7: **You don't need to clone, install or run anything.** Vapi hosts this server for you:
> L110: npx -y @vapi-ai/mcp-server

## 星数曲线

```mermaid
xychart-beta
    title "VapiAI/mcp-server 星数(近 2 点)"
    x-axis ["2026-10-31", "2026-12-03"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-10-31 58 → 2026-12-03 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `264a10dc630a` · [字段定义](../../DATASET.md)*
