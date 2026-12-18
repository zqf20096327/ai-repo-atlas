# sparelay/sparelay

⭐ 5 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sparelay/sparelay) · 个人维护

**自托管搜索网关：为 OpenWebUI、LLM agent 与 RAG 聚合搜索 API**

部署在应用与多个搜索 API 之间的自托管网关服务：注册自有搜索服务账号，按拖拽顺序组成回退链路，调用统一端点；某 provider 报错、超时、限流或返回空结果时自动切换下一个，并将 429 响应的 provider 置入冷却窗口。内置 Web UI 提供仪表盘（成功率、延迟、回退趋势）、搜索 playground、用量统计与逐请求日志，同时暴露 OpenWebUI 兼容的 HTTP 搜索端点和 MCP 工具 search_web。以 Docker 镜像分发，依赖 API_KEY 鉴权并加密管理会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多搜索 provider 回退路由，429 冷却窗口机制
- OpenWebUI 兼容 HTTP 端点与 MCP Streamable HTTP 端点（search_web 工具）
- 内置仪表盘、playground、用量分析与逐请求搜索日志
- 自托管运行，单 API_KEY 同时保护管理 UI 与 Bearer API

## 适用场景

- 为 OpenWebUI 配置统一的外部网页搜索端点
- 给 MCP 客户端中的 agent 提供带自动回退的网页搜索工具
- RAG 管道中聚合多个搜索 API 并统一记录调用日志

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14:  One search API. Many providers. Automatic fallback.
> L32: Sparelay sits between your application and search APIs. Register the providers you already pay for, put them in the
> L34: It ships with a web UI for provider management, a search playground, usage analytics, search logs, and an MCP endpo

## 星数曲线

```mermaid
xychart-beta
    title "sparelay/sparelay 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-18 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `889cc39924b6` · [字段定义](../../DATASET.md)*
