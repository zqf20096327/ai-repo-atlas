# caidaoli/ccLoad

⭐ 452 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护 · 中文 README

**自托管 AI API 网关：聚合多上游密钥与订阅账号供 Claude Code 等客户端**

运行在自己电脑或服务器上的网关程序，用 Go 编写，内置 SQLite 与管理控制台。将官方 API key、中转服务、ChatGPT/Claude 订阅账号等上游配置为 Channel，客户端只需 ccLoad 地址与 token 即可访问，客户端不接触真实上游密钥。按模型名选择通道，支持优先级加权轮询、按作用域分级冷却的故障转移、四种客户端协议间的相互转换、请求前敏感信息占位替换，以及按通道与 token 的费用统计与限额。提供 Docker、Docker Compose、Homebrew、二进制及 Hugging Face Spaces 部署方式。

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

- 订阅账号接入：Codex/ChatGPT、Claude、Cursor 等账号可登录为通道
- 协议转换：Anthropic Messages、OpenAI Chat、Codex Responses、Gemini 客户端互通
- 分级故障转移与指数退避冷却，SSE 流内限流与伪 200 错误计入失败
- 费用统计覆盖缓存读写、长上下文分档与图像生成，支持按日/月限额

## 适用场景

- 多个 AI 订阅与备用 API key 合并使用，配额耗尽自动切换
- 团队共享模型访问，给成员分配带预算与并发限制的 token
- 管理多上游通道的优先级、健康检查与请求日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI API gateway for Claude Code, Codex, Gemini, and OpenAI-compatible clients.**
> L18: You may have several AI sources: official API keys, third-party relay services, and ChatGPT or Claude subscriptions
> L191: - **Any client on any upstream**: Anthropic Messages, OpenAI Chat, Codex Responses and Gemini clients can all use 

## 星数曲线

```mermaid
xychart-beta
    title "caidaoli/ccLoad 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-26"]
    y-axis "stars" 447 --> 456
    line [449, 450, 448, 449, 450, 451, 452, 453, 454, 455, 454, 454]
```

2026-11-27 449 → 2026-12-26 454（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b343c383af22` · [字段定义](../../DATASET.md)*
