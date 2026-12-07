# proxy-intell/facebook-ads-library-mcp

⭐ 337 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/proxy-intell/facebook-ads-library-mcp) · [官网](https://useproxy.dev/) · 组织维护

**把 Meta 广告库接入 Claude/Cursor 的 MCP 服务器**

开源 Model Context Protocol 服务器，将 Claude、Cursor 等 AI 客户端连接到 Meta Ad Library，支持按品牌名查询在投广告、按关键词全库搜索（可按国家/格式/日期/投放时长过滤），并让模型分析广告图片与视频素材。视频拆解依赖 Gemini API；广告数据经 ScrapeCreators 付费接口获取。提供 git clone 安装脚本、手动 venv 安装、Docker 与 Render 云部署，另有官方托管版（useproxy.dev）覆盖更多平台。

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

- 按品牌名或关键词检索 Meta Ad Library 在投广告，支持 min_duration_days 过滤长投广告
- 11 个内置研究 playbook（UGC 脚本、竞品拆解、广告审计等）
- 视频广告逐镜头拆解经由 Gemini，图片广告直接交给模型视觉分析
- 支持 Docker/Render 云部署为远程 MCP 服务器，HTTP 模式要求 16+ 位鉴权 token

## 适用场景

- 在 AI 对话中查询竞品当前投放的全部广告素材
- 按关键词寻找某品类下有哪些广告主
- 定期回查品牌广告，对比新增与停投条目
- 用长投广告作为 UGC 脚本与创意参考素材

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Facebook Ads Library MCP** is an open-source Model Context Protocol server that connects Claude, Cursor and other
> L64: |Setup and updates|None, managed for you|Python or Docker; `git pull` for updates|

## 星数曲线

```mermaid
xychart-beta
    title "proxy-intell/facebook-ads-library-mcp 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 317 --> 338
    line [318, 323, 326, 327, 328, 330, 332, 331, 332, 330, 331, 332, 334, 335, 337, 337]
```

2026-11-07 318 → 2026-12-07 337（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `378aaf5260cb` · [字段定义](../../DATASET.md)*
