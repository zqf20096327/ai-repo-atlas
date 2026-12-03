# homeassistant-ai/ha-mcp

⭐ 8,227 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手配置与自动化 Home Assistant 的 MCP 服务器**

为 Home Assistant 提供 MCP 协议服务器的集成层，提供 87 个工具，使 AI 助手可创建/编辑自动化、更新 Lovelace 仪表盘、读取执行轨迹调试问题。推荐通过 Home Assistant 内置 Marketplace 安装的集成方式在进程内运行，兼容 OS/Supervised/Container/Core 全部安装类型；另有 app(add-on)、Docker、PyPI/uvx 等独立部署方式。远程访问通过 webhook、Nabu Casa 或隧道实现，支持 OIDC 与 HA 账号认证，提供面向 15+ 客户端的 Setup Wizard。仅支持当前稳定版 Home Assistant。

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

- 87 个 MCP 工具管理 Home Assistant 自动化与仪表盘
- 支持 Marketplace 集成、add-on、Docker、PyPI/uvx 多种部署
- Setup Wizard 生成 Claude Code、Gemini CLI、ChatGPT 等 15+ 客户端配置
- 支持 OIDC、HA 账号认证与远程 webhook 接入

## 适用场景

- 用自然语言让 AI 创建和修改家中自动化
- 让 AI 分析自动化执行轨迹并调试故障
- 通过公共演示服务器先试用再接入自己的实例

## 场景标签

 · 领域:智能家居/自动化

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 4896 --> 8529
    line [5370, 5379, 5392, 5198, 5505, 6551, 7225, 7675, 7749, 7814, 7868, 7907, 7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227]
```

2026-10-31 5,370 → 2026-12-03 8,227（+2,857）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `24c33c402580` · [字段定义](../../DATASET.md)*
