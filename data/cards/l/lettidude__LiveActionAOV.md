# lettidude/LiveActionAOV

⭐ 71 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/lettidude/LiveActionAOV) · [官网](https://youtu.be/HnosSnK1MKs) · 个人维护

**给 VFX 合成师从实拍镜头生成 Nuke 可用 AOV 通道的本地工具**

读取 EXR 镜头序列，一次运行生成逐物体软遮罩与 Cryptomatte、以米为单位的深度、法线、运动矢量、COLMAP 解算相机、场景的 3D 高斯泼溅背景，并写出已接线的 Nuke 合成脚本；输出为多层 EXR。遮罩基于 SAM 3 跟踪，软边缘默认经用户自有 ComfyUI 调用 LTX-2.5 Alpha，无 ComfyUI 时回退 ViTMatte。需 NVIDIA GPU（16 GB 显存可跑代理分辨率）与 Nuke 11+ 查看结果；SAM 3 为 Hugging Face gated 模型，需先接受条款并登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一次运行生成遮罩/Cryptomatte/深度/法线/运动矢量/相机/泼溅背景并写出 Nuke 脚本
- SAM 3.1/SAM 3 按名称查找与跟踪物体，点击或框选添加自定义对象
- LTX Alpha 经用户自有 ComfyUI 运行，无 ComfyUI 时回退 ViTMatte
- 相机解算带 GOOD/WEAK/FAILED 判定与旋转-only、深度锚定两类回退

## 适用场景

- 为镜头前期自动生成 roto 级遮罩与 Cryptomatte
- 实拍镜头的 matchmove 相机解算并导入 Nuke/其他 3D 软件
- 生成泼溅背景作为补绘（patch）的起点

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Live-action plates in, Nuke-ready AOVs out.** Point it at an EXR sequence and you get per-object mattes and a Cryp
> L19: |**Mattes**|Soft, roto-grade alpha per object, with hair and motion blur|SAM 3.1 (or SAM 3) finds and tracks the ob

## 星数曲线

```mermaid
xychart-beta
    title "lettidude/LiveActionAOV 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-23", "2026-11-27", "2026-11-29", "2026-12-01"]
    y-axis "stars" 54 --> 72
    line [55, 57, 55, 62, 64, 65, 66, 67, 69, 70, 71, 71]
```

2026-10-29 55 → 2026-12-01 71（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `9de38e0e4f6a` · [字段定义](../../DATASET.md)*
