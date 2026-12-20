# cool-japan/quantrs

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/cool-japan/quantrs) · 组织维护

**Rust 量子计算框架：量子电路模拟、算法开发与硬件连接工具包**

由多个 crate 组成 workspace 的量子计算框架，覆盖电路构建、态矢量/张量网络模拟、量子退火、远程硬件连接与量子机器学习（QNN、GAN）。支持门模型与退火两种范式，内置 QAOA、Grover、QFT、QPE、VQE 等算法与噪声模型、纠错码。100% 纯 Rust，无 C/C++ 依赖；通过 feature 开启 WGPU GPU 加速、IBM Quantum 与 D-Wave 连接；另经 PyO3 提供 Python 绑定（abi3-py39，最低 Python 3.9）。各 crate 标注为 Alpha 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 100% 纯 Rust，无需 C/C++/Fortran 外部依赖即可构建
- 多后端模拟：态矢量、张量网络（O(n²) 稳定子模拟）、可选 WGPU GPU 加速
- 通过 ibm/dwave feature 连接 IBM Quantum 真实硬件与 D-Wave 退火服务
- 内置噪声模型、纠错码与 QAOA/Grover/QFT/VQE 等算法实现

## 适用场景

- 在本地模拟量子电路并测试量子算法
- 提交电路到 IBM Quantum 真实设备执行
- 运行量子退火求解 MaxCut、TSP 等组合优化问题
- 从 Python 侧调用 Rust 量子模拟能力

## 场景标签

 · 领域:量子计算/科学计算

## 证据(README 行号)

> L18: QuantRS2 (`/kwɒntərz tu:/`) is a comprehensive Rust-based quantum computing framework that provides a modular, high
> L65: - **quantrs2-sim**: Quantum simulators (state-vector and tensor-network)
> L68: - **quantrs2-ml**: Quantum machine learning including QNNs, GANs, and specialized HEP classifiers

## 星数曲线

```mermaid
xychart-beta
    title "cool-japan/quantrs 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-19", "2026-12-20"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-21 19 → 2026-12-20 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4188efa1924d` · [字段定义](../../DATASET.md)*
