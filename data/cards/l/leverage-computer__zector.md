# leverage-computer/zector

⭐ 22 · Zig · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/leverage-computer/zector) · 组织维护

**给需要向量检索的开发者提供零依赖的 Zig 嵌入式向量搜索引擎**

用 Zig 编写的嵌入式向量搜索引擎，无第三方依赖，核心为内联 4-bit PQ4 FastScan 量化图索引，配合 FWHT 旋转、自适应提前终止与两阶段重排，支持 AVX-512/AVX2/NEON 指令路径。提供 f32/f16/sq8 三种存储模式与单文件 .zector 格式的 mmap 零拷贝持久化，附带 Python 绑定。README 给出基于 ANN Benchmarks 数据集（nytimes-256、glove-100）的第三方引擎对比基准与复现脚本。路线图中 SIFT-128 支持与过滤搜索尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内联 4-bit PQ4 FastScan 量化图索引，支持 AVX-512BW/AVX2/NEON 指令路径
- f32/f16/sq8 三种存储模式，sq8 内存占用最低
- 单文件 .zector 格式的 mmap 零拷贝 save/load
- 提供 Python 绑定与可复现的 ANN Benchmarks 基准套件

## 适用场景

- 在应用内嵌入向量搜索而无需部署独立向量数据库服务
- 对 ANN 引擎吞吐与召回做自建机器上的基准复现
- 用 Python 绑定在数据处理流程中直接构建和查询向量索引

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3:  Embedded vector search in Zig with zero third-party dependencies.
> L9:  Python bindings

## 星数曲线

```mermaid
xychart-beta
    title "leverage-computer/zector 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 23
    line [12, 22]
```

2026-12-25 12 → 2026-12-26 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f9b0bb535d68` · [字段定义](../../DATASET.md)*
