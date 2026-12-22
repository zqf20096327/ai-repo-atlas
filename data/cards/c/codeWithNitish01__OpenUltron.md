# codeWithNitish01/OpenUltron

⭐ 2,683 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**免费开源的 Windows 本地语音 AI 助手，可用语音操作电脑**

面向 Windows 10/11 用户的语音助手应用：离线唤醒词与语音识别、语音 ID 只回应主人、语音问答、提醒、日历/Gmail 读取、本地视觉模型看屏幕，以及 Pilot 模式——AI 读取屏幕按钮名称并代替用户点击操作应用与网页，删除/发送/购买类操作前会先询问，按两次 Esc 即可中止。默认使用免费 NVIDIA Nemotron/OpenRouter 模型经本地 OmniRoute 网关路由，断网时回退到本地 Ollama 模型（4 GB 显存或 CPU 可跑）。安装需 uv 与 Node.js 22+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线唤醒词、语音识别与 Voice ID 声纹过滤
- Pilot 模式通过读取屏幕按钮名称驱动 Windows 应用与浏览器
- OmniRoute 本地网关按序尝试免费云模型并自动回退
- 断网时回退本地 Ollama 模型，屏幕分析用本地视觉模型

## 适用场景

- 用语音问天气、日程、邮件并设置提醒
- 口述指令让 AI 代为操作计算器、网页与桌面应用
- 隐私敏感用户在本地运行语音助手

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### One free, open-source Windows app: a full voice assistant **and** Pilot, an AI that drives your PC by voice. A f
> L44: - 🎙️ **A real voice assistant.** Offline "Ultron" wake word, offline speech-to-text, spoken answers in a second or 
> L92: - 🏠 **Works offline.** No internet? It falls back to a local Ollama model that runs on a 4 GB GPU.

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 2950
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683]
```

2026-12-02 4 → 2026-12-22 2,683（+2,679）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5ac29e6509b1` · [字段定义](../../DATASET.md)*
