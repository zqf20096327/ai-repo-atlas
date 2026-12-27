# Thecimal/quantified-self-mcp

⭐ 43 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**个人健康数据的本地 MCP 服务器：带证据分级的 AI 查询**

面向个人健康数据导出（Apple Health、Fitbit、Garmin、Oura 等）的本地优先 MCP 服务器：数据与分析存于本地 SQLite，提供 20 个工具覆盖原始测量、纵向统计与数据健康检查。每个分析结果附带来源溯源、覆盖/缺口检查与 ClaimEvidence 证据分级，防止 AI 将弱数据表述为强结论；HRV 的 SDNN/RMSSD 不混算，混合即拒绝。支持字段级隐私脱敏、可选 SQLCipher 加密，通过 pip 安装并可接入 LM Studio、Ollama 或云端客户端。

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

- 每个分析结果附带 ClaimEvidence 证据分级与来源溯源
- 本地 SQLite 存储，服务器无遥测、默认无网络调用
- HRV 的 SDNN/RMSSD 统计口径不混合，混合区间拒绝计算
- 字段级脱敏（HEALTH_PRIVATE_FIELDS）与可选 SQLCipher 加密

## 适用场景

- 让 Claude Desktop 等客户端用自然语言查询自己的健康数据趋势
- 结合 Apple Watch/Oura 等可穿戴设备数据做长期量化自我分析
- 在不把健康数据上传云端的前提下接入本地模型推理

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Health Auto Export, Hea
> L185: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h
> L190:                               MCP Protocol

## 星数曲线

```mermaid
xychart-beta
    title "Thecimal/quantified-self-mcp 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 46
    line [10, 15, 19, 21, 22, 21, 23, 24, 25, 26, 31, 33, 36, 35, 38, 40, 41, 42, 43]
```

2026-12-02 10 → 2026-12-27 43（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b6cbc9d0371a` · [字段定义](../../DATASET.md)*
