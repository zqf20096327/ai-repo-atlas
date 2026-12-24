# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**LLM 服务栈与工具调用基准 CLI：109 场景确定性评测**

面向本地或托管 LLM 服务端点的命令行基准工具，运行 109 个工具调用场景（69 标准 + 40 Hard Mode），并叠加服务栈诊断：doctor 就绪检查、KV 前缀缓存探测、chat 模板回放、token 分布 KL 漂移、吞吐与投机解码测量。支持 16 个引擎与 OpenAI/Gemini/Anthropic 三种协议，结果存 SQLite 并输出 Markdown 报告与 A/B 对比卡片。需要可访问的推理服务端点，本身不加载模型。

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

- 109 个确定性工具调用场景（含 40 个对抗性 Hard Mode 场景）
- doctor/probe 服务栈健康检查与 KV 前缀缓存探测
- top-K 前向 KL/JSD 的量化漂移测量与离线 .kl.json.gz 对比
- 16 引擎自动检测，A/B 对比与 95% CI/McNemar 显著性检验

## 适用场景

- 部署 vLLM/llama.cpp 后验证工具调用链路是否正确解析
- 量化前后对比 token 分布漂移以验证保真度
- 多引擎/多参数矩阵跑分并生成可复现的对比报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Test whether your LLM serving stack actually handles tool calls, and verify quant fidelity and
> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L124: - **Self-hosted OpenAI-compatible (13).** vLLM, SGLang, llama.cpp, LiteLLM, Strata, TabbyAPI,

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 445 --> 459
    line [446, 448, 449, 450, 452, 455, 458, 458]
```

2026-12-14 446 → 2026-12-24 458（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f2d5739d6fd0` · [字段定义](../../DATASET.md)*
