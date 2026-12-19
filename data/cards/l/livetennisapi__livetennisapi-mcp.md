# livetennisapi/livetennisapi-mcp

⭐ 125 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/livetennisapi/livetennisapi-mcp) · [官网](https://docs.livetennisapi.com) · 组织维护

**给 MCP 客户端中的 LLM agent 提供实时网球比分与赔率的 MCP 服务器**

Live Tennis API 的 MCP 服务器，向 Claude、Cursor、Zed、Codex 等 MCP 客户端暴露约 25 个只读工具：进行中/即将开始的比赛、比分、球员、赛程、排名、赔率、比赛统计，以及 1968–2022 历史战绩档案与模型胜率分析。按 FREE/BASIC/PRO/ULTRA 四档计划分级开放工具，遇档位限制时以普通结果返回可读的升级说明而非错误；提供 stdio（密钥留在本地）与托管 Streamable-HTTP 两种端点。分发方式为 npx 按需拉取，需 Node 20+ 与 API key。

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

- 约 25 个只读 MCP 工具，覆盖实时比分、赔率、排名、统计与 1968–2022 历史档案
- 档位感知：命中计划限制时返回可读说明与升级指引，check_api_status 可诊断 key 所在档位
- 支持 stdio 本地运行（key 不离开本机）与托管 Streamable-HTTP 端点
- 附带 polymarket-tennis Agent Skill，提供市场对齐与结算规则参考（仅观察，不下单）

## 适用场景

- 在 Claude/Cursor 中直接问询正在进行的网球比赛比分与胜负概率
- 查询球员排名、交手记录与历史大满贯成绩做数据研究
- 体育交易场景下结合 Polymarket/Kalshi 规则核对网球市场数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **MCP server for the Live Tennis API.**
> L9: statistics, charting and model win-probability tools are included, and require
> L51: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "livetennisapi/livetennisapi-mcp 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-07", "2026-12-14", "2026-12-19"]
    y-axis "stars" 124 --> 130
    line [129, 126, 125, 126, 125, 125]
```

2026-11-20 129 → 2026-12-19 125（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `01dacb8567f3` · [字段定义](../../DATASET.md)*
