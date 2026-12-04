# wiresage/mikrotik-mcp

⭐ 367 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/wiresage/mikrotik-mcp) · [官网](https://mikrotik-mcp.com) · 组织维护

**让 AI 助手通过自然语言管理 MikroTik RouterOS 设备的 MCP 服务器**

在 AI 助手与 MikroTik RouterOS 设备之间提供桥接层：通过 MCP 协议暴露数百个工具调用，使助手能以自然语言请求执行管理 VLAN、配置防火墙规则、处理 DNS 等操作。0.14.0 起支持通过 inventory 结构管理多台设备。以 Python 包发布于 PyPI，提供针对 Claude Desktop、Claude Code 与 MCP Inspector 的集成配置文档，另有独立文档站点。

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

- 通过 MCP 暴露数百个 RouterOS 工具调用
- 支持 VLAN、防火墙、DNS 等管理操作
- inventory 机制支持管理多台 MikroTik 设备
- 提供 Claude Desktop/Claude Code 集成配置指南

## 适用场景

- 用自然语言让 AI 助手配置路由器防火墙规则
- 通过 inventory 批量管理多台 MikroTik 设备
- 用 MCP Inspector 交互式测试工具调用

## 场景标签

 · 领域:网络运维/AI 基础设施

## 证据(README 行号)

> L16: MikroTik MCP provides a bridge between AI assistants and MikroTik RouterOS devices. It allows AI assistants to inte
> L30: > Since MikroTik MCP version `0.14.0`, the MikroTik MCP will allow you to manage multiple MikroTik devices within y

## 星数曲线

```mermaid
xychart-beta
    title "wiresage/mikrotik-mcp 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 299 --> 373
    line [312, 313, 305, 327, 331, 332, 334, 336, 338, 341, 344, 348, 349, 354, 356, 357, 361, 363, 364, 367, 367]
```

2026-11-01 312 → 2026-12-04 367（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `93bc9a010811` · [字段定义](../../DATASET.md)*
