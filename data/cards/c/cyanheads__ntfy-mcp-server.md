# cyanheads/ntfy-mcp-server

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/cyanheads/ntfy-mcp-server) · [官网](https://www.npmjs.com/package/ntfy-mcp-server) · 个人维护

**让 MCP 客户端发送与管理 ntfy 推送通知的服务器**

基于 TypeScript 的 MCP 服务器，把 ntfy 推送通知服务接入支持 MCP 的 AI 客户端：提供发布/更新消息、清除/删除消息、轮询主题缓存消息、查询 emoji 标签短码四个工具及一个主题快照资源。支持 stdio 与 Streamable HTTP 传输、多服务器鉴权（bearer/basic）、敏感操作前用户确认、类型化错误码与配额上报，附带面向 agent 的使用技能文档。公网 ntfy.sh 无账号即可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个工具：发布/管理/轮询消息与 emoji 标签查询
- stdio 与 Streamable HTTP 双传输，可插拔鉴权（none/jwt/oauth）
- 敏感操作（清除/删除、email/call/动作按钮发布）前强制用户确认
- 类型化错误原因码与每日配额（limit/remaining）上报

## 适用场景

- 让 Claude Code 等客户端代为向手机发送提醒推送
- 通过对话查询与重放某主题的历史通知
- 为 agent 搭建带确认机制的通知动作通道

## 场景标签

 · 领域:LLM 基础设施/MCP 工具服务

## 证据(README 行号)

> L2:  Send, manage, and replay ntfy push notifications via MCP. STDIO or Streamable HTTP.
> L13: Push notifications to your phone or desktop through ntfy. Publish, update, and manage notifications, poll a topic's
> L80: Built on `@cyanheads/mcp-ts-core`: stdio and Streamable HTTP transports, pluggable auth (`none` / `jwt` / `oauth`),

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/ntfy-mcp-server 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-13", "2026-12-18", "2026-12-22"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-23 26 → 2026-12-22 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8cc963f346f6` · [字段定义](../../DATASET.md)*
