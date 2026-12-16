# yetone/magpie

⭐ 48,997 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**本地网关池化多订阅，供任意 agent 共用**

magpie 是一个本地网关应用：把用户为各 agent 购买的订阅与 API key 汇聚到 127.0.0.1:3425，该网关实现 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 四种协议并在其间互译，含流式、工具调用与推理。代理端配置由 magpie 原子化改写；配额用尽时按路由组（smart/order/rotate/usage/pace 五种模式）切换到下一账号或模型。另提供本地运行的隐私脱敏（默认关闭）、订阅发现与卸载还原机制。支持 macOS/Windows/Linux/Docker/Termux。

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

- 本地网关翻译 OpenAI/Anthropic/Gemini 四种协议，含流式与工具调用
- 路由组五种模式（smart/order/rotate/usage/pace）做配额用尽的账号切换
- 本地脱敏：密钥/密码/邮箱在请求离开前替换为占位符并回填
- 从 agent 本地登录文件与系统钥匙串读取订阅，可关闭

## 适用场景

- 多个 agent 共用多个已付费订阅与 key
- 某订阅配额用完时自动切换到下一账号或模型
- 不让 API key 等敏感值发送给模型厂商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L35: It's for you if you use more than one agent, more than one provider, or more than one account. If you use one agent

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 36397 --> 50142
    line [37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997]
```

2026-11-17 37,542 → 2026-12-16 48,997（+11,455）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fc6348ce154a` · [字段定义](../../DATASET.md)*
