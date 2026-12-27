# ruloCode/hermes-os

⭐ 17 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ruloCode/hermes-os) · 个人维护

**西语界面的本地优先个人 AI 操作系统，基于 Claude Agent SDK**

本地运行的个人 AI 操作系统：浏览器 dashboard（端口 31415）+ 本地 agent 服务（Hono，端口 8650）。执行 agent 通过 Claude Agent SDK 调用 Claude Code CLI，凭据来自用户的 Claude 订阅登录而非 API key。功能包括实时语音（ElevenLabs）、pgvector 统一知识检索、会议转录与直播 copilot、Linear 任务执行、内容生产 pipeline，以及 macOS 手势/灯光等系统控制。要求 macOS（推荐）、Node 22+、pnpm 10+、已登录的 Claude Code 和一个 Supabase 项目；语音、会议、Linear 等为可选集成，缺 key 时对应面板降级关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 Claude Agent SDK 运行本地执行 agent，使用 Claude Code 订阅登录、无需 API key
- pgvector 统一检索记忆、会议、执行记录、对话与 Obsidian vault
- 实时语音（ElevenLabs WebRTC）与英语学习陪练 agent
- 3D「Oficina」界面可视化每个 agent 会话的完整执行轨迹

## 适用场景

- 在本地跑一个订阅制执行 agent 管理任务与日程
- 会议实时转录并自动生成摘要与 Linear 行动项
- 把 Obsidian vault 与对话记忆合并成可检索知识库
- 按阶段 pipeline 制作内容并生成提词与剪辑

## 场景标签

`AI 助手` `语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L10: Sistema operativo de IA personal, **local-first** y en español: un dashboard estilo "AGENTIC OS" con voz en tiempo 
> L139: Hermes → @anthropic-ai/claude-agent-sdk → query() → spawnea el CLI `claude`
> L212: - **Reuniones**: ingest de grabaciones (resumen + accionables → Linear) y **junta EN VIVO** con transcripción diar

## 星数曲线

```mermaid
xychart-beta
    title "ruloCode/hermes-os 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `59bf6f290eab` · [字段定义](../../DATASET.md)*
