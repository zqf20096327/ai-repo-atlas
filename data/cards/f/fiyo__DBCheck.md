# fiyo/DBCheck

⭐ 199 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**面向 DBA/运维团队的多类型数据库巡检与运维平台**

RaccoonX（原名 DBCheck）是开源的跨平台数据库巡检运维平台，支持 22 种数据库与 839 条巡检规则，提供数据源统一管理、慢查询分析、锁诊断、索引健康、配置基线对比、定时巡检与 Word 报告生成。AI 相关功能为辅助性质：本地 Ollama 或兼容云 API 驱动的诊断、巡检对话、RAG 知识库与 MCP Server（12 个工具供 Claude/Cursor 等 MCP 客户端调用）。推荐 Docker Compose 部署，提供 Web UI 一键自动升级，多语言界面含中文。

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

- 22 种数据库类型、839 条巡检规则，自动生成 Word 巡检报告
- AI 诊断支持本地 Ollama 或兼容云 API，并提供 MCP Server（12 个工具）
- Docker Compose 部署支持 Web UI 一键自动升级，多架构镜像含 amd64/arm64
- 信创合规：支持 DM8、KingbaseES、OceanBase 等，含信创合规评分

## 适用场景

- 替代手工 SQL 脚本巡检，批量巡检多实例并生成报告
- 慢 SQL、锁等待、索引缺失的自动化诊断
- 对接 MCP 客户端用自然语言查询巡检系统
- 麒麟/鲲鹏等国产服务器上的数据库运维

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L142: |🛡️ Xinchuang Compliance|Compliance scoring by DB type with replacement checklist and mapping|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 186 --> 200
    line [187, 188, 189, 191, 194, 195, 196, 197, 199, 199]
```

2026-12-04 187 → 2027-01-02 199（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2283fac4b05f` · [字段定义](../../DATASET.md)*
