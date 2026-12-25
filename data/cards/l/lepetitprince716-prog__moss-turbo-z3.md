# lepetitprince716-prog/moss-turbo-z3

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/lepetitprince716-prog/moss-turbo-z3) · [官网](https://lepetitprince716-prog.github.io/moss-turbo-z3/) · 个人维护 · 中文 README

**给 MOSS-Image-Base 用户提供 10 步加速蒸馏模型与 ComfyUI 工作流**

对 OpenMOSS-Team/MOSS-Image-Base 做 10 步 CFG-free 蒸馏的模型发布仓库：提供 Hugging Face/ModelScope 权重下载（standalone INT8 ConvRot 与 LoRA 双格式）、可直接载入的 ComfyUI 工作流（含 vanilla 零自定义节点 API graph）、推荐的 ManualSigmas 调度表与采样参数，以及 training/ 目录下的单 GPU PyTorch 蒸馏与纯 CPU 导出源码、16 项 CPU 单元测试。使用需配合标准 MOSS-Image 文本编码器与 VAE，且不得与 MOSS-Image-SFT 权重混用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 步蒸馏权重提供 standalone INT8 与 dual-format LoRA 两种格式
- 附带 vanilla ComfyUI 零自定义节点 API 工作流与 ManualSigmas 调度表
- training/ 提供单 GPU 蒸馏管线、Qwen3.5-9B 嵌入缓存构建与纯 CPU 4 件套导出工具
- 提供中文技术报告（docs/TECH_REPORT_ZH.md）与同种子视觉对比

## 适用场景

- 在 ComfyUI 中以 10/8/6 步加速 MOSS-Image-Base 图像生成
- 对扩散模型做蒸馏训练与 INT8 量化导出的研究复现
- 保留第三方 MOSS-Image-Base 风格与角色 LoRA 的即插即用加速

## 场景标签

`图像生成` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5:  10-step CFG-free distillation, Regular-Hadamard H 256 INT8 pre-merge, and systems stacking for OpenMOSS-Team/MOSS-I
> L22: **MOSS-Image-Base Turbo v1** cuts `OpenMOSS-Team/MOSS-Image-Base` generation from **100 DiT passes** (50 steps, CFG

## 星数曲线

```mermaid
xychart-beta
    title "lepetitprince716-prog/moss-turbo-z3 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-19 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cdccb7a07fe1` · [字段定义](../../DATASET.md)*
