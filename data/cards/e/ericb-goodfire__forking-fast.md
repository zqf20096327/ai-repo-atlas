# ericb-goodfire/forking-fast

⭐ 10 · 推送 2026-08-19 · [GitHub](https://github.com/ericb-goodfire/forking-fast) · [官网](https://arxiv.org/abs/2608.19611) · 组织维护

**研究者用的高效估计 LLM 答案不确定性的论文代码与数据集**

论文《Forking Fast》的配套代码库：围绕 fork 分叉点 token 处答案分布的突变，提供前缀缓存采样器（forking_paths）以低代价收集重采样结果，CPU 上的平滑重建模型（otrecon）以更小 token 预算恢复完整曲线，并附 100 条 tinyMMLU × 2 个模型的结果数据集与离线交互浏览器。分析栈纯 CPU 即可运行；采集新样本需 A100 级 GPU；数据发布仅含答案类别存储，不含原始补全文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前缀缓存 GPU 采样器：分支枚举、批量重采样、结果抽取
- CPU 重建包：平滑模型、交叉验证调参、快速 PELT 分段（numba 可选）
- 发布 100 tinyMMLU × 2 模型的结果存储，含 SHA-256 清单与加载器
- 完全离线的单文件 HTML 交互浏览器（内嵌 plotly 与数据）

## 适用场景

- 研究语言/推理模型生成过程中答案分布何时突变
- 以缩减采样预算重建完整的不确定性曲线
- 离线浏览与核查已发布的分叉点数据集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Models*: a prefix-cached sampler that makes collection cheap
> L39: |`forking_paths/`|GPU sampling package: prefix-cached base-path decode, branch enumeration, batched resampling, out
> L58: Collecting *new* samples needs a GPU stack (the released dataset was

## 星数曲线

```mermaid
xychart-beta
    title "ericb-goodfire/forking-fast 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `de7b1efaf6e0` · [字段定义](../../DATASET.md)*
