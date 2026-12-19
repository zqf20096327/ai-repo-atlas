# nirholas/xspace-AI

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/nirholas/xspace-AI) · [官网](https://nirholas.github.io/xspace-AI/) · 个人维护

**让 AI agent 加入 X Spaces 收听并发言的 SDK 与 CLI**

TypeScript 编写的 SDK（npm 包 xspace-agent）与 CLI，用于构建可加入、收听并在 X (Twitter) Spaces 中发言的 AI agent。通过 Puppeteer 驱动无头 Chromium 并以浏览器 Cookie 认证，无需 X API 审批；音频经 WebRTC 捕获后进入可配置的 STT→LLM→TTS 管线，各阶段支持中间件（过滤、翻译、审核等）。支持多 agent 团队与 queue/round-robin/director 三种轮次策略，附带管理面板、12 个示例与 Docker/Railway/Render 部署方式。许可证为专有，非开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STT→LLM→TTS 全管线可配置，各阶段支持中间件
- Cookie 认证接入 Spaces，无需 X API 审批
- 多 agent 团队与 queue/round-robin/director 轮次策略
- 零代码 CLI 与 Web 管理面板

## 适用场景

- 让 AI agent 加入线上 Spaces 语音讨论并自动发言
- 监听 Spaces 并将音频转录为带时间戳的文本
- 组织多个 AI 人格进行同场辩论
- 通过 Discord 控制远端 Spaces agent 的进出与发言

## 场景标签

`语音 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: xspace-AI is a pnpm monorepo. Its core package, `xspace-agent` (on npm), lets you build **AI agents that join, list
> L187: The agent connects to X Spaces via a headless Chromium browser, hooks into the WebRTC audio stream, and routes it 
> L193: |**LLM**|OpenAI, Anthropic (Claude), Groq, Gemini, or a `custom` backend|

## 星数曲线

```mermaid
xychart-beta
    title "nirholas/xspace-AI 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-19"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-20 25 → 2026-12-19 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6da067a17e16` · [字段定义](../../DATASET.md)*
