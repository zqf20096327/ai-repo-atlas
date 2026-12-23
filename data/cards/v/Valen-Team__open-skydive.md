# Valen-Team/open-skydive

⭐ 613 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**跨平台开源桌面控制代理：语音/文本操控桌面并逐步审批**

Electron 桌面应用，用户通过语音或文字向真实桌面下达指令，由视觉模型规划操作，配合本地 ASR（Sherpa-ONNX Zipformer 打包中英转写，可选 Whisper 多语言包）、OCR/AX 读取与蓝色虚拟指针可视化执行。关键机制是分级审批：Smart/Dual 模式下低风险步骤自动执行，删除、支付、发布等操作强制确认，Esc 可随时中断或鼠标接管。提供 macOS/Windows/Linux 安装包与离线练习画布（无 API key 可用），支持从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音识别：134 MB 中英转写包随安装器内置，音频留在本机
- 三档审批模式（Single/Smart/Dual），点击需截图位置核验， typing 不被点击判定授权
- 接入 OpenAI/DeepSeek/Gemini/Anthropic/OpenRouter/NVIDIA NIM/Ollama/LM Studio/Codex CLI/自定义端点等多种视觉模型
- 离线练习画布与控制数字（1–48）无需 API key 即可使用

## 适用场景

- 用语音让 AI 代理代我在浏览器里查找信息并起草回复
- 希望在每一步关键操作前人工审批的桌面自动化
- 无网络或不想上传音频的本地离线练习与操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Steer your real desktop by voice or text, with human control at every critical step. Local speech recognition, blue
> L21: 1. **Speak or type.** The `134 MB` Apache-2.0 Sherpa-ONNX Zipformer pack transcribes English and Mandarin locally (
> L23: 3. **Review the target.** In **Smart** mode, verified low-risk steps can run automatically. In **Dual**, automatic 

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39 --> 665
    line [91, 273, 370, 418, 468, 557, 613]
```

2026-12-17 91 → 2026-12-23 613（+522）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `293d4a034997` · [字段定义](../../DATASET.md)*
