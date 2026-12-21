# Thecimal/quantified-self-mcp

⭐ 36 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Thecimal/quantified-self-mcp) · [官网](https://glama.ai/mcp/servers/Thecimal/quantified-self-mcp) · 个人维护

**本地 MCP 服务器：让 AI 分析个人健康导出数据并标注证据等级**

本地运行的 MCP 服务器，读取 Apple Health、Garmin、Fitbit、Oura、WHOOP、Health Connect 等健康数据导出，存入本地 SQLite。每个分析结果附带来源溯源、覆盖缺口检查与 ClaimEvidence 证据等级；HRV 的 SDNN/RMSSD 不做混算，混用范围直接拒绝计算。提供 20 个工具，支持字段级脱敏与可选 SQLCipher 加密；可通过 LM Studio/Ollama 全本地推理，或接入 Claude Desktop/Cursor/Windsurf 云端助手。README 注明多数适配器仅经合成数据测试，仅 Fitbit 导入器经真实导出验证。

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

- 每个分析结果携带来源溯源、缺口检查与 ClaimEvidence 证据等级
- HRV 记录 SDNN/RMSSD 算法来源，混用范围拒绝计算（incompatible_statistics）
- 支持 LM Studio/Ollama 全本地推理，或云端助手加 HEALTH_PRIVATE_FIELDS 字段脱敏
- 自带 quantified-self-doctor 诊断工具验证依赖与数据库就绪

## 适用场景

- 把多平台可穿戴设备健康导出汇总到一个本地数据库供 AI 查询
- 让 AI 助手分析睡眠、心率、HRV 趋势但不被薄弱数据误导
- 在不上传健康数据的前提下使用本地模型做推理
- 对体重、情绪等敏感字段做 AI 端脱敏

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Evidence-aware AI access to your personal health data — local storage, deterministic analytics, and claim-tier cav
> L5: A local-first Model Context Protocol (MCP) server for personal health exports (Apple Health, Health Auto Export, Gar
> L170: Quantified Self MCP ships with 20 specialized tools spanning raw measurements, longitudinal statistics, and data h

## 星数曲线

```mermaid
xychart-beta
    title "Thecimal/quantified-self-mcp 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 8 --> 38
    line [10, 15, 19, 21, 22, 21, 23, 24, 25, 26, 31, 33, 36]
```

2026-12-02 10 → 2026-12-21 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ac34d302c80a` · [字段定义](../../DATASET.md)*
