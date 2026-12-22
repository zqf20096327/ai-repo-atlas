# hpdss-group/CCL-D

⭐ 4 · C++ · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/hpdss-group/CCL-D) · 组织维护 · 中文 README

**面向分布式 GPU 训练的诊断工具：定位慢速/挂起的集合通信**

基于 xCCL 的实验性复现：通过 GPU kernel 向映射宿主内存写进度计数器，每节点 agent 采样缓存、独立 CPU 上的 analyzer 跨 rank 比较进度，区分迟到 rank 与集合通信内部慢速，输出 JSON 判定并给出责任 rank。默认分支插桩 NVIDIA NCCL v2.24.3-1，RCCL 用 rccl 分支。通过 LD_PRELOAD 挂接现有 PyTorch/MPI 训练任务，提供 H1（未进入）/H2（签名不匹配）/H3（进度停滞）判定与 Ring/Tree 定向等待诊断，含 Slurm FSDP 示例。限制：需 Linux、CUDA/C++ 工具链自行编译，无发布安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 rank 进度计数器 + 节点 agent + 独立 analyzer 的三段式架构
- H1/H2/H3 判定延迟进入、签名不匹配与进度停滞
- 通过 LD_PRELOAD 挂接既有 PyTorch/MPI 训练任务，无需改训练代码
- 附带 Slurm FSDP 示例与 Ring/Tree 定向等待诊断开关

## 适用场景

- 训练作业中 AllReduce 卡住时定位是哪个 rank 迟到或变慢
- 多节点 H100 训练集群排查集合通信 hang 问题
- 用 Slurm 跑 FSDP 时收集训练耗时与诊断输出

## 场景标签

 · 领域:AI 基础设施/训练诊断

## 证据(README 行号)

> L6: When a collective slows down or hangs, many GPU ranks can appear to be waiting. CCL-D tracks progress on each rank s
> L12: GPU kernels write progress counters to mapped host memory. A monitor on each rank samples those counters, and one a
> L59: 3. **Launch training with the instrumented library.** Export the agent

## 星数曲线

```mermaid
xychart-beta
    title "hpdss-group/CCL-D 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9db031255313` · [字段定义](../../DATASET.md)*
