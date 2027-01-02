# whanyu1212/Krill.jl

⭐ 30 · Julia · MIT · 推送 2026-12-30 · [GitHub](https://github.com/whanyu1212/Krill.jl) · [官网](https://whanyu1212.github.io/Krill.jl/) · 个人维护

**Julia 编写的开源 LLM agent 运行时，接入 Telegram/Discord**

受 nanobot 与 OpenClaw 启发、以纯 Julia 实现的 AI agent 运行时：通过单个 krill.toml 配置将 LLM 连接到 Telegram 或 Discord，提供流式回复、多模态媒体与语音转写、BM25 记忆召回、本地工具、定时任务与子代理。支持 OpenAI Responses、Gemini 原生、ChatGPT Codex OAuth 及 OpenAI 兼容端点；ClawHub 技能注册表带隔离→验证→可信存储的管道与提示层限制。项目标注 WIP，API 可能变动，部署工作流针对 GCP Compute Engine。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单配置文件接入 Telegram/Discord，支持流式与多模态、语音 STT
- LLM 后端覆盖 OpenAI Responses/Gemini 原生/Codex OAuth/OpenAI 兼容端点
- ClawHub 3,200+ 技能注册表，含隔离验证管道与提示层第三方技能限制
- 纯 Julia BM25 记忆召回、MCP 工具服务器接入、Cron 与子代理

## 适用场景

- 把 LLM agent 部署为 Telegram/Discord 机器人，处理文本、图片、PDF 与语音消息
- 用 krill.toml 配置定时任务与后台子代理执行自动化流程
- 从 ClawHub 安装社区技能并以验证管道控制第三方技能风险
- 在 GCP VM 上运行常驻 bot 并持久化记忆与 CLI 登录态

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  A Julia-native, channel-agnostic AI agent runtime
> L25: Connect an LLM to Telegram or Discord with live streaming, multimodal media & voice notes, BM25 memory recall, tool
> L39: |🧠|**LLM Providers**|OpenAI Responses API, Gemini native, ChatGPT Codex OAuth, OpenAI-compatible (Ollama, vLLM, xAI

## 星数曲线

```mermaid
xychart-beta
    title "whanyu1212/Krill.jl 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-04 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c459f0c3c01e` · [字段定义](../../DATASET.md)*
