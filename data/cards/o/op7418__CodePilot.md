# op7418/CodePilot

⭐ 6,557 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/op7418/CodePilot) · [官网](https://www.codepilot.sh/) · 个人维护 · 中文 README

**多模型 AI Agent 桌面客户端：接入多家服务商并支持手机远程控制**

基于 Electron + Next.js 的桌面 AI Agent 客户端：内置 17+ 服务商预设（Anthropic、OpenRouter、Bedrock、智谱 GLM、Kimi、Ollama 等），支持会话中途切换模型；通过 MCP 服务器（stdio/sse/http）与 skills.sh 市场扩展能力；含 Assistant Workspace（persona/memory 文件）、生成式 UI、图像生成、cron 任务调度、token 用量统计、Telegram/QQ/微信等 Bridge 远程控制。提供 macOS/Windows/Linux 安装包，亦可从源码构建；Claude Code CLI 为可选增强。许可证为 BSL-1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 17+ AI 服务商预设，会话中可切换模型不丢失上下文
- 支持添加 MCP 服务器（stdio/sse/http）并运行时监控
- Assistant Workspace：soul.md/user.md/memory.md 持久记忆
- Bridge 支持经 Telegram/飞书/Discord/QQ/微信远程控制

## 适用场景

- 用一个桌面客户端接入并切换多家 AI 服务商
- 通过 MCP 服务器与自定义技能扩展 AI 助手能力
- 在手机上通过聊天软件远程操控桌面上的 AI 会话

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A multi-model AI agent desktop client** -- connect any AI provider, extend with MCP & skills, control from your ph
> L39: Connect to **17+ AI providers** out of the box. Switch providers and models mid-conversation without losing context
> L116: |Providers|17+ providers: Anthropic, OpenRouter, Bedrock, Vertex, Zhipu GLM, Kimi, Moonshot, MiniMax, Volcengine, 

## 星数曲线

```mermaid
xychart-beta
    title "op7418/CodePilot 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6520 --> 6559
    line [6524, 6523, 6525, 6524, 6540, 6539, 6538, 6541, 6543, 6545, 6546, 6545, 6546, 6548, 6549, 6550, 6552, 6553, 6554, 6555, 6554, 6556, 6555, 6556, 6556]
```

2026-11-28 6,524 → 2026-12-27 6,556（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-23 · 置信度 high · 依据 README sha `ea4c59ff1ef7` · [字段定义](../../DATASET.md)*
