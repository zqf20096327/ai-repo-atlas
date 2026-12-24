# vllm-project/perf-eval

⭐ 21 · Python · 推送 2026-12-23 · [GitHub](https://github.com/vllm-project/perf-eval) · 组织维护

**为 vLLM 生成性能基准与精度评测的 YAML 配方仓库**

面向 vLLM 的评测工作负载集合：每个 YAML 配方定义一个（模型、硬件、任务集）组合，通过 Buildkite 流水线自动发现并执行。配方支持五种评测块——vllm 服务定义、lm_eval 精度任务、vllm_bench 性能基准、aiperf 客户端压测、BFCL 函数调用评测与 Kimi 供应商验证；结果落盘到 results/ 目录并汇入评测面板。仓库内置 lm-eval 未提供的任务配置（aime26、gpqa_diamond、ruler_chat），由 vLLM 项目维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配方驱动，PR 提交即被 Buildkite 流水线自动发现执行
- 五种评测块：vllm/lm_eval/vllm_bench/aiperf/bfcl（另有 kvv）
- 内置自定义 lm-eval 任务：aime26、gpqa_diamond、ruler_chat（32K–256K）
- 并发扫描与重复运行中位数聚合、Buildkite 工件上传

## 适用场景

- 为新模型在指定 GPU 上提交一组精度与性能评测
- 按 vLLM commit 跟踪 nightly 版本的性能变化
- 对模型跑函数调用（BFCL）与长上下文大海捞针测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Run accuracy + perf workloads against vLLM, defined by small YAML recipes in `workloads/`.
> L34: - **`lm_eval:`** — *what accuracy to measure.* Lists lm-evaluation-harness tasks to run against the live server (e.
> L35: - **`vllm_bench:`** — *what perf to measure.* Lists `vllm bench serve` configs (input/output lengths, concurrency, 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/perf-eval 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-25 19 → 2026-12-24 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `9725ca2939b3` · [字段定义](../../DATASET.md)*
