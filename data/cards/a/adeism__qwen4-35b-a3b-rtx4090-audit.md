# adeism/qwen4-35b-a3b-rtx4090-audit

⭐ 8 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/adeism/qwen4-35b-a3b-rtx4090-audit) · 个人维护

**单张 RTX 4090 上 Qwen4-35B-A3B 的实测审计与调优配置**

一份对 Qwen4-35B-A3B（混合 SSM + 稀疏注意力 MoE，1M 原生上下文）在单张 24 GB 显卡上的实测报告：对比 llama.cpp b12966 与 Strata q4-lite 两个运行时，记录 KV 缓存几何结构、64K–256K 上下文的可用配置、MTP 草稿头各深度下的解码速度，以及导致吞吐 2-3 倍差距的配置陷阱。所有数字标注测量环境（i9-13900K、DDR5-5200、显示输出走 iGPU），未证实之处明确标记；每格多为单次 368 token 采样，作者提示 5% 以内差异视为噪声。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 与 Strata 同量化档下的 prefill/decode 对比数据
- 64K–256K 上下文的分档工作配置预设表
- MTP 草稿头深度 2/3/4 的接受率与速度实测
- 推理 effort A/B 测试（off/high/xhigh 的正确率与耗时）

## 适用场景

- 在 24 GB 显存上部署 Qwen4-35B-A3B 前查找可用上下文配置
- 排查本地大模型推理吞吐异常偏低的配置原因
- 对比 llama.cpp 与 Strata 在长上下文场景的吞吐表现

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L1: # Qwen4-35B-A3B on one RTX 4090 — measured audit and tuned configs
> L5: against **Strata q4-lite 0.1.74**. Every number here was measured on the

## 星数曲线

```mermaid
xychart-beta
    title "adeism/qwen4-35b-a3b-rtx4090-audit 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 7, 8, 8]
```

2026-12-14 3 → 2027-01-01 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `85ae00150b04` · [字段定义](../../DATASET.md)*
