# kriddss3/kryzz-ai

⭐ 20 · Kotlin · MIT · 推送 2026-11-27 · [GitHub](https://github.com/kriddss3/kryzz-ai) · [官网](https://github.com/kriddss3/kryzz-ai/releases/latest) · 个人维护

**自带 API key 的本地优先 Android AI 工作区应用**

面向 Android 用户的私有 AI 工作区应用（APK 发行，Android 9+），提供聊天、多步工具执行的 Agent 运行、语音对话、图像/视频生成、可复用图片搜索与定时运行的个性化 bot 八个功能模块。用户自备 API key（OpenRouter 必需，MiniMax/Parallel/Fish Audio 可选），key 经 Android Keystore 加密存储于设备；会话、记忆、文件存于本地 Room/DataStore，无遥测与账号。模型在云端运行，手机不跑模型。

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

- 八个模块：Talk 对话、Run 多步工具工作流、Voice 语音、Make 图像生成、Find 图片搜索、Crew 定时 bot 等
- BYOK：自备 API key，AES-GCM 加密存于 Android Keystore，不外发遥测
- 生成 DOCX/XLSX/PDF/SQLite/PPTX 等文件输出
- MIT 开源，780 个单元测试，APK 经 GitHub Release 分发

## 适用场景

- 在手机上用自己的 API key 与多个模型对话
- 让 Agent 完成搜索、取网页、生成文档的多步任务并控制单次成本
- 不希望对话数据上传到第三方服务器的移动端 AI 使用

## 场景标签

`AI 助手` `聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L5: **A private AI workspace for Android: chat, autonomous runs, voice, images, free-to-reuse image search and personal 
> L124: **Does it run models on my phone?** No. Kryzz is a client for hosted model APIs. "Local-first" means your conversa
> L35: - **Your keys, your data.** You bring the API keys. They are stored encrypted under a non-exportable Android Keysto

## 星数曲线

```mermaid
xychart-beta
    title "kriddss3/kryzz-ai 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-13", "2026-12-25"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-26 18 → 2026-12-25 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3734e205d4cd` · [字段定义](../../DATASET.md)*
