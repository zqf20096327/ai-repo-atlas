# vllm-project/perf-eval

⭐ 21 · Python · 推送 2026-12-24 · [GitHub](https://github.com/vllm-project/perf-eval) · 组织维护

**面向 vLLM 的性能与精度评测编排仓库**

vLLM 项目的评测仓库：通过 workloads/ 下的小型 YAML recipe 定义 (模型, 硬件, 任务集) 组合，由 Buildkite 流水线自动发现并触发运行。recipe 可包含五种可选评测块——lm_eval（精度，如 gsm8k/aime25）、vllm_bench（吞吐/并发压测）、aiperf（前缀缓存等场景压测）、bfcl（函数调用评测）与 kvv，结果落盘并接入性能看板。新增评测只需复制现有 YAML、修改字段并提交 PR。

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

- YAML recipe 定义 (model, hardware, tasks) 组合，Buildkite 流水线自动发现
- 五种可选评测块：lm_eval / vllm_bench / aiperf / bfcl / kvv
- 支持并发扫描、重复运行取中位数聚合
- 内置自定义 lm-eval 任务：aime26、gpqa_diamond、ruler_chat（32K/128K/256K）

## 适用场景

- 针对特定模型与 GPU 组合运行 vLLM 精度评测
- 跟踪 nightly 版本的性能回归
- 对函数调用能力按 BFCL 类别做抽样评测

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
    x-axis ["2026-12-02", "2026-12-04", "2026-12-23", "2027-01-01"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-02 19 → 2027-01-01 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `062af78a27fd` · [字段定义](../../DATASET.md)*
