# SeraphimSerapis/tool-eval-bench

⭐ 458 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SeraphimSerapis/tool-eval-bench) · [官网](https://pypi.org/project/tool-eval-bench/) · 个人维护

**LLM 推理栈与工具调用能力的确定性评测 CLI**

面向自建或托管 LLM 服务端的基准测试工具：通过 109 个确定性场景（69 个标准场景 + 40 个 Hard Mode）评测 tool-calling 质量，配套 doctor 健康检查、KV prefix-cache 探针、吞吐测量、量化 KL 漂移检测与长上下文检索等插件。目标端点为 OpenAI 兼容 /v1/chat/completions 及原生 Gemini、Anthropic Messages API，自动检测 15 种服务引擎。场景使用带噪声的确定性 mock 工具而非真实多智能体环境。结果落盘 SQLite 并支持 Markdown 报告、A/B 对比卡与本地 Web UI。安装方式包括 PyPI、Docker、uvx 免安装运行与源码开发检出。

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

- 109 个确定性工具调用场景，含 40 个 Hard Mode 对抗/有状态场景
- doctor 命令一站式检查 wire 解析、chat 模板、KV cache 与 12 场景 canary
- top-K 前向 KL / JSD 下界的量化漂移测量与离线 .kl.json.gz 对比
- 支持 15 种服务引擎自动检测及参数矩阵扫描、安全评分封顶机制

## 适用场景

- 部署 vLLM/SGLang/llama.cpp 后验证工具调用链路是否可用
- 量化前后对比模型输出分布漂移
- 对多个推理后端做 A/B 基准对比并生成对比卡
- 多语言场景下检查工具调用质量（de/es/zh/ja）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: throughput from the same CLI. `tool-eval-bench` runs 109 scenarios in total across 16 categories:
> L53: |**Serving probes and `doctor`**|Endpoint reachability, tool-call wire parsing (`--check-tools`), chat-template rep
> L122: Supported serving stacks (15 engines):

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a094495acaf5` · [字段定义](../../DATASET.md)*
