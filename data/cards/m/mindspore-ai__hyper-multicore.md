# mindspore-ai/hyper-multicore

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mindspore-ai/hyper-multicore) · 组织维护 · 中文 README

**昇腾 NPU 上的 MegaKernel 编程框架，加速 MoE 训练**

面向 Ascend NPU 的 MegaKernel 编程框架，将计算与通信合并到单次 kernel 启动中，使不同核心可并发处理不同数据块。提供 PyTorch 组件（MegaGate、MegaMoE、MegaMHC）覆盖专家路由、专家计算与残差流混合，核心机制包括算子的计算与调度分离、融合后的逐位一致（bitwise）校验、可替换激活算子等组件，以及通过复制繁忙专家实现负载均衡的 HotReplica。从 PyPI 安装，需 Linux、Ascend NPU、CANN 与 torch-npu 环境；文档多为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次 kernel 启动内合并计算与通信，跨核心调度与同步
- 提供 MegaGate/MegaMoE/MegaMHC 等 PyTorch 组件，替换 native_experts 即可接入
- BF16 MegaMoE 与 NativeExperts 逐位一致（八卡 BF16 测试）
- HotReplica 通过在空闲 NPU 上复制繁忙专家动态均衡负载

## 适用场景

- 在昇腾 SuperPoD 上做 MoE 大模型低精度训练加速
- 用 PyTorch 组件替换现有 MoE 层的专家计算部分
- 开发新的 MegaKernel 时复用算子并自动处理跨核调度
- 排查多核执行问题（时间线与张量值诊断）

## 场景标签

`模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: HyperMultiCore is a MegaKernel programming framework for Ascend NPUs. It combines computation and communication
> L17: while other tokens are still in transit. HyperMultiCore provides PyTorch components for
> L25: - ⚡ **Faster MegaKernel development.** Build a new MegaKernel by composing compute and communication tasks,

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-multicore 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-23"]
    y-axis "stars" 66 --> 71
    line [67, 68, 67, 68, 69, 70, 70]
```

2026-11-24 67 → 2026-12-23 70（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1b15df70443d` · [字段定义](../../DATASET.md)*
