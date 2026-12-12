# Scottcjn/ram-coffers

⭐ 164 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Scottcjn/ram-coffers) · [官网](https://rustchain.org) · 个人维护

**在旧 POWER8 服务器上做 NUMA 权重分库的本地 LLM 推理优化**

一个面向 LLM 推理的成本优化项目：将模型权重按领域分片存放在 NUMA 内存库中，通过嵌入余弦相似度路由选择库，配合路径剪枝与缓存预取，在 CPU-only 的 IBM POWER8 上运行推理。README 自报 147 t/s（8.8x 原版 llama.cpp），并明确注明结果为作者单机自报、无原始日志、未获第三方独立复现。以 C 头文件形式提供构建说明，同一机器还参与 RustChain 硬件证明生态赚取代币。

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

- NUMA 分布式权重分库 + 嵌入相似度路由选择内存库
- 自报 POWER8 上 pp128 147.54 t/s（8.8x 原版 llama.cpp，未独立复现）
- CPU-only 推理，无云 API 依赖，支持 x86_64/ARM64/Apple Silicon 回退路径
- 提供 BENCHMARK.md 复现命令与单机拓扑自采集指引

## 适用场景

- 在翻新 POWER8 等多 NUMA 企业服务器上本地运行 LLM 推理
- 复现或验证其 POWER8 基准数字并自行采集拓扑数据
- 在无 GPU、无云 API 条件下做边缘推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: RAM Coffers is LLM infrastructure for inference cost reduction: a NUMA-aware conditional memory architecture that ro
> L16: Source of everything below: BENCHMARK.md, `benchmarks/BENCHMARK_REPORT.md` and `QUICK_START.md`. These are the auth
> L22: |Build flags|`cmake .. -DCMAKE_BUILD_TYPE=Release -DGGML_OPENMP=ON -DCMAKE_C_FLAGS="-mcpu=power8 -mvsx -maltivec -O

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/ram-coffers 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 163 --> 175
    line [174, 172, 170, 169, 168, 167, 166, 165, 166, 165, 164, 164]
```

2026-11-13 174 → 2026-12-12 164（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `57a245f87eda` · [字段定义](../../DATASET.md)*
