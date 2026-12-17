# tokayye/InterviewAssistantAndroid

⭐ 40 · Kotlin · MIT · 推送 2026-12-13 · [GitHub](https://github.com/tokayye/InterviewAssistantAndroid) · 个人维护 · 中文 README

**Android 面试辅助应用：实时转写面试问题并生成可编辑建议回答**

基于 Kotlin/Jetpack Compose 的 Android 应用：手机端通过内置无线 ADB 配对采集会议播放音频，先转写成问题，再结合本机导入的简历、岗位 JD 与项目资料生成面向口述的建议回答，可在悬浮窗中查看和修改。转写（豆包流式转写或 DeepSeek ASR）与文本回答（多家服务商）分别配置，凭证由 Android Keystore 保护；资料保存在本机私有存储。要求 Android 10+，采集功能需 Android 11+；在线识别与回答需自备服务凭证且可能收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手机端内置无线 ADB 配对采集会议音频（SPAKE2 自动重连，Shizuku 备用）
- 语音转写与文本回答可分别选择服务商，支持自定义 OpenAI 兼容接口
- 本地项目资料检索为回答提供相关片段，回答语言支持中英文切换
- 悬浮窗回答可拖动、收起、调整透明度，离线预览不调用云端 API

## 适用场景

- 面试时实时转写问题并获得可编辑的建议回答
- 导入简历与岗位 JD，让回答贴合个人背景
- 手机上悬浮查看回答，无需电脑连接

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L24: 面试时不用再手忙脚乱记问题：手机采集会议播放音频 → 实时转写成问题 → 结合你的简历与岗位 JD 生成可编辑的建议回答，悬浮窗里随时看、随时改。资料与悬浮窗都在手机本机管理；语音识别和 AI 回答使用你自行配置的服务凭证。
> L34: - 🧠 **多服务商自由选**：豆包方舟、DeepSeek（默认 `deepseek-flash`）、通义千问、OpenAI、Claude、Gemini，或自定义 OpenAI 兼容服务商；转写与文本回答可分别选择，凭证由 And

## 星数曲线

```mermaid
xychart-beta
    title "tokayye/InterviewAssistantAndroid 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 43
    line [5, 6, 7, 8, 9, 32, 40]
```

2026-12-05 5 → 2026-12-17 40（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `58c8f4ea0873` · [字段定义](../../DATASET.md)*
