# Mr-Skeleton-Max/Ledger

⭐ 166 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Mr-Skeleton-Max/Ledger) · 个人维护 · 中文 README

**长上下文 Transformer 的次线性 KV 缓存注意力机制官方实现库**

论文《Ledger: Sublinear KV-Cache Attention via Token Last Occurrences》的官方实现与实验存档：提供 Triton/CUDA 核函数与 pte 核心库，实现 Token 末次出现读取规则与跨层中继机制，使 KV 缓存随上下文次线性增长；通过 Split-Horizon 评分在不改动缓存键的情况下做免校准长度外推。面向研究人员复现论文实验，发布 10 个 Hugging Face BF16 检查点与 42MB 验证数据，附数据准备与实验复现脚本。要求 CUDA GPU，采用 Apache 2.0 许可。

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

- Token 末次出现访问规则与永久 KV 删除，缓存随 1M→64M token 仅增长 1.89×
- Split-Horizon 评分实现 8k 训练到 512k 的零校准外推
- 发布 10 个经 GPU 验证的 BF16 检查点及 42MB 打包验证数据
- results/ 下存档论文全部原始实验日志（JSON）

## 适用场景

- 复现论文中 RULER 长度外推与 PG19 语言建模实验
- 在自己的长上下文训练中集成次线性 KV 缓存注意力
- 在 GPU 上用打包检查点快速验证论文结果

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: Official implementation, Triton/CUDA kernels, and experimental archive for **Ledger: Sublinear KV-Cache Attention v
> L23: **Ledger** takes a different route — it replaces indefinite retention with a simple, causal, **token-recurrence acc
> L33:  Post-hoc RoPE scaling methods (YaRN, NTK, PI) require knowing the target length $L_{\text{test}}$ in advance, warp

## 星数曲线

```mermaid
xychart-beta
    title "Mr-Skeleton-Max/Ledger 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 30 --> 178
    line [42, 70, 81, 99, 109, 113, 131, 137, 139, 143, 149, 152, 153, 155, 158, 160, 164, 166, 166]
```

2026-12-12 42 → 2027-01-01 166（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0b999f3e1dce` · [字段定义](../../DATASET.md)*
