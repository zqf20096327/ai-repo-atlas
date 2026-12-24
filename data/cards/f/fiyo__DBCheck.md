# fiyo/DBCheck

⭐ 195 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/fiyo/DBCheck) · [官网](https://raccoonx.cn) · 个人维护 · 中文 README

**给 DBA/运维团队的数据库巡检与运维平台，含 AI 辅助诊断**

面向 DBA、数据库工程师、DevOps 与基础设施团队的开源跨平台数据库巡检平台：支持 22 种数据库、839 条巡检规则，覆盖慢查询分析、锁诊断、索引健康、配置基线对比、历史趋势与自动 Word 报告。AI 部分包括本地 Ollama 或云端 API 驱动的辅助诊断、巡检系统自然语言对话、RAG 知识库，以及向 Claude/Cursor 等 MCP 客户端暴露 12 个工具的 MCP Server。Docker 部署为主，亦提供二进制包路径，Web UI 支持一键升级。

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

- 支持 22 种数据库（含 DM8、TiDB、OceanBase、KingbaseES 等国产库）与 839 条巡检规则
- AI 诊断支持本地 Ollama 或兼容云端 API，配 RAG 知识库与巡检对话
- MCP Server 暴露 12 个工具（9 只读 + 3 写入需审批）供 MCP 客户端调用
- 官方镜像为 amd64/arm64 多架构，可在麒麟/鲲鹏/飞腾服务器运行

## 适用场景

- 对混合多数据库的生产环境做周期性巡检并生成报告
- 用 AI 辅助分析慢 SQL、锁等待与阻塞链
- 通过 MCP 客户端在对话中查询与操作巡检系统
- 国产化（信创）环境下的数据库合规检查与迁移映射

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
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 184 --> 196
    line [185, 186, 187, 188, 189, 191, 194, 195, 195]
```

2026-11-25 185 → 2026-12-24 195（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c3789fe166d3` · [字段定义](../../DATASET.md)*
