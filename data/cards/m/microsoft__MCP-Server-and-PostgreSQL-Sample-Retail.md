# microsoft/MCP-Server-and-PostgreSQL-Sample-Retail

⭐ 22 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/MCP-Server-and-PostgreSQL-Sample-Retail) · 组织维护

**教开发者用 MCP 连接 PostgreSQL 零售数据库的教学示例**

微软发布的教学示例仓库：演示如何用 Model Context Protocol 服务器让 AI 助手查询虚构零售商 Zava 的 PostgreSQL 销售数据，介绍行级安全（RLS）与基于嵌入的语义搜索，并附带 13 个模块、约 13 小时的分步学习指南，覆盖架构、安全、部署与监控。仓库明确声明为教育演示而非生产部署模板；运行示例依赖 Docker Compose，本地 Python 开发需 Python 3.11；语义搜索涉及 Azure OpenAI 嵌入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供可运行的 MCP 服务器，让 AI 助手以自然语言查询 PostgreSQL 销售数据
- 演示行级安全（RLS）与多租户隔离设计练习
- 基于 Azure OpenAI 嵌入的语义产品搜索
- 13 模块学习指南，约 780 分钟课程

## 适用场景

- 学习如何构建带数据库集成的 MCP 服务器
- 为零售/电商数据实现自然语言销售分析
- 了解多租户数据库安全隔离的设计思路
- 参考容器化与云部署的教学模块

## 场景标签

`语义搜索` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L5: This repository is an educational demonstration, not a production deployment template. Use sample data in an isolate
> L97: This repository includes a **13-module learning walkthrough**, numbered **00-12**, that explains the MCP retail sam

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/MCP-Server-and-PostgreSQL-Sample-Retail 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-24 22 → 2026-12-23 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `63b192ecdd08` · [字段定义](../../DATASET.md)*
