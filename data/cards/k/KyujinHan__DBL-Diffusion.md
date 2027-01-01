# KyujinHan/DBL-Diffusion

⭐ 15 · Python · 推送 2026-12-27 · [GitHub](https://github.com/KyujinHan/DBL-Diffusion) · 组织维护

**视频对象插入与视频图层分解的扩散模型（ICLR 2027）**

POSTECH 计算机图形实验室提出的研究项目，用显式图层表示（RGB 场景内容与 RGBA 前景层）实现两个任务：DBL-Insert（视频对象插入）与 DBL-Decompose（视频图层分解）。配套发布 TriLayer 数据集（3,908 组对齐的合成/前景/背景视频三元组）与 VLD-Benchmark（50 组），并提出 AGBI 背景修复方法去除残留伪影。提供 conda 环境配置、训练与推理脚本、Hugging Face 权重下载及 ComfyUI VFX 指南；推理代码与部分权重尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双任务模型：DBL-Insert 对象插入与 DBL-Decompose 图层分解
- TriLayer 数据集含 3,908 组 alpha 合成的对齐视频三元组
- VFX 模型支持 fire/smoke/water/explosion 四类特效
- 提供 ComfyUI 集成指南并与 ETRI 合作开发

## 适用场景

- 在现有视频中插入带阴影/反射效果的前景对象
- 将视频分解为前景 RGBA 层与干净背景层
- 视频特效合成（火焰、烟雾、水、爆炸）研究复现

## 场景标签

`视频生成` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18:  One scene. Two explicit representation. RGB scene content & RGBA foreground layer.
> L105: ## DBL-Insert⭐
> L119: ## DBL-Decompose⭐

## 星数曲线

```mermaid
xychart-beta
    title "KyujinHan/DBL-Diffusion 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-26", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-02 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d2ff97a40237` · [字段定义](../../DATASET.md)*
