# google-deepmind/gbench

⭐ 360 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://google-deepmind.github.io/gbench/) · 组织维护

**面向 Gemma 及开源权重 LLM/VLM 的性能与能力基准测试工具**

面向开源大模型与视觉语言模型的基准测试与评测套件：测量所在硬件上的推理服务性能（含开环压力扫描、投机解码/MTP 基准、可重复性统计），并按三层评估模型能力——学术/领域评测套件（9 大能力支柱）、49 项 Golden Set 确定性冒烟测试、GemmaClaw/OppenClaw agentic 质量套件。通过 --remote-endpoint 接入任意 OpenAI 兼容 /v1 服务器，或自行启动/停止本地 vLLM 服务器；按模型规模给出 GPU 档位建议与不适配拒绝机制。提供 CLI、本地 Web UI、MCP 只读服务器与 Docker/Cloud Run 部署。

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

- 三层能力评测：学术评测套件、Golden Set 冒烟测试、agentic 质量套件
- 开环压力扫描按 SLO（P99 TTFT/ITL）认证速率上限
- 投机解码/MTP 基准（tau、吞吐、成对加速比）与可重复性 CV 校验
- 提供 gbench-web 本地 Web UI 与 gbench-mcp MCP 服务器

## 适用场景

- 部署前测量模型在自有 GPU 上的服务性能极限
- 对开源模型做跨 9 大支柱的学术评测打分
- 用 Golden Set 冒烟测试区分 chat template 问题与模型能力问题
- 评测多轮工具调用与插件路由的 agent 质量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 300 --> 365
    line [305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 351, 352, 353, 354, 355, 356, 359, 360]
```

2026-11-28 305 → 2026-12-27 360（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `7e1f217bd731` · [字段定义](../../DATASET.md)*
