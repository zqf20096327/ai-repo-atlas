# pattern-ai-labs/agentcall

⭐ 277 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pattern-ai-labs/agentcall) · [官网](https://agentcall.dev) · 组织维护

**让 AI 编码 agent 以语音参会 Google Meet/Teams/Zoom 的技能**

以 Agent Skills 标准（SKILL.md）分发的技能而非独立应用，运行于 Claude Code、Cursor、Codex 等 30+ 编码 agent 之上，使 agent 作为会议参与者加入 Google Meet、Zoom、Microsoft Teams。提供语音对话（54 种声音、9 种语言）、实时转录、截图查看共享屏幕、动画头像、动态 screenshare 与会议聊天；agent 在通话中保留完整会话上下文，可继续执行搜索代码、编辑文件、运行命令等操作。提供 audio / webpage-av / webpage-av-screenshare 三种模式与四种语音策略，需注册 AgentCall 账户，基础套餐含 6 小时会议时长，超出按分钟计费。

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

- 以 bot 形式加入 Google Meet、Zoom、Microsoft Teams，支持语音、头像、screenshare、聊天
- 四种语音策略（direct / collaborative / realtime / realtime-pro），realtime 模式支持多语言与约 1 秒响应
- 转录以 JSONL 事件文件落盘，可生成带 [cut off] 标注的会议纪要
- 支持 VAD 缓冲、打断检测、断线重连与 agent 重启后的通话恢复

## 适用场景

- 让编码 agent 在会议中口头汇报并同步操作代码库
- 给团队会议加一个可提问、可记笔记的语音 bot
- 在会议中让 agent 展示 dashboard 或幻灯片

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: An AgentCall skill that enables AI coding agents (Claude Code, Cursor, Codex, Gemini CLI, OpenClaw, Windsurf, Junie,
> L26: This is a **skill, not a standalone app** — it runs on top of a coding agent. You'll need:
> L85: Then point your agent at `agentcall/SKILL.md` (the open Agent Skills standard, supported by 30+ frameworks):

## 星数曲线

```mermaid
xychart-beta
    title "pattern-ai-labs/agentcall 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 221 --> 282
    line [226, 229, 232, 234, 238, 239, 240, 243, 245, 246, 251, 255, 263, 267, 269, 270, 271, 273, 274, 275, 276, 277, 277]
```

2026-12-03 226 → 2027-01-02 277（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `cf2f1394ee13` · [字段定义](../../DATASET.md)*
