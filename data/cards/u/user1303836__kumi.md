# user1303836/kumi

⭐ 54 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/user1303836/kumi) · 个人维护

**在 DAW 中与你协作的通用 AI 音乐制作 agent**

Kumi 是一个在终端中运行的通用 AI agent，连接 Ableton Live、REAPER 和 Renoise 三个 DAW，功能在三者间一致：读取工程、修改其中几乎任何内容、监听结果并学习用户的声音、品味与习惯。每次修改记录历史并提供撤销，大改动前自动备份 Live 工程。支持工程分析、按教程复刻音色、修混音、对参考轨打分迭代、生成音效与音频转 MIDI、构建 Max for Live 设备、素材检索与整理等。模型由用户自选：订阅账号、API key 或本地模型。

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

- 支持 Ableton Live 12、REAPER 7+、Renoise 3.5+，三端能力一致
- 每次修改入历史并可撤销，Live 中还接入原生 undo 与大改前自动备份
- 音频分析与素材库索引本地完成，监听上传可通过 /slots 关闭
- 支持 ChatGPT 订阅、Anthropic/OpenAI/Gemini/OpenRouter 等 20+ API 及本地模型

## 适用场景

- 用自然语言完成重命名、路由、冻结、导出等工程杂务
- 粘贴 YouTube 教程链接让 agent 在工程里复刻其中的音色
- 对照参考轨迭代修混音并打分
- 检索和整理自己的采样与预设库

## 场景标签

 · 领域:音乐制作/音频工具

## 证据(README 行号)

> L14: **Kumi is a general-purpose AI agent that works alongside you in your DAW.** Kumi currently supports Ableton Live, 
> L88: - **Local:** Ollama, LM Studio or any OpenAI-compatible server such as llama.cpp or vLLM, on hardware that can run 

## 星数曲线

```mermaid
xychart-beta
    title "user1303836/kumi 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 37 --> 55
    line [38, 39, 41, 43, 44, 45, 46, 47, 48, 49, 52, 54, 54]
```

2026-11-22 38 → 2026-12-21 54（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a477113ea638` · [字段定义](../../DATASET.md)*
