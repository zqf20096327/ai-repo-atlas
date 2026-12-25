# google-deepmind/gbench

⭐ 356 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**面向开源权重 LLM 的性能与能力评测基准工具**

gBench 是 DeepMind 开源的开源权重 LLM/VLM 基准与评测套件，测量所在硬件上的服务性能与模型能力。能力评测分三层：144 个内置学术/领域评测套件（9 大支柱）、49 项 Golden Set 冒烟测试（capability/api_contract 双轨）、基于 GemmaClaw QA 场景的 agentic 质量套件。通过 --remote-endpoint 对接任意 OpenAI 兼容 /v1 服务（vLLM、Ollama 已验证），或自行启动本地 vLLM 服务器；含开环压力扫描、投机解码基准、重复性检验与 GPU 分档建议。以 Python 包安装，附 Web UI、MCP server 与 Docker 部署模式。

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

- 144 个内置评测套件覆盖 9 大能力支柱，支持自定义 JSONL 数据集与插件
- 开环压力扫描按 Poisson 调度递增速率，认证 P99 SLO 下的 QPS 上限
- 投机解码/MTP 基准：接受长度 tau、逐位衰减与配对加速比
- 提供 Web UI（gbench-web）与只读 MCP server（gbench-mcp）

## 适用场景

- 部署前后测量 vLLM/Ollama 服务的吞吐、延迟与压力极限
- 用学术评测套件横向对比开源模型能力
- 用 Golden Set 冒烟测试快速检查服务 API 契约与聊天模板

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud
> L13: - OpenAI API compatibility: measure any OpenAI-compatible `/v1` endpoint with `--remote-endpoint <URL>/v1` (validat

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 278 --> 363
    line [285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 351, 352, 353, 354, 355, 356, 356]
```

2026-11-26 285 → 2026-12-25 356（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0a6a237181ec` · [字段定义](../../DATASET.md)*
