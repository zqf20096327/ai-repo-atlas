# yetone/magpie

⭐ 46,204 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**本地网关池化多个付费订阅/API，供任意 agent 调用并自动切换**

一个本地网关应用：把用户付费的订阅计划（Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等）与 API key、本地模型池化到 127.0.0.1:3425 的统一网关，改写各 agent 配置中的密钥与 base URL，使 Claude Code、Codex 等任意 agent 可使用任意模型。网关翻译 OpenAI Chat、OpenAI Responses、Anthropic Messages、Gemini 四种协议，含流式、工具调用与推理；提供路由组（smart/order/rotate/usage/pace 五种模式）实现配额耗尽时的自动故障转移，另有本地隐私掩码功能在请求发出前遮蔽密钥等敏感值。支持 macOS/Windows/Linux、Docker 与 Termux，提供菜单栏、窗口、TUI、Web UI 与 CLI 形态。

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

- 本地网关翻译 OpenAI/Anthropic/Gemini 协议，含流式、工具调用与推理
- 订阅池化与多账户故障转移，路由组五种调度模式
- 本地隐私掩码：敏感值替换为占位符并在回复中还原，仅在内存持有
- 原子改写 agent 配置并支持 Profiles 一键切换全部 agent 设置

## 适用场景

- 同时使用多个 AI agent 时统一管理和切换模型
- 某个订阅配额用尽时自动切换到下一个账户或模型
- 不让密钥和敏感文件内容发往厂商服务器
- 通过 CLI 命令行为 agent 添加 provider 与指定模型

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30822 --> 47602
    line [32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46204]
```

2026-11-08 32,220 → 2026-12-08 46,204（+13,984）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0865355a4b2a` · [字段定义](../../DATASET.md)*
