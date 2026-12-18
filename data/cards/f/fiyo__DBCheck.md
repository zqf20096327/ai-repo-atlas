# fiyo/DBCheck

⭐ 194 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA 与运维团队的数据库巡检与 AI 诊断平台**

开源跨平台数据库巡检与运维平台，前身为 DBCheck，面向 DBA、数据库工程师、DevOps 与基础设施团队。支持 22 种数据库、839 条巡检规则并自动生成 Word 报告；功能包括慢查询分析、锁诊断、索引健康、配置基线、实时监控、定时任务、备份与 Workflow 编排。AI 部分：本地 Ollama 或兼容云 API 做辅助诊断，AI 巡检对话，RAG 知识库，多专家协同诊断中心；并通过 MCP Server 向 Claude、Cursor 等 MCP 客户端暴露 12 个工具。提供 Docker、Linux 二进制与源码三种安装方式。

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

- 22 种数据库类型与 839 条巡检规则，自动生成 Word 报告
- AI 诊断：本地 Ollama 或兼容云 API，含 AI 巡检对话与 RAG 知识库
- MCP Server 暴露 12 个工具（9 只读 + 3 需审批写）
- 多架构镜像支持 amd64/arm64，适配麒麟等国产服务器

## 适用场景

- 对生产环境多类型数据库做统一巡检并输出报告
- 通过自然语言对话与 AI 辅助分析排查慢查询和锁问题
- 在信创环境对国产数据库做合规巡检
- 定时巡检并通过 Email/Webhook 接收通知

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L145: |✍️ SQL Audit & Write Tickets|Write-SQL audit state machine with approval gate (WriteGate): auto-read, approved-wr

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 184 --> 195
    line [185, 186, 187, 188, 189, 191, 194]
```

2026-11-19 185 → 2026-12-18 194（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f8a566dc0c23` · [字段定义](../../DATASET.md)*
