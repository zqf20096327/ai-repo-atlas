# nicedreamzapp/nemotron-omni-mlx

⭐ 14 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nicedreamzapp/nemotron-omni-mlx) · [官网](https://nicedreamzwholesale.com/2026/07/16/nvidia-nemotron-omni-mlx-apple-silicon-vision-audio-runtime/) · 个人维护

**在 Apple Silicon Mac 本地运行 NVIDIA 三模态 Nemotron Omni 的纯 MLX 运行时**

将 NVIDIA Nemotron-3-Nano-Omni-30B（文本+视觉+音频）移植到纯 MLX 的运行时：标准 MLX 工具只能加载其文本骨干，本仓库补齐 C-RADIOv4-H 视觉塔、Parakeet Conformer 音频塔、处理器与 CLI，全部从 NVIDIA 参考实现移植并通过 23 项数值一致性测试验证。要求 ≥32 GB 内存的 Apple Silicon Mac（峰值约 22 GB），32 GB 机型图像路径可能需调整 GPU 内存上限。通过 git clone + pip 安装，用 setup_weights.py 下载约 19 GB 权重。作者另发布该模型的三个 abliterated（移除拒答）MLX 量化版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 MLX 实现 C-RADIO ViT-H 视觉塔与 Parakeet Conformer 音频塔，补齐标准 MLX 工具无法加载的部分
- 23 项 parity 测试对 NVIDIA PyTorch 参考实现做数值一致性验证
- 提供图像/视频/音频输入的统一 CLI（python -m src.omni），全程离线运行
- 发布 4-bit/8-bit/bf16 三个 abliterated MLX 量化构建

## 适用场景

- 在 Mac 上离线对图片、视频、音频提问并得到文字回答
- 需要验证 MLX 移植与 NVIDIA 参考实现数值一致性的场景
- 在无云端依赖的本地环境运行三模态推理

## 场景标签

`多模态` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L8: **Run NVIDIA's tri-modal Nemotron Omni — text + vision + audio — entirely on an Apple Silicon Mac.**
> L21: This repo is that runtime, in pure MLX. The vision tower, the audio tower, the processor, and the
> L60: - `src/omni.py`: the CLI that splices image, video and audio embeddings into the text backbone and generates.

## 星数曲线

```mermaid
xychart-beta
    title "nicedreamzapp/nemotron-omni-mlx 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `539020766c6e` · [字段定义](../../DATASET.md)*
