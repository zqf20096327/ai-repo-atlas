# opsonusdh/Termux-AI

⭐ 29 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/opsonusdh/Termux-AI) · 个人维护

**在 Termux 终端运行的多 API 密钥自主 AI Agent**

面向 Termux 环境的模块化自主 AI Agent（Orion），完全在设备端运行，通过免费云端 LLM API 完成推理，提供终端聊天循环，包含工具调用、持久记忆、语音输入输出与代理执行层。支持 /agent 直接代理模式及 Supervisor→Worker→Critic 项目任务循环，带权限门控、多提供商密钥轮换与故障切换、MCP 服务器管理、插件（WhatsApp/Gmail 等）以及语音独立的听/说开关。安装方式为 git clone 后运行 setup.sh 并填入 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商回退：Google Gemini、OpenRouter、Groq、NVIDIA，密钥按速率限制轮换
- 直接代理模式与 Supervisor→Worker→Critic 项目任务循环
- 独立语音输入/输出控制，云语音注册表加 edge-tts 回退
- 工具调用覆盖 shell、文件编辑、网页浏览、图像生成、摄像头与 MCP 服务器

## 适用场景

- 在 Android/Termux 上用终端与 AI Agent 对话并执行多步任务
- 通过 /agent 让 AI 完成编码、调试等工程任务
- 用语音在设备上免手操作 AI 助手
- 接入 MCP 服务器与 Google 插件扩展 Agent 能力

## 场景标签

`AI 助手` `编码 Agent` `语音合成` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L3: A modular, self-correcting autonomous AI agent for Termux. Orion runs entirely on-device, uses free cloud LLM APIs f
> L189: - **Multi-provider fallback** — Google Gemini, OpenRouter, Groq and NVIDIA; keys rotate on rate limits, and transi

## 星数曲线

```mermaid
xychart-beta
    title "opsonusdh/Termux-AI 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-12-05 26 → 2026-12-19 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `40ea641d823a` · [字段定义](../../DATASET.md)*
