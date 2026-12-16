# zkonduit/ezkl

⭐ 1,240 · Rust · 推送 2026-12-07 · [GitHub](https://github.com/zkonduit/ezkl) · [官网](https://docs.ezkl.xyz/) · 组织维护

**面向开发者的深度学习模型 zk-SNARK 推理与证明库**

ezkl 是一个库和命令行工具，将 PyTorch/TensorFlow 等导出的 .onnx 计算图转换为 ZK-SNARK 电路，用于生成可验证的推理证明，例如证明在私有数据上运行了公开神经网络并得到某输出。后端采用 Halo2 证明系统，证明可在链上（EVM）、浏览器或设备上以较少计算资源验证。提供 Python 绑定、CLI 与源码构建三种方式；注意 BN254 弃用导致本仓库公开版本被弃用，不应用于安全关键场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 .onnx 模型转换为 ZK-SNARK 电路并生成推理证明
- 证明可在链上（EVM）、浏览器或设备上验证
- 提供 Python 绑定（pip install ezkl / ezkl-gpu）与 CLI
- NVIDIA GPU 可通过 Icicle 特性加速证明生成

## 适用场景

- 在链上智能合约中验证机器学习推理结果
- 在不泄露输入数据的前提下证明模型推理输出
- 构建需要可验证 AI 输出的去中心化应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: `ezkl` is a library and command-line tool for doing inference for deep learning models and other computational grap
> L13: 1. Define a computational graph, for instance a neural network (but really any arbitrary set of operations), as you
> L31: The generated proofs can then be verified with much less computational resources, including on-chain (with the Ethe

## 星数曲线

```mermaid
xychart-beta
    title "zkonduit/ezkl 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-26", "2026-12-12", "2026-12-16"]
    y-axis "stars" 1236 --> 1241
    line [1237, 1238, 1239, 1240, 1240]
```

2026-11-17 1,237 → 2026-12-16 1,240（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `28f607ec1777` · [字段定义](../../DATASET.md)*
