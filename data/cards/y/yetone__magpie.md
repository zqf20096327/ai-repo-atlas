# yetone/magpie

⭐ 53,351 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个已付费的 AI 订阅/密钥池化到本地网关供任意 agent 使用**

magpie 是一个本地应用与本地网关（127.0.0.1:3425），把用户订阅的 Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等，以及 API 密钥和本地模型池化为统一供应商列表，供 Claude Code、Codex、Gemini CLI 等任意 agent 调用。网关在 OpenAI、Anthropic、Gemini 协议间互译（含流式、工具调用、推理）。配额耗尽时按路由组切换到下一账号或模型；memory/skills/MCP 存于本地 Library 可跨 agent 共享；默认关闭的隐私掩码在本地替换密钥等敏感值。支持 macOS/Windows/Linux/Docker/Termux。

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

- 本地网关翻译 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议
- 路由组提供 smart/order/rotate/usage/pace 等配额切换模式
- 隐私掩码在本地替换请求中的密钥/密码/邮箱并在回复中还原
- memory、skills、MCP 服务器存于本地 Library，跨 agent 共享

## 适用场景

- 同时使用多个 agent 和多个模型订阅，统一在一处切换
- 某个订阅配额用完时自动切换到下一个账号或模型
- 希望 agent 请求中的密钥和密码不出本机

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L80:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 42201 --> 54364
    line [43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317, 51616, 51951, 52265, 52545, 52767, 53351]
```

2026-12-01 43,214 → 2026-12-30 53,351（+10,137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c98d08592ca5` · [字段定义](../../DATASET.md)*
