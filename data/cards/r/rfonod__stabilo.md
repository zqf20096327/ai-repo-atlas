# rfonod/stabilo

⭐ 43 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/rfonod/stabilo) · [官网](https://rfonod.github.io/stabilo/) · 个人维护

**视频帧与目标轨迹对齐到参考帧的稳定化 Python 库与 CLI**

stabilo 提供两种核心管线：将视频帧对齐到选定参考帧，以及将逐帧检测框/轨迹变换到参考坐标系，支持 yolo/pascal/coco 等多种框编码的读写。配准使用单应/仿射鲁棒估计（默认 MAGSAC++，共 10 种 RANSAC 变体），可用排除掩码屏蔽车辆行人等动态区域，掩码支持五种几何。特征匹配侧提供 6 种经典检测器（ORB/SIFT 等）与 5 种学习型检测器（XFeat/DISK/LoFTR 等，权重首次使用时自动下载并离线复用）。以库（Stabilizer 类）和 CLI（stabilo video / stabilo tracks）两种形式提供，参数集中于单个 YAML 文件。README 注明学习型检测器在大面内旋转（约 30° 以上）下匹配失效，且内存消耗随处理帧尺寸增长。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种经典检测器与 5 种学习型检测器、3 种匹配器可通过单个参数互换
- 参考帧锚定：全视频坐标保持可比，支持仿射/投影变换与 10 种鲁棒估计方法
- 五种几何的排除掩码用于忽略运动目标，支持 7 种输入编码
- OpenCV CUDA 与 PyTorch device（cuda/mps）两条加速路径

## 适用场景

- 将无人机悬拍视频的帧与车辆轨迹统一到参考坐标系
- 含运动目标的动态场景中配准视频帧（掩码屏蔽车辆行人）
- 为下游轨迹提取流程（如 Geo-trax）提供对齐引擎
- 在离线或实时算力预算下批量评测不同配准管线

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Stabilo** stabilizes video frames and tracked object trajectories against a chosen reference frame, using robust h
> L15: - 🧠 **Classical and learned features in one API**: 6 classical detectors (ORB, SIFT, RootSIFT, BRISK, KAZE, AKAZE) 

## 星数曲线

```mermaid
xychart-beta
    title "rfonod/stabilo 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-26", "2026-12-01"]
    y-axis "stars" 37 --> 44
    line [38, 39, 38, 41, 42, 43, 43]
```

2026-10-29 38 → 2026-12-01 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0d3dfe59788b` · [字段定义](../../DATASET.md)*
