# yetone/magpie

⭐ 46,204 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个已付费 AI 订阅池化到本地网关，供任意 agent 复用**

本地运行的聚合网关（127.0.0.1:3425），将用户已付费的订阅与 API key（Claude、ChatGPT、Copilot、GLM、Kimi 等）池化为统一 provider，供任意支持 base URL 的 agent 使用；网关在 OpenAI/Anthropic/Gemini 协议间转换，含流式、工具调用与推理。提供路由组（smart/order/rotate/usage/pace）、多账号故障转移、订阅发现、可选的本地隐私掩码，以及菜单栏/TUI/Web/CLI 形态。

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

- 本地网关翻译 OpenAI/Anthropic/Gemini 协议，含流式与工具调用
- 路由组五种调度模式与多账号自动接管
- 订阅账号发现：读取 Claude Code/Codex 本地登录凭证
- 默认关闭的可选本地隐私掩码，密钥出机前替换、回复中还原

## 适用场景

- 多个订阅配额互为备份，一个用尽自动切换下一个
- 让 Claude Code 使用 ChatGPT 或 GLM 编码计划的模型
- 在本地对提示词中的密钥和敏感信息做掩码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L80:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 18135 --> 48755
    line [20686, 32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204]
```

2026-11-07 20,686 → 2026-12-07 46,204（+25,518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `01cd564a4169` · [字段定义](../../DATASET.md)*
