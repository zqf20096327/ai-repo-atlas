# christopherkarani/MetalANNS

⭐ 18 · Swift · MIT · 推送 2026-11-04 · [GitHub](https://github.com/christopherkarani/MetalANNS) · 个人维护

**Apple Silicon 上的 Swift 向量检索库，支持精确/近似搜索**

面向 Apple Silicon 的 Swift 向量检索库，搜索在设备端运行，通过 Metal GPU 与 NEON 实现融合精确扫描，同时构建 CAGRA 风格固定度数图用于构建、编辑与大规模回退。默认精确搜索（recall@10=1.000），可选 .fast（IVF-flat）模式换取更低延迟。提供元数据过滤 DSL（基于 SQLite/GRDB）、多种持久化方式（全量加载/mmap/磁盘只读）、类型状态 API 与并发安全突变。通过 Swift Package Manager 安装，支持 macOS 14+/iOS 17+/visionOS 1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认精确搜索，可选 .fast IVF-flat 近似模式
- 基于 Metal GPU 与 CPU NEON 的融合扫描，CAGRA 风格图用于构建与回退
- SQLite（GRDB）之上的元数据过滤 DSL
- 类型状态 VectorIndex 与并发安全的增删查

## 适用场景

- 在 Apple 设备端为 RAG 应用提供向量检索
- iOS/macOS 应用内的本地嵌入搜索与元数据过滤
- 对召回率有硬性要求的设备端精确近邻搜索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: **MetalANNS** is a Swift vector search library for Apple Silicon. Search runs on-device. Default search is **exact*
> L20: - **Filters.** Metadata DSL on top of SQLite (GRDB).
> L78:     .package(url: "https://github.com/christopherkarani/MetalANNS.git", from: "0.4.0")

## 星数曲线

```mermaid
xychart-beta
    title "christopherkarani/MetalANNS 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5e9a9ee8cc31` · [字段定义](../../DATASET.md)*
