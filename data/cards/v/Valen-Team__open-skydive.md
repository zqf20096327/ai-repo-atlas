# Valen-Team/open-skydive

⭐ 670 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**用语音/文字指挥桌面操作的跨平台电脑使用助手**

基于 Electron 的桌面自动化工具，用户以语音或文字下达指令，程序通过截图、视觉模型识别目标，用蓝色虚拟指针在真实桌面上执行点击与滚动。本地内置 Sherpa-ONNX 离线语音识别（英文/中文，134 MB），可选 Whisper 多语言语音包；点击执行带多重审批机制（Smart/Dual 模式、独立位置二次校验、Esc 中断、鼠标接管），可选离线练习画布无需 API key。提供 macOS DMG、Windows EXE、Linux DEB 安装包及 Homebrew/脚本安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 134 MB Sherpa-ONNX 离线语音识别，支持英文与中文，可选 198 MB Whisper 多语言包
- 点击审批机制：Dual 模式对自动点击做独立位置二次校验，点击判定不授权打字
- 48 个离线控制数字、全局按键说话、鼠标移动即时接管等人工控制手段
- 支持本地 Ollama/LM Studio 视觉模型及多家云端模型连接

## 适用场景

- 不动键盘鼠标，用语音让助手在浏览器和系统设置里完成操作
- 让助手起草邮件或消息回复，每一步危险点击自己确认
- 无网络或不想泄露隐私时用本地模型和本地语音做离线练习

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Steer your real desktop by voice or text, with human control at every critical step. Local speech recognition, blue
> L21: 1. **Speak or type.** The `134 MB` Apache-2.0 Sherpa-ONNX Zipformer pack transcribes English and Mandarin locally (

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 34 --> 727
    line [91, 273, 370, 418, 468, 557, 613, 670]
```

2026-12-17 91 → 2026-12-24 670（+579）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d563685f6e54` · [字段定义](../../DATASET.md)*
