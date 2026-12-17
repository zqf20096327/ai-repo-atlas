# Mr-Skeleton-Max/Ledger

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Mr-Skeleton-Max/Ledger) · 个人维护 · 中文 README

**亚线性 KV 缓存稀疏注意力方法的官方实现库**

论文《Ledger: Sublinear KV-Cache Attention via Token Last Occurrences》的官方实现，含 Triton/CUDA 核心库与实验归档。机制上按 token 最后出现规则永久删除旧 KV 条目，配合跨层中继与 Split-Horizon 评分实现无需校准的长度外推。面向研究人员复现论文结果：提供 9 个经 GPU 验证的 Hugging Face 检查点与 42 MB 打包验证数据，可无需下载完整训练语料直接验证指标；附数据准备与实验脚本。要求 Python>=3.10、PyTorch>=2.4、Triton>=3.0 与 CUDA GPU（推荐 Ampere/Ada/Hopper）。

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

- Last-Occurrence 访问规则使 KV 缓存随上下文亚线性增长
- 单个融合 Triton kernel 实现 Split-Horizon 评分（零校准外推）
- 发布 9 个 GPU 验证的 BF16 检查点与 42 MB 打包验证数据
- results/ 归档论文全部原始实验日志

## 适用场景

- 复现论文中的 RULER 外推与 PG19 语言建模实验
- 在 GPU 上用预训练检查点快速验证长上下文指标
- 研究亚线性 KV 缓存注意力机制的实现细节

## 场景标签

 · 领域:机器学习/大模型长上下文

## 证据(README 行号)

> L11: Official implementation, Triton/CUDA kernels, and experimental archive for **Ledger: Sublinear KV-Cache Attention v
> L19: ## How Ledger Works
> L61: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Mr-Skeleton-Max/Ledger 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 35 --> 120
    line [42, 70, 81, 99, 109, 113]
```

2026-12-12 42 → 2026-12-17 113（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5bbae842ec87` · [字段定义](../../DATASET.md)*
