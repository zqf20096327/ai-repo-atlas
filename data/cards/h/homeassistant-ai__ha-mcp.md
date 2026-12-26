# homeassistant-ai/ha-mcp

⭐ 8,570 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude/ChatGPT 等 AI 助手配置和自动化 Home Assistant 的 MCP 服务器**

为 Home Assistant 提供 85 个工具的 MCP 服务器，使 Claude、ChatGPT 等 AI 客户端能通过对话创建自动化、编辑仪表盘、调试执行轨迹。推荐以 HA-MCP integration 形式通过内置 Marketplace 装入 Home Assistant 并以 in-process 方式运行，也提供 app(add-on)、Docker、PyPI/uvx 等独立运行方式；支持 webhook/Nabu Casa 远程访问、OIDC 认证和可选的文件与 YAML 编辑工具（默认关闭）。要求 Home Assistant Core 2026.12.1 或更新版本，且同一实例只支持运行一个服务器。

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

- 提供 85 个 MCP 工具供 AI 客户端调用
- 通过内置 Marketplace 以 in-process integration 安装，覆盖全部 Home Assistant 安装类型
- 支持 Claude Code、Gemini CLI、ChatGPT、Open WebUI、VSCode、Cursor 等 15+ 客户端的配置向导
- 支持 OIDC 外部身份认证与本地 stdio 之外的多种服务器形态

## 适用场景

- 用自然语言让 AI 助手创建家庭自动化（如日落开灯）
- 让 AI 读取执行轨迹调试不工作的传感器自动化
- 让 AI 助手为 Lovelace 仪表盘添加卡片
- 在防火墙后通过 OpenAI Tunnel 接入 ChatGPT 连接器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  # HA-MCP — Manage Home Assistant with AI
> L18:  Configure and automate Home Assistant with Claude, ChatGPT, and other AI assistants.
> L34: 1. Install the **HA-MCP integration** (requires **Home Assistant 2026.12.1 or newer**; see compatibility details).

## 星数曲线

```mermaid
xychart-beta
    title "homeassistant-ai/ha-mcp 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8093 --> 8613
    line [8136, 8153, 8161, 8185, 8202, 8227, 8253, 8272, 8287, 8311, 8346, 8373, 8386, 8401, 8418, 8432, 8444, 8454, 8472, 8483, 8493, 8504, 8524, 8536, 8552, 8557, 8570]
```

2026-11-27 8,136 → 2026-12-26 8,570（+434）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fca99984cbfc` · [字段定义](../../DATASET.md)*
