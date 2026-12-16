# SeraphimSerapis/tool-eval-bench

⭐ 448 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向开发者的 LLM 推理栈与工具调用确定性基准 CLI**

以 CLI 与 Python 库形式提供的基准工具：针对 OpenAI 兼容端点及原生 Gemini、Anthropic Messages API 运行 109 个确定性场景（含 40 个 Hard Mode 对抗场景），提供 doctor 栈健康检查、KV 前缀缓存探针、token 分布 KL 漂移测量、吞吐与长上下文检索测试，支持 15 种推理引擎自动检测，结果落 SQLite 并生成排行榜与 A/B 卡片。面向部署与评测 LLM serving 栈的开发者。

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

- 109 个确定性场景覆盖工具选择、参数精度、多步链与安全注入等 16 类
- doctor 命令一次完成 wire 解析、chat template、KV cache 检查与 12 场景 canary
- drift 命令测量 top-K forward KL/JSD 下界并支持离线 .kl.json.gz 差分
- 支持 15 种引擎自动检测与 OpenAI/Gemini/Anthropic 三种 wire 协议

## 适用场景

- 部署 vLLM/SGLang 等推理服务后验证工具调用是否正确工作
- 量化模型上线前核验与全精度版本的 KL 漂移
- 多引擎或量化方案的 A/B 对比与排行榜沉淀

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L123: - **Self-hosted OpenAI-compatible (12).** vLLM, SGLang, llama.cpp, LiteLLM, Strata, TabbyAPI,
> L152: |---|---|

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 445 --> 449
    line [446, 448]
```

2026-12-14 446 → 2026-12-16 448（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `f38dc3686a78` · [字段定义](../../DATASET.md)*
