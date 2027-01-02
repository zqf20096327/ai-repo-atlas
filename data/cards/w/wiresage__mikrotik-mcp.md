# wiresage/mikrotik-mcp

⭐ 399 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wiresage/mikrotik-mcp) · [官网](https://mikrotik-mcp.com) · 组织维护

**让 AI 助手通过 MCP 管理 MikroTik RouterOS 设备的服务器**

MikroTik MCP 在 AI 助手与 MikroTik RouterOS 设备之间提供桥梁：通过 MCP 协议暴露数百个工具调用，使 AI 助手能以自然语言执行 VLAN 管理、防火墙规则配置、DNS 设置等路由器操作。自 0.14.0 起支持通过 inventory 管理多台设备。以 PyPI 包分发（MIT 许可），提供 Claude Desktop、Claude Code 与 MCP Inspector 的集成配置指引及演示视频。README 未给出具体安装命令，详见独立文档站。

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

- 通过 MCP 协议暴露数百个 RouterOS 工具调用
- 支持 VLAN、防火墙规则、DNS 等配置操作
- 0.14.0 起支持多设备 fleet/inventory 管理
- 提供 Claude Desktop / Claude Code / MCP Inspector 集成指引

## 适用场景

- 用自然语言让 AI 助手配置路由器的防火墙和 VLAN
- 通过 inventory 统一管理多台 MikroTik 设备
- 用 MCP Inspector 交互式测试工具调用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: MikroTik MCP provides a bridge between AI assistants and MikroTik RouterOS devices. It allows AI assistants to inte
> L30: > Since MikroTik MCP version `0.14.0`, the MikroTik MCP will allow you to manage multiple MikroTik devices within y

## 星数曲线

```mermaid
xychart-beta
    title "wiresage/mikrotik-mcp 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 364 --> 402
    line [367, 368, 371, 372, 374, 375, 378, 381, 382, 384, 385, 387, 388, 390, 391, 393, 394, 397, 398, 399, 399]
```

2026-12-04 367 → 2027-01-02 399（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bc6f1f299fb5` · [字段定义](../../DATASET.md)*
