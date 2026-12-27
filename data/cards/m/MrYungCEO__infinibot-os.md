# MrYungCEO/infinibot-os

⭐ 19 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/MrYungCEO/infinibot-os) · [官网](https://infinibotos.com) · 组织维护

**运行 AI agent 团队执行跨应用任务的桌面/云系统**

InfiniBot 定位为本地或云端运行的 AI agent 团队系统：主 agent 将任务分派给研究、写作、编码等子 agent，任务经审批门控后执行。功能覆盖多 agent 群聊、定时任务、看板项目管理、知识图谱、浏览器 agent、语音、Telegram/WhatsApp 等消息渠道。模型接入方式为复用用户已有的 Claude/ChatGPT/Gemini/Grok 订阅（通过官方 CLI，无需 API key）、Ollama/vLLM 本地模型或自有 key。桌面版支持 Windows/Linux，另提供 npm 安装与云托管；许可为 FSL-1.1-ALv2（source-available，非 OSI 开源），禁止作为商业服务提供给他人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 协作：主 agent 分派任务给研究/写作/编码子 agent，结果汇入单聊
- 复用已有订阅驱动 agent（Claude Code、Codex CLI、Gemini CLI 等官方 CLI），无需 API key
- Secure Mode 仅用本地模型，密钥存于 OS keyring 加密保险库
- 内置 MCP server 向编码 agent 暴露 InfiniBot 工具

## 适用场景

- 让 agent 团队后台做线索调研、内容起草并汇总到一个聊天窗口
- 通过 Telegram/WhatsApp 以自有业务信息自动回复消息
- 在自己电脑上 24/7 运行 Claude Code/Codex 等 coding agent

## 场景标签

`多智能体` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: **InfiniBot is an AI operating system: your own Jarvis — a team of AI agents that runs on your computer or in Infin
> L30: InfiniBot runs a team of agents that work in the background and report back to one chat. A main agent hands parts o
> L43: |**Use your subscription**|Run your agents on the Claude, ChatGPT, Google (Gemini) or Grok plan you already have, t

## 星数曲线

```mermaid
xychart-beta
    title "MrYungCEO/infinibot-os 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 20
    line [5, 6, 7, 13, 14, 16, 17, 18, 19, 19]
```

2026-12-05 5 → 2026-12-27 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4d6353ad25ac` · [字段定义](../../DATASET.md)*
