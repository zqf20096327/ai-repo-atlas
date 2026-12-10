# desy-ml/cheetah

⭐ 75 · Python · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/desy-ml/cheetah) · [官网](https://cheetah-accelerator.readthedocs.io) · 组织维护

**为加速器 ML 应用提供的可微粒子加速器光学仿真库**

Cheetah 是一个面向粒子加速器机器学习应用的高速可微束动力学仿真代码：以 Segments 表示晶格并在其中追踪束流，提供 ParticleBeam 与 ParameterBeam 两种束流模型，支持从 LatticeJSON、Ocelot cell、openPMD、Astra 加载晶格与束流。基于 PyTorch 自动微分计算束流位置对元件强度的梯度，可用于基于梯度的磁铁参数优化、系统辨识与贝叶斯优化的物理先验。通过 PyPI 安装，可选 3D 可视化扩展，提供文档、示例 notebook、Binder 在线运行与 Discord 社区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 PyTorch 的可微仿真，支持梯度式磁铁设定优化
- 高速束流追踪，面向数据需求量大的强化学习场景
- 支持 LatticeJSON/Ocelot/openPMD/Astra 的晶格与束流加载
- 可选 3D 晶格可视化扩展并可导出 glb 网格

## 适用场景

- 为加速器强化学习算法快速生成训练数据
- 基于梯度的加速器调谐与磁铁设定优化
- 将物理束流动力学模型与神经网络模型耦合
- 贝叶斯优化中的物理信息先验构建

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L11: Cheetah is a high-speed differentiable beam dynamics code specifically designed to support machine learning applica
> L13: Its speed helps generate data fast, for example for extremely data-hungry reinforcement learning algorithms, while 

## 星数曲线

```mermaid
xychart-beta
    title "desy-ml/cheetah 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-12-04", "2026-12-09", "2026-12-10"]
    y-axis "stars" 71 --> 76
    line [72, 73, 74, 75, 75]
```

2026-11-11 72 → 2026-12-10 75（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e6c7e12e4ffa` · [字段定义](../../DATASET.md)*
