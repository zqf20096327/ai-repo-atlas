# KallistoX/mcp-unifi-applications

⭐ 45 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/KallistoX/mcp-unifi-applications) · [官网](https://pypi.org/project/mcp-unifi-applications/) · 个人维护

**为 AI agent 提供可查询 UniFi API 文档的 MCP server**

将 Ubiquiti 官方 UniFi API 文档（Network、Protect、Site Manager、InnerSpace、Mobility 及已下线的 Carrier Fabric 的最后版本）打包为 MCP server 供 agent 查询。提供端点模糊搜索、按字段的 schema 子树下钻、五种语言（curl/Go/Node.js/Python/Ansible）示例与响应样例共 10 个工具。只读且无需控制器凭据，不接触真实网络；抓取的文档随包内置，自动工作流每周检查上游更新并发布新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search_endpoints/get_field_schema 支持端点搜索与字段级 schema 子树返回，避免整份 schema 进入上下文
- get_example 提供 curl、Go、Node.js、Python、Ansible 五种语言的请求示例与响应样例
- 覆盖 6 个 UniFi 应用 API，含 Ubiquiti 已下线的 Carrier Fabric 文档存档
- 每周自动检查 developer.ui.com 并自动发布新 API 版本

## 适用场景

- 让 Claude 等 agent 查询 UniFi API 端点、字段与示例来编写集成代码
- 在 agent 上下文受限时按需获取小粒度的 API schema 片段
- 查阅已从官方站点下线的 Carrier Fabric API 文档

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: An MCP server that makes the official UniFi API documentation
> L133: or change live state. This one is a **knowledge plane** and never sees your network.
> L15: It is **read-only and credential-free**. It serves documentation and never talks to

## 星数曲线

```mermaid
xychart-beta
    title "KallistoX/mcp-unifi-applications 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 44]
```

2026-11-18 40 → 2026-12-17 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8ed12e71274d` · [字段定义](../../DATASET.md)*
