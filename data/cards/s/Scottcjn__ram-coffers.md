# Scottcjn/ram-coffers

⭐ 164 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Scottcjn/ram-coffers) · [官网](https://rustchain.org) · 个人维护

**自托管 LLM 推理的 NUMA 内存路由架构，面向企业旧硬件**

RAM Coffers 是面向 LLM 推理的 NUMA 分布式条件内存架构：把模型权重按领域分片存放在多个 NUMA 内存 bank（coffer）中，查询嵌入经余弦相似度匹配后激活对应 coffer，配合路径剪枝减少全量权重访问，目标是让翻新企业硬件（IBM POWER8、Apple Silicon 级设备）在无云 API 依赖下本地服务模型。README 报告在 POWER8 上 pp128 147.54 t/s，为原版 llama.cpp 的 8.81 倍，并注明该结果为作者自报、未经第三方独立复现，机器离线时部分拓扑数据来自历史记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NUMA 节点按领域分片的权重 bank 与余弦相似度路由
- 在 IBM POWER8 S824 上报告 pp128 147.54 t/s（8.81x 原版 llama.cpp）
- 复现脚本（benchmark_harness.sh）与 FALLBACK_BEHAVIOR.md 覆盖 x86_64/ARM64/Apple Silicon
- 关联 RustChain Proof of Physical AI 生态，同一机器可运行推理并参与硬件证明

## 适用场景

- 在没有 GPU 的多 NUMA 服务器上自托管运行 LLM
- 评估翻新企业硬件跑推理的可行吞吐
- 复现或核查 NUMA 分片权重路由的基准结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: RAM Coffers is LLM infrastructure for inference cost reduction: a NUMA-aware conditional memory architecture that ro
> L59: This work introduces **RAM Coffers**, a NUMA-aware conditional memory architecture for efficient Large Language Mod
> L170: RAM Coffers is a hardware-local memory routing system for LLM inference: it places model knowledge into NUMA or ca

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/ram-coffers 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-18"]
    y-axis "stars" 163 --> 173
    line [172, 170, 169, 168, 167, 166, 165, 166, 165, 164, 164]
```

2026-11-19 172 → 2026-12-18 164（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c840589355ac` · [字段定义](../../DATASET.md)*
