# rfonod/stabilo

⭐ 43 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/rfonod/stabilo) · [官网](https://rfonod.github.io/stabilo/) · 个人维护

**视频帧与目标轨迹稳定化 Python 库，可配 CUDA 加速**

stabilo 将视频帧与检测框轨迹对齐到选定参考帧，而非帧间平滑，使全程坐标可比。核心机制：6 种经典检测器（ORB/SIFT 等）与 5 种学习型检测器（XFeat/DISK/LoFTR 等）经 kornia 提供，配 BF/FLANN/LightGlue 匹配器与 MAGSAC++ 等鲁棒估计；支持五种几何的排除掩码抑制动态区域。经典管线可用 OpenCV CUDA，学习模型支持 CUDA/MPS。提供 CLI 与 Stabilizer 类两种用法，参数集中于单个 YAML。学习型检测器存在旋转（约 30° 限制）与内存开销警示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种经典 + 5 种学习型特征检测器，单参数切换
- 五种几何排除掩码从配准中剔除动态物体
- 经典管线 OpenCV CUDA 与学习模型 torch CUDA/MPS 两条加速路径
- CLI 与 Stabilizer 库两种用法，参数集中于单个 YAML

## 适用场景

- 将无人机视频各帧对齐到统一参考帧以便跨帧比较
- 把逐帧检测框轨迹转换到参考坐标系做下游分析
- 对含车辆行人等动态区域的场景做排除掩码配准

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Stabilo** stabilizes video frames and tracked object trajectories against a chosen reference frame, using robust h
> L15: - 🧠 **Classical and learned features in one API**: 6 classical detectors (ORB, SIFT, RootSIFT, BRISK, KAZE, AKAZE) 

## 星数曲线

```mermaid
xychart-beta
    title "rfonod/stabilo 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-21", "2026-11-26", "2026-12-06"]
    y-axis "stars" 37 --> 44
    line [38, 41, 42, 43, 43]
```

2026-11-06 38 → 2026-12-06 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bc9cf3cd12c5` · [字段定义](../../DATASET.md)*
