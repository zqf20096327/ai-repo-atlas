# jcartu/WARMIND

⭐ 17 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jcartu/WARMIND) · [官网](https://huggingface.co/collections/jcartu/warmind-local-checkpoints-and-flare-sm120-cores-6b0c6439f7764becbfd62ff3) · 个人维护

**为本地推理工程师生成降低拒答的模型检查点与 SM120 运行核心**

WARMIND 提供一组经弃权与能力评测的本地模型检查点、独立残差流转向 sidecar，以及面向 Blackwell SM120 GPU 的 HyperFlare 编译运行核心。覆盖 Qwen4-35B-A3B、DeepSeek-V4.1-Flash、Qwen3.8 三个系列，支持单常驻核心按 HTTP 请求在 stock（0.0）与 WARMIND（1.0）模式间切换，并发布 SQuAD2 弃权、HumanEval/GSM8K/MMLU-Pro 配对基准、全词表 KL 散度与 SM120 吞吐数据于 results/benchmarks.json。运行依赖 Flare 运行时（特定版本或未合并 PR），部分制品提供 vLLM safetensors 路径，硬件要求 4x 96 GB SM120 GPU 级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单常驻核心按请求切换 stock/WARMIND 模式，无需加载第二检查点
- 每个旗舰版本附带弃权、配对能力/编码基准与 KL 散度评测数据
- 提供数百 KB 级独立转向 sidecar 与零依赖 scale_proxy.py
- 面向 SM120 GPU 的 TP1/TP2/TP4 编译核心及 vLLM NVFP4 备选路径

## 适用场景

- 在 SM120 GPU 上以更低拒答率运行本地大模型
- 对比 stock 与转向模型在能力基准上的差异
- 通过 sidecar 自定义导出转向检查点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **WARMIND** is an engineering suite of refusal-reduced local model checkpoints, standalone residual-stream steering 
> L9: ## 1. Per-Request `DUO` Mode Switching (`Flare >= v0.4.4`, `#505`)
> L13: `Flare >= v0.4.4` (`NVIDIA/hyperflare-inference#505`, commit `85de9eae`) binds signed `core_parameters` scalars per

## 星数曲线

```mermaid
xychart-beta
    title "jcartu/WARMIND 星数(近 12 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 18
    line [4, 5, 7, 8, 9, 10, 12, 13, 14, 16, 17, 17]
```

2026-12-06 4 → 2027-01-02 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9dfa92a69658` · [字段定义](../../DATASET.md)*
