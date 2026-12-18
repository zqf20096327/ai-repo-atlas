# user1303836/kumi

⭐ 54 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/user1303836/kumi) · 个人维护

**DAW 内通用 AI 代理：读项目、改参数、听混音、学习惯**

在终端中通过对话与 DAW 协作的通用 AI 代理，当前支持 Ableton Live、REAPER 和 Renoise。它读取工程内容、修改其中大部分设置、监听结果并索引用户的采样、预设与项目库；每次改动记录于历史并支持撤销，大改动前会备份 Live Set。模型由用户自选：可登录 ChatGPT 账户、使用 20 余家 API 提供商、或通过 Ollama/LM Studio/llama.cpp/vLLM 等本地服务运行。音频分析默认本地进行；监听描述、生成与 MIDI 转换任务需额外开启并配置对应模型。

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

- 支持 Ableton Live 12、REAPER 7+、Renoise 3.5+，三个 DAW 能力一致
- 每次改动进入带撤销的历史；Live 中还纳入 Live 自身撤销并预备份
- 模型可自选：ChatGPT 账户、Anthropic/OpenAI/Gemini/OpenRouter 等 API、或 Ollama/llama.cpp/vLLM 本地运行
- 音频分析与素材库索引在本地进行，可通过 /slots 关闭上传

## 适用场景

- 粘贴教程视频链接，让代理在新音轨上复现其中的音色搭建
- 让代理监听混音、定位频段冲突并逐次调整后复听
- 从自身素材库中按描述查找采样与预设，或将相似素材聚类成调色板
- 让代理代为处理命名、着色、路由、冻结、导出等工程杂务

## 场景标签

 · 领域:音乐制作/桌面工具

## 证据(README 行号)

> L14: **Kumi is a general-purpose AI agent that works alongside you in your DAW.** Kumi currently supports Ableton Live, 
> L82: - **API key:** Anthropic, OpenAI, Google Gemini, OpenRouter and 20 more, billed by the provider.
> L83: - **Local:** Ollama, LM Studio or any OpenAI-compatible server such as llama.cpp or vLLM, on hardware that can run 

## 星数曲线

```mermaid
xychart-beta
    title "user1303836/kumi 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 37 --> 53
    line [38, 39, 41, 43, 44, 45, 46, 47, 48, 49, 52]
```

2026-11-19 38 → 2026-12-18 52（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `168be060a0ac` · [字段定义](../../DATASET.md)*
