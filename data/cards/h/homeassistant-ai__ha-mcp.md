# homeassistant-ai/ha-mcp

⭐ 8,590 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器**

HA-MCP 是一个 Home Assistant 的 MCP 服务器，提供 85 个工具，供 Claude Desktop、ChatGPT 等 MCP 客户端通过自然语言配置与自动化 Home Assistant（创建自动化、编辑仪表盘、调试执行轨迹）。推荐安装方式为 Home Assistant 内置 Marketplace 中的集成（in-process 运行），另支持 add-on 应用、Docker、PyPI/uvx 等独立服务器方式；要求 Home Assistant Core 2026.12.1 或更新；本地 stdio 方式已标记 deprecated；同一实例只支持运行一个服务器。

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

- 提供 85 个 MCP 工具，供 AI 客户端操作 Home Assistant
- 推荐通过 Home Assistant 内置 Marketplace 安装集成，in-process 运行，支持所有安装类型
- 支持 Docker、PyPI/uvx 独立服务器与 add-on 等多种部署方式
- 提供远程访问（Nabu Casa webhook、OpenAI Tunnel）与 OIDC 认证选项

## 适用场景

- 用自然语言让 Claude 创建和管理 Home Assistant 自动化
- 通过对话更新 Lovelace 仪表盘卡片
- 让 AI 分析自动化执行轨迹并排查故障
- 在防火墙环境下通过隧道连接 ChatGPT 连接器

## 场景标签

 · 领域:智能家居/自动化

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L125: Just talk to Claude naturally. Here are some real examples:

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 8110 --> 8633
    line [8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454, 8472, 8483, 8493, 8504, 8524, 8536, 8552, 8557, 8570, 8590]
```

2026-11-28 8,153 → 2026-12-27 8,590（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7cab2547d100` · [字段定义](../../DATASET.md)*
