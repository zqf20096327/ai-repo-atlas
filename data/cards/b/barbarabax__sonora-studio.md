# barbarabax/sonora-studio

⭐ 44 · JavaScript · MIT · 推送 2026-11-03 · [GitHub](https://github.com/barbarabax/sonora-studio) · [官网](https://barichord.com) · 个人维护

**面向音乐创作者的本地优先 AI 音乐工作室界面**

本地优先的音乐创作工作台，通过 ComfyUI 调用 ACE-Step 1.5，或在 RunPod/Vast.ai 租用机器上运行，另支持 YuE2（先写旋律与和弦再演唱，可经量化的 yue2.cpp 在本地 GPU 运行）。包含提示词与歌词创作器、歌曲库、Remix/编辑、stem 分离混音、分析与母带工作区，以及可选的 RunPod LoRA 训练器。自身是控制台而非一键安装器：需用户自行安装 ComfyUI、Node.js 22+、FFmpeg 与 NVIDIA 驱动；AI 辅助功能需自备 DeepSeek 或 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 ACE-Step 1.5 与 YuE2 两条生成本地路径
- YuE2 先生成可编辑的旋律与和弦计划，再演唱；支持参考音频与 MIDI 导入
- 歌曲库/收藏/工作区数据保存在本地 data/ 目录
- Setup check 检测 Node.js、FFmpeg、ComfyUI、模型缺失项

## 适用场景

- 在本地 GPU 上用 ACE-Step 1.5 生成歌曲
- 用 YuE2 自定义和弦、调性与曲式后再演唱
- 对生成的音频做 stem 分离、混音与母带处理
- 无合适 GPU 时租用 RunPod/Vast.ai 运行模型

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Sonora Studio is a local-first music creation workspace. It makes songs with **ACE-Step 1.5** (through ComfyUI on yo
> L7: - **Create music**: new songs with ACE-Step or YuE2, plus Remix and Edit for songs you already made.
> L34: Sonora Studio is the control room, not a one-click installer. It needs a separate machine that actually runs the AC

## 星数曲线

```mermaid
xychart-beta
    title "barbarabax/sonora-studio 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-23", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 24 --> 45
    line [25, 28, 33, 34, 36, 37, 38, 39, 40, 43, 44, 44]
```

2026-11-07 25 → 2026-12-07 44（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `750790ddbf38` · [字段定义](../../DATASET.md)*
