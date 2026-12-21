# tokayye/InterviewAssistantAndroid

⭐ 106 · Kotlin · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tokayye/InterviewAssistantAndroid) · 个人维护 · 中文 README

**Android 面试辅助应用：手机采集会议音频、实时转写问题并生成可编辑建议回答**

以 APK 分发的 Kotlin/Compose Android 应用：通过无线 ADB 配对采集手机播放的会议音频，实时转写为问题，结合本机导入的简历与岗位 JD 调用用户自行配置的模型生成一句结论加三条要点的建议回答，悬浮窗展示且可编辑。支持本地 SenseVoice 与多家在线转写、模拟面试出题与评分、截图问答（本机 OCR/视觉模型）、岗位分析与 STAR 素材核对；记录持久化于本机并支持 Markdown/PDF/JSON 导出。真实 AI 功能需配置模型凭证，在线请求可能产生费用；Android 10+ 可用，会议收音需 Android 11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端无线 ADB 配对采集会议音频，无需电脑桥接（Android 11+）
- 转写支持本地 SenseVoice、豆包流式与 DeepSeek 音频识别，含热词纠错与语义判题
- 模拟面试全流程：动态追问、四维评分报告与弱项专项训练
- STAR 素材逐字证据核对，虚构来源被拒绝

## 适用场景

- 面试中实时获取可编辑的建议回答
- 模拟面试练习并生成评分复盘报告
- 从截图识题并分析算法/SQL/架构题
- 分析简历与岗位匹配度、生成自我介绍

## 场景标签

`语音识别` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **手机自己听题、自己答 —— 在手机上完成会议音频采集、问题转写与 AI 建议回答的 Android 面试辅助工具。**
> L52: - 🧠 **多服务商自由选**：豆包方舟、DeepSeek（默认 `deepseek-flash`）、通义千问、OpenAI、Claude、Gemini，或自定义 OpenAI 兼容服务商；转写与文本回答可分别选择，凭证由 And

## 星数曲线

```mermaid
xychart-beta
    title "tokayye/InterviewAssistantAndroid 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 116
    line [5, 6, 7, 8, 9, 32, 40, 84, 104, 100, 106]
```

2026-12-05 5 → 2026-12-21 106（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b1e56c4e9d42` · [字段定义](../../DATASET.md)*
