# tg-prplx/vellium

⭐ 155 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/tg-prplx/vellium) · 个人维护

**本地优先的桌面 AI 工作台：角色扮演/多角色聊天/长文写作/RAG**

基于 Electron 的本地优先桌面工作台，覆盖 AI 聊天、角色扮演、实时语音对话与长文写作。聊天支持分支时间线、多角色、LoreBooks、prompt 块与自动回合；写作模块提供章节管理、改写扩写与 DOCX 导入导出；RAG 模块支持集合摄入、嵌入与可选重排。接入 OpenAI 兼容 API、OpenRouter、Ollama、KoboldCpp 等后端及自定义端点，支持任务级模型路由与手动回退。数据以 SQLite 存于本地，提供 Full Local Mode 与权限门控插件，界面含中英俄日四语。Agent 功能已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天/写作/RAG/MCP 工具/插件一体化的桌面工作台
- 接入 OpenAI 兼容 API、OpenRouter、Ollama、KoboldCpp 等多种后端
- SQLite 本地存储与 Full Local Mode，可阻断公网 provider 端点
- Whisper 兼容 STT、流式 TTS 与 Inochi2D 皮套口型/表情驱动

## 适用场景

- 本地运行多角色对话与角色扮演聊天
- 用章节、角色与 RAG 上下文辅助长篇写作
- 通过知识集合为聊天与写作挂载个人资料
- 接入本地模型（Ollama/KoboldCpp）离线使用

## 场景标签

`聊天机器人` `语音 Agent` `AI 写作` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L10: Vellium is a local-first desktop workbench for AI chat, character roleplay, live
> L13: KoboldCpp, and configurable custom endpoints. Chats, characters, projects, settings, and knowledge collections are
> L31: - **Chat and roleplay:** branching timelines, message editing, multiple

## 星数曲线

```mermaid
xychart-beta
    title "tg-prplx/vellium 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-20"]
    y-axis "stars" 147 --> 156
    line [148, 149, 150, 151, 149, 151, 153, 154, 155, 155]
```

2026-11-21 148 → 2026-12-20 155（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1c6f70c415f1` · [字段定义](../../DATASET.md)*
