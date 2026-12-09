# onuralpszr/trackforge

⭐ 38 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/onuralpszr/trackforge) · [官网](https://onuralpszr.github.io/trackforge/) · 个人维护

**Rust 实现的多目标跟踪库：为 Python/Rust 开发者提供统一追踪算法接口**

以 Rust 实现核心、PyO3 绑定提供 Python 接口的多目标跟踪库，定位为 GPU 检测器与跟踪管线之间的 CPU 组件。统一 API 覆盖 ByteTrack、SORT、OC-SORT、DeepSORT、Deep OC-SORT、BoT-SORT、TrackTrack 七种算法，外观匹配接受外部传入的 embedding，图像 Re-ID 提取器为可选 feature。Python 侧经 pip 安装，Rust 侧经 crates.io 引入；构建需 Rust 1.92，API 处于活跃开发中可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 七种跟踪算法（ByteTrack/SORT/OC-SORT/DeepSORT/Deep OC-SORT/BoT-SORT/TrackTrack）统一 API
- Rust 原生核心加 PyO3 Python 绑定，双语言接口
- 可插拔 Re-ID：外观匹配接受外部 embedding，图像提取器为可选 feature
- 提供 track_ultralytics/from_ultralytics 直接对接 Ultralytics YOLO 与 RT-DETR 结果

## 适用场景

- 给 YOLO 检测结果加上多目标跟踪 ID
- 在 Rust 推理管线中做实时多目标跟踪
- 对同批跟踪算法做统一接口的对比实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Trackforge** is a unified, high-performance computer vision tracking library implemented in Rust with Python bindi
> L36: - 🎯 **Multi-Algorithm** ByteTrack, OC-SORT, DeepSORT, Deep OC-SORT, BoT-SORT, TrackTrack, and SORT with a unified A

## 星数曲线

```mermaid
xychart-beta
    title "onuralpszr/trackforge 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-20", "2026-11-27", "2026-12-09"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-11-10 35 → 2026-12-09 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d3562e9ee4b8` · [字段定义](../../DATASET.md)*
