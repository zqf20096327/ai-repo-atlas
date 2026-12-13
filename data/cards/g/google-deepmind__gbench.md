# google-deepmind/gbench

⭐ 350 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**开源大模型的服务性能与能力评测基准框架**

Google DeepMind 出品的开源评测基准工具，面向开源大语言模型与视觉语言模型，测量部署硬件上的服务性能和三层模型能力：86 个学术评测套件、49 项 Golden Set 确定性冒烟检查、以及基于 GemmaClaw 的 agentic 质量套件。通过 OpenAI 兼容 /v1 接口连接任意服务端（在 vLLM 和 Ollama 上验证过），也可自行启动本地 vLLM 服务器；支持开环压力扫描、可重复性统计（P50-P99、CV 阈值）、GPU 规格推荐与分布式分片运行。以 PyPI 包和 CLI 形式提供，附带本地 Web UI 与 Colab 笔记本。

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

- 三层能力评测：86 个学术套件 / 49 项确定性冒烟测试 / agentic 质量套件
- OpenAI 兼容 /v1 接口接入任意服务端，可自动启停本地 vLLM
- 开环压力扫描与 P99 SLO 认证，含重复性统计（CV 阈值检查）
- 基于 HuggingFace config.json 的模型发现与 GPU 档位校验

## 适用场景

- 部署 vLLM 服务后测量吞吐、TTFT/ITL 等 P99 SLO 表现
- 发布或选型开源模型前跑统一的能力评测与冒烟测试
- 对多轮工具调用与 agentic 行为做质量回归评估
- 跨节点分片执行大规模评测扫描并合并结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud
> L13: - OpenAI API compatibility: measure any OpenAI-compatible `/v1` endpoint with `--remote-endpoint <URL>/v1` (validat

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 383
    line [12, 13, 14, 15, 105, 285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350]
```

2026-11-14 12 → 2026-12-13 350（+338）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e3316b84ca6c` · [字段定义](../../DATASET.md)*
