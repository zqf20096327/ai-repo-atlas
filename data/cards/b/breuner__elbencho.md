# breuner/elbencho

⭐ 305 · C++ · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/breuner/elbencho) · 个人维护

**面向文件/对象/块存储的分布式基准测试工具，支持 GPU**

用 C++ 从零编写的统一存储基准测试工具，覆盖文件系统、S3 对象存储与块设备的延迟、吞吐与 IOPS 测量。通过分布式 service 模式测试本地与共享存储，支持 TCP/RDMA 的 N-to-M 网络测试、数据完整性校验、实时统计与 CSV/JSON 结果输出。GPU 直读直写依赖系统安装 CUDA (cuFile) 或 HIP (hipFile) 开发文件；S3 支持默认关闭以缩短构建时间。提供 Linux/Windows 预编译包与 Docker Hub 镜像，也可从源码构建 RPM/DEB 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件、对象、块三类存储的统一延迟/吞吐/IOPS 基准
- 分布式 service 模式测试共享存储，支持 Slurm 与 Kubernetes 示例
- Nvidia CUDA/GDS 或 AMD HIP/hipFile 的 GPU 直接 I/O 测试（--gpuids/--gpudirect）
- 内置 N-to-M 网络基准模式，支持 tcp/ibverbs/rdmacm/libfabric 引擎

## 适用场景

- 为深度学习训练集群测试 GPU 直通存储的读写性能
- 多客户端并行压测共享文件系统与 S3 对象存储
- 对比 NVMe 本地盘与网络存储的吞吐和 IOPS
- 通过 MPI 作业在 HPC 集群中跑基准并生成结果图表

## 场景标签

 · 领域:系统基础设施/存储性能测试

## 证据(README 行号)

> L16: * GPU storage access performance testing through Nvidia CUDA / GPUDirect Storage (GDS) or AMD HIP / hipFile
> L96: If GPU data transfer performance is critical for you, e.g. because you are running DeepLearning applications, you w
> L7: elbencho was inspired by traditional storage benchmark tools like fio, mdtest and ior, but was written from scratch 

## 星数曲线

```mermaid
xychart-beta
    title "breuner/elbencho 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-01"]
    y-axis "stars" 298 --> 306
    line [299, 300, 299, 300, 301, 302, 303, 304, 305, 305]
```

2026-10-29 299 → 2026-12-01 305（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `22b4f94a7055` · [字段定义](../../DATASET.md)*
