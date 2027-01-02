# thc1006/qwen3.6-speculative-decoding-rtx3090

⭐ 34 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/thc1006/qwen3.6-speculative-decoding-rtx3090) · 个人维护

**RTX 3090 上 Qwen3.6 投机解码的 llama.cpp 实测数据集**

一份基准测量研究仓库：在单张 24 GB RTX 3090 上，用 llama.cpp 固定 commit 3737e4137 测量投机解码（DFlash、MTP、n-gram、外部草稿模型）对 Qwen3.6-35B-A3B UD-Q4_K_XL 解码速度的影响。仓库保存请求记录、分析代码与修正声明清单，发布的图表由校验器从提交数据重新推导（漂移即失败），另附覆盖度探测与 ERRATA.md 自我勘误列表。报告覆盖 GPU 内存布局、草稿深度、并发请求、thinking 开关与 CPU 核心位置等变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提交的原始请求记录与分析代码，图表由校验器从数据重新推导
- ERRATA.md 记录本研究的自我勘误（A13/A14/A16/A17/A20 等）
- 覆盖单请求、并发、草稿深度、thinking 开关与 CPU 核心位置多组实验
- 报告 GPU 内存布局对速度与输出文本的影响（--fit 权重下移机制）

## 适用场景

- 在 RTX 3090 上为 Qwen3.6-35B-A3B 选择投机解码策略时参考实测数据
- 复现或核验投机解码基准结果的数值
- 研究 llama.cpp --fit 权重下移对 MoE 推理的影响

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Measurements of how much speculative decoding changes the decode speed of
> L7: repository holds the request records, the analysis code and a list of the claims
> L14: ## Results

## 星数曲线

```mermaid
xychart-beta
    title "thc1006/qwen3.6-speculative-decoding-rtx3090 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-03 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0d78b9f1a0c3` · [字段定义](../../DATASET.md)*
