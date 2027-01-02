# lettidude/LiveActionAOV

⭐ 84 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lettidude/LiveActionAOV) · [官网](https://youtu.be/P8TQD_swP0o) · 个人维护

**从实拍素材本地生成 Nuke 可用 AOV 的 VFX 工具**

面向 VFX 合成前期流程的工具：输入实拍 plate，本地运行多个 AI 模型（SAM 3/3.1、LTX-2.5 Alpha 或 ViTMatte、Video Depth Anything/MoGe-3、RAFT/MegaFlow、COLMAP、Gaussian splat），生成 matte、Cryptomatte、深度、法线、运动向量、解算相机与 splat 背景，输出多层 EXR、USD 与预构建的 Nuke 脚本。由 VFX 合成指导开发，免费供个人及 10 人以下工作室使用，相机解算带 GOOD/WEAK/FAILED 自检与运行报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从单条 plate 生成 matte、Cryptomatte、深度、法线、运动向量与解算相机
- 输出多层 EXR/USD 与已接线的 Nuke comp 脚本
- 全部模型本地运行，plate 不上传网络（LTX 步骤可选指向远端 ComfyUI）
- 相机解算自检分级（GOOD/WEAK/FAILED）并生成运行报告

## 适用场景

- 为合成镜头准备 grade、relight、fog、defocus 等前期的 AOV 素材
- 为实拍素材挑人、车辆等对象生成 Cryptomatte 遮罩
- 解算实拍相机并在 Nuke 中直接开始合成工作

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Local AI models can now pull a lot of useful information out of a plate. LiveActionAOV brings some of the latest o
> L4: It gives you mattes, Cryptomatte, depth, normals, motion, a solved camera and the set in 3D. Plain EXRs, for any sof
> L77: |**Mattes**|Soft alpha per object, with hair and motion blur|SAM 3.1 (or SAM 3) finds and tracks the objects; **LTX

## 星数曲线

```mermaid
xychart-beta
    title "lettidude/LiveActionAOV 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 70 --> 84
    line [71, 72, 73, 74, 75, 76, 77, 79, 83, 83]
```

2026-12-04 71 → 2027-01-02 83（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0777f355da79` · [字段定义](../../DATASET.md)*
