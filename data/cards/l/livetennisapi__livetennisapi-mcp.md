# livetennisapi/livetennisapi-mcp

⭐ 125 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/livetennisapi/livetennisapi-mcp) · [官网](https://docs.livetennisapi.com) · 组织维护

**让 Claude/Cursor 等 MCP 客户端读取实时网球比分、赔率与胜率的 MCP server**

面向 Live Tennis API 的 MCP server：将实时比分、赛程、球员与赛事检索、1968–2022 历史档案与 H2H、赔率、排名、比赛统计、击球级 charting 及模型胜率封装为约 25 个只读工具（全部 GET）。数据按 FREE/BASIC/PRO/ULTRA 四档订阅分级，配额按分钟/日限制；遇配额墙时返回可读的升级提示而非裸 403。通过 npx 以 stdio 本地运行（密钥留在本机），也提供托管 Streamable-HTTP 端点与自托管 systemd 脚本。要求 Node 20+。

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

- 约 25 个只读工具覆盖实时比分、赔率、排名、历史档案、模型胜率
- 分层感知：超档时以正常结果返回所需档位与升级指引
- stdio 本地运行保 key 不出本机，另提供托管 HTTP 端点与自托管脚本
- 附带 Claude Code 插件与 polymarket-tennis Agent Skill

## 适用场景

- 在 Claude 里直接问正在进行的比赛比分与球员近期战绩
- 查询跨时代 H2H 与 1968 年以来的比赛档案
- 获取比赛赔率与模型胜率辅助分析

## 场景标签

 · 领域:体育数据/API 工具接入

## 证据(README 行号)

> L5: **MCP server for the Live Tennis API.**
> L7: Give Claude, Cursor, Zed or any MCP client live tennis scores, players and
> L9: statistics, charting and model win-probability tools are included, and require

## 星数曲线

```mermaid
xychart-beta
    title "livetennisapi/livetennisapi-mcp 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-14", "2026-12-30"]
    y-axis "stars" 124 --> 127
    line [125, 126, 125, 125]
```

2026-12-01 125 → 2026-12-30 125（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `17f7d85c9e22` · [字段定义](../../DATASET.md)*
