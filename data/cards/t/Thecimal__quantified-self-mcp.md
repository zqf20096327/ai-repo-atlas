# Thecimal/quantified-self-mcp

⭐ 40 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**本地优先的健康数据 MCP 服务器，供 AI 助手分析个人健康记录**

本地运行的 Model Context Protocol 服务器，读取 Apple Health、Garmin、Fitbit、Oura、WHOOP、Health Connect 等个人健康导出数据，存入本地 SQLite，提供 20 个工具覆盖原始测量、纵向统计与数据健康检查。每个分析结果附带来源溯源、覆盖/缺口检查与 ClaimEvidence 证据分级（如 suggestive/supported），HRV 的 SDNN 与 RMSSD 统计不混用。通过 pip 安装，可搭配 LM Studio/Ollama 本地推理或 Claude Desktop/Cursor/Windsurf 云端客户端，支持 HEALTH_PRIVATE_FIELDS 字段级脱敏与可选 SQLCipher 加密。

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

- 每个分析结果附带来源溯源、覆盖/缺口检查与 ClaimEvidence 证据分级
- 支持 Apple Health/Garmin/Fitbit/Oura/WHOOP/Health Connect 等多源导入，存入本地 SQLite
- 0.12 版支持 launchd/systemd 定时自动同步 Oura 拉取与 Apple Health 推送
- HRV 的 SDNN 与 RMSSD 不做转换，混合统计的范围分析会被拒绝

## 适用场景

- 把可穿戴设备健康导出接到 Claude Desktop 等客户端做自然语言问答
- 在纯本地环境用 LM Studio/Ollama 分析健康数据，数据不出本机
- 对敏感健康指标做字段级脱敏后再交给云端 AI
- 避免 AI 对稀疏样本的健康趋势做过度解读

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Health Auto Export, Gar
> L185: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h

## 星数曲线

```mermaid
xychart-beta
    title "Thecimal/quantified-self-mcp 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 43
    line [10, 15, 19, 21, 22, 21, 23, 24, 25, 26, 31, 33, 36, 35, 38, 40]
```

2026-12-02 10 → 2026-12-24 40（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9218c4ecfc83` · [字段定义](../../DATASET.md)*
