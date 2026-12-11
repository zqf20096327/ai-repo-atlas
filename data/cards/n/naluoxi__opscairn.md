# naluoxi/opscairn

⭐ 5 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/naluoxi/opscairn) · [官网](https://opscairn.dev) · 个人维护 · 中文 README

**自托管运维控制台：服务器、数据库管理与 AI 协助排障**

OpsCairn 是一个自托管（self-hosted）的运维控制台，将服务器管理、数据库操作与 AI 辅助排障集成在同一浏览器界面：支持服务器监控、远程终端与桌面访问、文件与容器管理、数据库操作。内置 AI 助手使用与用户相同的主机和数据库工具进行调查与执行操作，用户自带模型（bring your own models），可控制助手可访问与执行的范围，并在对话中查看其工具调用。以单容器 Docker Compose 方式部署，数据存于 PostgreSQL，Agent 经双向 TLS 回连，无 Agent 主机可用 SSH 管理。README 标明为早期阶段项目，建议在隔离环境试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 助手复用主机与数据库工具进行排障，工具调用可在对话中展开查看
- 自带模型接入，可控助手的访问与执行权限
- 浏览器内完成监控、远程终端/桌面、文件、容器与数据库操作
- 单容器部署，Agent 支持七种平台组合，无 Agent 主机走 SSH

## 适用场景

- 在 homelab 中统一管理多台主机、容器与数据库
- 让 AI 助手协助排查服务器与数据库问题
- 通过浏览器远程访问终端、桌面与文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: OpsCairn brings server management, database operations, and AI-assisted troubleshooting together in a single self-h
> L18: The built-in AI assistant works alongside you, using the same host and database tools to investigate issues and car
> L42: The Panel runs as a single container, serves the console and API, and stores its data in PostgreSQL. Agents connect

## 星数曲线

```mermaid
xychart-beta
    title "naluoxi/opscairn 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-06 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3398dad95a1d` · [字段定义](../../DATASET.md)*
