# AEmotionStudio/ComfyUI-ShaderNoiseKSampler

⭐ 71 · Python · GPL-3.0 · 推送 2026-11-06 · [GitHub](https://github.com/AEmotionStudio/ComfyUI-ShaderNoiseKSampler) · [官网](https://aemotionstudio.org/) · 个人维护

**ComfyUI 自定义采样器节点：以 shader 噪声定向探索潜空间**

作为 KSampler 的替换节点接入 ComfyUI，将 shader 生成的噪声混入采样初始噪声，提供 14 种 shader 类型（domain_warp、curl_noise、kaleido 等）及 blend 模式、噪声变换、形状掩码、色彩方案四类控制，使固定 seed 后可沿参数路径系统性探索邻域而非随机换 seed。附 Direct、Walk（单参数最多 16 步批量采样）、Source（输出 NOISE 对象配合 custom sampling）三个节点，并内置 Shader Matrix 应用内文档。需已安装 ComfyUI，无 pip 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种 shader 噪声类型与可调参数（strength/octaves/warp/phase_shift）
- 固定 seed 的邻域探索模式与 jump 模式
- Walk 节点单次加载模型批量采样参数扫描
- 节点内 Shader Matrix 自包含文档（Alt+M）

## 适用场景

- 固定 seed 系统性探索图像变体而非随机换 seed
- 生成时间连贯的动画序列（temporal_coherent）
- 为 SDXL/Flux/WAN 等工作流替换原 KSampler 节点

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: ComfyUI-ShaderNoiseKSampler is a KSampler that blends shader-generated noise into the noise a run starts from. Stan
> L46: 1. **Add** `Shader Noise KSampler (Direct)` where your KSampler was, and connect `model`, `positive`, `negative` an

## 星数曲线

```mermaid
xychart-beta
    title "AEmotionStudio/ComfyUI-ShaderNoiseKSampler 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 68 --> 72
    line [69, 70, 71, 71]
```

2026-11-13 69 → 2026-12-12 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e5623eb99b5f` · [字段定义](../../DATASET.md)*
