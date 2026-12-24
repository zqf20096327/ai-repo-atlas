# yetone/magpie

⭐ 51,951 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已购的多家模型套餐池化，供任意 agent 通过本地网关调用**

本地网关型桌面/终端应用：将用户订阅的 Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等套餐与 API key 汇聚到 127.0.0.1:3425 的统一网关，翻译 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 四种协议（含流式、工具调用、reasoning）。agent 侧改写其配置中的 base URL/key 即可接入任意模型；配额耗尽时按路由组（smart/order/rotate/usage/pace）切换账号或模型。可选的本地隐私脱敏将密钥/邮箱等替换为占位符。提供 macOS/Windows/Linux 应用、TUI、CLI、Docker 与 Termux 形态。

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
- 订阅账号池化与多账号故障切换（routing groups 五种模式）
- 本地隐私脱敏：占位符替换并在回复中还原，默认关闭
- 原子改写 agent 配置，支持 Profiles 一键切换多套模型布局

## 适用场景

- 在多个 agent（Claude Code、Codex 等）间复用已订阅的多家模型套餐
- 某家套餐配额耗尽时自动切换到下一个账号或模型
- 在提示词离开本机前脱敏密钥与个人信息

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L77: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39372 --> 52729
    line [40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317, 51616]
```

2026-11-25 40,485 → 2026-12-24 51,616（+11,131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `45e749dd26ff` · [字段定义](../../DATASET.md)*
