# NVIDIA/swe-serve

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/swe-serve) · [官网](https://research.nvidia.com/benchmarks/swe-serve) · 组织维护

**评测 LLM/agent 完成生产级推理工程任务的基准（53 任务）**

由 NVIDIA 发布的 SWE-Serve 基准，从 SGLang 已合并的生产变更中提取 53 个任务（41 个 GPU/H100 任务、12 个 CPU 任务），测试正确性集成、持久状态与并发请求处理。以 Harbor 任务格式组织，每个任务含 instruction、Docker 环境、隔离的验证测试与参考解。通过 run_task.py 运行单任务或全量，支持 Oracle/No-op 校验、closed-book 模式与 mini-swe-agent harness。定位为版本化基准而非活跃开发项目，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 53 个源自 SGLang 生产 PR 的任务（41 GPU + 12 CPU）
- Harbor 任务格式：instruction/环境/测试/参考解分离
- 提供 Oracle（应得 1 分）与 No-op（应得 0 分）校验运行
- closed-book 模式限制 agent 只能访问模型端点，代理保留审计日志

## 适用场景

- 评估 agent 在推理引擎工程任务上的表现
- 复现论文排行榜并对比模型配置
- 以版本标签固定基准结果以保证可比性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: SWE-Serve evaluates LLMs/agents on production inference engineering tasks. The benchmark includes
> L154: SWE-Serve tasks use the Harbor task format.
> L168: SWE-Serve is a versioned benchmark rather than an actively developed project, and it follows

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/swe-serve 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 26, 26]
```

2026-11-20 24 → 2026-12-19 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f6784a827031` · [字段定义](../../DATASET.md)*
