# caidaoli/ccLoad

⭐ 454 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护

**自托管 AI API 网关：为编码代理聚合多上游密钥与订阅账号**

以 Go 单二进制运行的自托管网关，将官方 API 密钥、中转服务与 ChatGPT/Claude/Codex 等订阅账号统一为渠道，客户端仅需网关地址与 ccLoad token 访问。核心机制包括：按模型名匹配渠道的路由、首个字节前失败时对客户端透明的 failover、渠道内按范围的指数退避冷却、协议间转换（Anthropic Messages/OpenAI Chat/Codex Responses/Gemini，含 WebSocket）、每 token 与渠道的费用计量与封顶、内置管理控制台。默认嵌入 SQLite，可选 MySQL/PostgreSQL。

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

- 订阅账号（Codex/Claude/Cursor 等 10 类）与 API 密钥统一作为渠道接入
- 协议自动转换：Anthropic/OpenAI/Codex/Gemini 客户端可互用任意渠道
- 首字节前 failover 与渠道内指数退避冷却，识别 SSE 流内伪装 200 的错误
- 按渠道/按 token 的费用计量、封顶与请求日志

## 适用场景

- 多个 AI 订阅与备用密钥合并，配额耗尽时 Claude Code/Codex 会话不中断
- 团队为成员分发带模型/预算/并发限制的 token，上游凭据集中保管
- 运维方以优先级、健康排序与定时检查管理大量渠道

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI API gateway for Claude Code, Codex, Gemini, and OpenAI-compatible clients.**
> L20: ccLoad is a gateway you run on your own computer or server. It manages all of those sources, and every client only 

## 星数曲线

```mermaid
xychart-beta
    title "caidaoli/ccLoad 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 441 --> 455
    line [442, 444, 443, 445, 446, 448, 449, 450, 448, 449, 450, 451, 452, 453, 454]
```

2026-11-17 442 → 2026-12-16 454（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `bfec5d77e932` · [字段定义](../../DATASET.md)*
