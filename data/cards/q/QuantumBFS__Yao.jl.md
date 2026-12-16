# QuantumBFS/Yao.jl

⭐ 1,050 · Julia · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/QuantumBFS/Yao.jl) · [官网](https://yaoquantum.org) · 组织维护 · 中文 README

**面向量子信息研究者的 Julia 量子算法设计框架**

Yao 是 QuantumBFS 开源组织维护的 Julia 语言量子计算框架，目标是用软件工具支持量子信息研究，覆盖量子算法设计、量子软件 2.0 与量子计算教育三类用途。README 给出 3 行代码实现量子傅里叶变换的示例，通过 Julia REPL 的包模式安装；CUDA 支持由 CuYao.jl 提供，张量网络模拟由 YaoToEinsum.jl 提供。项目声明处于 early-release beta 阶段，可能有不稳定之处；另有 QuAlgorithmZoo 算法集合与在线文档、月度社区会议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 以 Julia 包形式提供量子算法设计与模拟能力
- 量子块（Quantum Blocks）组合式写法，3 行实现 QFT 示例
- CUDA 支持经由 CuYao.jl，张量网络模拟经由 YaoToEinsum.jl
- 提供教程、算法集合（QuAlgorithmZoo）与稳定/开发版在线文档

## 适用场景

- 设计和模拟量子算法与量子线路
- 量子计算课程教学与演示
- 配合 CUDA 加速做量子线路模拟

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: Yao is an open source framework that aims to empower quantum information research with software tools. It is design
> L18: - quantum algorithm design;
> L22: **We are in an early-release beta. Expect some adventures and rough edges.**

## 星数曲线

```mermaid
xychart-beta
    title "QuantumBFS/Yao.jl 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-26", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1048 --> 1052
    line [1049, 1050, 1049, 1050, 1051, 1049, 1049]
```

2026-11-17 1,049 → 2026-12-16 1,049（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `491e4051c9e8` · [字段定义](../../DATASET.md)*
