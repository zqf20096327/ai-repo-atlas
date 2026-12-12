# google-deepmind/gbench

⭐ 348 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**面向开源权重 LLM 的性能与能力基准评测套件**

gBench 是针对开放权重 LLM 与 VLM 的基准评测与性能测量工具。它测量所在硬件上的推理服务性能（开环压力扫描、P99 SLO、变异系数复现性检查），并分三层评估模型能力：86 个学术评测套件、16 项确定性 Golden Set 冒烟测试、以及基于 GemmaClaw QA 场景的 agentic 质量套件。通过 --remote-endpoint 接入任何 OpenAI 兼容 /v1 服务器，或自行启停本地 vLLM 服务器；提供 CLI 与本地 Web UI，发布于 PyPI。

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

- 三层能力评估：86 个学术套件、16 项 Golden Set 冒烟测试、GemmaClaw agentic 质量套件
- 开环压力扫描并认证 P99 SLO 下的吞吐上限（Poisson 调度、多重复 bracket）
- 基于 HuggingFace config.json 的模型发现与 GPU 档位校验（装不下会拒绝）
- 支持 --remote-endpoint 接入任何 OpenAI 兼容 /v1 端点，或自动启停本地 vLLM

## 适用场景

- 在新硬件上测量开源模型的服务吞吐与延迟上限
- 模型发布前跑一套学术评测与确定性冒烟测试
- 验证部署端点的聊天模板与工具调用是否正常
- 以固定套件版本保证跨模型结果可比

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L13: - OpenAI API compatibility: measure any OpenAI-compatible `/v1` endpoint with `--remote-endpoint <URL>/v1` (validat

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 19 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 381
    line [12, 13, 14, 15, 105, 285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348]
```

2026-11-13 12 → 2026-12-12 348（+336）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ab5322c5fef6` · [字段定义](../../DATASET.md)*
