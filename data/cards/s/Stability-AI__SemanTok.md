# Stability-AI/SemanTok

⭐ 10 · Python · NOASSERTION · 推送 2026-10-01 · [GitHub](https://github.com/Stability-AI/SemanTok) · 组织维护

**视频语义 tokenizer 推理与评测库：自回归视频生成研究者使用**

Stability AI 发布的 SemanTok 推理与评测代码库：提供 tokenizer 重建、class-to-video（Kinetics-600）与 text-to-video（uCO3D）生成，以及论文评测协议的复现脚本，同时包含 VideoFlexTok 基线；训练代码未包含。机制上 tokenizer 将每潜帧编码为 256 个有序 token，任意前缀 k 可解码为视频，AR 模型由粗到细预测 token 并由扩散解码器渲染。模型权重托管于 Hugging Face（完整下载约 26 GB），需 CUDA GPU 与 Python ≥ 3.10；d30/d36 两个 AR 模型尚未发布到 Hub，论文标记为 coming soon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tokenizer 任意前缀 k（1–256）解码为视频，AR 模型逐级预测 token
- 提供论文评测协议复现脚本（gFVD/gFID/ViCLIP/ClipV）与固定 clip 池
- 提供 Python API（Tokenizer、load_ar）供集成到自定义代码
- 同时含 VideoFlexTok 基线，在同一 AR 模型下对比两种 tokenizer

## 适用场景

- 复现论文中的视频生成评测指标与采样协议
- 在给定 token 预算下重建或生成视频片段
- 在自己的代码中通过 Python API 调用 tokenizer 与 AR 模型

## 场景标签

`视频生成` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L32: SemanTok is an inference and evaluation release: tokenizer reconstruction, class-to-video
> L41: frame decodes to a video. The AR model predicts tokens coarse to fine, up to the budget *k* chosen
> L58: video. A CUDA GPU and Python >= 3.10 are required.

## 星数曲线

```mermaid
xychart-beta
    title "Stability-AI/SemanTok 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c97a78b1a76a` · [字段定义](../../DATASET.md)*
