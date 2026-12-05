# yetone/magpie

⭐ 45,723 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yetone/magpie) · [官网](https://usemagpie.ai) · 个人维护 · 中文 README

**把多个订阅计划池化，供任意 agent 共用的本地网关**

magpie 是一个本地网关应用：将用户已付费的各类订阅（Claude、ChatGPT、Copilot、GLM Coding Plan、Kimi Code 等）、按量计费 key 和本地模型池化到 127.0.0.1:3425 的网关后，让任意 agent 通过改写其配置文件中的一个 key 来使用任意模型；配额耗尽时按路由组（smart/order/rotate/usage/pace 五种模式）在账号与模型间自动切换。网关支持 OpenAI Chat/Responses、Anthropic Messages 与 Gemini 协议互译，含流式、工具调用与推理。另有隐私脱敏功能（默认关闭）：在本机把 prompt 中的密钥、邮箱等替换为占位符并在回复中还原。提供 GUI、TUI、CLI、Docker 与 Termux 形态。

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

- 本地网关在 OpenAI/Anthropic/Gemini 协议间互译，含流式与工具调用
- 五种路由组模式在账号与模型间自动故障转移
- 订阅账号读取（claude/Codex 文件、Keychain）可一键关闭
- 本机隐私脱敏：占位符替换与回复还原，内存持有不落盘

## 适用场景

- 多个 agent 共享多份订阅，某份配额用完自动切换
- 在 Claude Code 里用 ChatGPT 订阅的模型跑任务
- 发送前在本机脱敏 prompt 中的密钥与个人信息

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
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 18183 --> 48226
    line [27524, 20686, 32220, 33845, 34669, 35387, 36082, 36512, 36907, 37542, 38079, 38600, 39040, 39507, 39767, 40014, 40485, 41464, 42006, 42510, 42860, 43214, 43855, 44739, 45268, 45723]
```

2026-11-02 27,524 → 2026-12-05 45,723（+18,199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e3e43dbe1f4b` · [字段定义](../../DATASET.md)*
