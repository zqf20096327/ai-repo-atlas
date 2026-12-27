# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**给 LLM 服务栈做工具调用与量化保真确定性评测的 CLI**

面向自托管推理服务与托管 API 的基准测试 CLI，运行 112 个场景（16 类，含 43 个 Hard Mode 对抗场景），针对 OpenAI 兼容 /v1/chat/completions 端点及原生 Gemini、Anthropic Messages API。用确定性 mock 工具观测多步工具调用，另提供 doctor 栈健康检查、KV 前缀缓存与 SSE 缓冲探测、token 分布 KL 漂移测量、吞吐基准、长上下文检索、工具集规模等探针，结果写入 SQLite 并生成 Markdown 报告与 A/B 对比卡片，支持 Python API 与本地 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 112 个确定性场景（16 类）+ 43 个 Hard Mode 对抗场景
- doctor 一站式栈检查：wire 解析、chat template、KV 缓存、12 场景 canary
- 量化保真：top-K forward KL/JSD 下界与 .kl.json.gz 离线 diff
- 16 个引擎支持与 --backend/--format 协议选择，compare 提供配对置信区间与显著性检验

## 适用场景

- 部署 vLLM/SGLang/llama.cpp 后验证工具调用链路是否正确解析
- 量化前后用 KL drift 对比模型 token 分布漂移
- 多引擎 A/B 跑分并生成对比报告卡片
- 对服务栈做长上下文有效窗口与吞吐压测

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 112 scenarios in total across 16 categories:
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep
> L124: - **Self-hosted OpenAI-compatible (13).** vLLM, SGLang, llama.cpp, LiteLLM, Strata, TabbyAPI,

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 445 --> 459
    line [446, 448, 449, 450, 452, 455, 458, 458]
```

2026-12-14 446 → 2026-12-27 458（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3a45b99fe59f` · [字段定义](../../DATASET.md)*
