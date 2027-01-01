# Thecimal/quantified-self-mcp

⭐ 45 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**本地健康数据的 MCP 服务器：带证据分级让 AI 如实解读**

本地优先的 Model Context Protocol 服务器，导入 Apple Health、Garmin、Fitbit、Oura、Health Connect 等健康数据导出，存入本地 SQLite。提供 20 个工具覆盖原始测量、纵向统计与数据健康检查；每个分析结果附带来源溯源、覆盖/缺口检查与 ClaimEvidence 证据分级，混合 SDNN/RMSSD 的 HRV 计算会被拒绝。支持 Claude Desktop、Cursor、Windsurf 接入，也可配 LM Studio/Ollama 本地推理；提供字段级脱敏与可选 SQLCipher 加密。作者声明非医疗工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个分析结果带来源溯源、覆盖/缺口检查与 ClaimEvidence 证据分级
- HRV 的 SDNN 与 RMSSD 永不混算，混合区间的分析被拒绝并标记 incompatible_statistics
- 20 个专用工具，本地 SQLite 存储，无遥测，支持字段级脱敏（HEALTH_PRIVATE_FIELDS）
- 0.12 起支持 launchd/systemd 定时自动同步 Oura 与 Apple Health 推送，token 存于系统钥匙串

## 适用场景

- 让 Claude Desktop 或本地模型分析我的睡眠、心率趋势并给出证据分级
- 把 Apple Health/Garmin/Fitbit 等导出整合到一个本地数据库统一查询
- 通过脱敏字段控制哪些健康指标暴露给 AI 客户端
- 用合成数据先体验再导入自己的真实导出

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Health Auto Export, Hea
> L187: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h

## 星数曲线

```mermaid
xychart-beta
    title "Thecimal/quantified-self-mcp 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 12 --> 48
    line [15, 19, 21, 22, 21, 23, 24, 25, 26, 31, 33, 36, 35, 38, 40, 41, 42, 43, 44, 45, 45]
```

2026-12-03 15 → 2027-01-01 45（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5a06a65597d9` · [字段定义](../../DATASET.md)*
