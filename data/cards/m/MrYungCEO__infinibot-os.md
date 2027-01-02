# MrYungCEO/infinibot-os

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/MrYungCEO/infinibot-os) · [官网](https://infinibotos.com) · 组织维护

**个人 AI 操作系统：一组 agent 在本地或云端跨应用执行任务**

InfiniBot 以桌面应用（Windows/Linux）、npm 网关或 InfiniBot Cloud 三种形式运行，内含主 agent 调度专家 agent（研究、写作、编码）的后台团队，任务覆盖线索调研、内容起草、多渠道消息回复、调度任务与项目看板管理。关键机制：通过各厂商官方 CLI 复用用户已有订阅（无需 API key）、Ollama/vLLM 本地模型、审批门控（花钱/发消息需人工确认）、MCP server 向编码 agent 暴露工具。限制：source-available（FSL-1.1-ALv2）而非 OSI 开源，禁止作为竞争性商业服务；macOS 原生应用尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 主 agent 调度专家 agent 团队，后台运行并汇报到单一聊天
- 通过官方 CLI 复用 Claude/ChatGPT/Gemini/Grok 订阅，无需 API key
- Secure Mode 仅用本地模型，配加密保险箱与工具白名单
- 内置 MCP server 向 Claude Code 等编码 agent 暴露 InfiniBot 工具

## 适用场景

- 让 agent 团队自动调研并写带来源的摘要
- 用已有订阅在本地跑 Claude Code/Codex 编码 agent 24/7
- 通过 Telegram/WhatsApp 自动回复业务消息，疑难转人工
- 本地离线处理敏感文件（Secure Mode + 本地语音）

## 场景标签

`多智能体` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: **InfiniBot is your own personal AI operating system: a team of AI agents that runs on your computer or in InfiniBo
> L30: InfiniBot runs a team of agents that work in the background and report back to one chat. A main agent hands parts o
> L216: **Which AI models does it work with?**

## 星数曲线

```mermaid
xychart-beta
    title "MrYungCEO/infinibot-os 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 21
    line [5, 6, 7, 13, 14, 16, 17, 18, 19, 20, 20]
```

2026-12-05 5 → 2027-01-02 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `62a7fd21c096` · [字段定义](../../DATASET.md)*
