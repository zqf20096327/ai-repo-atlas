# yetone/magpie

⭐ 51,038 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个订阅计划汇聚为本地网关，供任意 agent 共用**

magpie 是一个本地应用与本地网关：将用户已付费的 Claude、ChatGPT、GitHub Copilot、GLM Coding Plan、Kimi Code 等订阅与 API key 汇聚到 127.0.0.1:3425 的网关，网关支持 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 协议并相互转换（含流式、工具调用、推理）。它改写 agent 自身配置中的 key/base URL，使其可选用任一模型；配额用尽时按路由组在账户/模型间故障转移。提供可选的本地隐私掩码（默认关闭），在请求离开本机前遮蔽密钥与邮箱。支持 CLI、TUI、菜单栏、web UI、Docker 与 Termux 运行。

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

- 本地网关在 OpenAI/Anthropic/Gemini 协议间翻译（含流式、工具调用、推理）
- 多账户故障转移与 smart/order/rotate/usage/pace 五种路由组模式
- 本地隐私掩码：密钥、邮箱等在请求发出前被占位符替换并在回复中还原
- 列表式改写 agent 配置文件，保留原有注释、顺序与格式

## 适用场景

- 在 Claude Code 上使用 ChatGPT Pro 订阅的模型
- 某个订阅配额耗尽时自动切换到下一个账户或模型
- 阻止 prompt 中的密钥与邮箱发送到厂商服务器
- 用一套配置在多个 agent 间统一切换模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L77: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L36: Runs on macOS, Windows and Linux (menu bar app, window, TUI, web UI and CLI), in Docker, and on Termux.

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 38912 --> 52140
    line [40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038]
```

2026-11-23 40,014 → 2026-12-22 51,038（+11,024）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `31245acd414f` · [字段定义](../../DATASET.md)*
