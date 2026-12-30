# supermemoryai/memorybench

⭐ 348 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/supermemoryai/memorybench) · [官网](https://supermemory.ai/docs/memorybench/overview) · 组织维护

**AI 记忆系统评测框架：可复现、可审计地运行记忆基准**

MemoryBench 是面向 AI 记忆系统与 RAG 的统一评测框架：以 SHA-256 固定提交运行已发布的记忆基准（BEAM、LongMemEval、LoCoMo、ATM-Bench、DolphinBench 等）及其上游数据集、提示词与 Python 评估器，将每次 HTTP 调用记录进哈希链账本，并支持离线 verify/audit/report/compare。提供 Python CLI 与基于 Cloudflare Containers + R2 的云端运行方式。面向需要独立复核、审计记忆基准运行结果的开发者与研究者。当前 provider 范围以 Supermemory 为起点，其他记忆 provider 将按同一接口加入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 SHA-256 固定提交复现上游基准的数据集、提示词与评估器
- 哈希链账本记录每次 HTTP 调用，支持零 API 调用的离线 verify 与 audit
- 运行持续 checkpoint，同 run-id 可断点续跑
- GitHub Actions 云端运行，每 30 秒同步增量 checkpoint 到 R2 并自动恢复

## 适用场景

- 独立验证与审计一次已完成的记忆基准运行结果
- 在统一运行器上复现 BEAM、LongMemEval 等已发布基准
- 用 GitHub Actions 云端跑多小时的大规模基准而不占用本地机器
- 对比两次基准运行的结果差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **OpenBench for memory benchmarks** — a reproducible, auditable evaluation harness for AI memory systems.
> L5: MemoryBench runs published memory benchmarks against their **authors' own datasets, prompts, and Python evaluators**
> L86:   protocol/           Unified Python runner: CLI, ledger, transport, verify, audit, report, compare

## 星数曲线

```mermaid
xychart-beta
    title "supermemoryai/memorybench 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 336 --> 349
    line [338, 337, 338, 339, 341, 342, 343, 344, 345, 346, 348]
```

2026-12-01 338 → 2026-12-30 348（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f2ccc015bbee` · [字段定义](../../DATASET.md)*
