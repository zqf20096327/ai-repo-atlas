# proxy-intell/facebook-ads-library-mcp

⭐ 342 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/proxy-intell/facebook-ads-library-mcp) · [官网](https://useproxy.dev/) · 组织维护

**把 Meta 广告库接入 AI 助手的 MCP 服务器**

开源 Model Context Protocol 服务器，将 Claude、Cursor 等 AI 客户端连接到 Meta Ad Library，可查询任一品牌在 Facebook/Instagram/Messenger/Audience Network 上投放的广告，支持按关键词搜索所有广告主、按国家/格式/日期/状态过滤，并对图片与视频广告素材做分析。数据通过 ScrapeCreators API 获取（每次调用消耗积分），视频拆解依赖 Gemini API。另提供 useproxy.dev 托管版，覆盖 Meta/Google/LinkedIn/TikTok 四个广告库且免 API key。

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

- 品牌名直查当前在投广告：文案、素材、上线日期、平台、EU 广告曝光
- 关键词跨广告主搜索，min_duration_days 保留长跑广告并按时长/最新排序
- 通过 Gemini 做视频广告分镜拆解：画面、字幕、配音转录、hook 与节奏
- 内置 11 个研究 playbook（UGC 脚本、竞品拆解、选品验证、广告审计等）

## 适用场景

- 让 Claude/Cursor 分析竞品当前投放的全部广告素材
- 按关键词找出谁在投放某类产品的广告
- 定期拉取品牌广告，对比新增与停止投放的变化
- 基于跑得最久的广告生成 UGC 脚本与创意简报

## 场景标签

 · 领域:营销/广告分析工具

## 证据(README 行号)

> L27: **Facebook Ads Library MCP** is an open-source Model Context Protocol server that connects Claude, Cursor and other
> L8: > **Proxy (useproxy.dev) is the free hosted version of this server.** One connection gives ChatGPT, Claude, Cursor a

## 星数曲线

```mermaid
xychart-beta
    title "proxy-intell/facebook-ads-library-mcp 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 329 --> 343
    line [332, 330, 331, 332, 334, 335, 337, 338, 339, 340, 341, 342, 342]
```

2026-11-28 332 → 2026-12-27 342（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2087d89fba7f` · [字段定义](../../DATASET.md)*
