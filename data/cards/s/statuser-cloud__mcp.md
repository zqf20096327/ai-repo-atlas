# statuser-cloud/mcp

⭐ 24 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/statuser-cloud/mcp) · [官网](https://statuser.cloud) · 组织维护

**Statuser 监控服务的 MCP 服务器：让 AI 客户端直接管理账号**

Statuser（服务监控/状态页平台）的官方 MCP 服务器，将 Statuser 公开 API 封装为 100+ 个工具，分 8 个工具组（账号、项目、监控、事件、状态页、通知等），供 Claude Code、Cursor、VS Code、Windsurf 等 MCP 客户端调用。支持两种接入：托管地址 https://mcp.statuser.cloud（Bearer key 认证），或本地 npx 运行（需 Node.js 22.19+ 与 STATUSER_API_KEY 环境变量，本地模式才支持上传本地文件）。默认阻止写操作，需 confirm:true 或 STATUSER_ALLOW_WRITE 放开；不支持 SSE 传输与仅 OAuth 的客户端。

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

- 100+ 工具分 8 组，可按 toolsets 参数裁剪以减少上下文与 token
- 托管地址接入无需安装，本地 npx 运行无需全局安装与 Docker
- 写操作默认阻断，逐次 confirm 或环境变量放行
- 已收录于官方 MCP 注册表 io.github.statuser-cloud/mcp，支持 MCP-deeplink 一键安装

## 适用场景

- 在 Claude Code/Cursor 里用自然语言查看服务器监控状态与事件诊断
- 通过 AI 客户端在状态页发布事件报告和维护窗口
- 用 AI 生成事件摘要并配置通知规则

## 场景标签

 · 领域:运维监控/LLM基础设施

## 证据(README 行号)

> L10: MCP-сервер для управления Statuser из ИИ-клиента — Claude Code, Cursor, VS Code, Windsurf, Claude Desktop и любого 
> L197: Более 100 инструментов разбиты на **8** логических групп. По умолчанию включены все; оставить только нужные можно 
> L232: API-ключ Statuser даёт полный доступ к аккаунту, поэтому MCP-сервер по умолчанию блокирует все инструменты, которы

## 星数曲线

```mermaid
xychart-beta
    title "statuser-cloud/mcp 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c31665f68f0f` · [字段定义](../../DATASET.md)*
