# homeassistant-ai/ha-mcp

⭐ 8,614 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/homeassistant-ai/ha-mcp) · [官网](https://homeassistant-ai.github.io/ha-mcp/) · 组织维护

**让 Claude、ChatGPT 等 AI 助手配置和管理 Home Assistant 的 MCP 服务器**

在 Home Assistant 内运行 85 个工具的 MCP 服务器，AI 助手经 MCP 协议调用这些工具来创建自动化、修改仪表盘、调试故障、管理脚本与设备。推荐以集成方式从 Marketplace 安装，也提供 add-on、Docker、PyPI/uvx 等运行方式；支持本地网络与经 Nabu Casa 的远程接入，提供 Read Only Mode、按工具审批、自动备份与独立专用账户等安全设置。要求 Home Assistant 2026.12.1 及以上版本和管理员账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85 个工具覆盖搜索、控制、自动化、监控、备份与系统管理
- 经 MCP 协议对接任何支持该协议的 AI 应用
- 支持集成、add-on、Docker、PyPI/uvx 多种安装运行方式
- 提供 Read Only Mode、工具审批与自动编辑备份

## 适用场景

- 用自然语言让 AI 助手创建和修改家庭自动化
- 让 AI 分析自动化执行轨迹并排查故障
- 通过对话批量控制设备和管理仪表盘

## 场景标签

 · 领域:智能家居/自动化工具

## 证据(README 行号)

> L16:  HA-MCP connects your AI assistant to Home Assistant.
> L45: You keep using the AI app you already know. HA-MCP gives it the tools to work with your Home Assistant. The two tal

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9432dfd187dc` · [字段定义](../../DATASET.md)*
