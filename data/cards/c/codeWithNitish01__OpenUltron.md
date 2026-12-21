# codeWithNitish01/OpenUltron

⭐ 2,249 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**面向 Windows 用户的免费本地优先语音 AI 助手，可语音操控 PC**

基于 Stanford OpenJarvis 的 Windows 语音助手与 Pilot 语音操控代理：离线唤醒词与语音识别、Voice ID 只响应本人、本地视觉模型解读屏幕，并能通过读取屏幕按钮名称用语音点击操作应用与网页。默认接入免费 NVIDIA Nemotron 与 OpenRouter 模型，经本地 OmniRoute 网关路由，断网时回退到本地 Ollama 模型（4 GB 显存即可运行）。需 Windows 10/11、uv、Node.js 22+；Pilot 联网任务效果依赖所用站点与模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线唤醒词、语音识别与 Voice ID 本人校验
- Pilot 模式读取屏幕按钮名称并用语音驱动点击
- 默认免费 NVIDIA Nemotron/OpenRouter 模型，经本地 OmniRoute 网关回退
- 断网回退本地 Ollama 模型，屏幕截图仅用本地视觉模型处理

## 适用场景

- 语音提问天气、日程、邮件并口头回答
- 用语音让 AI 自动操作计算器、网页表单等桌面任务
- 在隐私优先要求下本地运行语音助手

## 场景标签

`AI 助手` `语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### One free, open-source Windows app: a full voice assistant **and** Pilot, an AI that drives your PC by voice. A f
> L44: - 🎙️ **A real voice assistant.** Offline "Ultron" wake word, offline speech-to-text, spoken answers in a second or 
> L92: - 🏠 **Works offline.** No internet? It falls back to a local Ollama model that runs on a 4 GB GPU.

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 2473
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249]
```

2026-12-02 4 → 2026-12-21 2,249（+2,245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `21834aafe503` · [字段定义](../../DATASET.md)*
