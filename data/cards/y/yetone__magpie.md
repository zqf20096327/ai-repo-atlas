# yetone/magpie

⭐ 47,981 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已订阅的多家模型套餐池化，供任意 agent 共用与故障切换**

本地网关应用：把用户付费的各模型订阅与 API key（Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 及按量 key、本地模型）统一池化，agent 侧通过 127.0.0.1:3425 网关以 OpenAI/Anthropic/Gemini 协议访问，额度耗尽时按路由组在账户与模型间切换。提供模型选择器、订阅账户发现（可关闭）、本地隐私脱敏（默认关闭）、多种路由模式（smart/order/rotate/usage/pace）。提供菜单栏、TUI、Web UI、CLI、Docker 与 Termux 形态，单账户无路由组时无法切换。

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

- 本地网关 127.0.0.1:3425 翻译 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议，含流式、工具调用与推理
- 路由组支持 smart/order/rotate/usage/pace 五种切换模式，账户间 failover
- 本地隐私脱敏：规则匹配加可选本机模型，占位符在回复中还原，值仅存内存
- 读取 agent 的登录凭据发现订阅（Keychain/Secret Service/Credential Manager 可隔离）

## 适用场景

- 多个 agent（Claude Code、Codex 等）共用我买的各家订阅与 key
- 一个套餐额度用完自动切到下一个账户或模型
- 在 prompt 中隐藏 API key 等敏感信息再发给厂商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L132: A **routing group** is several models an agent picks as one, such as `group/daily-coding`. The gateway spreads req

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 34918 --> 48894
    line [36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730]
```

2026-11-13 36,082 → 2026-12-12 47,730（+11,648）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7ee0c5d58d5f` · [字段定义](../../DATASET.md)*
