# google-deepmind/gbench

⭐ 356 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**面向开源权重 LLM 的评测与推理服务性能基准测试工具**

Google DeepMind 发布的开源基准测试套件，针对开源 LLM 与 VLM 测量两方面：在本机硬件上的推理服务性能（开环压力扫描、P99 SLO 门控、投机解码/MTP 加速测量），以及三层能力评测（143 个学术评测套件、49 项确定性 Golden Set 冒烟检查、基于 GemmaClaw QA 场景的 agentic 质量套件）。通过 --remote-endpoint 接入任何 OpenAI 兼容 /v1 服务器，也可自行启动本地 vLLM 服务器；提供 CLI、本地 Web UI 与 Cloud Run 部署，Python 3.11+ 从 PyPI 安装。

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

- 143 个内置评测套件，覆盖 9 个能力支柱，支持自定义 JSONL 数据集与评测插件
- 开环压力扫描以 P99 TTFT/ITL SLO 门控认证吞吐上限，输出 P50/P95/P99 与变异系数
- Golden Set 49 项确定性检查区分能力问题与 chat template/API 合同问题
- 投机解码与 MTP 基准：接受长度 tau、逐位衰减、配对基线加速比

## 适用场景

- 部署 vLLM/Ollama 前测定硬件上的推理吞吐与延迟上限
- 发布模型前跑冒烟测试检查 API 合同与 chat template 正确性
- 用学术套件与 agentic QA 场景评估模型能力并保证结果可复现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: # gBench: performance and capability benchmarks for open models
> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 390
    line [15, 105, 285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 351, 352, 353, 354, 355, 356]
```

2026-11-24 15 → 2026-12-23 356（+341）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `83bee3a88c44` · [字段定义](../../DATASET.md)*
