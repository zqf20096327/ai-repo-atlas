# rnr1721/depthnet

⭐ 44 · PHP · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rnr1721/depthnet) · 个人维护

**自托管的持久 AI Agent 平台：记忆、工具、调度、消息一体化**

基于 Laravel 的自托管平台，把此前需拼装的组件整合为一套系统：持久记忆（笔记、情景日志、向量语义记忆、人物、世界模型图）、Docker 沙箱代码执行、Playwright 浏览器、MCP 服务器接入、SKILL.md 技能、定时自主唤醒、Telegram 用户账号通道与本地 Whisper+Piper 语音。以预设（模型+提示词+插件）定义 Agent，多 Agent 可相互委托或在确定性编排器下协作。需要 Docker/Compose/Git/Make，自主思考需 Supervisor，沙箱执行需 Docker 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久记忆体系：向量语义记忆、情景日志、RAG 与上下文压缩
- 工具集成：Docker 沙箱代码执行、持久终端、Playwright 浏览器、任意 MCP 服务器
- 自主调度唤醒与多 Agent 编排（委托/角色流水线）
- Telegram 用户账号通道与本地 Whisper+Piper 语音容器

## 适用场景

- 在 Telegram 上搭建记得你的长期个人助理
- 部署带沙箱和浏览器的编码/研究 Agent 跨周期执行任务
- 设置定时自动运行的 Agent（晨报、周期巡检）
- 接入 Home Assistant 构建读传感器、看摄像头的家用 Agent

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A self-hosted platform for persistent AI agents — memory, tools, schedules and messengers built as one system.** |
> L13: Most agent setups are assembled from parts: one library for memory, another for tools, a cron job for scheduling, a
> L54: - Claude, DeepSeek, Qwen, Grok, OpenRouter, Novita, Fireworks, and local models (Ollama, LM Studio, any OpenAI-comp

## 星数曲线

```mermaid
xychart-beta
    title "rnr1721/depthnet 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-14 44 → 2026-12-17 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `2ea4fa7409d1` · [字段定义](../../DATASET.md)*
