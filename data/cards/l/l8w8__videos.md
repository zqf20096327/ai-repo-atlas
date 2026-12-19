# l8w8/videos

⭐ 4 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/l8w8/videos) · [官网](https://www.youtube.com/@l8w8ai) · 个人维护

**为 l8w8 本地 AI 视频频道提供可复现基准数据与配置**

该仓库是 l8w8 YouTube 频道的配套资料库，提供本地 AI 基准测试的可复现配方、精确运行参数、固定校验和以及逐任务的 CSV/JSON 原始数据集。内容围绕 Mac Studio M5 Ultra 512GB 上的本地模型运行，按 YYYY/NNN 路径组织剧集目录，包含速查表、6 条实测规则、技术笔记与剧集索引。README 未提供安装与运行说明，代码与脚本采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供固定校验和与精确运行参数的可复现基准
- 原始逐任务 CSV/JSON 数据集（如 1,760 行 CSV）
- 按 YYYY/NNN 永久路径组织的剧集目录
- 覆盖 oMLX 与 llama.cpp 运行时配置对比

## 适用场景

- 复现视频中的本地模型基准测试结果
- 查找 Mac Studio 上本地模型的推荐运行配置
- 获取长上下文编码代理的实测数据

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5: Reproducible local-AI benchmarks, exact runtime flags, pinned checksums, and raw per-task CSV/JSON datasets backing 
> L38: |001|2026-11|Local AI - Apple Silicon|512GB Mac Studio M5 Ultra: My 22-Setup Local AI Test Run|Watch (12:24)|`2026/

## 星数曲线

```mermaid
xychart-beta
    title "l8w8/videos 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2ad7a3fbea7a` · [字段定义](../../DATASET.md)*
