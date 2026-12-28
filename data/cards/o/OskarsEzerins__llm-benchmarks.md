# OskarsEzerins/llm-benchmarks

⭐ 78 · Ruby · MIT · 推送 2026-12-25 · [GitHub](https://github.com/OskarsEzerins/llm-benchmarks) · [官网](https://benchmarks.oskarsezerins.site/) · 个人维护

**对 LLM 的 Ruby 代码生成能力运行基准测试并汇总排名**

以 Ruby 实现的 LLM 基准测试项目，要求 Ruby 3.4+，通过 git clone 获取源码运行。包含两类基准：性能基准（大规模 CSV 处理、图最短路径、LRU 缓存、游程编码优化）与程序修复基准（日历调试、停车库逻辑修复等）。通过 bin/main 添加被测模型，CLI 从 RubyLLM/OpenRouter 读取模型能力并自动生成 thinking 变体，bin/aggregate_results 将结构化元数据汇总到结果网站。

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

- 性能与程序修复双类型基准，覆盖 CSV/图算法/LRU 等任务
- bin/main 从 RubyLLM/OpenRouter 读取模型能力并自动生成 thinking 变体
- bin/aggregate_results 将结构化元数据汇总到结果网站
- 提供交互式结果网站展示排名与指标

## 适用场景

- 我想测试某个 LLM 生成 Ruby 代码的实际性能
- 我想对比各模型修复 Ruby 程序缺陷的表现
- 我想为榜单贡献新模型或新基准类型

## 场景标签

`模型评测` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: ### 🧪 Where AI Models Come to Face Their `RuntimeError`s
> L48: > **Adding a new benchmarkable model or reasoning variant?** Run `bin/main`.
> L49: > The CLI reads model capabilities from RubyLLM/OpenRouter, auto-generates thinking

## 星数曲线

```mermaid
xychart-beta
    title "OskarsEzerins/llm-benchmarks 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-28"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-29 77 → 2026-12-28 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f22489f0c0af` · [字段定义](../../DATASET.md)*
