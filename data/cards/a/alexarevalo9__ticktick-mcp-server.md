# alexarevalo9/ticktick-mcp-server

⭐ 73 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alexarevalo9/ticktick-mcp-server) · 个人维护

**让 AI 助手通过 MCP 管理 TickTick 任务与项目的服务器**

对接 TickTick API 的 MCP 服务器，向 AI 助手（如 Claude Desktop）暴露 16 个工具：任务与项目的增删改查、子任务管理、优先级/提醒/重复规则设置、批量更新、收件箱与已完成任务查询、用户信息获取。采用 OAuth2 认证，需在 TickTick 开发者平台注册应用获取凭据。通过 stdio 本地运行，凭据保存在本机环境。README 列明两个已知接口问题及 workaround。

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

- 16 个 MCP 工具覆盖任务/项目全生命周期操作
- 完整 OAuth2 认证流程与 .env 凭据管理
- 每个工具独立 Zod schema，同一 schema 用于描述与校验
- 支持 NPX、Smithery 自动安装与 Docker 构建三种途径

## 适用场景

- 通过 Claude Desktop 用自然语言管理 TickTick 待办任务
- 批量创建/更新/删除任务实现自动化整理
- 查询指定日期范围内的已完成任务做复盘

## 场景标签

 · 领域:生产力/任务管理集成

## 证据(README 行号)

> L5: MCP Server for the TickTick API, enabling AI assistants to manage tasks and projects.
> L176: - **It runs on your machine.** The server uses stdio, so your credentials stay in your own environment. The tradeo

## 星数曲线

```mermaid
xychart-beta
    title "alexarevalo9/ticktick-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 72 --> 74
    line [73, 73]
```

2026-11-27 73 → 2026-12-26 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1074f4eea721` · [字段定义](../../DATASET.md)*
