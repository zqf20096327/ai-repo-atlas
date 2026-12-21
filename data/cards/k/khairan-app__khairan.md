# khairan-app/khairan

⭐ 12 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/khairan-app/khairan) · [官网](https://getsteno.app) · 组织维护

**本地优先的笔记与会议转录应用：转录会议并生成带出处摘要**

基于 Rust/Tauri/Svelte 的桌面应用（macOS 与 Debian/Ubuntu），将 Markdown 笔记与会议记录放在同一界面。核心机制：手动触发的会议监听后在本地完成实时转录与说话人区分，会末可用更准确模型重转录并识别说话人；摘要由用户自选的 agent CLI（Claude Code 等）或本地模型生成，每条决定与行动均指向原文出处。数据（SQLite）与音频均留在本机，无服务器、无账号、无遥测；语音问答可检索代码、Jira、Confluence、Datadog。限制：本地模型仅支持写摘要，不支持搜索问答等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地实时转录，区分用户麦克风与通话音频，会末可用更准确模型重转录
- 摘要中每条决定与行动指向来源句子，支持手动编辑与版本历史
- 复用用户已有的 AI agent（Claude Code、Codex、Gemini CLI 等）或内置本地模型目录离线写摘要
- 支持导入音视频文件与 WebVTT/SRT/Markdown 转录稿及 Granola 导出历史

## 适用场景

- 在 Teams/Zoom 等通话中记录笔记并自动转录会议
- 为每次会议生成标注出处的决定与行动摘要
- 开会期间用语音向自己的代码、Jira、Datadog 提问
- 按项目归组例会并跟踪上次遗留的行动项

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: Sténo keeps your notes, transcribes your meetings and writes sourced summaries of them;
> L18: model that works offline. Audio and transcription never leave your computer, and **Sténo never
> L128: - **Local AI for the summaries** (optional, supported in 1.0; the measurements are in

## 星数曲线

```mermaid
xychart-beta
    title "khairan-app/khairan 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-20 12 → 2026-12-21 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9aee7de8fa82` · [字段定义](../../DATASET.md)*
