# yetone/magpie

⭐ 44,739 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**将多个已付费模型计划池化的本地网关，供任意 agent 使用**

本地网关应用，将用户已订阅的各模型计划（订阅账号、编码计划 key、按量 key、本地模型）汇入统一池，任何 agent 都可通过其 127.0.0.1:3425 网关使用，网关在 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议间转换。提供配额耗尽时的账号/路由组故障转移（smart/order/rotate/usage/pace 五种模式）、本地隐私掩码（默认关闭，需手动开启）、可选本地 CPU 模型（1.6 GB 下载）用于掩码识别。支持 70+ agent，安装方式含安装脚本、Nix、go install、Docker。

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

- 本地网关在 OpenAI/Anthropic/Gemini 协议间互转，含流式、工具调用与推理
- 路由组故障转移：一个账号配额耗尽自动切换下一个
- 本地隐私掩码：key/密码/邮箱在请求发出前替换、回复中还原
- macOS/Windows/Linux/Termux/Docker 运行，含菜单栏、TUI、Web UI 与 CLI

## 适用场景

- 我在多个 agent（Claude Code、Codex 等）间复用已付费的订阅计划
- 某个账号配额用完时自动切到下一个账号或模型
- 希望发送给厂商的 prompt 中的密钥和邮箱先被掩码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L132: A **routing group** is several models an agent picks as one, such as `group/daily-coding`. The gateway spreads req

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 18281 --> 47144
    line [26200, 26878, 27524, 20686, 32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739]
```

2026-10-31 26,200 → 2026-12-03 44,739（+18,539）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `815a27b5d987` · [字段定义](../../DATASET.md)*
