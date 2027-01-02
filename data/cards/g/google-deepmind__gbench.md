# google-deepmind/gbench

⭐ 369 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://google-deepmind.github.io/gbench/) · 组织维护

**为开源权重 LLM/VLM 提供性能与能力基准评测的测试工具**

gBench 是一个面向开源 LLM 与 VLM 的基准与评测套件：在本地硬件上测量推理服务性能，并在三层能力体系上评测模型——学术/领域评测套件（9 个能力支柱）、49 项确定性 Golden Set 冒烟测试、基于 GemmaClaw 场景的 agentic 质量套件。通过 --remote-endpoint 连接任意 OpenAI 兼容 /v1 服务，或自行启停本地 vLLM 服务器；提供开环压力测试、投机解码基准、GPU 规模建议与可重复性统计（均值/P95/CV 校验）。以 Python 包分发，附 Web UI、TUI、MCP server 与 Colab 笔记本示例。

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

- 三层能力评测：学术套件、Golden Set 冒烟测试、agentic 质量套件
- 支持任意 OpenAI 兼容 /v1 端点或自启本地 vLLM 服务器
- 开环压力扫描与 P99 SLO 认证、P50/P95/P99/CV 可重复性统计
- 投机解码/MTP 基准（eagle3、mtp、ngram 等）与 GPU 规模检查

## 适用场景

- 部署前测量模型在自己硬件上的服务性能与吞吐极限
- 对新模型跑冒烟测试排查聊天模板与 API 合同问题
- 按 9 个能力支柱对模型做学术评测与打分
- 评测多轮工具调用与 agentic 行为质量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 332 --> 369
    line [335, 336, 337, 339, 340, 347, 348, 350, 351, 352, 353, 354, 355, 356, 359, 360, 361, 364, 366, 366]
```

2026-12-04 335 → 2027-01-02 366（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `945e2039b43e` · [字段定义](../../DATASET.md)*
