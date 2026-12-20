# GetStream/agent-skills

⭐ 36 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/GetStream/agent-skills) · 组织维护

**给 AI 编码代理接入 Stream 聊天/视频/动态/审核开发的技能集**

面向 AI 编码代理的 Stream 产品技能集合，按 Chat、Video、Activity Feeds、Moderation、Agents 等产品组织 Markdown 指令文件，代理据此获取对应产品与平台（React/Next.js、React Native、Swift、Kotlin、Flutter、Unity、Unreal 及 7 种服务端语言）的集成指导。通过 MCP 服务器以 Stream 账号登录后，代理可列出用户的 Stream 应用并调用 Stream API；配合 getstream CLI 执行数据查询、应用配置与文档检索。提供 Claude Code、Cursor、Gemini CLI、Antigravity 插件安装方式，及通用 CLI 安装途径。注意插件不含 getstream CLI，需要时由技能请求安装脚本完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按产品组织的技能路由（/stream 路由到具体产品技能）
- Stream MCP 服务器支持登录账号后由代理调用 Stream API
- 支持 Claude Code、Cursor、Gemini CLI、Antigravity 等多种代理宿主安装
- 含 SDK 只读安全审计技能（160 项显式检查与校准报告）

## 适用场景

- 用 AI 编码代理在多平台上集成 Stream Chat 或 Video
- 让代理查询 Stream 应用实时数据并配置应用
- 规划 Feeds v2 到 v3 的迁移
- 对 SDK 或库执行只读安全审计

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Build with Stream Chat, Video, Activity Feeds, Moderation, and Agents from your AI coding agent. Skills are organize
> L56: |`/stream`|Start here: routes requests to the right product skill, runs `getstream` CLI commands for data queries, 

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/agent-skills 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 20 --> 37
    line [21, 22, 34, 36, 36]
```

2026-11-21 21 → 2026-12-20 36（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ae7ce6813f54` · [字段定义](../../DATASET.md)*
