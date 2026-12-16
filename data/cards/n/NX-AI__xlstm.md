# NX-AI/xlstm

⭐ 2,223 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NX-AI/xlstm) · [官网](https://www.nx-ai.com/) · 组织维护

**xLSTM 循环神经网络架构的官方 PyTorch 实现**

NX-AI 发布的 xLSTM（扩展 LSTM）架构官方代码库，基于指数门控与矩阵记忆机制实现新型循环神经网络。提供 xlstm pip 包（含 xLSTMBlockStack 与 xLSTMLMModel 两个核心模块）、xLSTM Large 7B 语言模型的单文件实现与 HuggingFace 权重、以及配套的 mlstm_kernels 快速内核包与 sLSTM CUDA 内核。附带 demo notebook 与合成任务实验脚本，依赖 PyTorch >=1.8，提供 conda 环境文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 xLSTMBlockStack（可作替代骨干）与 xLSTMLMModel（语言模型）两类实现
- 7B 参数 xLSTM Large 模型，权重发布于 HuggingFace，含单文件架构实现
- 提供 Triton 内核（支持 NVIDIA/AMD GPU）与 sLSTM CUDA 内核（需 Compute Capability >= 8.0）
- 附 Parity 与 Multi-Query Associative Recall 合成实验脚本

## 适用场景

- 在已有项目中用 xLSTMBlockStack 替换 Transformer 骨干
- 加载 xLSTM-7b 权重进行语言建模
- 在非语言任务中集成 xLSTM 模块
- 复现论文中的合成任务实验

## 场景标签

 · 领域:深度学习/模型架构

## 证据(README 行号)

> L17: xLSTM is a new Recurrent Neural Network architecture based on ideas of the original LSTM.
> L109: For non language applications or for integrating in other architectures you can use the `xLSTMBlockStack` and for 

## 星数曲线

```mermaid
xychart-beta
    title "NX-AI/xlstm 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16"]
    y-axis "stars" 2217 --> 2225
    line [2218, 2220, 2218, 2219, 2218, 2219, 2220, 2222, 2224, 2223, 2223]
```

2026-11-17 2,218 → 2026-12-16 2,223（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f32c87f27df1` · [字段定义](../../DATASET.md)*
