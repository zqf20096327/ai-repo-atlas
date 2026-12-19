# Thecimal/quantified-self-mcp

⭐ 33 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**面向个人健康数据的本地 MCP 服务器，供 AI 客户端查询分析**

本地优先的 Model Context Protocol 服务器，从 Apple Health、Oura、Garmin、Fitbit、Health Connect、Google Fit、WHOOP 与 CSV 导入个人健康数据到本地 SQLite。内置 20 个工具覆盖测量、纵向统计与数据健康检查，每条分析结果附带来源溯源、覆盖缺口检查与 ClaimEvidence 证据等级，防止弱数据被表述为强结论。支持字段级脱敏、可选 SQLCipher 加密与 WAL 一致性备份，适配 LM Studio/Ollama 本地推理或 Claude Desktop/Cursor/Windsurf 云端客户端。各导入适配器目前仅通过合成样本测试，未经真实导出文件验证。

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

- 20 个 MCP 工具覆盖测量、统计与数据健康检查
- 每条结果附带来源溯源与 ClaimEvidence 证据等级
- 字段级脱敏（HEALTH_PRIVATE_FIELDS）与可选 SQLCipher 加密
- 适配 LM Studio/Ollama 本地推理与 Claude Desktop/Cursor/Windsurf 客户端

## 适用场景

- 用日常对话查询自己的睡眠、心率、HRV 趋势
- 把 Apple Health 等导出数据汇总到本地 SQLite 管理
- 让 AI 分析健康数据时避免忽略数据缺口导致的误读
- 通过字段脱敏控制哪些敏感指标暴露给 AI 客户端

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Health Auto Export, Gar
> L166: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h
> L209: |Client / Assistant|Compatibility|Documentation|

## 星数曲线

```mermaid
xychart-beta
    title "Thecimal/quantified-self-mcp 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8 --> 35
    line [10, 15, 19, 21, 22, 21, 23, 24, 25, 26, 31, 33, 33]
```

2026-12-02 10 → 2026-12-19 33（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ae6ae2f5fb7` · [字段定义](../../DATASET.md)*
