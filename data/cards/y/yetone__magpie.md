# yetone/magpie

⭐ 45,268 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个已付费模型套餐池化，供任意 Agent 使用的本地网关**

一个本地应用与本地网关（127.0.0.1:3425）：将用户在 Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等订阅与 API key 池化为统一资源，供 Claude Code、Codex 等上百种 Agent 选用。网关在 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 协议间翻译，含流式、工具调用与推理。机制包括路由组（smart/order/rotate/usage/pace）、多账户故障转移、默认关闭的本地隐私脱敏、意图路由与插件系统。适用于同时使用多个 Agent、多个供应商或多账户的用户；单一 Agent 单套餐用户 README 明确表示不需要。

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

- 本地网关翻译 OpenAI Chat / OpenAI Responses / Anthropic Messages / Gemini 协议
- 路由组五种模式与多账户配额故障转移，Agent 不感知切换
- 本地脱敏（默认关闭）：密钥/密码/邮箱在请求离开本机前替换、回复中还原
- 支持 macOS/Windows/Linux 的菜单栏、窗口、TUI、Web UI、CLI、Docker 与 Termux

## 适用场景

- 把 ChatGPT Pro 订阅的模型用于 Claude Code 等其他 Agent
- 某个套餐配额用尽后自动切换到下一账户或模型
- 在发送提示词前对本机密钥和隐私信息做脱敏
- 用 CLI 一条命令为 Agent 切换模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L113: > **Presets include** Anthropic · OpenAI · Google Gemini · Google Vertex AI · Amazon Bedrock (runtime and Mantle) 

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 18228 --> 47726
    line [26878, 27524, 20686, 32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268]
```

2026-11-01 26,878 → 2026-12-04 45,268（+18,390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6d0c437b9810` · [字段定义](../../DATASET.md)*
