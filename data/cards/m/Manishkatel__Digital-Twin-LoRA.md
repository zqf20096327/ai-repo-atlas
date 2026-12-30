# Manishkatel/Digital-Twin-LoRA

⭐ 16 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Manishkatel/Digital-Twin-LoRA) · [官网](https://digital-twin-lora.vercel.app) · 个人维护

**把真人文本变成带本人语音说话视频的人物 LoRA 与训练配方**

作者用 19 段带字幕的手机自拍片段训练 LTX-Video 2.5/2.3 与 Wan 2.1 的人物 LoRA，使一行文本生成其本人开口说话的视频（LTX 版本带合成语音，Wan 2.1 无声）。仓库提供数据集、ai-toolkit 训练配置、ComfyUI 工作流、10 个成品视频、8 项实验数据（渲染耗时、WER、LSE-C 等）与最终参数配方，并以论文图表与幻灯片形式记录。复现需 RTX 4090 级显卡，实验均在一块 RTX 4090 (24 GB) 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 LTX 2.5 四种 ComfyUI 工作流：文生视频、图生视频、首尾帧锚定、音频唇同步
- 8 项实验给出渲染时间、台词准确率（WER 0.8%）与拼接跳变等量化结果
- 包含 10,000 步训练日志、损失曲线与每 250 步的采样视频
- 附完整四阶段复现流程：录制数据、ai-toolkit 训练、选 checkpoint、ComfyUI 生成

## 适用场景

- 训练自己的数字人 LoRA，用一行文本生成带本人声音的讲解视频
- 按最终配方批量逐行生成课程或安全培训长视频并自动质检
- 参考实验数据选择分辨率、步数、锚定帧与重渲染策略

## 场景标签

`视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: Character LoRAs for LTX-Video 2.5, LTX-Video 2.3 and Wan 2.1 that turn a line of text into a video of Manish saying
> L59: 1. **Training.** The LoRA is trained on LTX-2.5 22B dev with 19 captioned phone clips (104 s in total), and the
> L143: ### 1. Record the dataset

## 星数曲线

```mermaid
xychart-beta
    title "Manishkatel/Digital-Twin-LoRA 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 3 --> 17
    line [4, 6, 11, 12, 14, 15, 16, 16]
```

2026-12-16 4 → 2026-12-30 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `52d1b579ae33` · [字段定义](../../DATASET.md)*
