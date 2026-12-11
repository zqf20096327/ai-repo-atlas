# NVIDIA/torch-harmonics

⭐ 734 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/NVIDIA/torch-harmonics) · 组织维护

**PyTorch 球面信号处理库：可微 SHT 与神经算子构件**

在 PyTorch 中实现球面上的可微信号处理与机器学习：提供球谐变换（标量/向量、正/逆）、谱卷积、DISC O 卷积、球面注意力、重采样/积分/高斯随机场等模块，全部以 torch.nn.Module 形式提供，可微且兼容 torch.compile。最初为实现球面傅里叶神经算子（SFNO）而写，被用于构建可微 PDE 求解器。支持六种经纬网格、径向积网格与二维进程网格的分布式版本；要求 Python≥3.11、PyTorch≥2.9，自定义 CUDA 扩展需 GPU 架构≥7.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 球谐变换（标量/向量，正/逆）以 torch.nn.Module 提供，支持独立截断参数
- 谱卷积、DISCO 卷积、球面全局/邻域注意力等神经算子构件
-  equiangular/Fejér-1/Legendre-Gauss/Lobatto/trapezoidal/HEALPix 六种网格及径向积网格
- torch_harmonics.distributed 提供每个层的分布式对应实现（2D 进程网格）

## 适用场景

- 构建球面上的神经算子模型（如 SFNO）用于气象/气候类场预测
- 对球面数据做可微的谱变换与积分运算
- 实现球面上的可微 PDE 求解器
- 在大规模并行训练中对球面层做模型并行切分

## 场景标签

 · 领域:科学计算/机器学习库

## 证据(README 行号)

> L16: torch-harmonics implements differentiable signal processing and machine learning on the sphere in PyTorch. The pack
> L20: All of it is provided as `torch.nn.Module`s, differentiable, `torch.compile`-friendly, with custom CPU and CUDA ker
> L30: torch-harmonics has been used to implement a variety of differentiable PDE solvers, which generated the animations 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/torch-harmonics 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-11"]
    y-axis "stars" 728 --> 736
    line [729, 731, 733, 734, 735, 734, 734]
```

2026-11-12 729 → 2026-12-11 734（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c03fcfcb072d` · [字段定义](../../DATASET.md)*
