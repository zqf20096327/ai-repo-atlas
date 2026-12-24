# argonne-lcf/dlio_benchmark

⭐ 114 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/argonne-lcf/dlio_benchmark) · [官网](https://dlio-benchmark.readthedocs.io) · 组织维护

**深度学习应用的 I/O 行为基准测试工具**

DLIO 以可执行程序形式模拟深度学习应用的 I/O 行为，运行分三阶段：生成合成数据、执行基准、后处理生成报告。通过 Benchmark Runner、Data Generator、Format Handler、I/O Profiler 四个模块化组件构成，workload 经 YAML 配置文件与 hydra 命令行覆盖定义，可通过 mpirun 多进程运行。数据加载器支持 PyTorch DataLoader、TensorFlow tf.data、load_mem 与 synthetic；文件格式支持 tfrecord/hdf5/npz/csv/jpg/jpeg；存储后端支持本地文件系统、AWS S3 与 AIStore。样本假设为 2D 图像且数据/标签同文件，为当前限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化设计：数据加载器、数据格式、数据集与配置参数可扩展
- 支持 PyTorch DataLoader、TF tf.data、load_mem、synthetic 四类数据加载路径
- 存储后端支持本地文件系统、AWS S3 与 AIStore
- 基于 hydra 的 YAML workload 配置与命令行覆盖

## 适用场景

- 为 HPC 存储系统评估深度学习训练负载的 I/O 性能
- 对比不同数据格式与加载器配置下的 I/O 行为
- 在集群上以 MPI 多进程复现深度学习 I/O 模式

## 场景标签

 · 领域:系统基准测试/深度学习基础设施

## 证据(README 行号)

> L8: DLIO is an I/O benchmark for Deep Learning. DLIO is aimed at emulating the I/O behavior of various deep learning app
> L161: * Data Loader support: we support reading datasets using TensorFlow tf.data data loader, PyTorch DataLoader, Load 
> L157: * Storage backend support: we support local filesystem, AWS S3, and AIStore as storage backends. Other storage bac

## 星数曲线

```mermaid
xychart-beta
    title "argonne-lcf/dlio_benchmark 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-24"]
    y-axis "stars" 112 --> 115
    line [113, 114, 114]
```

2026-11-25 113 → 2026-12-24 114（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `54280a531abb` · [字段定义](../../DATASET.md)*
