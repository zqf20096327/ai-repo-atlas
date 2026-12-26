# VIAME/VIAME

⭐ 351 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/VIAME/VIAME) · [官网](http://www.viametoolkit.org/) · 组织维护

**面向 DIY 人工智能的计算机视觉应用套件，覆盖检测/跟踪/标注**

计算机视觉应用与工具集，最初面向海洋物种分析，现作为通用 CV 工具包使用。功能包括目标检测、目标跟踪、数据标注、多相机处理、尺寸测量、图像增强、快速模型生成、基于查询的检索、拼接与算法评估。核心是可连接 C++/Python 节点的多线程流水线框架，算法通过桌面 GUI、Web 界面、命令行与 Python 包（pypi，Python 3.10–3.14）多种形态交付。提供预构建二进制、Docker 镜像与源码构建路径；GPU 版需 NVIDIA 驱动 570.65 以上及 8GB 显存以上 GPU，macOS 不支持完整桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目标检测/跟踪/标注/搜索/尺寸测量等功能的流水线框架，连接 C++/Python 节点
- 多形态分发：桌面二进制、Docker 镜像、pypi Python 包、源码构建
- GPU 版本依赖 NVIDIA 驱动（≥570.65）与 8GB+ VRAM 的 CUDA GPU
- 附带 Model Zoo/add-ons 机制下载更大模型与附加包

## 适用场景

- 对水下/海洋物种影像做检测与跟踪分析
- 对视频序列进行标注与训练检测器
- 多相机影像处理与图像增强
- 对检测/跟踪算法做评估比较

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: VIAME is a computer vision application designed for do-it-yourself artificial intelligence
> L8: toolkit. It contains a number of tools for accomplishing the above, a pipeline framework
> L110: VIAME is available on pypi (for Python 3.10 through 3.14), with wrappers around both

## 星数曲线

```mermaid
xychart-beta
    title "VIAME/VIAME 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-26"]
    y-axis "stars" 344 --> 352
    line [345, 346, 347, 348, 349, 350, 351, 351]
```

2026-11-27 345 → 2026-12-26 351（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3c028ad224b8` · [字段定义](../../DATASET.md)*
