# movieclaw/MovieClaw

⭐ 322 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/movieclaw/MovieClaw) · [官网](https://movieclaw.io) · 组织维护 · 中文 README

**AI 媒体服务器：一个容器替代整套家庭影音自动化栈**

自托管的家庭媒体服务器，单个容器内置播放/海报墙、订阅自动下载、索引器、字幕（含 AI 翻译）、成员请求管理，替代 Sonarr/Radarr/Prowlarr/Bazarr/Jellyseerr/Jellyfin 六件套。内置自主 AI Agent 可经 WeChat/Telegram/Discord/飞书对话操作库管理、订阅与升级规则；Agent 需在设置中接入任一 OpenAI 兼容端点，不接则其余功能照常。所有功能经统一 API 暴露给 mclaw CLI 与 MCP，供 ChatGPT、Claude 等外部 Agent 调用。发布名解析用大模型蒸馏的小 NER 模型，CPU 上约 3ms 一条。个人及家庭使用免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单容器整合播放、订阅下载、索引、字幕、成员管理全流程
- 内置 AI Agent 可对话式完成找片、做字幕、设升级规则
- 全部功能经 mclaw CLI 与 MCP 暴露给外部 Agent
- 蒸馏 NER 模型解析发布名，CPU 约 3ms，歧义进待确认队列

## 适用场景

- NAS 上自托管家庭影音库并自动追番订阅
- 在微信/Telegram 里一句话让 AI 找片、补字幕
- 给家人分配独立账号和可见库权限
- 用 Infuse 等第三方播放器直连服务器并同步进度

## 场景标签

`聊天机器人` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L98: MovieClaw puts an autonomous, general-purpose AI agent inside your media server.
> L112: The agent needs an LLM connected under **Settings → Model Providers** (any OpenAI-compatible
> L113: endpoint). Skip it and everything else still works. Teach it "skills" in plain Markdown:

## 星数曲线

```mermaid
xychart-beta
    title "movieclaw/MovieClaw 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 256 --> 328
    line [262, 263, 265, 267, 268, 269, 272, 273, 272, 274, 277, 278, 281, 287, 295, 298, 300, 303, 316, 322]
```

2026-12-02 262 → 2027-01-01 322（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3400f178e4e6` · [字段定义](../../DATASET.md)*
