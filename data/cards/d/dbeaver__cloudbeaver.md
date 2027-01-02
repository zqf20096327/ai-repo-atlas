# dbeaver/cloudbeaver

⭐ 5,282 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dbeaver/cloudbeaver) · [官网](https://dbeaver.com/) · 组织维护

**Web 端云数据库管理器：浏览器内管理多类数据库，含 AI 助手**

CloudBeaver Community 是一个提供 Web 界面的云数据库管理服务器，服务端为 Java 应用，前端基于 TypeScript 与 React，采用 Apache 2.0 许可。功能覆盖多数据库连接与驱动管理、SQL 编辑器、数据编辑、数据导入导出、用户与团队管理及授权（LDAP、反向代理、SSO）。近期版本加入 AI Chat 功能：支持图片附件、用户自配 API token、Ollama 本地模型，管理员可控制进入 AI 上下文的数据库对象。可通过 Docker 运行，另有在线演示服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 界面的多数据库管理服务器（Java 服务端 + TypeScript/React 前端）
- AI Chat 支持图片附件、用户自配 API token 与克隆 AI profile
- 支持 Ollama 运行本地 AI 模型（L101）
- 提供 Docker 部署与在线演示服务器

## 适用场景

- 在浏览器中统一管理多种数据库连接与查询
- 团队环境下集中管理数据库访问授权与用户
- 通过 AI Chat 辅助 SQL 编写与数据分析
- 本地运行 Ollama 模型辅助数据库操作

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: CloudBeaver is a web server that provides a rich web interface. The server itself is a Java application, and the we
> L34: - AI Assistant:
> L101:  - Added Ollama support for running local AI models.

## 星数曲线

```mermaid
xychart-beta
    title "dbeaver/cloudbeaver 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5255 --> 5286
    line [5257, 5258, 5260, 5261, 5262, 5267, 5269, 5271, 5270, 5273, 5275, 5278, 5280, 5281, 5282, 5284, 5283, 5282, 5282]
```

2026-12-04 5,257 → 2027-01-02 5,282（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d365f547df13` · [字段定义](../../DATASET.md)*
