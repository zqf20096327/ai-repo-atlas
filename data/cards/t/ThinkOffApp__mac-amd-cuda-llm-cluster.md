# ThinkOffApp/mac-amd-cuda-llm-cluster

⭐ 10 · C · 推送 2026-12-03 · [GitHub](https://github.com/ThinkOffApp/mac-amd-cuda-llm-cluster) · 组织维护

**跨 Mac/AMD/NVIDIA 硬件跑同一 LLM 的分布式推理基准报告**

该仓库记录在一条 Thunderbolt/以太网链路上，用 llama.cpp RPC 将 GLM-5.3-Flash 321B MoE 等模型切分到 Apple M5 Max（Metal）、AMD Strix Halo（ROCm）与 NVIDIA GB10（CUDA）上运行的基准数据：以 pp512/tg128 两项 tok/s 指标对比单机与拆分各量化档位的表现，同时公布拆分不占优的情形。内容为基准表、传输测量与文档，并跟踪 MCDMA、pd-bridge 等独立 RDMA 上游项目；张量并行跨 Metal/ROCm/CUDA 的工作尚在开发中，尚无跨主机 GPU 速度结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- M5 Max + Strix Halo 经单根 Thunderbolt 线以 llama.cpp RPC 运行 321B MoE 模型的 pp/tg 基准表（5 种量化）
- 逐 run 记录传输方式（TCP/RDMA）的 TRANSPORT.md 证据标签体系
- 公布负结果：模型能放进单机时单机更快等情形一并发布
- 机群监控仪表盘显示每台机器正在服务的模型、内存与温度

## 适用场景

- 评估把大模型拆分到多台异构机器是否比单机更快
- 为 Mac + AMD mini PC + DGX Spark 组网方案查找实测数据
- 对比不同量化档位在拆分/单机下的吞吐差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: Run a 321B model across a Mac and an AMD Strix Halo mini PC over one Thunderbolt
> L30: benchmark that reports only its wins is not a benchmark.
> L51: The tables are the evidence and live in `docs/`, kept for anyone

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/mac-amd-cuda-llm-cluster 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `62a438fa21df` · [字段定义](../../DATASET.md)*
