# Boussenme/deciplain

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Boussenme/deciplain) · [官网](https://deciplain.boussen.me) · 个人维护

**桌面应用：Guide 与 Architect 两个角色协作处理你的软件项目**

Deciplain 是开源桌面应用，提供 Guide（对话伙伴）与 Architect（推理、规划、委派、审查）两个协作角色，配合用户自选的 AI 提供商与编码 agent 在沙箱中完成软件项目工作。角色与模型解耦：每个角色可配置不同提供商（OpenAI/Anthropic 兼容协议或本地服务器）。变更需用户签名的项目权限，且仅在项目自身测试通过后应用。全部在本机运行、无遥测，凭据存系统 keyring。Linux x86-64 为正式候选版，Windows/macOS 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Guide/Architect 双角色协作，各自可配置不同提供商与模型
- 支持 OpenAI 兼容、Anthropic Messages 协议及 Ollama/LM Studio/llama.cpp/vLLM 本地模型
- 签名权限的沙箱执行：AI 变更须在隔离环境中测试通过后才应用
- 本地运行、无遥测、无用量限制与订阅要求

## 适用场景

- 用自选模型和编码 agent 在本地协作开发软件项目
- 以签名的权限与测试门控约束 AI 代码变更
- 接入本地模型离线处理私有代码项目

## 场景标签

`编码 Agent` `AI 助手` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: Deciplain is a desktop application that works on your software projects with two cooperating roles and the coding
> L18: They are roles, not AI models: each uses the provider and model **you** choose, and the two can differ. Codex,
> L81: |OpenAI-compatible Chat Completions|OpenAI, OpenRouter, third-party gateways and free providers; local servers such

## 星数曲线

```mermaid
xychart-beta
    title "Boussenme/deciplain 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fbbede8f078a` · [字段定义](../../DATASET.md)*
