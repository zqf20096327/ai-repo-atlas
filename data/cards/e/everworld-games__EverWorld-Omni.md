# everworld-games/EverWorld-Omni

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/everworld-games/EverWorld-Omni) · [官网](https://everworld.games/omni/) · 组织维护 · 中文 README

**面向创作者/开发者的 33B 音视频同生开源模型**

EverWorld-Omni-1.0 是从 MiniMax-H3 微调的单一 33B transformer，支持四种生成模式（T2VA/I2VA/FL2VA/REF2VA）以及组合关键帧与图像、视频、音频引用的 Compose2VA，同时输出 24 fps 视频与 32 kHz 立体声。提供 50-step Base、6-step Turbo 权重、ComfyUI 单文件、GGUF 量化（最低约 11.97 GiB，面向 16–24 GB 消费级 GPU）及 SDK/CLI/Gradio。推理侧支持 vllm-omni 服务，权重下载附带校验脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 33B 模型统一四种音视频生成模式与 Compose2VA
- 同步生成 24 fps 视频与 32 kHz 立体声（含语音克隆引用）
- 提供 ComfyUI 单文件、GGUF 量化与 16–24 GB 显存配方
- 发布 6-step Turbo 与 50-step Base 双版本权重

## 适用场景

- 从文本或首帧生成带同步音频的视频
- 用关键帧加独立语音/图像引用合成镜头
- 在消费级 GPU 上用 GGUF 量化运行本地推理
- 通过 ComfyUI 工作流 JSON 快速搭建生成管线

## 场景标签

`视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: **Compose2VA · Set the frame. Cast the scene.** Combine a first frame or a pair of keyframes with image, video or au
> L44: **EverWorld-Omni-1.0** is our first step in scaling video generation toward an open, real-time interactive world mo
> L61: - **2026-12-29** · **Official GGUF (`stable-diffusion.cpp` & `ComfyUI-GGUF`) + `vllm-omni` Serving**: Published **E

## 星数曲线

```mermaid
xychart-beta
    title "everworld-games/EverWorld-Omni 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 53
    line [12, 24, 25, 39, 47, 50, 50]
```

2026-12-25 12 → 2027-01-02 50（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ea068a4208c5` · [字段定义](../../DATASET.md)*
