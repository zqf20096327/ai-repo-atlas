# caidaoli/ccLoad

⭐ 452 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护 · 中文 README

**自托管 AI API 网关：为多客户端统一池化密钥与订阅账号**

以 Go 单二进制运行的自托管网关，将官方 API key、中转服务与 ChatGPT/Claude/Codex 等订阅账号聚合为通道，客户端只需 ccLoad 地址加 ccLoad token 即可访问。按模型名路由通道，支持优先级、加权轮询、健康排序与按范围的指数退避冷却；协议不匹配时在 Anthropic Messages、OpenAI Chat、Codex Responses、Gemini 之间转换，含流式。提供管理控制台、按请求日志、成本统计与每日/按 token 消费上限。启动必须设置管理员密码 CCLOAD_PASS。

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

- 通道路由与范围化故障转移：key/model/channel/client 分级失败与冷却
- Anthropic/OpenAI/Codex/Gemini 协议间转换，含 Responses WebSocket 与 SSE 流
- 订阅账号授权接入（Codex/ChatGPT、Claude、Cursor 等）并支持 token 刷新
- 成本计量覆盖缓存读写、长上下文分档与 service_tier，可设消费上限

## 适用场景

- 把多个 AI 订阅与闲置 API key 合并，避免 Claude Code/Codex 会话因配额用尽中断
- 团队内按 token 分发模型访问并设置预算与并发限制
- 管理多上游通道的优先级、健康检查与请求日志
- 在公开部署前替换请求中的密钥与敏感信息占位符

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI API gateway for Claude Code, Codex, Gemini, and OpenAI-compatible clients.**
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `53e2a870a41a` · [字段定义](../../DATASET.md)*
