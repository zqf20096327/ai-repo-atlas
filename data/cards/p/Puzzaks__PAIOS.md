# Puzzaks/PAIOS

⭐ 178 · Dart · Unlicense · 推送 2026-12-20 · [GitHub](https://github.com/Puzzaks/PAIOS) · [官网](https://puzzak.page) · 个人维护

**Android 离线运行 Gemini Nano 的私人 AI 聊天应用**

面向 Android 设备的第三方界面应用，通过 Google AI Core/ML Kit GenAI Prompt API 在本机离线运行 Gemini Nano，聊天、附件与提示全程保留在手机上，在线扩展默认关闭。功能包括多模型通道管理、思维模式、图片输入、屏幕上下文助手、6 轮工具链调用，以及在本机 11435 端口提供 OpenAI 兼容的 LAN API 与自托管离线 Web UI。要求 Android 14+、8GB+ 内存、锁定引导加载程序及支持的芯片组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Google AI Core 100% 离线运行 Gemini Nano，数据留在本机
- 本地 HTTP 服务器暴露 OpenAI 兼容 /v1/chat/completions 等 API（端口 11435）
- 支持多模型通道切换、思维模式与图片/屏幕上下文输入
- 自托管离线 Flutter Web UI，支持 6 种语言

## 适用场景

- 在无网络环境下在手机上使用本地 AI 对话
- 把手机作为局域网内的 OpenAI 兼容推理服务器
- 需要聊天记录不上传云端时的隐私场景

## 场景标签

`聊天机器人` `AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L26: - **100% Offline & Private by design**: Inference runs on-device with Gemini nano (`Google AI Core`). Prompts, chat
> L40:  - On-device HTTP server on port `11435` exposing `/v1/chat/completions`, `/v1/completions`, and `/v1/models` with 
> L55: - **Device & OS Requirements**: Requires **Android 14+ (`minSdk 34`)**, **8 GB+ RAM**, a **locked bootloader**, and

## 星数曲线

```mermaid
xychart-beta
    title "Puzzaks/PAIOS 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-19", "2026-12-21"]
    y-axis "stars" 171 --> 179
    line [172, 173, 174, 175, 176, 177, 178]
```

2026-11-22 172 → 2026-12-21 178（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `81919f9fdd58` · [字段定义](../../DATASET.md)*
