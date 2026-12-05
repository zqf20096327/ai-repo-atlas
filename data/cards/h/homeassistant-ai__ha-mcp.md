# homeassistant-ai/ha-mcp

⭐ 8,272 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude、ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器**

提供 87 个工具的 MCP 服务器，将 Home Assistant 暴露给 AI 客户端，用户通过自然语言创建自动化、修改仪表盘、调试自动化故障等。推荐安装方式为内置 Marketplace 的 HA-MCP 集成（进程内运行，适配 OS/Supervised/Container/Core 全部安装类型），另提供 app(add-on)、Docker、PyPI/uvx 等部署方式；支持 webhook、Nabu Casa、OIDC 等远程接入，并附 Setup Wizard 生成 15+ 客户端的配置。限制：每实例仅支持一台服务器，并发写入不受官方支持，本地 stdio 方式已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 87 个 MCP 工具覆盖 Home Assistant 配置与自动化操作
- 通过 Marketplace 集成进程内运行，适配全部 Home Assistant 安装类型
- Setup Wizard 为 15+ AI 客户端生成连接配置
- 提供公开演示服务器，可先试后接

## 适用场景

- 用对话方式创建和管理智能家居自动化
- 让 AI 帮忙调试失效的传感器自动化
- 为 Claude Desktop / ChatGPT 等客户端接入 Home Assistant

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 4891 --> 8579
    line [5392, 5198, 5505, 6551, 7225, 7675, 7749, 7814, 7868, 7907, 7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272]
```

2026-11-02 5,392 → 2026-12-05 8,272（+2,880）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0eccff2f2c7e` · [字段定义](../../DATASET.md)*
