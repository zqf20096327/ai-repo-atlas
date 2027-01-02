# AlessandroAvi/Master_Thesis

⭐ 13 · C · 推送 2026-12-29 · [GitHub](https://github.com/AlessandroAvi/Master_Thesis) · 个人维护

**硕士论文项目：在微控制器上实现持续学习的图像/手势识别**

作者硕士论文的代码仓库，将多种持续学习（CL）策略应用于两个嵌入式应用：基于 STM32 加速度计的空中写字母手势识别，以及基于 OpenMV 摄像头的 MNIST 数字分类。流程为在 PC 上用 Python/Keras 训练冻结模型，通过 X-CUBE-AI 部署到微控制器，末层作为可在线更新的 OL 层，实现 OL/LWF/CWR 等七种训练算法对比。仓库还包含论文 LaTeX 源、数据集划分说明与 3D 打印支架文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 STM32 与 OpenMV 两种微控制器上部署持续学习
- 实现 OL、OL_V2、LWF、CWR 等七种训练算法并对比优缺点
- 冻结模型 + 可在线更新末层（OL layer）的部署结构
- 包含手势识别数据集（A/E/I/O/U/B/R/M）及训练测试划分

## 适用场景

- 在微控制器上复现持续学习实验
- 研究 TinyOL 类在线学习方法在嵌入式设备的落地
- 参考 X-CUBE-AI 模型部署与笔记本-开发板通信的实现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: The code in this repo is the project that I developed for my master thesis. The project concerns the application of
> L29: This project applies a similar framework in two applications. In the first the idea is to use a NN model for the re
> L30: The second application uses a OpenMV, which is a MCU equipped with a camera. The idea in this case is to train a CN

## 星数曲线

```mermaid
xychart-beta
    title "AlessandroAvi/Master_Thesis 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-31 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `000b549705bf` · [字段定义](../../DATASET.md)*
