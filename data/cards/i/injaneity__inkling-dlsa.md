# injaneity/inkling-dlsa

⭐ 8 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/injaneity/inkling-dlsa) · 个人维护

**为 Inkling-2-Mini 提供免微调的亚二次稀疏注意力补丁与蒸馏路由器**

以 4.21 MB（2.11M 参数）自监督蒸馏的索引路由器，将 thinkingmachines/Inkling-2-Mini 的 8 个全局注意力通道替换为 BF16 Triton 内核（精确局部注意力 + 稀疏远场注意力），基座权重全部冻结。提供两种用法：直接加载预训练路由器做推理补丁，或在 1x H200 上约 3.1 分钟从 36 篇 FineWeb-Edu 文档蒸馏自己的路由器。要求 Linux、支持 Triton 的 NVIDIA GPU、Python 3.10+、PyTorch 2.6+，基座模型约需 53 GB BF16 显存；KV 缓存显存仍为 O(T)。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4.21 MB 蒸馏路由器免微调替换 8 个全局注意力通道
- 局部+远场稀疏 BF16 Triton 内核，FP32 online-softmax 合并
- 支持在 Modal 上运行完整蒸馏与评测流水线（modal run 脚本）
- 提供 patch/unpatch 接口，可恢复原始稠密注意力

## 适用场景

- 在长上下文（最长 1M token）下加速 Inkling-2-Mini 推理
- 复现 BABILong/LongBench-v2/RULER 基准评测
- 为其他研究蒸馏自己的稀疏注意力路由器

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: `inkling-dlsa` replaces Inkling-2-Mini's 8 logical global attention passes with BF16 Triton kernels (exact local att
> L19: **Requirements:** Linux, NVIDIA GPU with Triton support (Ampere/Hopper/Blackwell), Python 3.10+, PyTorch 2.6+, and 

## 星数曲线

```mermaid
xychart-beta
    title "injaneity/inkling-dlsa 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 9
    line [3, 6, 8, 8]
```

2026-12-07 3 → 2026-12-12 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `30fb89cbe4b4` · [字段定义](../../DATASET.md)*
