# caidaoli/ccLoad

⭐ 452 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护 · 中文 README

**自托管 AI API 网关：为多客户端聚合池化 API key 与订阅账号**

ccLoad 是一个用 Go 编写的自托管 AI API 网关，把官方 API key、第三方中转服务和 Codex/Claude 等订阅账号统一为通道（Channel），客户端只需配置 ccLoad 地址与令牌即可访问。核心机制包括按模型名选择通道的优先级路由、健康检查、指数退避冷却、分级故障转移、客户端与上游协议间的自动转换、每请求日志与成本核算及按通道/令牌的支出上限。单二进制内嵌 SQLite 与管理控制台，MySQL/PostgreSQL 可选。适合持有多个 AI 订阅的开发者、共享模型访问的团队和多通道运维人员。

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

- Anthropic/OpenAI/Codex/Gemini 协议间自动转换，客户端可接任意上游
- 首字节前故障转移与分级冷却（key/模型/通道级隔离）
- 订阅账号登录作为通道，支持令牌刷新与额度跟随
- 成本核算覆盖缓存读写与长上下文分档，支持按日/按令牌封顶

## 适用场景

- 多个 AI 订阅额度互补，避免 Claude Code 会话因配额耗尽中断
- 团队为成员发放带模型/预算/并发限制的令牌，统一保管上游凭据
- 运维多通道接入，配置优先级、健康排序与请求日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: ccLoad is a gateway you run on your own computer or server. It manages all of those sources, and every client only 
> L191: - **Any client on any upstream**: Anthropic Messages, OpenAI Chat, Codex Responses and Gemini clients can all use 

## 星数曲线

```mermaid
xychart-beta
    title "caidaoli/ccLoad 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 447 --> 456
    line [448, 449, 450, 451, 452, 453, 454, 455, 454, 452, 453, 452]
```

2026-12-01 448 → 2026-12-30 452（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8d2fe57eab26` · [字段定义](../../DATASET.md)*
