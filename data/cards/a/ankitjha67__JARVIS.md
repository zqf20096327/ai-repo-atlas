# ankitjha67/JARVIS

⭐ 88 · Python · 推送 2026-12-03 · [GitHub](https://github.com/ankitjha67/JARVIS) · 个人维护

**Windows 桌面个人 AI 助手：语音控制、231 工具、8 家 LLM**

全栈个人 AI 助手，运行于本机（Windows 10/11，macOS beta），将请求路由到本地或云端 LLM，通过 231 个经审计的工具（64 个模块）操作电脑，以 React 19 HUD 展示。支持唤醒词、语音识别（faster-whisper 兜底）、隐私模式（仅本地/混合/云端）、模型阶梯自动升级、四级风险审批（T0-T3）与 Kill switch。技术栈 Python 3.12 + React 19 + Kotlin（安卓伴侣应用），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 231 个工具覆盖桌面控制、文件、浏览器、邮件、智能家居等 64 个模块
- 8 家 LLM 提供商支持，含 LM Studio/Ollama 本地运行，健康度自动回退
- 四级风险分层（T0-T3）审批机制与不信任内容污点追踪
- 简单命令经 fast-path 模式匹配执行，不调用 LLM

## 适用场景

- 用语音/对话让 AI 代为操作电脑（开应用、管文件、发邮件）
- 本地 LLM 隐私模式下做离线桌面助手
- 通过 Home Assistant 集成控制智能家居设备
- 安卓手机上通过伴侣应用远程发送指令

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: JARVIS is a full-stack personal AI assistant that runs entirely on your own machine: Windows 10/11, and Apple Silic
> L40: - **8 LLM providers** out of the box: LM Studio, Ollama, NVIDIA NIM, Anthropic, OpenAI, Google Gemini, OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "ankitjha67/JARVIS 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 96
    line [4, 11, 28, 45, 49, 52, 66, 72, 78, 83, 87, 88]
```

2026-11-22 4 → 2026-12-05 88（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e09163a88585` · [字段定义](../../DATASET.md)*
