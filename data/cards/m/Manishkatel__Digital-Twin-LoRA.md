# Manishkatel/Digital-Twin-LoRA

⭐ 16 · Python · 推送 2026-12-23 · [GitHub](https://github.com/Manishkatel/Digital-Twin-LoRA) · 个人维护

**个人数字分身 Character LoRA 权重与复现教程：文本一行生成带本人声音的说话视频**

作者为 LTX-Video 2.5/2.3 与 Wan 2.1 训练的个人形象 LoRA，输入一行台词即可生成该人物开口说话的视频，LTX LoRA 同步生成语音，Wan 2.1 为无声视频。仓库内含 10 个成品视频、示例片段、训练数据集、ai-toolkit 训练配置、4 个 LTX 2.5 ComfyUI 工作流（文生视频/图生视频/锚定说话头/音频唇形同步）、33 次实验记录与训练日志，并提供从录制 19 段自拍数据、训练、选 checkpoint 到 ComfyUI 渲染的完整复现步骤，渲染在 RTX 4090 上测试。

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

- LTX 2.5 LoRA 生成视频的同时生成人物语音，支持文本/图片/首尾帧锚定/音频唇同步 4 种工作流
- 提供 ai-toolkit 训练配置（rank/步数/学习率等参数表）与 19 段自拍数据集结构说明
- 仅使用 ComfyUI 核心节点，附每个工作流的 _api.json 副本与实际渲染参数清单
- 33 次实验、训练 loss 曲线与按 250 步采样的样例用于 checkpoint 选择

## 适用场景

- 用自己录制的短视频训练数字分身 LoRA 并生成说话视频
- 基于给定工作流在 ComfyUI 里做文本到带语音视频的生成
- 复现 LoRA 训练到渲染的完整流程做实验记录

## 场景标签

`视频生成` `教程课程` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: Character LoRAs for LTX-Video 2.5, LTX-Video 2.3 and Wan 2.1 that turn a line of text into a video of Manish saying
> L63: ## Reproducing the pipeline

## 星数曲线

```mermaid
xychart-beta
    title "Manishkatel/Digital-Twin-LoRA 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 3 --> 17
    line [4, 6, 11, 12, 14, 15, 16, 16]
```

2026-12-16 4 → 2026-12-28 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f929a46d59b7` · [字段定义](../../DATASET.md)*
