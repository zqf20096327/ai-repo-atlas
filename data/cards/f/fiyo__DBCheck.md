# fiyo/DBCheck

⭐ 195 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 组织维护 · 中文 README

**数据库巡检与运维平台，面向 DBA 与运维团队**

开源跨平台数据库巡检与运维平台（前身为 DBCheck），支持 22 种数据库、839 条巡检规则，提供数据源管理、慢查询分析、锁诊断、索引健康、配置基线、定时任务、报表生成与实时监控。AI 部分包括：本地 Ollama 或兼容云 API 的辅助诊断、巡检对话、RAG 运维知识库，以及暴露 12 个工具的 MCP Server。推荐 Docker Compose 部署，Web UI 默认端口 5003，支持 amd64/arm64 镜像与在线自动升级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 22 种数据库、839 条巡检规则与自动化 Word 报告
- AI 辅助诊断：本地 Ollama 或兼容云 API，配 RAG 知识库
- MCP Server 暴露 12 个工具供 Claude、Cursor 等客户端调用
- 多语言 UI（9 种语言）与信创合规评分

## 适用场景

- 替代手工执行 SQL 脚本收集巡检数据并生成报告
- 对 MySQL/Oracle/达梦等多种数据库做统一巡检管理
- 通过自然语言对话查询巡检系统进行辅助诊断
- 国产化环境（麒麟/鲲鹏/飞腾）下部署数据库运维平台

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L133: |📚 RAG Knowledge Base|Upload operational documentation for AI-assisted diagnosis|

## 星数曲线

```mermaid
xychart-beta
    title "fiyo/DBCheck 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 184 --> 196
    line [185, 186, 187, 188, 189, 191, 194, 195, 195]
```

2026-11-24 185 → 2026-12-23 195（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `891b19fa3487` · [字段定义](../../DATASET.md)*
