# yetone/magpie

⭐ 52,265 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个已付费模型计划池化到本地网关，供任意 agent 使用**

本地运行的应用与网关（127.0.0.1:3425）：把用户订阅的 Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等计划以及 API key、本地模型统一池化，将 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议互转后供给各 agent。配额耗尽时按路由组（smart/order/rotate/usage/pace）切换账号或模型；提供模型选择器改写 agent 配置、隐私脱敏（本机掩码后复原）、订阅账号发现等机制。支持 macOS/Windows/Linux/Docker/Termux，含菜单栏、TUI、Web UI 与 CLI 形态。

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

- 本地网关在 OpenAI、Anthropic、Gemini 协议间互转（含流式、工具调用、推理）
- 路由组在账号/模型间自动接管，quota 耗尽不向 agent 报错
- 隐私脱敏在本机掩码密钥/邮箱等敏感值并回填（默认关闭，需手动开启）
- 支持 90+ agent，任何接受 base URL 的工具都可接入网关

## 适用场景

- 让 Claude Code 使用 ChatGPT Pro 的额度
- 多个 agent 共享同一批订阅与 API key，按优先级自动切换
- 在发送给厂商前掩码提示词中的密钥与隐私信息

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L77: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L79:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 40981 --> 53290
    line [42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317, 51616, 51951, 52265]
```

2026-11-27 42,006 → 2026-12-26 52,265（+10,259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1484b9a2b45d` · [字段定义](../../DATASET.md)*
