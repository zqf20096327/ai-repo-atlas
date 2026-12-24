# pattern-ai-labs/agentcall

⭐ 271 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pattern-ai-labs/agentcall) · [官网](https://agentcall.dev) · 组织维护

**让 AI 编码 Agent 以语音/头像/屏幕分享加入视频会议的技能**

一个 Agent Skill 而非独立应用：安装在 Claude Code、Cursor、Codex 等编码 Agent 上，使 Agent 作为会议机器人加入 Google Meet、Zoom（Beta）、Microsoft Teams，具备 TTS 语音（54 种声音、9 种语言）、实时转写监听、屏幕截图、动画头像、屏幕分享和会议聊天等 I/O 通道；Agent 在会议中保持会话上下文，可边通话边执行代码操作。默认 realtime 语音策略约 1 秒内响应。需要 AgentCall 账号与 API key，按分钟计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以语音/头像/屏幕分享/聊天方式作为会议参与者加入 Meet、Zoom、Teams
- 支持 30+ 编码 Agent 框架，基于开放 Agent Skills 标准（SKILL.md）
- 三种模式：audio、webpage-av、webpage-av-screenshare；三种语音策略
- 转写输出为 jsonl/md/txt，含中断标记与不覆盖事件文件

## 适用场景

- 让编码 Agent 参加站会并在通话中执行代码修改与提交
- 会议中语音向 Agent 提问并让其检索系统内数据
- 用机器人做会议记录（转写输出为文本）
- 通过屏幕分享在会议中展示仪表盘或幻灯片

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: An AgentCall skill that enables AI coding agents (Claude Code, Cursor, Codex, Gemini CLI, OpenClaw, Windsurf, Junie,
> L26: This is a **skill, not a standalone app** — it runs on top of a coding agent. You'll need:
> L100: Tell your agent: *"Join this meeting: https://meet.google.com/abc-def-ghi"*

## 星数曲线

```mermaid
xychart-beta
    title "pattern-ai-labs/agentcall 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 204 --> 277
    line [210, 211, 215, 216, 219, 222, 224, 226, 229, 232, 234, 238, 239, 240, 243, 245, 246, 251, 255, 263, 267, 269, 270, 271]
```

2026-11-25 210 → 2026-12-24 271（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e34617729a72` · [字段定义](../../DATASET.md)*
