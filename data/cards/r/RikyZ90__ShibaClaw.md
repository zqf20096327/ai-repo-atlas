# RikyZ90/ShibaClaw

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/RikyZ90/ShibaClaw) · [官网](https://rikyz90.github.io/ShibaClaw/) · 个人维护 · 中文 README

**自托管个人 AI 助手：WebUI、记忆、工具、MCP 与自动化**

部署在自己机器或服务器上的个人 AI agent，内置 WebUI 与 Windows 桌面启动器，支持局域网移动端访问。接入本地（Ollama、llama.cpp、vLLM 等兼容端点）或云端模型，提供三级记忆体系、文件/shell/网页工具、MCP 外部工具、子代理与定时自动化，并内置加密凭据库、SSRF 过滤与提示注入防护。通过安装包、Docker 或 pip 安装，另支持 Discord/Telegram/钉钉/飞书/QQ 等消息渠道与插件扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地（Ollama/LM Studio/llama.cpp/vLLM）与云端模型的适配器接入
- 三级记忆：会话工作记忆、跨会话长期记忆、技能/自动化程序性记忆
- MCP agent：连接外部工具服务器并注册返回的工具
- 核心内置安全层：加密凭据库、工作区沙箱、SSRF 过滤、提示注入防御

## 适用场景

- 在自己服务器上搭建带 UI 与记忆的个人 AI 助手
- 用定时任务与子代理自动化日常工作流
- 通过 MCP 把外部工具接入统一的对话界面
- 在 Discord/Telegram/飞书等渠道接入同一个助手

## 场景标签

`AI 助手` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A self-hosted personal AI agent with a built-in WebUI. Use local or cloud models, with memory, tools and automation
> L22: For people who want a personal AI assistant they can install and operate on their own machine or server, with a UI 
> L159: **Local** — Ollama, LM Studio, llama.cpp, vLLM, or any OpenAI-compatible endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "RikyZ90/ShibaClaw 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-20", "2026-11-23", "2026-12-04", "2026-12-07"]
    y-axis "stars" 81 --> 86
    line [84, 85, 84, 82, 83, 84, 84]
```

2026-11-07 84 → 2026-12-07 84（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd72f6def17b` · [字段定义](../../DATASET.md)*
