# google-deepmind/gbench

⭐ 350 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/google-deepmind/gbench) · [官网](https://pypi.org/project/gbench/ ) · 组织维护

**开源 LLM/VLM 的性能与能力基准评测工具**

gBench 是一个面向开源权重大模型与视觉语言模型的基准评测与发布就绪检查套件。通过 `--remote-endpoint` 接入任意 OpenAI 兼容 `/v1` 服务，也可自行启动/停止本地 vLLM 服务器。评测分三层：98+10 个学术评测套件、49 项 Golden Set 确定性冒烟检查、基于 GemmaClaw QA 场景的 agentic 质量套件；另提供 GPU 显存适配检查、Poisson 开环压力扫描、重复性与 P50/P95/P99 统计、本地 Web UI 与 Cloud Run 部署。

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

- 三层能力评测：学术套件、49 项 Golden Set 冒烟测试、agentic 质量套件
- OpenAI 兼容 `/v1` 远端模式，验证过 vLLM 与 Ollama
- 开环压力扫描给出认证的 P99 SLO 吞吐极限
- 按模型尺寸推荐 GPU 档位并检查 --num-gpus 适配性

## 适用场景

- 部署开源模型后测量推理服务的吞吐与时延极限
- 模型发布前跑确定性冒烟测试排查 API 契约问题
- 对比模型在 108 个学术评测套件上的能力表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: gBench is an open-source benchmarking and evaluation suite for open large language models (LLMs) and vision-language
> L7: It works with any OpenAI-compatible `/v1` server through `--remote-endpoint` (validated on vLLM and Ollama; on Cloud

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gbench 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 383
    line [13, 14, 15, 105, 285, 298, 305, 307, 311, 322, 326, 335, 336, 337, 339, 340, 347, 348, 350, 350]
```

2026-11-15 13 → 2026-12-14 350（+337）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `92b61a23a625` · [字段定义](../../DATASET.md)*
