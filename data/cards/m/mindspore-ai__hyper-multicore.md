# mindspore-ai/hyper-multicore

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mindspore-ai/hyper-multicore) · 组织维护 · 中文 README

**面向昇腾 NPU 开发者的 MoE MegaKernel 编程框架**

面向华为昇腾 NPU 的 MegaKernel 编程框架，将计算与通信合并到单次 kernel launch 中，使不同核心可并行处理不同数据块，覆盖 MoE 路由（MegaGate）、专家计算（MegaMoE）与残差/RMSNorm 混合（MegaMHC）三类算子。提供 PyTorch API、位级一致性验证、可替换激活组件与 HotReplica 负载均衡，可通过 pip 安装或从源码构建，需搭配 CANN、torch-npu 等环境。面向在昇腾硬件上训练大模型（如 MoE、多模态长序列）的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MegaGate/MegaMoE/MegaMHC 三个 MegaKernel，提供对应 PyTorch API
- 计算与通信融合于单次 kernel launch，跨核心调度与同步由框架处理
- 融合后保持位级一致（BF16 测试对照 NativeExperts 逐位校验）
- HotReplica 通过复制繁忙专家实现动态负载均衡

## 适用场景

- 在昇腾 NPU 上训练 MoE 模型时替换 native_experts 提升吞吐
- 开发新的融合算子 kernel，组合计算与通信任务
- 多模态长序列（1M token）训练场景下接入 MegaGate/MegaMHC

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L14: HyperMultiCore is a MegaKernel programming framework for Ascend NPUs. It combines computation and communication
> L20: ## 🧩 Supported MegaKernels
> L56: ## 🛠️ Installation

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-multicore 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 66 --> 73
    line [67, 68, 69, 70, 71, 72, 72]
```

2026-12-02 67 → 2027-01-01 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7091135f5d69` · [字段定义](../../DATASET.md)*
