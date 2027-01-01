# VapiAI/mcp-server

⭐ 58 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/VapiAI/mcp-server) · [官网](https://vapi.ai/) · 组织维护

**让 MCP 客户端通过协议管理 Vapi 语音助手与电话代理**

Vapi 官方 MCP 服务器：暴露读取文档、管理助手、发起/查询呼叫、配置电话号码、函数调用工具与模拟测试等工具，使支持 Model Context Protocol 的 agent 或应用可操作 Vapi。提供托管远程端点（无需安装，配 Bearer API key）与本地 stdio 运行（npx 启动 npm 包）。知识类旧工具已标记弃用，统一迁往 read_vapi；Call Health 相关 8 个工具默认关闭需环境变量开启，且仅限美国区域。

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

- 托管远程端点 mcp.vapi.ai/mcp，无需克隆安装即可连接
- 工具覆盖助手 CRUD、呼叫发起、号码路由、模拟测试套件
- read_vapi 工具查询 Vapi 工作流、文档与 API 形状
- 弃用工具保留至最早 2027-04-09 并提供迁移说明

## 适用场景

- 在 Claude Code/Cursor 等客户端里用对话管理 Vapi 语音助手
- 通过 agent 发起定时外呼提醒或客服呼叫
- 为语音助手批量运行模拟通话测试与评估

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Build AI voice assistants and phone agents with Vapi from any agent or app that speaks the Model Context Protocol.
> L86: npx -y @vapi-ai/mcp-server

## 星数曲线

```mermaid
xychart-beta
    title "VapiAI/mcp-server 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-03 58 → 2027-01-01 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5fd63eba8e68` · [字段定义](../../DATASET.md)*
