# fiyo/DBCheck

⭐ 194 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 组织维护 · 中文 README

**面向 DBA/运维团队的数据库巡检与运维平台，含 AI 辅助诊断**

跨平台数据库巡检与运维平台，前身 DBCheck：支持 22 种数据库、839 条巡检规则，采集元数据、配置、性能、资源与安全信息并按规则评估，生成 Word 报告。功能覆盖数据源管理、慢查询分析、锁诊断、索引健康、配置基线、实时监控、计划任务、灾备备份、SQL 审计等。AI 部分包括本地 Ollama 或兼容云 API 的 AI 辅助分析、自然语言巡检对话、RAG 运维知识库及 MCP Server（12 个工具）。Docker 为推荐安装方式，另提供 Linux 二进制与源码运行。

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
- AI 诊断支持本地 Ollama 或兼容云 API，附 RAG 运维知识库
- MCP Server 向 Claude、Cursor 等 MCP 客户端提供 12 个工具
- 多架构 Docker 镜像（amd64/arm64），适配麒麟等国产服务器

## 适用场景

- 对生产环境多种数据库执行统一自动化巡检并出报告
- 通过 AI 对话与 RAG 知识库辅助诊断慢查询与锁问题
- 用 MCP 客户端调用巡检工具进行数据库运维操作
- 在麒麟/ARM64 国产服务器上部署数据库巡检平台

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: ### Open Source Intelligent Database Inspection & Operations Platform
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L133: |📚 RAG Knowledge Base|Upload operational documentation for AI-assisted diagnosis|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 184 --> 195
    line [185, 186, 187, 188, 189, 191, 194, 194]
```

2026-11-20 185 → 2026-12-19 194（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4ee8e29479de` · [字段定义](../../DATASET.md)*
