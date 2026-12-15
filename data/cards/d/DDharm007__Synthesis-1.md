# DDharm007/Synthesis-1

⭐ 5 · Python · 推送 2026-12-09 · [GitHub](https://github.com/DDharm007/Synthesis-1) · 个人维护

**本地神经网络观测台：可视化并追踪真实模型的神经元活动**

本地优先的神经网络观测与研究平台，支持检查 TensorFlow/Keras、PyTorch 与 Hugging Face Transformers 模型。内置预配置模型注册表（MLP、ResNet-18、GPT-2、Qwen2.5-3B 等 7 个模型），通过 forward hooks 做活体神经监测，提供 2D/3D 可视化、神经元级权重与激活追踪、假设验证实验（神经新生、行通信）、剪枝/重连/自愈实验引擎以及推理录制回放。前后端分离，Python 后端 + Node 前端，本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预配置模型注册表 M-001..M-007，覆盖 Keras/PyTorch/Transformers 模型
- 基于 forward hooks 的活体神经监测与 NaN/Inf/dead ReLU 异常检测
- Three.js WebGL 2D/3D 可视化与神经元级权重/激活追踪
- 6 个研究实验引擎：自愈网络、动态生长、剪枝重连、Transformer 分析等

## 适用场景

- 可视化检查自己训练的模型的神经元激活与结构
- 验证关于神经网络自愈/神经新生的研究假设
- 对小型本地 LLM 做逐神经元推理遥测

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A local-first neural-network observatory and experimental research platform for inspecting real TensorFlow/Keras, Py
> L15: - **Live Neural Instrumentation**: Real PyTorch forward hooks and TensorFlow multi-output extractors with numerical
> L19: - **2D/3D Neural Visualization**: Interactive Three.js WebGL and 2D schematic canvas with deterministic IDs (`L-001

## 星数曲线

```mermaid
xychart-beta
    title "DDharm007/Synthesis-1 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-15"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-12 5 → 2026-12-15 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c4b1f6bf335e` · [字段定义](../../DATASET.md)*
