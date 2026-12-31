# Thecimal/quantified-self-mcp

⭐ 45 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**让 AI agent 以证据分级方式读取本地个人健康数据的 MCP 服务器**

本地优先的 Model Context Protocol 服务器，导入 Apple Health、Garmin、Fitbit、Oura、WHOOP、Health Connect、Google Fit 等 10 类健康导出数据，存入本地 SQLite，提供 20 个工具覆盖原始测量、纵向统计与数据健康检查。每条分析结果附带来源溯源、覆盖/缺口检查和 ClaimEvidence 证据分级，混合 SDNN/RMSSD 的 HRV 计算会被拒绝；支持字段级隐私脱敏与可选 SQLCipher 加密。数据本地存储，可配 Claude Desktop/Cursor 等云客户端或 LM Studio/Ollama 本地推理。仅 Fitbit JSON 导入器经真实导出验证，其余为合成数据测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条分析结果携带来源溯源、覆盖检查与 ClaimEvidence 证据分级
- HRV 的 SDNN/RMSSD 分开记录，混合统计的计算被拒绝并报 incompatible_statistics
- 本地 SQLite 存储、字段级脱敏（HEALTH_PRIVATE_FIELDS）、可选 SQLCipher 加密
- 0.12 支持 Oura 拉取与 Apple Health 推送的 launchd/systemd 定时自动同步

## 适用场景

- 把 Apple Health/Garmin 等可穿戴数据接入 Claude Desktop 做问答分析
- 全程本地隐私：用 LM Studio/Ollama 本地模型替代云助手
- 要求 AI 回答区分 statistically supported 与 suggestive 结论
- 按字段脱敏后才让 AI 客户端读取敏感指标

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Health Auto Export, Hea
> L148: Your database and MCP server run locally in SQLite with no proprietary health cloud. The MCP server makes no netwo
> L191: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h

## 星数曲线

```mermaid
xychart-beta
    title "Thecimal/quantified-self-mcp 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 48
    line [10, 15, 19, 21, 22, 21, 23, 24, 25, 26, 31, 33, 36, 35, 38, 40, 41, 42, 43, 44, 45, 45]
```

2026-12-02 10 → 2026-12-31 45（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b744b7af80b7` · [字段定义](../../DATASET.md)*
