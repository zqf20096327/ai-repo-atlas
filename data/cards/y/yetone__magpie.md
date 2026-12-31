# yetone/magpie

⭐ 53,666 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护

**把多个付费模型套餐汇聚成本地网关，供任意 agent 共用**

一个本地应用加本地网关（127.0.0.1:3425）：把用户已付费的订阅与 API key（Claude、ChatGPT、Copilot、GLM、Kimi Code 等）汇成一个模型池，供 90+ 个 agent（Claude Code、Codex、Gemini CLI 等）共用；配额耗尽时按路由组自动切换到下一账号或模型。网关在 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议间翻译，支持流式、工具调用与推理。另有本地隐私脱敏、记忆/skills/MCP 配置随 agent 切换共享、失败账号切换与每日预热。支持 macOS/Windows/Linux、Docker 与 Termux，提供 GUI/TUI/CLI 多形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 89,126 位贡献者
- 涨星:近 1 天 **+1,002**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX / ANDROID / WEB · 协议:MCP / OLLAMA

## 能力要点

- 本地网关翻译 OpenAI Chat/Responses、Anthropic Messages、Gemini 四种协议（含流式/工具调用/推理）
- 路由组在多账号与多模型间自动故障切换，配额耗尽时 agent 不感知错误
- 本地隐私脱敏：密钥/邮箱等在请求离开本机前替换为占位符，回复中还原
- 记忆、skills、MCP 服务器集中存于本机 Library，跨 agent 共享

## 适用场景

- 同时使用 Claude Code 和 Codex，想共用一个订阅的额度
- 一个账号配额耗尽时自动切换到另一个账号继续工作
- 多 agent 间共享记忆与 MCP 配置而不重复配置
- 让 prompt 中的密钥不出本机即被脱敏

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 42874 --> 54647
    line [43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317, 51616, 51951, 52265, 52545, 52767, 53351, 53666]
```

2026-12-02 43,855 → 2026-12-31 53,666（+9,811）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9af86f79df27` · [字段定义](../../DATASET.md)*
