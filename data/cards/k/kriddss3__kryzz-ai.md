# kriddss3/kryzz-ai

⭐ 20 · Kotlin · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kriddss3/kryzz-ai) · [官网](https://github.com/kriddss3/kryzz-ai/releases/latest) · 个人维护

**自带 API key 的 Android 本地优先 AI 工作台应用**

面向 Android 用户的 AI 客户端应用：对话、语音、多步 agent 运行（Run）、图像/视频生成（Make）、可复用图搜索（Find）、定时机器人（Crew）等八个模块。不内置任何模型，模型在用户选择的托管 API 处运行；对话、记忆、文件与 API key 全部存于本机（Room/DataStore），key 经 Android Keystore 加密且不可导出，无遥测与分析。MIT 协议，以 GitHub Release APK 分发（Android 9+），需自备 OpenRouter key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个模块：Talk/Run/Voice/Make/Find/Crew/Inkwell/Tune
- 生成 DOCX/XLSX/PDF/SQLite/代码 ZIP 等真实文件
- agent 模式带每次运行费用上限（默认 $0.25）
- key 加密存储、无遥测，数据留存本机

## 适用场景

- 用自己的 API key 在手机上进行多模态对话与语音交互
- 让 agent 自动完成搜索、研究与文档/表格生成
- 在无遥测的本地环境中管理定时任务机器人

## 场景标签

`AI 助手` `聊天机器人` `语音 Agent` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L5: **A private AI workspace for Android: chat, autonomous runs, voice, images, free-to-reuse image search and personal 
> L130: **Does it run models on my phone?** No. Kryzz is a client for hosted model APIs. "Local-first" means your conversa
> L65: - **Run.** Bounded tool workflows, deep research, wide web search, content creation, reusable local skills, and gen

## 星数曲线

```mermaid
xychart-beta
    title "kriddss3/kryzz-ai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-02 19 → 2026-12-31 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0b0c71958a78` · [字段定义](../../DATASET.md)*
