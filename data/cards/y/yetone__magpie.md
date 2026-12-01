# yetone/magpie

⭐ 43,214 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已付费的多个模型订阅池化，供任意 agent 使用的本地网关**

本地运行的代理网关应用（127.0.0.1:3425）：读取用户已登录的订阅账号（Claude Code、Codex 文件与 Keychain）与各类 API key，统一暴露为 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议并互相转译，含流式、工具调用与推理内容。核心机制是路由组（smart/order/rotate/usage/pace 五种模式）在多账号多模型间故障转移，以及可选的本机隐私脱敏（默认关闭，正则加本地模型识别密钥、邮箱等并以占位符替换）。提供菜单栏应用、窗口、TUI、Web UI 与 CLI，支持 macOS/Windows/Linux/Docker/Termux。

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

- 本地网关转译 OpenAI/Anthropic/Gemini 协议，含流式与工具调用
- 路由组五种模式在多账号/多模型间自动接管配额
- 订阅账号自动发现与多账号故障转移，含每日预热
- 本机隐私脱敏：密钥/邮箱替换为占位符并在回复中还原

## 适用场景

- 在 Claude Code 上使用 ChatGPT Pro 订阅（或在 Codex 上用 Claude Max）
- 一个订阅配额耗尽时自动切到下一个账号或模型
- 多个 agent 统一从一个模型列表里切换模型
- 让发往厂商的请求先在本机脱敏密钥与个人信息

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L132: A **routing group** is several models an agent picks as one, such as `group/daily-coding`. The gateway spreads req
> L30: - **Pool every plan you pay for**: the Claude, ChatGPT, Copilot, Gemini or Grok plan you're signed in to, a coding 

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 18434 --> 45466
    line [24534, 25336, 26200, 26878, 27524, 20686, 32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43214]
```

2026-10-29 24,534 → 2026-12-01 43,214（+18,680）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `deceef9afa8c` · [字段定义](../../DATASET.md)*
