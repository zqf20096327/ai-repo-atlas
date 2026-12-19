# SeraphimSerapis/tool-eval-bench

⭐ 450 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**面向开发者评测 LLM 推理栈与工具调用能力的基准 CLI**

针对 OpenAI 兼容端点及原生 Gemini、Anthropic API 的推理栈基准工具，共 109 个场景（16 类，含 40 个 Hard Mode 场景）。测量工具调用质量、KV 前缀缓存、SSE 缓冲、token 分布 KL 漂移、吞吐、长上下文检索、工具集规模与投机解码接受率等；提供 doctor 就绪检查、SQLite 结果存储、配对统计比较、A/B 卡片与本地 Web UI。以 PyPI 包、uvx、Docker 或源码方式分发，评分对安全违规设上限封顶。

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

- 109 个确定性工具调用场景，含对抗性与有状态的 Hard Mode 类别
- doctor/probe 检查推理栈健康：wire 解析、chat 模板、KV 前缀缓存
- 基于 logprob 的 top-K forward KL/JSD 漂移测量与离线 .kl.json.gz 包对比
- 支持 15 种推理引擎的自动识别与 A/B 对比卡片、leaderboard 导出

## 适用场景

- 上线前验证自建 vLLM/SGLang/llama.cpp 服务是否正确解析工具调用
- 量化对比两个推理栈在吞吐与工具调用精度上的差异
- 检测量化模型相对基线的 token 分布漂移
- 用 doctor 快速巡检本地推理服务器端口与模型可用性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L52: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 445 --> 451
    line [446, 448, 449, 450]
```

2026-12-14 446 → 2026-12-19 450（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `583b23973af0` · [字段定义](../../DATASET.md)*
