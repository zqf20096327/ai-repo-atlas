# proxy-intell/facebook-ads-library-mcp

⭐ 342 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/proxy-intell/facebook-ads-library-mcp) · [官网](https://useproxy.dev/) · 组织维护

**连接 AI 助手查询 Meta 广告库的 MCP 服务器**

开源的 Model Context Protocol 服务器，将 Claude、Cursor 等 AI 客户端接入 Meta Ad Library，可按品牌查询在投广告、按关键词搜索广告主、追踪竞品广告变化，并通过 Gemini 对视频广告做逐场景拆解。提供两种形态：免费托管版（useproxy.dev，覆盖 Meta/Google/LinkedIn/TikTok 四个广告库，OAuth 登录、无 API key）和本仓库的自托管版（仅 Meta，需 ScrapeCreators API key，按调用付费）。支持 11 个内置研究 playbook，可用 Python 脚本、手动源码或 Docker 部署，也可部署到 Render 作为远程 MCP 服务器。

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

- MCP 协议接入 Claude Desktop/Code、Cursor、ChatGPT 等 AI 客户端
- 按品牌查询广告、按关键词搜索、基于 min_duration_days 筛选长投广告
- 通过 Gemini 对视频广告做场景、字幕、旁白逐段拆解
- 11 个内置研究 playbook 与竞品广告新增/停止追踪

## 适用场景

- 在 AI 对话中调研竞品在 Meta 系平台的在投广告
- 按关键词找到投放某类产品的广告主并按国家/格式筛选
- 跟踪竞品广告的新增与下线变化
- 基于长投广告生成 UGC 脚本与创意拆解

## 场景标签

 · 领域:营销/广告情报工具

## 证据(README 行号)

> L27: **Facebook Ads Library MCP** is an open-source Model Context Protocol server that connects Claude, Cursor and other
> L78: |Setup and updates|None, managed for you|Python or Docker; `git pull` for updates|
> L79: |Best for|Marketers, agencies, teams|Developers who want to change the code|

## 星数曲线

```mermaid
xychart-beta
    title "proxy-intell/facebook-ads-library-mcp 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-26", "2026-12-29"]
    y-axis "stars" 329 --> 343
    line [330, 331, 332, 334, 335, 337, 338, 339, 340, 341, 342, 342]
```

2026-11-30 330 → 2026-12-29 342（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8e1f0d948c9f` · [字段定义](../../DATASET.md)*
