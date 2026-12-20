# TrillionxLabs/TrillFlix

⭐ 3 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/TrillionxLabs/TrillFlix) · 组织维护

**本地优先的追剧发现与片单应用，可经 MCP 接入 AI 助手**

TrillFlix 是一个运行在 localhost:4310 的本地 Web 应用，提供流媒体内容发现、片单管理（Queue/Watching/Seen/Dropped）、区域可看性查询、二维码跨设备交接、防剧透 Co-Pilot 追剧进度等，数据来自 TMDB 与 OMDb 的单向查询。零 npm 依赖，直接以 Node.js 运行。AI 部分通过本地 stdio MCP 服务器把片单与口味档案（taste.md）暴露给 Claude、Cursor、Codex、Gemini 等 agent，用紧凑 brief 端点降低 token 消耗；应用本身不内置模型，AI 能力依赖用户自选的外部 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 stdio MCP 服务器（mcp/server.mjs）连接外部 AI agent，不存放 API key
- agent brief 端点将 62 部片库上下文压缩到约 840 tokens
- 零 npm 依赖，Node.js v18+ 直接运行，无构建步骤
- 基于 TMDB/OMDb 的单向元数据查询与区域流媒体可看性

## 适用场景

- 管理个人跨 Netflix/Hulu/Prime 等平台的追剧片单
- 让 AI 助手根据口味档案推荐当前区域正在流媒体上映的内容
- 追剧时让 agent 提供不剧透的剧情回顾

## 场景标签

 · 领域:消费者应用/影视娱乐工具

## 证据(README 行号)

> L15: Streaming algorithms optimize for retention, not your taste. **TrillFlix** gives you a calm, cinema-grade local web
> L111: TrillFlix stays running locally. Your agent talks to it through a small, zero-dependency `stdio` MCP server (`mcp/

## 星数曲线

```mermaid
xychart-beta
    title "TrillionxLabs/TrillFlix 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `b32ba3d35b22` · [字段定义](../../DATASET.md)*
