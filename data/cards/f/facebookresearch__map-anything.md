# facebookresearch/map-anything

⭐ 4,269 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/facebookresearch/map-anything) · 组织维护

**面向研究者的通用前馈度量三维重建框架**

开源研究框架，核心是端到端训练的 transformer 模型，输入图像、标定、位姿或深度即可直接回归场景的度量三维几何；单一前馈模型支持多视图 SfM、多视图立体、单目度量深度估计、配准、深度补全等 12 类以上任务。框架提供数据处理、训练、推理与性能剖析的完整链路，模块化设计允许 VGGT、DUSt3R、MASt3R 等模型经统一接口互换使用，输出格式统一以便对比与基准测试。安装基于 git clone 与 pip editable，未固定 PyTorch/CUDA 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一前馈模型支持 12 类以上三维重建任务（SfM/MVS/单目深度/配准/深度补全等）
- 模块化模型工厂接口，可互换运行 VGGT、DUSt3R、MASt3R、MUSt3R、π³ 等外部模型并输出统一格式
- 提供 Gradio 本地演示、Hugging Face 在线演示与 Rerun 三维可视化演示
- 支持 GPU 内存/速度剖析脚本与省内存推理模式（140GB 上至 2000 视图）

## 适用场景

- 从多张图像直接重建场景的度量三维点云与相机位姿
- 在统一接口下对比评测多个三维重建模型的速度与显存占用
- 读取 COLMAP 输出并以 MVS 模式运行重建、导出 COLMAP/GLB 结果
- 本地启动 Gradio 界面上传图像/视频做交互式重建

## 场景标签

 · 领域:计算机视觉/三维重建

## 证据(README 行号)

> L46: MapAnything is an **open-source research framework** for universal metric 3D reconstruction. At its core is a simpl
> L48: The framework provides the **complete stack**—data processing, training, inference, and profiling—with a **modular 
> L65: Note that we don't pin a specific version of PyTorch or CUDA in our requirements. Please feel free to install PyTor

## 星数曲线

```mermaid
xychart-beta
    title "facebookresearch/map-anything 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3898 --> 4302
    line [3931, 3932, 3966, 3980, 3982, 3989, 3993, 3994, 3993, 3999, 4005, 4008, 4015, 4020, 4026, 4043, 4066, 4096, 4109, 4129, 4135, 4153, 4188, 4219, 4256, 4269]
```

2026-11-27 3,931 → 2026-12-26 4,269（+338）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3fae79d84bbb` · [字段定义](../../DATASET.md)*
