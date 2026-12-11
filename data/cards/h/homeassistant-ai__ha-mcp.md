# homeassistant-ai/ha-mcp

⭐ 8,373 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器**

面向 Home Assistant 的 MCP 服务器，向 AI 客户端提供 87 个工具，用于创建自动化、编辑仪表盘卡片、调试自动化执行轨迹、生成脚本等。推荐安装方式是通过 Home Assistant 内置 Marketplace 的 HA-MCP integration（in-process 运行，适用于 OS/Supervised/Container/Core 全部安装类型）；另有 app(add-on)、Docker、PyPI/uvx 等独立运行方式，local stdio 方式已标记 deprecated。要求 Home Assistant Core 2026.12.1 或更新版本，一个 Home Assistant 实例只支持运行一个服务器。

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

- 提供 87 个 MCP 工具，覆盖自动化创建、仪表盘编辑、故障调试、脚本生成
- 支持 Marketplace integration（in-process）、app(add-on)、Docker、PyPI/uvx 多种安装方式
- Setup Wizard 支持 15+ 客户端的连接配置（Claude Code、Gemini CLI、ChatGPT、VSCode、Cursor 等）
- 支持 Nabu Casa/Webhook Proxy/OpenAI Tunnel 等远程访问路径及 OIDC 认证

## 适用场景

- 用自然语言让 AI 创建和修改 Home Assistant 自动化
- 让 AI 分析并修复不工作的自动化
- 为 Lovelace 仪表盘添加卡片
- 连接公开演示服务器先行试用

## 场景标签

 · 领域:智能家居/MCP 基础设施

## 证据(README 行号)

> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L24: The recommended way to run ha-mcp is the **HA-MCP integration**. It installs into Home Assistant through the built-
> L74: > - **One server per Home Assistant.** The component's in-process server entry, the app, and the Docker and PyPI HT

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 7606 --> 8442
    line [7675, 7749, 7814, 7868, 7907, 7951, 7984, 8000, 8021, 8035, 8070, 8088, 8124, 8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8373]
```

2026-11-12 7,675 → 2026-12-11 8,373（+698）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `c31f028c39b1` · [字段定义](../../DATASET.md)*
