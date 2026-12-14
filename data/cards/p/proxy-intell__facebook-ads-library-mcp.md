# proxy-intell/facebook-ads-library-mcp

⭐ 340 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/proxy-intell/facebook-ads-library-mcp) · [官网](https://useproxy.dev/) · 组织维护

**把 Meta 广告库接入 Claude/Cursor 等 MCP 客户端的查询服务器**

开源的 Model Context Protocol 服务器，连接 Claude、Cursor 等 AI 助手到 Meta Ad Library，支持按品牌查询在投广告、按关键词搜索全部广告主、按投放时长筛选长期广告，并通过 Gemini 对视频广告做分镜与口播转录分析。提供两种使用方式：useproxy.dev 托管版（免费额度、无 API key、覆盖 Meta/Google/LinkedIn/TikTok）和自托管版（仅 Meta，需 ScrapeCreators 付费数据 key，视频分析需 Gemini key，支持 Python 或 Docker 运行，HTTP 模式强制设置 16+ 位令牌）。内置 11 个研究 playbook。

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

- 按品牌与关键词查询 Meta Ad Library，支持国家/格式/日期/状态过滤
- min_duration_days 筛选长期投放广告，追踪品牌广告的新增与停止
- 通过 Gemini 对视频广告做分镜、屏幕文字与口播转录分析
- 11 个内置研究 playbook（UGC 脚本、竞品拆解、广告审计等）

## 适用场景

- 在 AI 对话中调研竞品当前的 Facebook/Instagram 广告投放
- 按关键词找出在某个利基投放广告的全部广告主
- 对比多个品牌的广告量、信息主题与创意策略
- 批量生成基于真实广告的 UGC 脚本与创意简报

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L25: **Facebook Ads Library MCP** is an open-source Model Context Protocol server that connects Claude, Cursor and other
> L63: |Ad libraries|Meta, Google, LinkedIn and TikTok (EU) in one server|Meta (Facebook, Instagram) only|
> L150: - An API key for an ads data provider, set as `SCRAPECREATORS_API_KEY` (see configuration below). Without one, the

## 星数曲线

```mermaid
xychart-beta
    title "proxy-intell/facebook-ads-library-mcp 星数(近 14 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 327 --> 341
    line [328, 330, 332, 331, 332, 330, 331, 332, 334, 335, 337, 338, 339, 340]
```

2026-11-15 328 → 2026-12-14 340（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `a6b61a173572` · [字段定义](../../DATASET.md)*
