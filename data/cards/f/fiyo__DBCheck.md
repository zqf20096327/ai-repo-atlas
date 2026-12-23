# fiyo/DBCheck

⭐ 195 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**给 DBA/运维团队的数据库巡检与运维平台，含 AI 辅助诊断**

面向 DBA、数据库工程师、DevOps 与基础设施团队的跨平台数据库巡检运维平台（前身为 DBCheck）。支持 22 种数据库与 839 条巡检规则，功能覆盖数据源管理、慢查询分析、锁诊断、索引健康、配置基线、定时巡检、Word 报告生成、实时监控与 3D 数字孪生看板。AI 部分包括基于本地 Ollama 或兼容云 API 的辅助诊断、自然语言巡检对话、RAG 知识库与暴露 12 个工具的 MCP Server。通过 Docker 镜像部署，Web UI 访问。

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
- AI 诊断支持本地 Ollama 或兼容云 API，附带 RAG 知识库
- MCP Server 向 Claude、Cursor 等 MCP 客户端暴露 12 个工具
- 多架构镜像（amd64/arm64），支持麒麟/ARM64 国产服务器部署

## 适用场景

- 定期对生产环境多种数据库批量巡检并生成报告
- 通过 AI 对话与知识库辅助分析慢查询与故障
- 国产化（信创）环境下的数据库合规检查与替换评估

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > **RaccoonX** is an open-source, cross-platform database inspection and operations platform designed for DBAs, data
> L126: |🤖 AI Diagnostics|Local Ollama or compatible cloud APIs for AI-assisted analysis|
> L128: |🧰 MCP Server|Exposes 12 tools (9 read-only + 3 approval-gated writes) to Claude, Cursor and other MCP clients|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8eec5d109834` · [字段定义](../../DATASET.md)*
