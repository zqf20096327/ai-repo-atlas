# google-deepmind/gbench

⭐ 356 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**给开源权重 LLM 做评测与推理性能基准的工具套件**

gBench 是面向开放权重 LLM 与 VLM 的基准测试与评测套件：通过 OpenAI 兼容 /v1 端点（--remote-endpoint，经 vLLM 和 Ollama 验证）或自启动本地 vLLM 服务器，测量所在硬件上的推理服务性能。能力评测分三层：143 个内置学术/领域评测套件（9 大支柱）、49 项 Golden Set 确定性冒烟检查、基于 GemmaClaw 的 agentic 质量套件；另含 GPU 选型建议、可重复性统计（CV 校验）、开环压力扫描与投机解码基准。以 CLI 为主，附带本地 Web UI 与 Cloud Run 部署。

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

- 143 个内置评测套件，覆盖 9 大能力支柱（含 audio/safety 元目标）
- 开环压力扫描：Poisson 负载逐步加倍直到失败点，按 P99 SLO 认证极限
- 投机解码/MTP 基准：接受长度 tau、逐位置衰减、配对加速比
- 模型发现与 GPU 分层检查：从 HuggingFace config.json 读取参数量与拓扑

## 适用场景

- 上线前测一下模型在自家 GPU 上的吞吐与延迟极限
- 按 9 大支柱跑学术评测套件对比模型能力
- 用 Golden Set 冒烟检查服务的 API 合同与聊天模板是否正常
- 测投机解码（eagle/mtp/ngram 等）的实际加速效果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud
> L13: - OpenAI API compatibility: measure any OpenAI-compatible `/v1` endpoint with `--remote-endpoint <URL>/v1` (validat

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 80 --> 381
    line [105, 285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 351, 352, 353, 354, 355, 356, 356]
```

2026-11-25 105 → 2026-12-24 356（+251）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e8c8c4fd886b` · [字段定义](../../DATASET.md)*
