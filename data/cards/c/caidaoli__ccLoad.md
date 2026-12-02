# caidaoli/ccLoad

⭐ 449 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护 · 中文 README

**自托管 AI API 网关：为 Claude Code/Codex 等客户端池化密钥与订阅账号**

用 Go 编写的自托管 AI API 网关，运行于自有服务器。将官方 API 密钥、中转服务与 ChatGPT/Claude/Codex 订阅账号统一为 Channel 上游，客户端只需指向网关地址与 ccLoad token。机制包括：按模型名路由到可用 Channel、首字节前失败自动 failover、按 key/模型/URL 粒度的指数退避冷却、Anthropic/OpenAI/Gemini 协议互转、按 token 的模型与预算限额、成本统计与每日/每月消费上限。单二进制内嵌 SQLite，需设置 CCLOAD_PASS 管理密码，默认监听 8080。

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

- 多上游 Channel 池化：API 密钥与 Codex/Claude/Cursor 等订阅账号均可作为通道，支持浏览器授权或凭证导入
- 客户端无感 failover 与分级冷却，含 SSE 流内限速与伪 200 错误识别
- Anthropic Messages、OpenAI Chat、Codex Responses（含 WebSocket）与 Gemini 协议互转
- 成本追踪覆盖缓存读写、长上下文分层与 service_tier，支持按通道/按 token 设消费上限

## 适用场景

- 多个 AI 订阅与备用 API key 合并使用，避免额度耗尽中断编码会话
- 团队为每个成员发放带预算与并发限制的 token，统一保管上游凭证
- 运维大量上游通道：优先级、健康排序、定时检查与 CSV 导入导出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: ccLoad is a gateway you run on your own computer or server. It manages all of those sources, and every client only 
> L198: A reverse proxy forwards requests. ccLoad is built for coding agents that stream long responses, run for hours, an
> L201: - **Any client on any upstream**: Anthropic Messages, OpenAI Chat, Codex Responses and Gemini clients can all use 

## 星数曲线

```mermaid
xychart-beta
    title "caidaoli/ccLoad 星数(近 19 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 424 --> 452
    line [428, 429, 430, 426, 434, 437, 438, 439, 440, 442, 444, 443, 445, 446, 448, 449, 450, 448, 449]
```

2026-10-30 428 → 2026-12-02 449（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `80a91fee7f58` · [字段定义](../../DATASET.md)*
