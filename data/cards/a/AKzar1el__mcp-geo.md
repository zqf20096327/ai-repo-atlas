# AKzar1el/mcp-geo

⭐ 75 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AKzar1el/mcp-geo) · [官网](https://github.com/AKzar1el/mcp-geo/blob/main/docs/ai-visibility-audit-methodology.md) · 个人维护

**给 SEO 从业者测量品牌在 AI 引擎中提及与引用的 MCP 服务器**

开源、可自托管的 MCP 服务器，用于测量品牌在 ChatGPT、Claude、Gemini、Perplexity 等 AI 问答界面上的提及与来源引用。工作流程为三步：track_brand 建立品牌与提示词，refresh_brand 触发扫描，check_visibility/get_citations 查看分数与证据；另提供竞品份额对比、分数不确定性上下界、提示词集可比性警告、未测量引擎原因标注等审计机制。本地 stdio 运行，需用户自备各引擎 API key，扫描可能产生费用；亦支持 Cloudflare 托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 track_brand/refresh_brand/check_visibility/get_citations/compare_competitors 等 MCP 工具
- 分数不确定性上下界与 per-engine 可用/预期提示词数分解
- 提示词集可比性、配置可比性警告与未测量引擎原因关联
- 区分品牌提及（engines_mentioned_in）与品牌链接出现（engines_with_brand_link）

## 适用场景

- 跟踪品牌在多个 AI 问答引擎中的提及与引用情况
- 与竞品按引擎对比提及份额并抽取证据样本
- 审计扫描覆盖缺口、历史身份变更与提示词集更替的影响

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: **mcp-geo** is a free, self-hostable MCP server for measuring brand mentions and, where providers return them, sour
> L55: Runs locally over stdio with your own API keys. Brands, scan history, and cached responses are stored on your machi
> L57: **Runtime:** Node.js 22.13+ (CI exercises Node 22 and 24).

## 星数曲线

```mermaid
xychart-beta
    title "AKzar1el/mcp-geo 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 58 --> 77
    line [59, 60, 62, 64, 65, 66, 67, 70, 68, 66, 68, 69, 72, 73, 72, 76, 75]
```

2026-12-02 59 → 2026-12-31 75（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `542aa38fe607` · [字段定义](../../DATASET.md)*
