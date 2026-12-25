# GetStream/agent-skills

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/GetStream/agent-skills) · 组织维护

**为 AI 编码代理提供 Stream Chat/Video/Feeds/Moderation 技能包**

面向 AI 编码代理的 Stream 产品技能集合：以 Markdown 指令形式提供 /stream 路由及 chat、video、feeds、moderation、agents、security-audit 六个产品技能，覆盖 React/Next.js、React Native、Swift、Kotlin、Flutter、Unity、Unreal 客户端 SDK 与 7 种服务端语言。配套 hosted MCP 服务器（mcp.getstream.io）经 Stream 账号登录后可列出应用并调用 Stream API；数据查询依赖 getstream CLI（不随插件安装）。支持 Claude Code、Cursor、Gemini CLI、Antigravity 及通用代理安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个产品技能按产品组织，覆盖 7 服务端语言与多平台客户端 SDK
- Hosted MCP 服务器（mcp.getstream.io）登录后调用 Stream API
- 支持 Claude Code、Cursor、Gemini CLI、Antigravity 与任意代理（经 Stream CLI）安装
- /stream-security-audit 提供 160 项只读检查与覆盖率清单

## 适用场景

- 在 React/iOS/Android 等平台集成 Stream Chat 消息或从 Sendbird 迁移
- 搭建视频通话、直播间、语音房并做上线前集成审查
- 通过代理配置审核规则、黑名单与 webhook 签名校验
- 对任意 SDK 做只读安全审计并生成报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Build with Stream Chat, Video, Activity Feeds, Moderation, and Agents from your AI coding agent. Skills are organize
> L86: Skills are Markdown instructions and supporting files. The Stream MCP server is hosted by Stream at `https://mcp.ge

## 星数曲线

```mermaid
xychart-beta
    title "GetStream/agent-skills 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 20 --> 38
    line [21, 22, 34, 36, 37, 37]
```

2026-11-26 21 → 2026-12-25 37（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ff1e7af4c1b1` · [字段定义](../../DATASET.md)*
