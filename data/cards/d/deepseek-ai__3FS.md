# deepseek-ai/3FS

⭐ 10,883 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/deepseek-ai/3FS) · 组织维护

**面向 AI 训练/推理工作负载的高性能分布式文件系统**

3FS 是一个分布式文件系统，结合大量 SSD 与 RDMA 网络提供共享存储层，采用分解式架构与 CRAQ 强一致性设计，通过 FoundationDB 支撑的无状态元数据服务提供标准文件接口，并提供 FUSE、USRBIO 及原生客户端。面向数据预处理、跨节点随机访问 dataloader、高吞吐并行 checkpoint、以及替代 DRAM 的推理 KVCache 缓存等场景。vnext 分支新增纠删码支持与直接访问 chunk API 的 KVCache 客户端。构建需 Docker 构建环境或 Clang-18/CMake/Rust 原生工具链，全量构建约需 32GiB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分解式架构聚合数千 SSD 吞吐与数百存储节点带宽
- CRAQ 强一致性与标准文件接口（FUSE/USRBIO/原生客户端）
- KVCache 客户端直接经 chunk API 访问存储服务
- 提供 Docker 构建环境与组件运行时镜像构建脚本

## 适用场景

- 为大规模训练提供高吞吐 checkpoint 存储
- 跨计算节点随机访问训练样本而无需预取/打乱数据集
- 作为 LLM 推理的 KVCache 缓存层替代 DRAM 缓存
- 组织数据分析管道的海量中间输出

## 场景标签

 · 领域:AI 基础设施/存储

## 证据(README 行号)

> L9: The Fire-Flyer File System (3FS) is a high-performance distributed file system designed to address the challenges of
> L17: - Diverse Workloads
> L21:  - **KVCache for Inference**: Provides a cost-effective alternative to DRAM-based caching, offering high throughput

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/3FS 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10461 --> 10767
    line [10486, 10488, 10493, 10495, 10499, 10509, 10512, 10519, 10520, 10524, 10529, 10534, 10538, 10539, 10540, 10547, 10551, 10554, 10555, 10557, 10559, 10560, 10563, 10564, 10742]
```

2026-11-20 10,486 → 2026-12-19 10,742（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `af3aa1fd8b0b` · [字段定义](../../DATASET.md)*
