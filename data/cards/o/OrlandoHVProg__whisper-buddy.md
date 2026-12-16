# OrlandoHVProg/whisper-buddy

⭐ 5 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/OrlandoHVProg/whisper-buddy) · [官网](https://whisperdev.es/#whisperbuddy) · 个人维护

**面向 macOS 用户的本地会议转录与问答助手**

运行于 Apple Silicon Mac 的会议助手应用：分别转录麦克风与通话音频，支持西英双语及双语会话；用户可在会话中提问已达成内容或获取回复建议，回答附引用可跳转至会议分钟、PDF 页、Markdown 笔记或 Git 仓库行。转录模型（Parakeet Ultra / Whisper Turbo）下载后在本地运行；回答提供方支持本地 Ollama 或 Gemini（文本/音频），本地捕获无需密钥。以 DMG 安装包分发，需 macOS 14.2+，归档需自建 Docker Compose 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 麦克风与通话音频分别转录，支持双语会话与本地运行转录模型
- 回答附可核查引用，可跳转会议分钟、PDF、Markdown 笔记与仓库行
- 回答提供方可选本地 Ollama 或 Gemini（文本与音频）
- 导出 PDF/Markdown，四类交付物：转录、纪要、工单与简报

## 适用场景

- 会议中实时查询已达成共识并获得回复建议
- 生成西英双语会议转录与纪要归档
- 将选定会议的 Markdown 归档发布到自有服务器

## 场景标签

`语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: WhisperBuddy transcribe el micrófono y el audio de la llamada por separado. Mientras conversas, puedes preguntar qu
> L25: 1. Pulsa **Nueva reunión** y elige el idioma. Para una sesión bilingüe, descarga **Parakeet Ultra**. Para fijar esp
> L26: 2. Elige un proveedor de asistencia. Puedes empezar con **Simulador** para probar el flujo con respuestas de ejempl

## 星数曲线

```mermaid
xychart-beta
    title "OrlandoHVProg/whisper-buddy 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-16"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-09 5 → 2026-12-16 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `89630cc294f5` · [字段定义](../../DATASET.md)*
