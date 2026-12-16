# google-deepmind/gbench

⭐ 353 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**给开源 LLM 部署者做性能与能力基准评测的工具集**

面向开源大模型与视觉语言模型的开源基准评测套件：测量其所在硬件上的推理服务性能，并以三层结构评测模型能力——138 个学术/领域评测套件、49 项 Golden Set 确定性冒烟检查、基于 GemmaClaw QA 场景的 agent 质量套件。通过 --remote-endpoint 对接任意 OpenAI 兼容 /v1 服务器，也可自行启停本地 vLLM；含开环压力扫描、GPU 档位匹配与可重复性校验。面向模型服务与评测工程师。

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

- 138 个内置评测套件，覆盖 8 个能力支柱
- 通过 --remote-endpoint 测任意 OpenAI 兼容 /v1 端点（在 vLLM 和 Ollama 上验证过）
- 开环压力扫描按 P99 SLO 认证吞吐上限
- Golden Set：33 项能力检查 + 16 项 API 契约检查

## 适用场景

- 部署 vLLM/Ollama 服务后测量吞吐与延迟指标
- 模型发布前跑三层能力评测与冒烟测试
- 压力测试找到服务的最大承载 QPS

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L13: - OpenAI API compatibility: measure any OpenAI-compatible `/v1` endpoint with `--remote-endpoint <URL>/v1` (validat

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 385
    line [14, 15, 105, 285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 351, 352]
```

2026-11-17 14 → 2026-12-16 352（+338）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `9f655d683338` · [字段定义](../../DATASET.md)*
