# tokayye/InterviewAssistantAndroid

⭐ 100 · Kotlin · MIT · 推送 2026-12-19 · [GitHub](https://github.com/tokayye/InterviewAssistantAndroid) · 个人维护 · 中文 README

**面试者用手机采集会议音频并实时生成AI建议回答**

Android 面试辅助应用：手机通过内置无线 ADB 采集会议播放音频，实时转写为问题，结合本机导入的简历与岗位 JD 生成可编辑的建议回答，悬浮窗展示。支持本地 SenseVoice 离线转写与豆包/DeepSeek 在线转写，文本回答支持多服务商切换，凭证由 Android Keystore 本机保存。提供面试历史、复盘、SAF 导出 Markdown/PDF/JSON。提供 APK 下载，也可源码构建；在线请求可能产生费用。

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

- 手机端无线 ADB 采集会议音频，无需电脑桥接（Android 11+）
- 本地 SenseVoice 与在线豆包/DeepSeek 转写，含中英热词纠错与语义判题
- 多服务商文本模型切换（豆包方舟/DeepSeek/通义千问/OpenAI/Claude/Gemini/自定义兼容服务）
- 面试历史按场次保存，支持 AI 建议与本人回答区分及整场 AI 复盘

## 适用场景

- 面试时实时查看转写问题和 AI 建议回答的悬浮窗
- 导入简历与 JD 生成贴合个人背景的回答
- 面试后逐题复盘并导出 Markdown/PDF 记录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **手机自己听题、自己答 —— 在手机上完成会议音频采集、问题转写与 AI 建议回答的 Android 面试辅助工具。**
> L31: 面试时不用再手忙脚乱记问题：手机采集会议播放音频 → 实时转写成问题 → 结合你的简历与岗位 JD 生成可编辑的建议回答，悬浮窗里随时看、随时改。资料与悬浮窗都在手机本机管理；语音识别和 AI 回答使用你自行配置的服务凭证。
> L52: - 🧠 **多服务商自由选**：豆包方舟、DeepSeek（默认 `deepseek-flash`）、通义千问、OpenAI、Claude、Gemini，或自定义 OpenAI 兼容服务商；转写与文本回答可分别选择，凭证由 And

## 星数曲线

```mermaid
xychart-beta
    title "tokayye/InterviewAssistantAndroid 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 113
    line [5, 6, 7, 8, 9, 32, 40, 84, 104]
```

2026-12-05 5 → 2026-12-19 104（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `66d43b39341f` · [字段定义](../../DATASET.md)*
