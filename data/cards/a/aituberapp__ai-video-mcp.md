# aituberapp/ai-video-mcp

⭐ 10 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/aituberapp/ai-video-mcp) · [官网](https://aituber.app/mcp) · 组织维护

**AITuber 的远程 MCP 服务器：让 AI 助手生成并发布短视频**

托管于 mcp.aituber.app 的无状态远程 MCP 服务器（Cloudflare Worker，源码在本仓库），把 AITuber 的视频生成 API 以工具形式暴露给 AI 客户端。提供 13 个命名工具（创建/查询/导出/发布视频、音乐视频、语音与订阅查询等）及 4 个通用 API 工具，端点目录由 OpenAPI 定义生成。支持 OAuth 登录与 API key 两种认证；视频生成与导出消耗积分，导出与发布需付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个命名工具覆盖视频创建、导出、发布与订阅管理
- OAuth 浏览器登录与 API key（Bearer token）两种认证方式
- 支持 1,300+ AI 语音、27+ 视觉风格、最长 20 分钟视频
- 无状态 Worker 实现，端点目录由 OpenAPI 自动生成

## 适用场景

- 在 Claude Desktop 或 ChatGPT 里用一句话生成短视频并发布到 TikTok
- 用 API key 在 CI 或 cron 中自动批量生成视频
- 为 AI 数字人剧集生成带口型同步的对话视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Create AI-powered videos from your AI assistant. Generate narrated videos with visuals and synced captions, dramas a
> L106: The server exposes named tools for the common path and three generic tools for the rest of the API.
> L223: The server is a stateless Cloudflare Worker (`src/remote.ts`, source in this repo). It verifies your AITuber sign-

## 星数曲线

```mermaid
xychart-beta
    title "aituberapp/ai-video-mcp 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fcfdccf89ada` · [字段定义](../../DATASET.md)*
