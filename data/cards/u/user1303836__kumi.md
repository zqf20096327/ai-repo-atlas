# user1303836/kumi

⭐ 45 · Rust · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/user1303836/kumi) · 个人维护

**在 DAW 中用自然语言帮你改工程的通用 AI agent**

Kumi 是运行于终端的通用 AI agent，接入 Ableton Live 12、REAPER 7、Renoise 3.5 三个 DAW：读取工程、修改参数、监听音频结果，并把每步变更记入历史，多数附带撤销。用户以自然语言对话驱动，任务包括修混音、对齐参考曲目、音频转 MIDI、生成 VST3 预设、编写 Max for Live 设备、整理采样库与批量杂务（路由/冻结/导出）。模型可选 ChatGPT 账号、20 余家 API 或本地运行时，音频分析在本地执行。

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

- 支持 Ableton Live 12、REAPER 7、Renoise 3.5，三个 DAW 能力一致
- 每次变更列入历史并附撤销，大改动前备份 Live Set
- 模型可选账号登录、20+ API 供应商或本地 Ollama/LM Studio/llama.cpp/vLLM
- 音频分析与音色库索引在本地运行

## 适用场景

- 粘贴 YouTube 教程链接，让 Kumi 在新轨上复现其中的音色搭建
- 用一句话检查并修复低音浑浊等混音问题
- 把参考曲目交给 Kumi 对比打分并迭代打磨自己的版本
- 重命名、配色、路由、冻结、导出等工程杂务自动化

## 场景标签

 · 领域:音乐制作/桌面工具

## 证据(README 行号)

> L14: **Kumi is a general-purpose AI agent that works alongside you in your DAW.** Kumi currently supports Ableton Live, 
> L79: Kumi is free and open source (MIT). You choose the model:
> L83: - **Local:** Ollama, LM Studio or any OpenAI-compatible server such as llama.cpp or vLLM, on hardware that can run 

## 星数曲线

```mermaid
xychart-beta
    title "user1303836/kumi 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 19 --> 47
    line [21, 25, 27, 30, 34, 35, 38, 39, 41, 43, 44, 45, 45]
```

2026-11-06 21 → 2026-12-06 45（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9c0040a7eabe` · [字段定义](../../DATASET.md)*
