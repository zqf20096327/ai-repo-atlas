# RAZZULLIX/fast_topk_batched

⭐ 18 · C · MIT · 推送 2026-12-27 · [GitHub](https://github.com/RAZZULLIX/fast_topk_batched) · 组织维护

**面向 CPU 推理 LLM 采样的批量 Top-K 选择库**

以 C 语言实现并通过 ctypes 从 Python 调用的批量 Top-K 选择库，针对 CPU 推理的 LLM 采样负载优化。采用自适应采样加最小堆追踪、AVX2 SIMD 8 路并行比较、缓存友好的分块扫描，并对已排序/常量输入提供快速路径。README 附带延迟与吞吐基准表（Batch=1/64，词表 128K，对比 PyTorch CPU/CUDA）。安装方式为从源码用 gcc 编译共享库，Windows 与 Linux/macOS 各给出编译命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AVX2 SIMD 8 路并行比较与自适应采样+最小堆实现
- 提供排序/常量输入的快速路径与缓存优化分块扫描
- Python ctypes 调用方式，单文件 C 实现
- README 附含延迟与吞吐基准数据表

## 适用场景

- LLM 推理采样阶段在 CPU 上做 Top-K 候选筛选
- 小批量场景下在无 GPU 环境执行 top-k 运算
- 将 top-k 计算集成进自建的推理管线

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: High-performance batched Top-K selection for CPU inference. Optimized for LLM sampling workloads.
> L48: - AVX2 SIMD for 8-wide parallel comparisons

## 星数曲线

```mermaid
xychart-beta
    title "RAZZULLIX/fast_topk_batched 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-02 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ed07861ecd53` · [字段定义](../../DATASET.md)*
