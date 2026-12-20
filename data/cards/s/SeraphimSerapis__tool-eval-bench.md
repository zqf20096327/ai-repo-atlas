# SeraphimSerapis/tool-eval-bench

⭐ 452 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**确定性 LLM 服务栈与工具调用基准测试 CLI：109 个场景评测推理引擎**

面向自托管或托管推理端点的基准测试工具：通过 OpenAI 兼容 /v1/chat/completions 及原生 Gemini、Anthropic Messages API，运行 109 个确定性工具调用场景（含 40 个 Hard Mode 对抗场景），并提供 doctor 健康检查、KV 前缀缓存探针、token 分布 KL 漂移测量、吞吐与投机解码基准、长上下文检索测试。结果按 2/1/0 计分写入 SQLite 与 Markdown 报告，支持 A/B 对比卡与排行榜。以 PyPI 包、uvx 免安装方式及 Docker 提供。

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

- 109 个确定性场景覆盖工具选择、参数精度、多步链、安全与提示注入等 16 类
- doctor 命令一次性检查端点可达性、wire 解析、chat 模板、KV 缓存与 12 场景 canary
- drift 命令测量 top-K 前向 KL/JSD 下界并支持离线 .kl.json.gz 包 diff
- 支持 15 个引擎的后端自动检测与参数矩阵扫描、A/B 对比报告

## 适用场景

- 部署 vLLM/SGLang/llama.cpp 后验证工具调用是否正确工作
- 量化模型与原模型间 token 分布漂移与吞吐对比
- 对多个推理后端生成 A/B 评测卡片供选型参考

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L122: Supported serving stacks (15 engines):
> L131: vLLM. `--backend` pins the reporting label while `--format` (`openai`, `gemini`, `anthropic`)

## 星数曲线

```mermaid
xychart-beta
    title "SeraphimSerapis/tool-eval-bench 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 445 --> 453
    line [446, 448, 449, 450, 452]
```

2026-12-14 446 → 2026-12-20 452（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6f05ea9cc0cd` · [字段定义](../../DATASET.md)*
