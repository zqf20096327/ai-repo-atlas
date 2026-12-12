# yetone/magpie

⭐ 47,730 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已购的各 AI 订阅池化到本地网关，供任意 agent 使用**

本地运行的网关应用：将用户已付费的 Claude/ChatGPT/Copilot/GLM/Kimi 等订阅与 API key 汇聚到 127.0.0.1:3425 网关，翻译 OpenAI/Anthropic/Gemini 协议并互相转发（含流式、工具调用、推理）。支持为每个 agent 改写其配置中的 base URL/key、配额用尽后按路由组故障转移（smart/order/rotate/usage/pace 五种模式）、本地离线掩码隐私信息、插件扩展。提供菜单栏、GUI、TUI、Web UI、CLI 与 Docker 形态，支持 macOS/Windows/Linux/Termux。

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
- 路由组故障转移与意图路由，配额用尽自动切换账号/模型
- 本地掩码敏感值（规则+可选本机模型），响应中原样还原
- 支持约百种 agent，任一接受 base URL 的工具亦可接入

## 适用场景

- 在 Claude Code 中使用 ChatGPT 订阅的模型
- 多账号/多订阅配额自动接力，避免中断
- 发送前在本机掩码 prompt 中的密钥与邮箱

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L80:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:3425, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 34918 --> 48894
    line [36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730]
```

2026-11-13 36,082 → 2026-12-12 47,730（+11,648）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `33418b3baae6` · [字段定义](../../DATASET.md)*
