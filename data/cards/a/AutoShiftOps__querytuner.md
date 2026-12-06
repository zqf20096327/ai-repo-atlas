# AutoShiftOps/querytuner

⭐ 40 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/AutoShiftOps/querytuner) · [官网](https://querytuner.com) · 组织维护

**给开发者的 AI SQL 查询诊断工具：无需连库即可分析**

以粘贴文本方式诊断 SQL 查询的 Web 服务与 REST API，无需连接数据库。两层机制：17 条确定性规则的启发式引擎（无外部 API 依赖，始终可用）；可选的 AI 层调用 Anthropic Claude（默认）或 OpenAI 生成 CTE 重写、建索引 DDL 与自然语言诊断。支持 5 种方言（PostgreSQL、MySQL、Oracle、SQL Server、SQLite），粘贴 DDL 可升级为确认级建议。提供客户端脱敏器、可分享报告 URL、SQL 注入检测。限制：不连接实时数据库，AI 功能依赖 Anthropic/OpenAI API 可达。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启发式引擎 17 条确定性规则，无需 API key 即可分析
- 双 AI 供应商：Anthropic Claude（默认）或 OpenAI，结构化 JSON 输出
- 客户端查询脱敏器，真实表名列名不出浏览器
- REST API 可集成到 CI/CD 流水线

## 适用场景

- 上线前诊断慢 SQL 查询的性能反模式
- 生成方言正确的建索引 DDL 语句
- 代码评审中量化查询可读性与安全隐患
- 把 SQL 分析接入 CI/CD 工具链

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L18: **No database connection required. Paste-in and analyze.**
> L31: 2. **AI Layer** (optional) — powered by Anthropic Claude (default) or OpenAI
> L38: - ⚡ **Heuristic Engine** — 17 deterministic rules, always available, no external API calls required

## 星数曲线

```mermaid
xychart-beta
    title "AutoShiftOps/querytuner 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 40, 40]
```

2026-11-06 39 → 2026-12-06 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `54329e046621` · [字段定义](../../DATASET.md)*
