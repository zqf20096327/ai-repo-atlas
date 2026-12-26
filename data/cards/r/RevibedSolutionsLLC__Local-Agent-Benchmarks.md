# RevibedSolutionsLLC/Local-Agent-Benchmarks

⭐ 15 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/RevibedSolutionsLLC/Local-Agent-Benchmarks) · 个人维护

**消费级显卡上本地 LLM 代理的基准测试与研究记录**

单人研究项目：在 RTX 3060 Ti（8GB VRAM/16GB RAM）工作站上测试本地推理的吞吐、长上下文检索与代理持久任务表现，记录推理引擎与编码代理栈的组合结果。提供基准脚本、复现指南、结果 JSON 与源码归档下载，并附一个由本地 Qwen 代理生成的承包商管理应用作为工作量证明。自述为单工作站研究，精确推理复现不完整，未确立生产可用性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 601K-token 无缓存检索 9/9 正确、256K 上下文下 100/100 代理任务
- 峰值生成 208.2 tok/s、组合生成 157.45 tok/s 的量化记录
- 代理生成的承包商管理应用：163/163 测试、106/108 独立验收检查
- 提供基准脚本、复现指南与冻结发布归档下载

## 适用场景

- 在 8GB 显存消费级硬件上复现本地代理基准
- 评估本地模型的长上下文检索可靠性
- 参考代理长时间任务持久性的测试方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Can a $650 desktop do useful long-running AI work? I'm testing local inference, context reliability and software dev
> L55: Independent replication, alternate hardware and failed runs are welcome. This is single-workstation research; exact

## 星数曲线

```mermaid
xychart-beta
    title "RevibedSolutionsLLC/Local-Agent-Benchmarks 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 16
    line [10, 14, 15, 15]
```

2026-12-20 10 → 2026-12-26 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b68e3d3e88a1` · [字段定义](../../DATASET.md)*
