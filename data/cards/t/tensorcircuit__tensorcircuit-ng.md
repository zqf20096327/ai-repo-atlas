# tensorcircuit/tensorcircuit-ng

⭐ 96 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/tensorcircuit/tensorcircuit-ng) · [官网](https://tensorcircuit-ng.readthedocs.io/en/latest/platform/index.html) · 组织维护 · 中文 README

**AI 原生张量网络量子计算框架，面向量子研究**

基于张量网络引擎的量子软件框架，构建于 Jax/TensorFlow/PyTorch 之上，支持自动微分、JIT 编译、向量化并行、多机多 GPU 分布式模拟与 GPU/QPU 混合部署。覆盖理想、噪声（密度矩阵）、Clifford、qudit、MPS 近似、模拟-数字混合（脉冲）、U(1) 对称与费米子高斯态等电路模拟，并提供量子硬件访问与误差缓解方法。提供 pip 安装、200+ 示例与 40+ 教程，内置 AGENTS.md 规则与 .agents/skills 技能目录，供 Claude Code 等 AI 编码智能体直接在仓库中开展量子研究工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 张量网络引擎模拟，兼容 Jax/PyTorch/TensorFlow 后端
- 支持多 GPU 多主机分布式模拟与 CPU/GPU/QPU 混合部署
- 内置 AGENTS.md 规则与 8 个 agentic skills（arxiv-reproduce、meta-explorer 等）
- 支持理想/噪声/Clifford/qudit/MPS/模拟/对称/费米子多种电路模拟

## 适用场景

- 变分量子算法（VQE/QAOA/QML）的大规模经典模拟
- 通过 AI 编码智能体用自然语言编写量子研究脚本
- 噪声模拟与量子误差缓解流水线实验
- 将论文方法复现为可验证的研究工件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: TensorCircuit-NG is the next-generation open-source high-performance quantum software framework and an AI-native qu
> L49: ### Agentic Quantum Research (Recommended)
> L249:  - Fully **AI-native ecosystem** with built-in agentic skills and standardized development rules for AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "tensorcircuit/tensorcircuit-ng 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-02", "2026-12-03"]
    y-axis "stars" 91 --> 97
    line [93, 92, 94, 95, 96, 96]
```

2026-10-31 93 → 2026-12-03 96（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cf18bc7d72cc` · [字段定义](../../DATASET.md)*
