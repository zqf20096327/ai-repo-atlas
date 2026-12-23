# ozerozdas/sprigo

⭐ 73 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ozerozdas/sprigo) · [官网](https://mehmetozer.dev/sprigo) · 个人维护

**本地优先的桌面语言学习应用，用本地模型生成课程与对话练习**

免费开源的桌面语言学习应用，提供 A1–C2 多语言课程、故事/角色扮演与视频通话式 AI 会话练习，内容由本机运行的模型生成（Ollama 或 LM Studio），也支持 OpenAI/Anthropic/Gemini/OpenRouter 云端 API。语音链路为本地 whisper.cpp 识别加 Piper/Kokoro 语音；数据存于本地 SQLite，密钥入系统钥匙串，无需账号与订阅。通过 Homebrew cask、安装脚本或 Releases 页安装包分发，MIT 许可，macOS 手动安装 .dmg 需自行移除隔离标志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 课程、故事与对话练习由本地模型生成，支持 A1–C2 多语言课程
- 本地语音链路：whisper.cpp 识别 + Piper/Kokoro 语音，免手动免提模式
- 本地 SQLite 存储、系统钥匙串管理密钥，无需账号与订阅
- 可切换本地（Ollama/LM Studio）或云端（OpenAI/Anthropic/Gemini/OpenRouter）提供商

## 适用场景

- 在不上传个人数据的前提下用 AI 课程和会话练习学外语
- 通过对话式 AI 导师练习口语并获得实时纠正
- 离线或局域网环境（含手机经 Tailscale 连回电脑）做听说训练

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L5:  A free, open-source Duolingo alternative that runs on your own computer. Lessons, stories and live conversation pra
> L23: - **Courses from A1 to C2** in English, Spanish, French, German, Turkish and Hungarian, Dutch A1 to C1, and starter

## 星数曲线

```mermaid
xychart-beta
    title "ozerozdas/sprigo 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23 --> 77
    line [27, 28, 30, 31, 32, 37, 38, 47, 51, 54, 57, 59, 61, 63, 65, 67, 69, 71, 72, 73]
```

2026-11-24 27 → 2026-12-23 73（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3ad512b64459` · [字段定义](../../DATASET.md)*
