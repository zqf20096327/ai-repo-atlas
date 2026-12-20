# LakyFx/deepseek-v41-flash-exl3-tp3-tp4-spark

⭐ 23 · Python · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/LakyFx/deepseek-v41-flash-exl3-tp3-tp4-spark) · 个人维护

**在 3-4 台 DGX Spark 上运行 DeepSeek 1017 EXL3 量化的部署配方与基准**

提供 DeepSeek 1017 在 DGX Spark 集群上的 TensorFold 部署配方，分 TP3（3 机）与 TP4（4 机）两条独立路线，使用 EXL3 ~3.51 bpw 混合量化路由专家。内含 Smart CUDA Graph / KV Cache / 自适应推测三个控制器、图像感知前缀缓存与带校验修复的 JSON 兼容层，附各版本精确构建源码、可复现基准数据与机器可读测量导出，上下文达 401,408 token。需自备 DGX Spark 硬件并按配方从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TP4 4.0.x 配方：4,277 tok/s 冷 prefill、C16 下 331.7/287.5 tok/s 代码/散文解码总和
- 三个智能控制器：Smart CUDA Graph、KV Cache 与自适应推测控制
- TP3 1.2.8：32K–128K 冷 prefill 较 1.2.7 提升 51–58%
- 136/136 冻结 agent/工具工作流任务通过，附机器可读测量与离线审计

## 适用场景

- 在自有 DGX Spark 集群上按精确配方部署 DeepSeek EXL3 推理
- 参考公开基准数据评估 Spark 集群推理吞吐
- 查阅推理内核与控制器实现源码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L77: **Current production recipe: 4.0.4.** DeepSeek 1017, four DGX Sparks,
> L163: **Choose TP3 or TP4 - the same TensorFold foundations, smart adaptive

## 星数曲线

```mermaid
xychart-beta
    title "LakyFx/deepseek-v41-flash-exl3-tp3-tp4-spark 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 23, 23]
```

2026-11-21 20 → 2026-12-20 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `52b1f6d026b6` · [字段定义](../../DATASET.md)*
