# NVIDIA/torch-harmonics

⭐ 734 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA/torch-harmonics) · 组织维护

**球面可微信号处理 PyTorch 库，支撑球面神经算子**

torch-harmonics 在 PyTorch 中实现球面上的可微信号处理：球面谐波变换（SHT）、向量 SHT、DISCO 离散-连续卷积与球面（邻域）注意力算子，以 torch.nn.Module 形式提供，quadrature 可分布到多 rank 实现空间分布式计算。最初为 Spherical Fourier Neural Operators（SFNO）而建，也被用于实现球面上的可微 PDE 求解器。安装提供按 CUDA 版本分包的预编译 wheel、CPU-only PyPI wheel、源码编译与 Docker 四种途径；自定义 CUDA 扩展要求 GPU 架构 ≥7.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 球面谐波变换与向量 SHT 的可微实现
- DISCO 离散-连续卷积与球面（邻域）注意力
- 支持 equiangular、HEALPix 等多种网格类型与层间映射
- quadrature 可分布到多 rank，支持空间分布式计算

## 适用场景

- 训练球面神经算子（SFNO）做球面场预测
- 构建球面网格上的可微 PDE 求解器
- 在经纬度或 HEALPix 网格数据上做谱变换与球面卷积

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: torch-harmonics implements differentiable signal processing on the sphere. This includes differentiable implementat
> L161: The main functionality of `torch_harmonics` is provided in the form of `torch.nn.Modules` for composability. A min

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/torch-harmonics 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 719 --> 736
    line [721, 720, 727, 729, 731, 733, 734, 735, 734]
```

2026-11-02 721 → 2026-12-05 734（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2e287a286054` · [字段定义](../../DATASET.md)*
