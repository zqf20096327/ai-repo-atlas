# supermemoryai/memorybench

⭐ 342 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/supermemoryai/memorybench) · [官网](https://supermemory.ai/docs/memorybench/overview) · 组织维护

**评测记忆与上下文系统的可插拔基准框架**

面向记忆与上下文系统的基准测试框架：将待测 provider 与多个基准数据集（LoCoMo、LongMemEval、BEAM、ATM-Bench、DolphinBench 等）和评审模型解耦组合，按 ingest→index→search→answer→evaluate→report 流水线运行，逐阶段断点续跑，输出准确率、延迟与上下文 token 构成的 MemScore 三元组指标，并提供 Web UI 检查运行、问题与失败项。用 Bun/TypeScript 构建，需配置至少一个 provider 的 API key。支持以数据作者原始协议复跑基准并输出可审计的请求账本。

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

- provider 与 benchmark 任意组合，同一基准多 provider 并排对比
- 流水线逐阶段 checkpoint，失败可从上次成功点恢复
- MemScore 三元组（准确率/延迟/上下文 token）而非单一分数
- 支持基准作者原始协议复跑，请求记录于哈希链账本可复核

## 适用场景

- 对比 supermemory、mem0、zep 等记忆服务在同一基准上的表现
- 接入自建数据集评测自有记忆/上下文系统
- 按原论文协议复现已发布的基准结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A pluggable benchmarking framework for evaluating memory and context systems.
> L9: - 🔌 Interoperable: mix and match any provider with any benchmark
> L45: |`run`|Full pipeline: ingest → index → search → answer → evaluate → report|

## 星数曲线

```mermaid
xychart-beta
    title "supermemoryai/memorybench 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 333 --> 343
    line [334, 335, 336, 338, 337, 338, 339, 341, 342, 342]
```

2026-11-14 334 → 2026-12-13 342（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1306cdf6603f` · [字段定义](../../DATASET.md)*
