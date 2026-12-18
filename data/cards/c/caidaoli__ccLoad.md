# caidaoli/ccLoad

⭐ 455 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护 · 中文 README

**自托管 AI API 网关：聚合密钥与订阅账号，故障转移与成本追踪**

ccLoad 是一个自托管的 AI API 网关，用 Go 编写并内置 SQLite 与管理控制台。它将官方 API 密钥、第三方中转服务和 ChatGPT/Claude 等订阅账号统一为通道，客户端只需配置 ccLoad 地址与 ccLoad token 即可访问；支持按模型名路由、上游失败时的透明故障转移与指数退避冷却、协议转换（Anthropic Messages/OpenAI Chat/Codex Responses/Gemini），以及按通道和 token 的花费上限与成本统计。安装需设置管理员密码 CCLOAD_PASS，默认监听 8080 端口。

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

- 支持订阅账号与 API 密钥混合作为通道（Codex/ChatGPT、Claude、Vertex AI 等）
- 客户端无感知的故障转移与通道级冷却（指数退避、尊重上游重置时间）
- 跨协议转换：Anthropic/OpenAI/Codex/Gemini 客户端可访问任何服务的通道
- 按通道与 token 的花费上限、成本统计（含缓存读写与长上下文计费）

## 适用场景

- 多个 AI 订阅与 API 密钥统一管理，配额耗尽时 Claude Code/Codex 会话不中断
- 团队共享模型访问，为成员分配带预算与并发限制的 token
- 运维多条上游通道，按优先级与健康状态调度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI API gateway for Claude Code, Codex, Gemini, and OpenAI-compatible clients.**
> L20: ccLoad is a gateway you run on your own computer or server. It manages all of those sources, and every client only 
> L201: - **Any client on any upstream**: Anthropic Messages, OpenAI Chat, Codex Responses and Gemini clients can all use 

## 星数曲线

```mermaid
xychart-beta
    title "caidaoli/ccLoad 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 442 --> 456
    line [444, 443, 445, 446, 448, 449, 450, 448, 449, 450, 451, 452, 453, 454, 455, 455]
```

2026-11-19 444 → 2026-12-18 455（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `13202b860b73` · [字段定义](../../DATASET.md)*
