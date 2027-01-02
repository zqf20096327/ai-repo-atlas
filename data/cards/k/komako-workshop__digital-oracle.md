# komako-workshop/digital-oracle

⭐ 1,185 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/komako-workshop/digital-oracle) · [官网](https://oracle.komako.me) · 组织维护

**给 AI agent 的宏观与市场价格数据技能：34 个免密钥数据源 + MCP 服务器**

面向 AI agent 的预测市场与宏观经济数据工具：零依赖（标准库实现）的 MCP 服务器与 CLI，聚合 34 个免 API key 的数据源（Polymarket、Kalshi、FRED、CFTC、GPU/LLM 价格、上海金溢价、航运等），生成带日期的 signal card（含数据日期、陈旧标记、7d/30d 变化、方向），并按预设主题（recession、gold、btc_crypto 等 9 个）并行汇总快照。SKILL.md 以 34 行 signal atlas 指导 agent 推理，报告以证伪触发条件收尾。限制：薄市场报价可能误导，数据源存在地区封锁（如 Binance HTTP 451）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 34 个免 API key 数据源，核心仅用 Python 标准库
- 内置 MCP 服务器（stdio / Streamable HTTP）供任意 MCP 客户端使用
- signal card 确定性记录：数值、日期、陈旧标记、变化、方向
- SKILL.md 按证据分层与 signal atlas 路由，报告附证伪触发条件

## 适用场景

- 让 AI agent 对比 Polymarket 与 Kalshi 对同一事件的定价差异
- 查询 GPU 时租、百万 token 价格等 AI 算力市场数据
- 生成 gold、recession 等预设主题的宏观信号快照

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **A prediction market and macro forecasting skill for AI agents. Compare Polymarket and Kalshi odds with signals fro
> L30: |**2**|Local MCP server|Any MCP client, on your own network|One `uvx` line|
> L116: - **A built-in MCP server.** `digital-oracle mcp` serves the snapshots, all 34 sources and a cross-venue predictio

## 星数曲线

```mermaid
xychart-beta
    title "komako-workshop/digital-oracle 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 894 --> 1201
    line [919, 920, 924, 938, 957, 981, 997, 1020, 1033, 1036, 1040, 1048, 1058, 1066, 1079, 1095, 1103, 1119, 1131, 1137, 1153, 1163, 1176, 1176]
```

2026-12-04 919 → 2027-01-02 1,176（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `26ddfac1e4a7` · [字段定义](../../DATASET.md)*
