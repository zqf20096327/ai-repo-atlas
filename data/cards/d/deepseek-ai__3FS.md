# deepseek-ai/3FS

⭐ 12,687 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/deepseek-ai/3FS) · 组织维护

**面向 AI 训练与推理负载的高性能分布式文件系统**

3FS 是一个分布式文件系统，利用 SSD 与 RDMA 网络为 AI 训练和推理负载提供共享存储层。采用分解式架构聚合大量存储节点的吞吐，通过 CRAQ 实现强一致性，提供 FUSE、USRBIO 及原生文件系统与 blob 客户端接口，元数据服务基于事务型键值存储（如 FoundationDB）。vnext 分支新增纠删码支持与直连 chunk API 的 KVCache 客户端。构建需 Clang-18/CMake/Rust 工具链，推荐在 Docker 构建环境中进行。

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

- 提供 FUSE 与 USRBIO 接口及原生文件系统、blob 客户端
- CRAQ 链式复制实现强一致性
- 支持高吞吐并行 checkpoint 与跨节点随机访问 dataloader
- KVCache 客户端直连存储服务的 chunk API

## 适用场景

- 为大规模训练集群提供共享存储与并行 checkpoint
- 替代 DRAM 缓存存储 LLM 推理的 KVCache
- 组织数据分析管线的中间输出与数据准备

## 场景标签

 · 领域:AI 基础设施/分布式存储

## 证据(README 行号)

> L9: The Fire-Flyer File System (3FS) is a high-performance distributed file system designed to address the challenges of
> L52: KVCache is a technique used to optimize the LLM inference process. It avoids redundant computations by caching the 

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/3FS 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10299 --> 12704
    line [10499, 10509, 10512, 10519, 10520, 10524, 10529, 10534, 10538, 10539, 10540, 10547, 10551, 10554, 10555, 10557, 10559, 10560, 10563, 10564, 10742, 10883, 10982, 11563, 12072, 12504]
```

2026-11-25 10,499 → 2026-12-24 12,504（+2,005）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `93f3400b1f98` · [字段定义](../../DATASET.md)*
