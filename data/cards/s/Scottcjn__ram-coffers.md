# Scottcjn/ram-coffers

⭐ 164 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Scottcjn/ram-coffers) · [官网](https://rustchain.org) · 个人维护

**面向自托管企业旧硬件的 NUMA 权重分库 LLM 推理架构**

RAM Coffers 提供一种 NUMA 感知的条件内存架构：将模型权重按领域分区到多个内存库（coffer），查询经嵌入与余弦相似度路由到对应内存库，配合剪枝与 PowerPC 缓存预取来降低全量权重访问。运行于 IBM POWER8 等多 NUMA Linux 主机，CPU-only 推理，不依赖云 API，与 RustChain Proof of Physical AI 生态绑定（同机可参与硬件证明）。作者自报 147 t/s（8.8x 原版 llama.cpp），但 README 明确说明无原始基准日志入库、无第三方独立复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- NUMA 分布式权重分库 + 余弦相似度共振路由
- 非双射剪枝与 DCBT 缓存预取（预取未计入实测加速）
- 提供 x86_64/ARM64/Apple Silicon 回退行为文档
- 基准数据自报、注明未独立复现与多处信息缺口

## 适用场景

- 在多 NUMA 的旧款企业服务器上自托管 LLM 推理
- 复现或核验 POWER8 上的推理基准数据
- 在无云 API 依赖的本地环境中运行小模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: RAM Coffers is LLM infrastructure for inference cost reduction: a NUMA-aware conditional memory architecture that ro
> L59: This work introduces **RAM Coffers**, a NUMA-aware conditional memory architecture for efficient Large Language Mod
> L63: 1. **NUMA-Distributed Weight Banking**: Model weights partitioned across NUMA nodes by domain (e.g., core knowledge

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/ram-coffers 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-25", "2027-01-01"]
    y-axis "stars" 162 --> 167
    line [166, 165, 166, 165, 164, 163, 164, 164]
```

2026-12-03 166 → 2027-01-01 164（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1f8058df93ef` · [字段定义](../../DATASET.md)*
