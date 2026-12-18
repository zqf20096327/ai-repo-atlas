# yetone/magpie

⭐ 49,870 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把已购各订阅计划池化成统一本地网关，供任意 agent 使用**

magpie 是一个本地网关应用：将用户已付费的订阅（Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等）、API key 与本地模型汇成一处，在 127.0.0.1:3425 提供 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 四种协议并相互转换。每个 agent 指向该网关即可任选模型；配额耗尽时按路由组在账户与模型间故障转移；另有本地隐私掩码、订阅账号读取开关、5 种路由模式与每 key 独立代理。支持菜单栏/窗口/TUI/Web UI/CLI 形态，可卸载并还原 agent 配置。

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

- 本地网关翻译 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 协议，含流式、工具调用与推理
- 路由组 5 种模式（smart/order/rotate/usage/pace）实现配额耗尽后的账户与模型切换
- 本地隐私掩码：键值在请求离开本机前替换为占位符，回复中还原，内存保存不上盘
- 从 agent 的登录文件/Keychain 发现订阅并作为 provider 提供给其他 agent

## 适用场景

- 我买了多个订阅计划，想让每个 agent 都能用上全部额度
- 一个 provider 配额用完时自动切到下一个账户，不让 agent 报错
- 让 prompt 里的密钥和隐私信息在本机先被掩码再发出
- 为不同 agent 统一管理模型列表并一键切换 Profile

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L28: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L78: The gateway at `127.0.0.1:3425` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L113: > **Presets include** Anthropic · OpenAI · Google Gemini · Google Vertex AI · Amazon Bedrock (runtime and Mantle) 

## 星数曲线

```mermaid
xychart-beta
    title "yetone/magpie 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 37473 --> 50997
    line [38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723, 45983, 46204, 46660, 47322, 47730, 47981, 48182, 48493, 48997, 49261, 49870]
```

2026-11-19 38,600 → 2026-12-18 49,870（+11,270）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b09ab664e054` · [字段定义](../../DATASET.md)*
