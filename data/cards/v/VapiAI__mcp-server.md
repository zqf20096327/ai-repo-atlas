# VapiAI/mcp-server

⭐ 58 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/VapiAI/mcp-server) · [官网](https://vapi.ai/) · 组织维护

**让任意 MCP 客户端接入 Vapi 构建语音助手与电话 agent**

Vapi 官方提供的 MCP 服务器，封装 31 个工具，使支持 Model Context Protocol 的客户端（Claude Code、Codex、Cursor、VS Code 等）能通过自然语言管理 Vapi 语音 agent 平台：创建/更新助手、发起外呼、管理电话号码、自定义函数工具、搜索公开技能，以及对助手运行模拟测试与目标/通话健康分析。默认使用 Vapi 托管的远程服务器（仅需 API key），也可经 npx 在本地以 stdio 运行；本地开发需 npm 环境与构建测试脚本。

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

- 31 个 MCP 工具覆盖助手、外呼、号码、函数工具与模拟测试管理
- 提供托管远程服务器（Streamable HTTP），无需本地安装
- 支持 create_call 中的动态变量注入与默认日期/时间变量
- Goals 与 Call Health 工具默认关闭，需环境变量开启

## 适用场景

- 在 Claude Code/Cursor 中对话式管理 Vapi 语音助手
- 通过 agent 发起和管理外呼（如预约提醒）
- 用模拟调用者批量测试语音助手的应答表现
- 查询 Vapi 文档获取当前接口用法

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Build AI voice assistants and phone agents with Vapi from any agent or app that speaks the Model Context Protocol.
> L110: npx -y @vapi-ai/mcp-server
> L228: The catalog contains 31 tools. Simulation lists default to 50 results.

## 星数曲线

```mermaid
xychart-beta
    title "VapiAI/mcp-server 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-07 58 → 2026-12-07 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `01d1c9e8eaba` · [字段定义](../../DATASET.md)*
