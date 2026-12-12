# Tencent-Hunyuan/UniCom

⭐ 35 · Python · NOASSERTION · 推送 2026-11-05 · [GitHub](https://github.com/Tencent-Hunyuan/UniCom) · 组织维护 · 中文 README

**在压缩视觉嵌入上直接生成的统一多模态模型推理代码**

UniCom 的官方代码仓库（腾讯混元与北大、浙大等合作），论文被 NeurIPS 2026 收录。仓库提供推理流水线，覆盖文生图、单图/多图编辑和图像重建：模型将高维语义特征压缩到连续潜空间，由 Transfusion 式 transformer 预测压缩视觉潜变量，再用扩散解码器还原为图像；输出目录先导出 latents（.pt/csv）再解码为 PNG。安装流程为 huggingface-cli 下载权重（UniCom 主模型、解码 transformer、Flux VAE、SigLIP2 四个组件）、conda 建环境、按 CUDA 版本装 PyTorch 后 pip 装 requirements。支持 CSV 批量推理与 no-CoT 模式。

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

- 在压缩视觉嵌入上直接生成，统一理解与生成接口
- 提供文生图、单图/多图编辑、图像重建推理流水线
- 支持 CSV 批量推理，输出先导出 latents 再解码为图像
- 权重含四个组件：UniCom 主模型、解码 Transformer、Flux VAE、SigLIP2

## 适用场景

- 文本描述生成图像
- 按自然语言指令编辑单张或多张图片
- 对输入图像做压缩重建并对比效果
- 用 CSV 清单批量跑推理评测

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L18: UniCom is a unified large-scale multimodal model that performs generation directly over compressed visual embedding
> L28: *Overview of UniCom. UniCom compresses high-dimensional semantic features into a compact continuous latent space th

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/UniCom 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-13 34 → 2026-12-12 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `98e214e2e35e` · [字段定义](../../DATASET.md)*
