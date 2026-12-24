# KallistoX/mcp-unifi-applications

⭐ 46 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/KallistoX/mcp-unifi-applications) · [官网](https://pypi.org/project/mcp-unifi-applications/) · 个人维护

**把 UniFi 官方 API 文档做成 AI agent 可查询的 MCP 服务器**

以 MCP 服务器形式发布，将 Ubiquiti 官方 UniFi API 文档（Network、Protect、Site Manager、InnerSpace、Mobility 及已下线的 Carrier Fabric）打包供 AI agent 查询，提供端点模糊搜索、端点/字段 schema 下钻、5 种语言代码示例与响应样例等 10 个工具。只读、无需控制器凭据、文档随包分发，无 API key；工作流每周自动抓取上游新版本。与控制平面类 UniFi MCP 服务器互补。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个查询工具：端点搜索、schema 下钻到单字段子树、多语言示例
- 覆盖 6 个 UniFi 应用 API 文档，含上游已删除的 Carrier Fabric 存档
- 只读、无凭据、无需 API key，文档随包内置
- 每周自动检查 developer.ui.com 并发布新 API 版本

## 适用场景

- 让 Claude 等 agent 直接查询 UniFi API 用法并生成集成代码
- 编写自动化脚本时查找 UniFi 端点 schema 与示例
- 查阅已下线的 Carrier Fabric API 文档

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8: An MCP server that makes the official UniFi API documentation
> L133: or change live state. This one is a **knowledge plane** and never sees your network.

## 星数曲线

```mermaid
xychart-beta
    title "KallistoX/mcp-unifi-applications 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 39 --> 46
    line [40, 41, 42, 43, 44, 45, 45]
```

2026-11-25 40 → 2026-12-24 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `423181ef8c8d` · [字段定义](../../DATASET.md)*
