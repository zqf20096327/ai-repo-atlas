# fourson/Deblurring-Low-Light-Images-with-Events

⭐ 24 · Python · 推送 2026-12-31 · [GitHub](https://github.com/fourson/Deblurring-Low-Light-Images-with-Events) · 组织维护

**面向科研的图像去模糊模型实现：用事件相机信息恢复低光清晰图像**

IJCV 2023 论文的配套代码，实现两阶段去模糊框架与运动感知神经网络：从事件相机触发的事件中提取运动线索，重建低光照条件下的清晰图像。通过 RGB-DAVIS 混合相机系统支持高分辨率 RGB 图像去模糊。提供合成与真实数据的预训练模型、推理与训练脚本，以及训练数据生成流程。运行于 Linux，依赖 NVIDIA GPU 与 CUDA cuDNN，数据文件从 OneDrive 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 APS 与 RGB-DAVIS 两类预训练模型（final.pth / final_rgb.pth）
- 支持合成 APS、真实 DAVIS346、RGB-DAVIS 混合相机三种数据推理
- 包含训练数据生成脚本与多进程加速版本
- 提供配置文件与学习率调度函数供编辑

## 适用场景

- 在低光照拍摄场景下用事件相机数据辅助图像去模糊
- 复现论文的合成与真实数据实验结果
- 基于提供的配置训练自己的去模糊模型

## 场景标签

`科研工具` `图像视频处理` · 领域:学习与行业

## 证据(README 行号)

> L9: Modern image-based deblurring methods usually show degenerate performance in low-light conditions since the images o
> L53: python execute/infer_full.py -r checkpoint/final.pth --rgb 0 --data_dir data/test --result_dir <path_to_result> --d

## 星数曲线

```mermaid
xychart-beta
    title "fourson/Deblurring-Low-Light-Images-with-Events 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2027-01-01 24 → 2027-01-02 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b41fe33b586c` · [字段定义](../../DATASET.md)*
