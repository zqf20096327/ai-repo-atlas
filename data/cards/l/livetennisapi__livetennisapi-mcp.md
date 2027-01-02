# livetennisapi/livetennisapi-mcp

⭐ 126 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/livetennisapi/livetennisapi-mcp) · [官网](https://docs.livetennisapi.com) · 组织维护

**给 MCP 客户端接入实时网球比分、赔率与胜率预测的 MCP 服务器**

Live Tennis API 的 MCP 服务器，让 Claude、Cursor、Zed 等 MCP 客户端获取 ATP、WTA、Challenger、ITF 与青少年赛事的实时比分、赛程、球员与排名，并提供赔率、逐分统计、charting 与模型胜率工具（需 ULTRA 付费计划）。按 FREE/BASIC/PRO/ULTRA 四档订阅分级开放工具，超档调用返回解释性结果而非报错。通过 npx 按需运行，需 Node 20+ 与 API key，另有托管 HTTP 端点与自托管脚本。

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

- 28 个工具覆盖实时比分、1968–2022 历史档案、赔率与模型胜率分析
- tier awareness：超计划调用以普通结果返回升级说明而非错误
- 支持 stdio 本地运行（key 不出本机）与托管 Streamable-HTTP 端点
- 附带 Polymarket/Kalshi 网球交易数据的 observe-only Agent Skill

## 适用场景

- 在 Claude/Cursor 里查询正在进行的比赛比分与统计
- 让 AI 助手回答历史交手记录与大满贯档案问题
- 获取比赛的赔率与模型胜概率用于研究
- 结合 Polymarket/Kalshi 规则观察网球交易市场

## 场景标签

 · 领域:体育数据/LLM 工具接入

## 证据(README 行号)

> L5: **MCP server for the Live Tennis API.**
> L9: statistics, charting and model win-probability tools are included, and require
> L251: - Requires Node 20+.

## 星数曲线

```mermaid
xychart-beta
    title "livetennisapi/livetennisapi-mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-14", "2027-01-02"]
    y-axis "stars" 124 --> 127
    line [125, 126, 125, 125]
```

2026-12-04 125 → 2027-01-02 125（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `30e907bf3d2f` · [字段定义](../../DATASET.md)*
