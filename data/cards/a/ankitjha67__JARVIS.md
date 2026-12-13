# ankitjha67/JARVIS

⭐ 95 · Python · 推送 2026-12-11 · [GitHub](https://github.com/ankitjha67/JARVIS) · 个人维护

**面向 Windows/macOS 用户的本地运行个人 AI 桌面助手**

在用户本机全栈运行的个人 AI 助手：将请求路由到本地或云端 LLM，通过 316 个经审计的工具（81 个模块）操作计算机，涵盖桌面控制、文件处理、浏览器自动化、邮件/消息、语音（唤醒词、STT/TTS）、智能家居、天气空气质量等，并以 HUD 界面呈现。支持隐私模式（仅本地/混合/云端）、模型自动路由与分级，简单命令跳过 LLM 直接执行。Windows 正式支持，macOS 处于 beta 且标注未经真机手工测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 316 个经审计工具，覆盖桌面/文件/浏览器/通信/智能家居
- 8 个 LLM 提供方开箱支持，含本地 LM Studio 与 Ollama，运行时自动发现模型
- 隐私模式：仅本地/混合/云端，自动路由与健康度回退
- 唤醒词检测、语音控制与每日 Desk 面板

## 适用场景

- 在本机部署一个语音控制的个人助手管理待办、邮件与日程
- 本地模式下屏蔽云端获取隐私可控的 AI 助手
- 通过自然语言控制电脑应用、文件和浏览器
-  India 环境下查看国家 AQI 标准的空气质量与天气

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: JARVIS is a full-stack personal AI assistant that runs entirely on your own machine: Windows 10/11, and Apple Silic
> L98: - **8 LLM providers** out of the box: LM Studio, Ollama, NVIDIA NIM, Anthropic, OpenAI, Google Gemini, OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "ankitjha67/JARVIS 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 104
    line [4, 11, 28, 45, 49, 52, 66, 72, 78, 83, 87, 88, 89, 91, 93, 94, 95]
```

2026-11-22 4 → 2026-12-13 95（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `44ce333d82fe` · [字段定义](../../DATASET.md)*
