# yetone/magpie

⭐ 42,860 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**为多 agent 汇集已购订阅与 API 的本地网关**

本地运行的网关型应用：把用户已付费的订阅（Claude、ChatGPT、Copilot 等）与按量付费 key、本地模型汇入统一池，在 127.0.0.1:3425 提供 OpenAI、Anthropic、Gemini 协议并互相翻译（含流式、工具调用、推理）。面向同时使用多个 agent 与多个服务商的用户，核心机制包括账号故障转移、五种模式的路由分组、意图路由，以及默认关闭的本地隐私脱敏。提供 macOS/Windows/Linux 桌面、TUI、Web UI、CLI、Docker 与 Termux 形态，卸载脚本可还原 agent 原配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 89,126 位贡献者
- 涨星:近 1 天 **+1,002**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX / ANDROID / WEB · 协议:MCP / OLLAMA

## 能力要点

- 本地网关翻译 OpenAI/Anthropic/Gemini 协议，含流式、工具调用与推理
- 路由分组支持 smart/order/rotate/usage/pace 五种配额调度模式
- 本地隐私脱敏：密钥、密码、邮箱在请求发出前替换为占位符并回填
- 支持订阅账号发现、多账号故障转移与每日预热

## 适用场景

- 一个订阅的配额用完后自动切换到下一个账号或服务商
- 在 Claude Code 里使用 ChatGPT 订阅的模型，或在 Codex 里使用 Claude 模型
- 把提示词中的密钥和密码在本地脱敏后再发给厂商
- 按意图把测试请求路由到强模型、简单问题路由到便宜模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 18469 --> 45077
    line [22527, 23537, 24534, 25336, 26200, 26878, 27524, 20686, 32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860]
```

2026-10-27 22,527 → 2026-11-29 42,860（+20,333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2af39ff8d577` · [字段定义](../../DATASET.md)*
