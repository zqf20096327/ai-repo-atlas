# homeassistant-ai/ha-mcp

⭐ 8,444 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器**

提供 87 个工具的 MCP 服务器，将 Home Assistant 暴露给 Claude、ChatGPT 等 AI 客户端，用自然语言完成实体搜索、设备控制、自动化与脚本管理、仪表盘编辑、历史统计与自动化追踪分析等操作。推荐通过 Home Assistant Marketplace 安装集成，以 in-process 方式运行，另有 app(add-on)、Docker、PyPI/uvx 等部署方式；需要 Home Assistant Core 2026.12.1 及以上，本地 stdio 方式已弃用。附带覆盖 15+ 客户端的 Setup Wizard 与远程访问方案（webhook、Nabu Casa、OpenAI Tunnel）。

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

- 87 个 MCP 工具，覆盖搜索/控制/管理/监控四类能力
- 提供覆盖 15+ 客户端的 Setup Wizard 生成配置
- 支持 Marketplace in-process、add-on、Docker、PyPI/uvx 多种运行方式
- 支持 secret URL、HA 账号登录、OIDC 等访问认证方式

## 适用场景

- 用对话创建和修改 Home Assistant 自动化
- 让 AI 分析自动化执行记录并排查故障
- 为不同 AI 客户端生成连接配置并打通远程访问

## 场景标签

 · 领域:智能家居/AI 客户端接入

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-
> L74: > - **One server per Home Assistant.** The component's in-process server entry, the app, and the Docker and PyPI HT

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7854 --> 8497
    line [7907, 7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444]
```

2026-11-17 7,907 → 2026-12-16 8,444（+537）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `73f5390d6451` · [字段定义](../../DATASET.md)*
