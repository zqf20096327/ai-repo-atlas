# pattern-ai-labs/agentcall

⭐ 270 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pattern-ai-labs/agentcall) · [官网](https://agentcall.dev) · 组织维护

**让 AI 编码代理以语音/视频参会者的身份加入在线会议**

以 Agent Skills 标准发布的 skill（非独立应用）：让 Claude Code、Cursor、Codex 等 30+ 编码代理作为机器人加入 Google Meet、Zoom、Teams 会议。机器人可语音对话（TTS 54 种声音、9 种语言）、接收实时转录、截屏共享画面、展示动画头像、共享屏幕与收发会议聊天，同时代理保留完整会话上下文可继续编码。需 Python 3.10+ 或 Node.js 18+，依赖 aiohttp/websockets 或 ws，运行时调用 api.agentcall.dev 云端服务，按免费基础配额与按分钟计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Google Meet、Zoom、Microsoft Teams 三类会议，三种模式（audio/webpage-av/screenshare）
- realtime 默认语音策略：机器人自听自答，约 1 秒内响应，支持多语言
- 语音协作机制：VAD 断句缓冲、防插话、自动打断检测、断线重连与崩溃恢复
- 通过 Claude Code 插件市场、npm、git clone 等多种方式安装

## 适用场景

- 让编码代理在会议中边讨论边改代码、跑命令
- 会议自动记录笔记与实时转录
- 在会议中让机器人演示仪表盘或幻灯片

## 场景标签

`编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: An AgentCall skill that enables AI coding agents (Claude Code, Cursor, Codex, Gemini CLI, OpenClaw, Windsurf, Junie,
> L26: This is a **skill, not a standalone app** — it runs on top of a coding agent. You'll need:

## 星数曲线

```mermaid
xychart-beta
    title "pattern-ai-labs/agentcall 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 202 --> 276
    line [208, 210, 211, 215, 216, 219, 222, 224, 226, 229, 232, 234, 238, 239, 240, 243, 245, 246, 251, 255, 263, 267, 269, 270]
```

2026-11-24 208 → 2026-12-23 270（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `96ab993d424a` · [字段定义](../../DATASET.md)*
