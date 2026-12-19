# KallistoX/mcp-unifi-applications

⭐ 45 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/KallistoX/mcp-unifi-applications) · [官网](https://pypi.org/project/mcp-unifi-applications/) · 个人维护

**把 UniFi 官方 API 文档变为 AI agent 可查询的 MCP server**

一个 MCP server，将 Ubiquiti 官方发布的 UniFi API 文档（Network、Protect、Site Manager、InnerSpace、Mobility 及已下线的 Carrier Fabric）打包为 AI agent 可查询的知识源，提供端点模糊搜索、完整 schema、字段级子树下钻以及 curl/Go/Node.js/Python/Ansible 五种语言的示例。文档随包发布，每周自动检查上游更新。只读、不需要控制器凭据与 API key，不与控制器通信。通过 uvx 或 pip 运行，配置到支持 MCP 的客户端。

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

- 覆盖 Ubiquiti 发布的 6 个应用的 API 文档，含已下线的 Carrier Fabric 存档
- get_field_schema 只返回字段子树，避免整份 schema 撑爆上下文
- 每个端点附最多 10 个代码示例与响应样例，5 种语言
- 每周自动检查 developer.ui.com 并自动发布新 API 版本

## 适用场景

- 让 Claude 等 MCP 客户端直接查询 UniFi API 的端点与参数
- 编写调用 UniFi API 的代码时查找请求示例
- 查阅已不再官方发布的 Carrier Fabric API 文档
- 与控制实际设备的 UniFi control-plane MCP server 配合使用

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: An MCP server that makes the official UniFi API documentation
> L133: or change live state. This one is a **knowledge plane** and never sees your network.

## 星数曲线

```mermaid
xychart-beta
    title "KallistoX/mcp-unifi-applications 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 39 --> 46
    line [40, 41, 42, 43, 44, 45, 45]
```

2026-11-20 40 → 2026-12-19 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0cf838c6db2e` · [字段定义](../../DATASET.md)*
