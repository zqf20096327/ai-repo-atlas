# yetone/magpie

⭐ 46,660 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**多订阅池化本地网关：让任一 agent 用所有已购模型额度**

以本地应用与本地网关（127.0.0.1:3425）形式管理用户已订阅的各家模型服务：汇总订阅账号、按量计费 key 与本地模型为统一模型列表，改写各 agent 自身配置文件中的关键项实现任选模型；额度耗尽时按路由组规则（smart/order/rotate/usage/pace）切换账号或供应商；提供本地隐私脱敏、订阅账号发现、每日预热与插件机制。支持 macOS/Windows/Linux、Docker、Termux，含 GUI、TUI、Web UI 与 CLI。面向同时使用多个 agent、多个供应商或多账号的用户。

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

- 本地网关翻译 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 协议，含流式、工具调用与推理内容
- 路由组五种模式在账号与供应商间自动接管，agent 侧不报错
- 本地脱敏：key/邮箱等在请求发出前替换为占位符、回复中还原
- 订阅账号发现可关闭（MAGPIE_NO_ACCOUNTS=1 或设置开关）

## 适用场景

- 让 Claude Code 使用 ChatGPT 订阅里的模型
- 一个额度用完后自动切换到下一个账号或供应商
- 在把 prompt 发给供应商前掩盖本机 key 与密码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30822 --> 47602
    line [32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46204]
```

2026-11-08 32,220 → 2026-12-08 46,204（+13,984）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ea65e84113d5` · [字段定义](../../DATASET.md)*
