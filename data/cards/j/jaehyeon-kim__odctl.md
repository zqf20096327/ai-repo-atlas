# jaehyeon-kim/odctl

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jaehyeon-kim/odctl) · [官网](https://jaehyeon.me/odctl) · 个人维护

**一条命令在本机启动已互联的开源数据栈**

odctl 是命令行工具，通过 Docker Compose 在本机启动 Kafka、Flink、Spark、Iceberg、Trino、ClickHouse、MLflow、Feast、Airflow 等数据服务；用户按 profile（如 kafka-lite、airflow）命名所需组件，工具自动带上其依赖服务（PostgreSQL、S3、Iceberg catalog 等）。提供 init/list/up/down/restart/logs/check 等子命令，支持 --json 输出；附 MCP 服务器与面向 Claude Code、Codex、Antigravity 的插件，使 AI 助手可调用其命令。要求 Docker 与 Python 3.10+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 profile 组合一键启动多个互联数据服务及其依赖
- 提供 init/list/up/down/logs/check 等 CLI 命令，支持 --json 输出
- odctl mcp 将命令暴露为 MCP 工具，附 Claude Code/Codex/Antigravity 插件
- 从 1.0 起遵循语义化版本，1.x 内保证稳定

## 适用场景

- 在本机搭建包含 Kafka/Flink/Spark/Iceberg 的本地数据工程环境
- 为演示与教学快速启动一套预连好的开源数据栈
- 让 AI 助手通过 MCP 工具代为管理本地数据栈

## 场景标签

 · 领域:数据工程/开发工具

## 证据(README 行号)

> L9: odctl is a command-line tool that runs an open data stack on your machine with Docker Compose: Kafka, Flink, Spark, 
> L46: - **AI agents:** `odctl mcp` gives an AI agent odctl's commands as MCP tools; it needs the `mcp` extra.
> L50: odctl has a plugin for Claude Code, Codex and Antigravity. It installs an agent skill, which tells an assistant whi

## 星数曲线

```mermaid
xychart-beta
    title "jaehyeon-kim/odctl 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b6d7e6bb002a` · [字段定义](../../DATASET.md)*
