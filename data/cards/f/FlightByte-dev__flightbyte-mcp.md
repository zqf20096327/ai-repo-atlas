# FlightByte-dev/flightbyte-mcp

⭐ 15 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/FlightByte-dev/flightbyte-mcp) · [官网](https://flightbyte.dev/docs/mcp) · 组织维护

**把实时航班状态与签名 webhook 以 MCP 工具形式接入 AI 助手**

一个航班数据 MCP 服务器，提供实时航班状态查询（航班阶段、登机口、航站楼、延误、行李转盘）、航班搜索与时间线查询，以及带签名 webhook 的航班订阅管理（创建/暂停/恢复/删除、投递记录排查），另有免 key 的文档搜索与页面读取工具。支持托管端点或 npx 本地运行，接入 Claude、Cursor、VS Code 等任意 MCP 客户端；托管端点为 OAuth 2.1 保护资源，支持 PKCE 与令牌交换。需注册获取 API key，订阅工具按套餐计费。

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

- 航班实时快照、搜索与航司变更时间线三类只读工具
- 签名 webhook 订阅全生命周期管理与投递调试工具
- 免 key 的文档搜索/读取工具，供助手先读文档
- 工具标注 read-only/destructive，密钥不进入模型上下文

## 适用场景

- 在 Claude/Cursor 里直接问航班是否准点、哪个登机口
- 监控指定航班并在每次变化时推送到自己的 webhook 接收端
- 排查 webhook 未触发的投递记录与 HTTP 错误
- 让 AI 助手按官方文档为 Express 应用写带签名校验的接收器

## 场景标签

 · 领域:航空/航班数据 API 工具

## 证据(README 行号)

> L7:  FlightByte MCP server
> L9:  Live flight status and flight webhooks as tools for your AI assistant.
> L96: Parameters carry the API's own names (`carrier`, `flightNumber`, `date`, `origin`, `webhookUrl`, `Idempotency-Key`,

## 星数曲线

```mermaid
xychart-beta
    title "FlightByte-dev/flightbyte-mcp 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 15, 15]
```

2026-12-30 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ca6679858196` · [字段定义](../../DATASET.md)*
