# GMS64260/mcp-glpi

⭐ 42 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/GMS64260/mcp-glpi) · 个人维护

**让 AI 助手通过 MCP 操作 GLPI 工单系统的服务器**

面向 GLPI IT 服务管理套件的 Model Context Protocol 服务器，向 Claude Desktop、Claude Code、Cursor、Open WebUI 等 MCP 客户端提供 48 个工具（9 个工具集），覆盖工单、问题、变更、资产、用户、知识库的查询与写入操作。输出为紧凑 JSON 以适配模型上下文窗口；写工具带注解，可用环境变量切换只读模式；支持 stdio 与 streamable HTTP 两种传输，含重试、会话恢复与自签名 CA 配置。v3 的 50 个工具名保留为隐藏别名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 48 个工具覆盖工单/变更/资产/知识库等 GLPI 对象
- 写工具带 readOnlyHint/destructiveHint 注解，支持一键只读模式
- 支持 stdio 与 streamable HTTP 两种传输及 Bearer 令牌认证
- 内置指数退避重试与 401 会话重开机制

## 适用场景

- 让 Claude Desktop 查询和创建 GLPI 工单
- 通过 Open WebUI 集成 ITSM 工单操作工具
- 以只读模式安全地让 AI 检索 IT 服务数据

## 场景标签

 · 领域:IT 运维/服务管理

## 证据(README 行号)

> L3: A Model Context Protocol server for
> L6: WebUI, any MCP client) 46 tools over the GLPI REST API: tickets and their
> L16: ## Install and configure

## 星数曲线

```mermaid
xychart-beta
    title "GMS64260/mcp-glpi 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-22", "2026-12-24"]
    y-axis "stars" 35 --> 44
    line [36, 37, 38, 40, 42, 43, 42, 42]
```

2026-11-25 36 → 2026-12-24 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4aaf34203f98` · [字段定义](../../DATASET.md)*
