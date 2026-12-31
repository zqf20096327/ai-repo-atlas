# Noineri/vibe_tavern

⭐ 94 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Noineri/vibe_tavern) · [官网](https://vibe-tavern.com) · 个人维护

**本地优先的 AI 角色扮演客户端：聊天、角色卡、语音一站式自托管**

一个本地运行的 AI 角色扮演前端客户端，围绕长会话与移动端体验构建。核心机制包括：可视化提示词组装画布与展示实际请求构成的 Prompt Trace、SillyTavern V2/V3 角色卡导入与结构化角色编辑、多层级记忆摘要与 Objective/Scene Tracker、掷骰系统、Lorebook 世界书引擎（AND/OR/NOT 逻辑、递归激活）、沙箱化 JS 脚本、14 种 TTS 引擎与多种云端/本地 STT。用户自带 API key，数据留在本机。项目处于活跃开发中，更新前需备份数据目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可视化提示词画布 + Prompt Trace 展示最终请求的各层构成与 token 消耗
- 支持 SillyTavern V2/V3 卡片、预设、正则与 Lorebook 格式导入导出
- 14 种 TTS 引擎（含浏览器端 Kokoro WebGPU）与云端/本地/浏览器内 Whisper 语音识别
- 掷骰系统、Objective Tracker、Scene Tracker 等游戏化扩展

## 适用场景

- 本地自托管 AI 角色扮演聊天
- 导入并编辑 SillyTavern 角色卡与世界书
- 带骰子与场景追踪的互动文字游戏
- 给对话加语音合成、语音消息与旁白朗读

## 场景标签

`聊天机器人` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: **A local AI roleplay client built for good UX, long sessions, and mobile screens that don't feel like an afterthoug
> L61: Vibe Tavern is a local AI roleplay client I am building around everyday comfort, long-running sessions, and mobile 
> L82: - **Local runtime and mobile access** — one process, your providers, QR access over your network, and a purpose-bui

## 星数曲线

```mermaid
xychart-beta
    title "Noineri/vibe_tavern 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 83 --> 95
    line [84, 85, 87, 88, 89, 90, 91, 92, 93, 94, 94]
```

2026-12-02 84 → 2026-12-31 94（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `835348d0c361` · [字段定义](../../DATASET.md)*
