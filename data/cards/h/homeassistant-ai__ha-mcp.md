# homeassistant-ai/ha-mcp

⭐ 8,185 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手通过 MCP 管理 Home Assistant**

HA-MCP 是一个 MCP 服务器，提供 87 个工具，使 Claude、ChatGPT 等 AI 客户端能够配置和自动化 Home Assistant。官方推荐以 HA-MCP integration 形式通过内置 Marketplace 安装并在 Home Assistant 进程内运行，适用于 OS、Supervised、Container、Core 全部安装类型；另有 app（add-on）、Docker、PyPI/uvx、本地 stdio 等安装方式，但同一客户端只能配置一种。支持 webhook 远程访问、本地网络直连、OIDC 认证，并提供连接托管 demo 环境的一键脚本（Windows/macOS/Linux）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 87 个工具供 AI 客户端操作 Home Assistant
- 支持 Marketplace 集成、add-on、Docker、PyPI/uvx、stdio 多种安装方式
- 支持 webhook 远程访问、本地网络直连与 OIDC 认证
- 提供接入托管 demo 环境的一键安装脚本

## 适用场景

- 通过对话让 AI 助手配置和自动化家庭设备
- 在 Claude Desktop 或 ChatGPT 中连接自建的 Home Assistant 实例
- 没有公网地址时通过隧道或 webhook 代理远程接入

## 场景标签

 · 领域:智能家居/LLM 基础设施

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L42: 6. Paste that URL into your AI client — done.

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 4900 --> 8483
    line [5323, 5352, 5370, 5379, 5392, 5198, 5505, 6551, 7225, 7675, 7749, 7814, 7868, 7907, 7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8185]
```

2026-10-29 5,323 → 2026-12-01 8,185（+2,862）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0d5f4b0ca360` · [字段定义](../../DATASET.md)*
