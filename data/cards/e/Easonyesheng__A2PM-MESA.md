# Easonyesheng/A2PM-MESA

⭐ 172 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Easonyesheng/A2PM-MESA) · 个人维护 · 中文 README

**给研究者的高分辨率图像点匹配增强框架**

A2PM 家族（SGAM/MESA/DMESA）的官方 Hydra 实现：先用 SAM 生成的区域掩码做区域匹配，再在每个裁剪图像对上运行点匹配器，最后用几何区域匹配融合结果。即插即用地封装 7 种点匹配器（SP+SG、LoFTR、ASpanFormer、ELoFTR、DKM、DUSt3R、MASt3R），无需重训练。附带 ScanNet1500/MegaDepth1500 基准脚本、单图像对 demo 与评测指标（pose AUC、MMA）。预训练权重不含在仓库内，需自行下载并在 yaml 中配置路径。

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

- 即插即用封装 7 种点匹配器，无需重训练
- 区域匹配先行以减少点匹配冗余
- 每个组件为 class+yaml 对，可一行配置组合
- 提供 ScanNet1500/MegaDepth1500 基准与评测脚本

## 适用场景

- 在高分辨率、大视角或尺度变化下做特征匹配
- 在 ScanNet/MegaDepth 上复现相对位姿估计基准
- 接入自定义区域匹配器或点匹配器做实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  Match areas first, then points.
> L4:  A training-free, plug-and-play framework that boosts any point matcher on high-resolution images and large viewpoin
> L27: - 🔌 **Plug-and-play**: wraps **7 point matchers** (SP+SG, LoFTR, ASpanFormer, ELoFTR, DKM, DUSt3R, MASt3R) without 

## 星数曲线

```mermaid
xychart-beta
    title "Easonyesheng/A2PM-MESA 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 171 --> 173
    line [172, 172]
```

2026-11-01 172 → 2026-12-04 172（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d5ed7af77bd0` · [字段定义](../../DATASET.md)*
