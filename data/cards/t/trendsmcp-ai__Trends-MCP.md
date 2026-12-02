# trendsmcp-ai/Trends-MCP

⭐ 51 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/trendsmcp-ai/Trends-MCP) · [官网](https://trendsmcp.ai/) · 组织维护

**为 AI agent 提供 27 个平台趋势数据的 MCP 服务器**

以 MCP 协议对外提供 53 个数据集：来自 Google、TikTok、YouTube、Amazon、Reddit 等 27 个平台的搜索热度、增长、实时榜单与相关内容。提供 6 个工具（时间序列、增长、实时榜单、上下文、热门帖子、用量查询），数据归一化为 0–100 指数。默认为托管 HTTP 服务（单一 Bearer API key），仓库内另有 stdio 适配器（pip 安装，仅暴露 3 个工具）。按月请求量分 Free/Starter/Pro/Business 计费，并有按量付费积分包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个数据集覆盖 27 个平台，单一 MCP 连接与单一 API key
- 6 个 MCP 工具：历史时间序列、点对点增长、实时榜单、上下文、热门帖子、用量查询
- 同一工具名称在 MCP 与 REST API（POST + Bearer key）下均可调用
- 托管 HTTP 为默认路径，仓库提供仅含 3 个工具的本地 stdio 适配器

## 适用场景

- 让 agent 对比一个关键词在多个平台近 6 个月的增长
- 在对话中查询当前 Google/TikTok/YouTube 的实时热门榜单
- 获取某关键词在社媒/新闻/预测市场的当前相关帖子和讨论
- 以 REST API 在非 MCP 环境中按请求调用趋势数据

## 场景标签

 · 领域:数据服务/AI agent 工具

## 证据(README 行号)

> L5: Live trend data for AI agents: 53 data sets from 27 platforms, including Google, TikTok, YouTube, Amazon, Reddit, Pi
> L48: Hosted MCP at `https://api.trendsmcp.ai/mcp`. Same Bearer key for `POST https://api.trendsmcp.ai/api`. This repo al

## 星数曲线

```mermaid
xychart-beta
    title "trendsmcp-ai/Trends-MCP 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-26", "2026-12-02"]
    y-axis "stars" 43 --> 52
    line [44, 47, 48, 49, 51, 51]
```

2026-10-30 44 → 2026-12-02 51（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `67f9626c0114` · [字段定义](../../DATASET.md)*
