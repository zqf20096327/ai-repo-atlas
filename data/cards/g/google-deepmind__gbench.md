# google-deepmind/gbench

⭐ 356 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**开源 LLM/VLM 的性能与能力基准测试套件**

gBench 是面向开源大模型和视觉语言模型的基准测试与评测套件，测量所在硬件上的推理服务性能，并按三层评估模型能力：143 个学术/领域评测套件、49 项 Golden Set 确定性冒烟检查、以及基于 GemmaClaw QA 场景的 agentic 质量套件。通过 --remote-endpoint 对接任意 OpenAI 兼容 /v1 端点，或自行启动/停止本地 vLLM 服务器；提供开环压力扫描、推理重复性检查、投机解码/MTP 基准、GPU 档位推荐，输出 P50/P95/P99 等统计。支持 CLI、本地 Web UI 与 Cloud Run 部署。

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

- 143 个内置评测套件覆盖 9 个能力支柱，支持自定义 JSONL 数据集与插件
- 开环压力扫描按 Poisson 调度递增速率并给出认证吞吐极限
- 投机解码/MTP 基准：接受长度 tau、逐位衰减与配对加速比
- 基准选择技能供 Codex/OpenCode/Claude Code 读取推荐运行方案

## 适用场景

- 上线前测量模型在自有 GPU 硬件上的服务性能与吞吐极限
- 按 49 项确定性检查冒烟验证模型能力与服务端 API 契约
- 对比不同模型/不同版本在学术评测套件上的得分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud
> L43: - Benchmark selection skill for choosing what to run. It checks suite IDs, scoring, prerequisites and comparability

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b652316a829c` · [字段定义](../../DATASET.md)*
