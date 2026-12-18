# NVIDIA/nsight-perf-sdk-for-ai

⭐ 128 · CMake · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/nsight-perf-sdk-for-ai) · [官网](https://developer.nvidia.com/nsight-perf-sdk) · 组织维护

**面向 AI 工作负载的常驻低开销 GPU/CUDA 性能追踪 SDK**

NVIDIA 提供的 C++ SDK，通过独立 service 进程持续采集 NVIDIA GPU 与 CUDA API 的性能数据：CUDA API 调用、GPU 工作负载、性能计数器、功耗、上下文切换与 NVTX 范围等，供客户端流式或快照消费，生成 .nvtsf 数据模型并导出为 Perfetto 追踪。配置经 YAML 管理。运行前需满足较新的硬件与驱动前提：Blackwell/Rubin 架构 GPU、CUDA Toolkit 13.5+、驱动 620 或兼容包；部分二进制（nvidia-nsight-perf/nvperf-core）为专有文件，随构建下载而非源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 常驻后台追踪，GPU 受限负载下代表性测量开销 <1%
- 采集 CUDA API、GPU 计数器、功耗、上下文切换、NVTX 等多类数据
- Trace Stream 数据可经 Perfetto 导出器导出并在 ui.perfetto.dev 查看
- 提供 C++ 客户端 API、CLI 工具与 CUDA 示例/基准

## 适用场景

- 训练或推理任务运行期间持续采集 GPU 性能数据定位瓶颈
- 不改源码对现有 CUDA 应用做无侵入性能剖析
- Slurm 集群上对多进程工作负载做性能追踪
- 将采集数据导出 Perfetto 进行事后分析

## 场景标签

 · 领域:AI 基础设施/性能观测

## 证据(README 行号)

> L5: The NVIDIA Nsight Perf SDK provides APIs and tools for continuously collecting and consuming performance data from N
> L27: The service uses YAML configuration for resource limits, provider selection, GPU metrics, and sampling rates. Trace

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/nsight-perf-sdk-for-ai 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-18"]
    y-axis "stars" 114 --> 129
    line [115, 116, 117, 118, 122, 123, 125, 126, 128, 128]
```

2026-11-19 115 → 2026-12-18 128（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4dadd71480d2` · [字段定义](../../DATASET.md)*
