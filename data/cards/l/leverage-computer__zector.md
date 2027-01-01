# leverage-computer/zector

⭐ 29 · Zig · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/leverage-computer/zector) · 组织维护

**零第三方依赖的 Zig 嵌入式向量检索库**

用 Zig 实现的嵌入式向量搜索引擎，无第三方依赖，提供 FastScan 检索与 Python 绑定。检索路径为 4-bit PQ4 量化图加自适应提前终止与两阶段重排，支持 AVX-512/AVX2/NEON。支持 f32/f16/sq8 存储模式、过滤检索（标签、数值范围、复合谓词）与增量更新/删除，单文件 .zector 格式的 mmap 零拷贝保存/加载。通过 zig build 构建运行与测试。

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

- 4-bit PQ4 FastScan 量化图检索，AVX-512/AVX2/NEON 指令路径
- 过滤检索（元数据标签、数值范围、复合谓词）与增量更新/删除
- f32/f16/sq8 三种存储模式，单文件 mmap 零拷贝 save/load
- Python 绑定，通过 zig build 生成 libzector

## 适用场景

- 在应用内嵌入向量相似度检索，不引入外部依赖
- 对带元数据标签或数值范围的向量做过滤检索
- 复现或对比 ann-benchmarks 数据集上的检索吞吐

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3:  Embedded vector search in Zig with zero third-party dependencies.
> L9:  Python bindings

## 星数曲线

```mermaid
xychart-beta
    title "leverage-computer/zector 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 30
    line [12, 22, 25, 27, 29, 29]
```

2026-12-25 12 → 2027-01-01 29（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8df8abac118b` · [字段定义](../../DATASET.md)*
