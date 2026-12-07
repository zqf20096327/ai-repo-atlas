# NVIDIA/torch-harmonics

⭐ 734 · Jupyter Notebook · BSD-3-Clause · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA/torch-harmonics) · 组织维护

**球面可微信号处理与球面机器学习的 PyTorch 库**

torch-harmonics 在 PyTorch 中实现球面上的可微信号处理与机器学习，最初为支撑 Spherical Fourier Neural Operators（SFNO）而开发。所有功能以 torch.nn.Module 提供，支持 torch.compile，部分层带有自研 CPU/CUDA kernel；提供球谐变换、谱卷积、DISCO 卷积、球面注意力、重采样/积分/随机场，以及覆盖 6 种网格（含 HEALPix）的统一网格描述符，另有用于模型并行的分布式版本。要求 Python 3.11+ 与 PyTorch 2.9+，旧版本组合需 Docker 或源码编译且未经测试。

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

- 球谐变换（标量/向量，正/逆）及谱卷积、DISCO 卷积、球面注意力等层
- 6 种球面网格（含 HEALPix）统一描述符，可组合径向网格处理体数据
- 每个层提供分布式对应版本，支持 2D 进程网格模型并行
- 提供 15 个教程 notebook，覆盖 SHT、PDE 求解与 SFNO 训练

## 适用场景

- 在球面数据上做可微的谱变换与滤波（如气候/再分析数据）
- 训练球面神经算子（SFNO）或构建可微 PDE 求解器
- 处理 HEALPix 等天文/地理网格数据并跨网格转换
- 大规模分布式训练中按经纬度切分球面张量

## 场景标签

 · 领域:机器学习库/科学计算

## 证据(README 行号)

> L16: torch-harmonics implements differentiable signal processing and machine learning on the sphere in PyTorch. The pack
> L20: All of it is provided as `torch.nn.Module`s, differentiable, `torch.compile`-friendly, with custom CPU and CUDA ker

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/torch-harmonics 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 719 --> 736
    line [720, 727, 729, 731, 733, 734, 735, 734, 734]
```

2026-11-07 720 → 2026-12-07 734（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5ef86606455e` · [字段定义](../../DATASET.md)*
