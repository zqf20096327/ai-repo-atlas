# intel/iaprof

⭐ 262 · C++ · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/intel/iaprof) · 组织维护

**为开发者生成 Intel GPU 上 AI 工作负载火焰图的性能分析工具**

iaprof 基于 Intel Xe 系 GPU 的硬件采样收集性能剖析数据，将 EU 停顿、CPU 栈与 GPU kernel 信息关联，把 CPU 代码链接到 GPU 性能指标，输出 AI 火焰图与亚秒偏移热力图。输出为制表符分隔文本流，可由 ProVis、flamegraph.pl 等外部工具可视化。运行需 Linux 6.15+、xe 驱动、带 USDT 探针的补丁版 NEO 运行时，被分析应用须启用帧指针；当前版本面向单一活跃工作负载，不用于多租户持续剖析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于硬件采样生成 AI 火焰图与亚秒偏移热力图
- 关联 EU 停顿、CPU 栈与 GPU kernel 信息
- 输出制表符分隔文本流，兼容 flamegraph.pl 等外部工具
- 支持 Arc B 系列、Core Ultra (Lunar Lake) 等 Xe 系硬件

## 适用场景

- 定位 PyTorch 等 AI 工作负载中 CPU 代码与 GPU 性能指标的关联
- 对 OpenCL/SYCL 工作负载做火焰图可视化分析
- 排查 EU 停顿与 GPU kernel 性能问题

## 场景标签

 · 领域:开发者工具/性能分析

## 证据(README 行号)

> L9: This tool collects profiles of Intel GPU performance based on hardware sampling and
> L13: CPU stacks, and GPU kernel information to link CPU code to GPU performance metrics.
> L151: PyTorch workloads typically use a mix of SYCL, oneDNN, and oneMKL kernels. Frame

## 星数曲线

```mermaid
xychart-beta
    title "intel/iaprof 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 261 --> 265
    line [262, 263, 264, 263, 262, 262]
```

2026-11-27 262 → 2026-12-26 262（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e270962559fd` · [字段定义](../../DATASET.md)*
