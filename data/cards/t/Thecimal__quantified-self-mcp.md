# Thecimal/quantified-self-mcp

⭐ 33 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**本地健康数据的 MCP 服务器，供 AI 助手分析个人健康导出**

本地运行的 Model Context Protocol 服务器，读取 Apple Health、Oura、Health Connect、Google Fit、WHOOP v2 JSON 与 CSV 等个人健康导出，存入本地 SQLite 数据库，提供 20 个覆盖原始测量、纵向统计与数据健康的工具。分析结果附带来源溯源与样本缺口等数据质量提示，支持字段级脱敏，配合 WAL 模式的备份与诊断 CLI。推理可走本地模型（LM Studio/Ollama）或云端客户端，后者数据会发往对应 LLM 提供商。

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

- 读取 6 类健康数据源并存入本地 SQLite（health.db）
- 20 个 MCP 工具，分析结果附带数据质量与来源提示
- 字段级脱敏（HEALTH_PRIVATE_FIELDS）阻断敏感指标暴露
- WAL 一致性备份/恢复与 quantified-self-doctor 诊断工具

## 适用场景

- 让 Claude Desktop 或 Cursor 以自然语言分析我的睡眠和心率趋势
- 在本地跑 LLM 端到端私密地查询健康数据
- 把 Apple Health / WHOOP 等多个来源的数据合并去重

## 场景标签

 · 领域:个人健康数据/量化自我

## 证据(README 行号)

> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Oura, Health Connect, G
> L159: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h
> L123: Your database and MCP server run locally in SQLite with no proprietary health cloud or telemetry. **Local storage 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `647a155846f5` · [字段定义](../../DATASET.md)*
