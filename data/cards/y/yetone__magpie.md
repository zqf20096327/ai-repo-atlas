# yetone/magpie

⭐ 51,317 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护

**把多个付费订阅池化为本地网关，供任意 AI agent 使用**

magpie 是一个本地网关应用：将用户付费的 Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等订阅计划聚合到 127.0.0.1:3425 端口，供 Claude Code、Codex、Claude Desktop 等约百个 agent 调用。核心机制包括：一个账号配额耗尽后自动切换到下一个账号或模型的故障转移、smart/order/rotate/usage/pace 五种路由分组模式、可选的本地隐私脱敏（默认关闭）、订阅账号自动发现。支持 macOS/Windows/Linux/Docker/Termux，提供 GUI、TUI、CLI 多形态。适合同时使用多个 agent 和多个付费计划的用户。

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

- 本地网关支持 OpenAI Chat/Responses、Anthropic Messages 和 Gemini 协议互译
- 路由分组提供 smart/order/rotate/usage/pace 五种配额切换模式
- 可选本地隐私脱敏：密钥、密码、邮箱在本机替换后发出、回复中还原
- 提供 GUI、菜单栏、TUI、web UI 和 CLI 多种运行形态

## 适用场景

- 在 Claude Code 里使用 ChatGPT Pro 或 GLM Coding Plan 的额度
- 一个账号或模型配额用完后自动切换到下一个
- 把提示词中的密钥和敏感信息在本机脱敏后再发给厂商
- 为多个 agent 统一管理和切换模型配置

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 38884 --> 52447
    line [40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317]
```

2026-11-24 40,014 → 2026-12-23 51,317（+11,303）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a8386a867a26` · [字段定义](../../DATASET.md)*
