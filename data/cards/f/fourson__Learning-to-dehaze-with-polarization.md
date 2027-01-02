# fourson/Learning-to-dehaze-with-polarization

⭐ 44 · Python · 推送 2026-12-31 · [GitHub](https://github.com/fourson/Learning-to-dehaze-with-polarization) · 个人维护

**NeurIPS 2021 偏振去雾论文的模型实现与推理代码**

论文《Learning to Dehaze with Polarization》的官方代码库：提供预训练去雾模型 full.pth 与示例测试数据下载，通过 infer_full.py 对合成与真实偏振图像执行去雾推理；包含偏振/非偏振图像与结果的可视化脚本、Cityscapes 合成数据与偏振相机 raw 格式真实数据的预处理脚本，以及两阶段训练（透射光估计、场景辐射重建）加整体微调的完整流程。依赖 Linux、NVIDIA GPU 与 PyTorch。面向复现论文结果或在其上做去雾研究的科研人员。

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

- 提供预训练去雾模型 checkpoint 下载与一键推理脚本
- 支持合成数据与偏振相机实拍图像两类输入的预处理
- 两阶段子网络训练加整体网络微调的训练流程
- 提供偏振图、非偏振图与去雾结果的可视化脚本

## 适用场景

- 对偏振相机拍摄的雾天图像做去雾处理
- 复现论文中合成数据与真实数据的实验结果
- 基于该流水线训练自己的去雾模型

## 场景标签

`科研工具` `图像视频处理` · 领域:学习与行业

## 证据(README 行号)

> L9: Haze, a common kind of bad weather caused by atmospheric scattering, decreases the visibility of scenes and degenera
> L33: python execute/infer_full.py -r checkpoint/full.pth --data_dir <path_to_input_data> --result_dir <path_to_result_da
> L61: ## Training your own model

## 星数曲线

```mermaid
xychart-beta
    title "fourson/Learning-to-dehaze-with-polarization 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2027-01-01 44 → 2027-01-02 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1816137b0dda` · [字段定义](../../DATASET.md)*
