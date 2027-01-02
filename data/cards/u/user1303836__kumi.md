# user1303836/kumi

⭐ 61 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/user1303836/kumi) · 个人维护 · 中文 README

**在 DAW 中协作的通用 AI agent，读取并修改音乐项目**

Kumi 是运行在终端中的通用 AI agent，通过扩展连接 Ableton Live、REAPER 和 Renoise 三种 DAW：读取项目、按自然语言指令修改几乎所有内容、监听结果并索引用户的采样与习惯。每次改动记录在历史中并支持撤销；大改动前自动备份 Live Set。需编程的任务（Live 的 Python、REAPER/Renoise 的 Lua）由 Kumi 自行编写运行。通过脚本一行安装，模型可选用 ChatGPT 账号、多家 API 或本地运行时（约 57k token 上下文）。当前对 Live 12 的支持最成熟，Windows/Linux 上的 REAPER/Renoise 支持尚新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ableton Live、REAPER、Renoise，三个 DAW 能力一致
- 自然语言操控项目：路由、sidechain、冻结、导出等杂务，改动均有历史与撤销
- 音频分析与素材库索引进度在本地进行；可配置 15 秒监听片段是否上传
- 可用 Ollama/LM Studio/llama.cpp/vLLM 等本地 OpenAI 兼容服务器

## 适用场景

- 用一句话修混音，比如让 Kumi 找出低频浑浊并逐次调整
- 粘贴 YouTube 教程链接，让 Kumi 在新音轨上复现其中的音色
- 描述效果器让 Kumi 生成 Max for Live 设备或 VST3 预设
- 整理采样库，把相似的音色聚类成可复用的 palette

## 场景标签

 · 领域:音乐制作/AI agent 工具

## 证据(README 行号)

> L14: **Kumi is a general-purpose AI agent that works alongside you in your DAW.** Kumi currently supports Ableton Live, 
> L85: Kumi is free and open source (MIT). You choose the model:
> L88: - **API key:** Anthropic, OpenAI, Google Gemini, OpenRouter and 20 more, billed by the provider.

## 星数曲线

```mermaid
xychart-beta
    title "user1303836/kumi 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 42 --> 62
    line [43, 44, 45, 46, 47, 48, 49, 52, 54, 55, 57, 60, 61, 61]
```

2026-12-03 43 → 2027-01-02 61（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `deaee009e2d6` · [字段定义](../../DATASET.md)*
