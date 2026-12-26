# google-deepmind/gbench

⭐ 360 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://google-deepmind.github.io/gbench/) · 组织维护

**面向开源大模型的性能与能力评测基准套件**

gBench 是针对开源 LLM 与 VLM 的基准测试与评估套件，测量本机硬件上的服务性能与模型能力，能力评估分三层：学术/领域评测套件、49 项确定性 Golden Set 冒烟检查、基于 GemmaClaw 的 agentic 质量套件。通过 OpenAI 兼容 /v1 端点连接任意服务端（vLLM、Ollama 验证过），也可自行启停本地 vLLM 服务器；支持开环压测、投机解码基准、可复现性统计与分布式分片运行，以 Python 包形式从 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层能力评估：学术评测套件（9 大支柱）、49 项 Golden Set 确定性检查、agentic 质量套件
- 通过 --remote-endpoint 测量任意 OpenAI 兼容 /v1 端点，或自动启停本地 vLLM 服务器
- 开环压测扫描输出经认证的速率上限（P99 SLO 探针）
- 投机解码/MTP 基准：接受长度、吞吐、配对加速比

## 适用场景

- 部署前测量开源模型在自有 GPU 上的服务性能与压测上限
- 用 Golden Set 冒烟测试检查服务端 API 契约与聊天模板
- 跑学术评测套件对比模型在推理、代码、多模态等维度的得分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 292 --> 365
    line [298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 351, 352, 353, 354, 355, 356, 359]
```

2026-11-27 298 → 2026-12-26 359（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8f6349580087` · [字段定义](../../DATASET.md)*
