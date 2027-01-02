# roitberg-group/torchani-amber

⭐ 18 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/roitberg-group/torchani-amber) · 组织维护

**在 Amber 分子动力学软件中运行 ANI 等神经网络势的接口**

连接 TorchANI 与 Amber（sander/pmemd）的接口，在分子动力学或能量最小化的每一步由深度神经网络计算能量与力，再由 MD 引擎传播。支持全 ML 模拟、由经典力场计算分子间非键相互作用的混合模式，以及通过 Sander QM/MM 子系统实现的 ML/MM 模拟。内置 ANI-1x/2x/1ccx/2xr/2dr、AimNet 2、Nutmeg 等模型，可按 TorchANI 2 API 接入自定义模型。从源码以 cmake 在 conda 环境中构建，GCC ≥ 12.2，默认带 CUDA，也可纯 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 full-ML、Amber-NB（力场算分子间非键）与 ML/MM 三种模拟模式
- 内置 ANI-1x/2x/1ccx/2xr/2dr、AimNet 2、Nutmeg 模型，可接入自定义 NN-IP
- 默认 CUDA 加速，可配置为 CPU-only 构建
- 提供 cuAEV 编译扩展与模型集成（ensemble）选项

## 适用场景

- 在 sander/pmemd 中用神经网络势跑分子动力学或能量最小化
- 对生物分子体系做 ML/MM 模拟，QM 区域由神经网络势描述
- 通过力场处理长程相互作用以降低内存占用的大体系模拟

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L6: Interface enabling molecular dynamics or minimizations with ANI-style NN-IPs (neural
> L8: Energies and forces are calculated with the deep NNs at each step of the simulation,
> L13: simulations are also possible. Both `sander` and `pmemd` are supported.

## 星数曲线

```mermaid
xychart-beta
    title "roitberg-group/torchani-amber 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [18, 17, 18, 18]
```

2026-12-03 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `38c4524be278` · [字段定义](../../DATASET.md)*
