# statuser-cloud/mcp

⭐ 24 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/statuser-cloud/mcp) · [官网](https://statuser.cloud) · 组织维护

**Statuser 监控服务的 MCP 服务器：让 AI 客户端直接管理监控与状态页**

Statuser 官方的 Model Context Protocol 服务器，把 Statuser 的公开 API 封装为 100 余个 MCP 工具，供 Claude Code、Cursor、VS Code、Windsurf 等 MCP 客户端调用。工具分 8 组，覆盖服务器监控、事件管理、状态页发布、通知规则与账户管理；支持远程 Streamable HTTP 接入和本地 npx 运行（需 Node.js 22.19+ 与 STATUSER_API_KEY）。默认阻止写入类工具，需 confirm 或环境变量放行；不支持 SSE 与纯 OAuth 客户端。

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

- 100+ 工具分 8 组，覆盖监控/事件/状态页/通知/账户
- 远程 https://mcp.statuser.cloud 与本地 npx 两种接入方式
- 写入类工具默认阻断，需 confirm:true 或 STATUSER_ALLOW_WRITE
- STATUSER_TOOLSETS 按组裁剪工具以减少上下文占用

## 适用场景

- 在 Claude Code 或 Cursor 里用自然语言查看服务器状态与事件
- 让 AI 助手代为发布状态页事件报告和维护窗口
- 仅给 AI 开放 monitors 组工具做只读巡检

## 场景标签

 · 领域:运维监控/MCP 基础设施

## 证据(README 行号)

> L10: MCP-сервер для управления Statuser из ИИ-клиента — Claude Code, Cursor, VS Code, Windsurf, Claude Desktop и любого 
> L12: С ним ассистент работает с вашим аккаунтом Statuser напрямую: смотрит состояние серверов, разбирает инциденты, публ
> L197: Более 100 инструментов разбиты на **8** логических групп. По умолчанию включены все; оставить только нужные можно 

## 星数曲线

```mermaid
xychart-beta
    title "statuser-cloud/mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-04 24 → 2027-01-02 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `668b3e9b9b7c` · [字段定义](../../DATASET.md)*
