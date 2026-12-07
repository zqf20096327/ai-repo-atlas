# breuner/elbencho

⭐ 306 · C++ · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/breuner/elbencho) · 个人维护

**分布式存储基准测试工具：测文件/对象/块设备性能**

统一测试文件系统、对象存储与块设备的延迟、吞吐与 IOPS，支持本地与共享存储的分布式服务模式，可通过 --hosts/--service 进行多客户端扩展测试。构建时可选启用 NVIDIA CUDA 与 AMD HIP 的 GPU 直接 I/O、S3（基于 AWS SDK）、NVMe-oF（SPDK）、RDMA 网络测试与 MPI 支持。结果以 First Done/Last Done 双口径呈现，支持 CSV/JSON 输出及配套图表工具，提供数据完整性校验选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件/对象/块三类存储的统一延迟、吞吐、IOPS 基准
- 分布式服务模式支持多客户端并发测试（N-to-M TCP/RDMA）
- 可选 NVIDIA CUDA/AMD HIP GPU 直接 I/O 测试
- CSV/JSON 结果输出与 elbencho-chart/elbencho-summarize-json 配套工具

## 适用场景

- 对集群共享文件系统做多客户端吞吐与 IOPS 压测
- 为深度学习负载评估 GPU 直接存储读写性能
- 对 S3 对象存储进行基准测试并生成图表
- 通过 Slurm/Kubernetes 分配节点运行分布式基准

## 场景标签

 · 领域:系统工具/存储性能测试

## 证据(README 行号)

> L5: **A distributed storage benchmark for files, objects & blocks with support for GPUs**
> L16: * GPU storage access performance testing through NVIDIA CUDA & AMD HIP
> L96: If GPU data transfer performance is critical for you, e.g. because you are running DeepLearning applications, you w

## 星数曲线

```mermaid
xychart-beta
    title "breuner/elbencho 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07"]
    y-axis "stars" 298 --> 307
    line [299, 300, 301, 302, 303, 304, 305, 306, 306]
```

2026-11-07 299 → 2026-12-07 306（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a1e7bbc3b190` · [字段定义](../../DATASET.md)*
