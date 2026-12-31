# fiyo/DBCheck

⭐ 197 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA/运维团队的数据库巡检与运维平台，含 AI 辅助诊断**

开源跨平台数据库巡检运维平台，覆盖 22 种数据库与 839 条巡检规则，功能包括数据源管理、慢查询分析、锁诊断、索引健康、配置基线、定时巡检、Word 报告生成与监控仪表盘（含数字孪生 3D 校园视图）。AI 部分：本地 Ollama 或云 API 的 AI 诊断、自然语言巡检对话、多专家协同诊断中心，以及通过 MCP Server 向 Claude/Cursor 等客户端暴露 12 个工具。面向 DBA、数据库工程师、DevOps 与基础设施团队。支持 9 种语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 种数据库、839 条巡检规则，自动生成 Word 报告
- AI 诊断支持本地 Ollama 或兼容云 API，并带 RAG 运维知识库
- MCP Server 暴露 12 个工具（9 只读 + 3 写审批）供 MCP 客户端调用
- 覆盖国产数据库（DM8/达梦、人大金仓、GBase、TiDB、OceanBase 等）与信创合规评分

## 适用场景

- 定时批量巡检多类型数据库实例并生成巡检报告
- 通过自然语言对话或 MCP 客户端查询巡检系统
- 慢 SQL、锁等待、索引健康与配置漂移的诊断分析
- 国产化（信创）环境下的数据库替换评估与合规检查

## 场景标签

 · 领域:数据库运维/基础设施

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 185 --> 198
    line [186, 187, 188, 189, 191, 194, 195, 196, 197, 197]
```

2026-12-02 186 → 2026-12-31 197（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `da3d316b11bb` · [字段定义](../../DATASET.md)*
