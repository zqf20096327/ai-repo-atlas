# nugroho-jose/mcp-hub

⭐ 440 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/nugroho-jose/mcp-hub) · [官网](https://nugroho-jose.github.io/mcp-hub/) · 个人维护

**给 AI 客户端用户集中管理本地 MCP 服务器与工具权限的桌面应用**

Mcp Hub 是一款 Windows 10/11 本地桌面应用，用于管理 Model Context Protocol 服务器：提供 Servers 面板查看与重启服务器、Connections 标签配置服务器连接、按客户端划分工作区与权限规则、Tool Registry 注册与禁用工具、Tool Activity 日志记录调用来源与参数、工作区配置可导出为 bundle 以便迁移。以参考页形式提供文档，面向需要将本地 MCP 服务器接入桌面 AI 客户端并控制工具调用的开发者与数据分析师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Servers 面板查看运行状态并手动重启服务器
- 按客户端划分工作区与工具权限规则
- Tool Activity 日志记录调用的服务器与参数
- 工作区配置导出为 bundle 用于交接

## 适用场景

- 把本地 MCP 服务器接入桌面 AI 客户端统一管理
- 为不同 AI 客户端分别设置工具权限避免越权调用
- 项目结束后导出配置包在新机器上复现服务器列表

## 场景标签

 · 领域:开发者工具/MCP 服务器管理

## 证据(README 行号)

> L59: Mcp Hub is a desktop application for managing Model Context Protocol servers locally. Model Context Protocol and re
> L5:  Mcp Hub - MCP server manager, local AI tool hub, desktop MCP client connector, tool permissions

## 星数曲线

```mermaid
xychart-beta
    title "nugroho-jose/mcp-hub 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 479
    line [42, 190, 264, 374, 440, 440]
```

2026-12-24 42 → 2026-12-29 440（+398）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e2c3cbf60950` · [字段定义](../../DATASET.md)*
