# Nikhil-creat/amith

⭐ 4 · HTML · NOASSERTION · 推送 2026-11-07 · [GitHub](https://github.com/Nikhil-creat/amith) · 个人维护

**语音、视觉、任务与记忆的个人 AI 助手应用**

AMITH 是一个多模态 AI 助手应用：通过浏览器 PWA 提供语音输入输出（支持打断）、摄像头画面与 Gemini 视觉分析、任务管理、长期记忆、聊天导出与主题切换；后端为 Node API 代理，接入 Groq 与 Gemini 并自动检测可用模型、提供回退，含管理员/访客口令、限流与安全头。部署路径为 Render（服务器）+ Vercel（前端），可打包为 Android APK。使用需自备 GROQ_API_KEY 与 GEMINI_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音输入输出（支持 barge-in 打断）与摄像头画面 + Gemini 视觉分析（/see）
- Groq + Gemini 自动检测可用模型并提供回退
- 长期记忆（/remember）与任务管理
- 可安装 PWA，可打包 Android 应用

## 适用场景

- 在浏览器或手机上运行一个语音交互的个人助手
- 用摄像头让助手分析所见内容
- 管理待办任务并保存跨会话记忆

## 场景标签

`AI 助手` `语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L1: # AMITH — Autonomous Multimodal Intelligent Technology Hub
> L5: Groq + Gemini with auto-detected live models and fallback · voice in/out with barge-in · camera presence + Gemini vi

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/amith 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a92bb53416ec` · [字段定义](../../DATASET.md)*
