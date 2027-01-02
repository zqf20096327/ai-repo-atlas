# yetone/magpie

⭐ 54,018 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已订阅的各家模型池化到本地网关，供任意 agent 使用**

一个本地桌面/CLI 应用：在 127.0.0.1:3425 运行网关，将用户已付费的订阅（Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等）与 API key、本地模型统一为可路由的 provider 池，供 90+ 个 agent 客户端通过改写其配置接入；网关在 OpenAI Chat/Responses、Anthropic Messages、Gemini 协议间互译（含流式、工具调用、reasoning）。配额耗尽时按路由组自动切换账号或模型。含隐私脱敏（默认关闭，本机掩码/还原）、Library 共享 memory/skills/MCP、安装脚本与卸载还原。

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

- 本地网关翻译四种 API 协议并承载流式/工具调用/reasoning
- 订阅账号间故障转移与 smart 路由组，agent 侧无感知切换
- 可选本机隐私脱敏：占位符发送、回复中还原，值仅存内存
- Library 集中管理 memory、skills、MCP servers，跨 agent 共用

## 适用场景

- 同时用多个 agent 时复用一份订阅与 key
- 某家配额用完后自动切到下一个账号/模型
- 把订阅账号的模型接到其他 agent 上使用
- 在提示词离开本机前掩码其中的密钥与个人信息

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L113: > **Presets include** Anthropic · OpenAI · Google Gemini · Google Vertex AI · Amazon Bedrock (runtime and Mantle) 

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44393 --> 54893
    line [45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870, 50212, 50458, 50700, 51038, 51317, 51616, 51951, 52265, 52545, 52767, 53351, 53666, 54018, 54018]
```

2026-12-04 45,268 → 2027-01-02 54,018（+8,750）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1f003cd02819` · [字段定义](../../DATASET.md)*
