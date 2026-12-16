# superlinked/sie

⭐ 3,600 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**自托管推理引擎：一个集群伺服 agent 所需的 100+ 开源模型**

SIE（Superlinked Inference Engine）是开源推理引擎/服务器，通过一个 OpenAI 兼容 API 伺服 agent 任务背后的模型：搜索与检索、文档转 markdown、结构化输出、内容安全判定、agent 循环、翻译、转录与视觉调用。模型按需加载并 LRU 逐出，内置预配置模型目录，提供 Kubernetes/Helm 部署配置（KEDA 自动伸缩、Grafana 面板），并集成 LangChain、LlamaIndex 等框架。提供 Python 与 TypeScript SDK；0.13.0 起遥测默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API：/v1/embeddings、/v1/chat/completions、/v1/completions、/v1/responses
- 一个集群同时伺服多模型，按需加载与 LRU 逐出
- 预配置 100+ 模型目录：bge-m3、SPLADE、Qwen3、GLiNER、SigLIP、whisper 等
- Kubernetes/Helm 部署、KEDA 自动伸缩（可缩至零）与 Grafana 面板

## 适用场景

- 为 agent 应用统一托管嵌入、重排、OCR、转录、生成等多种模型的推理
- 在自有云中替代每任务一个模型服务器的分散部署
- 用 Kubernetes 集群跑生产级负载均衡与自动伸缩推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L36: - OpenAI-compatible API for drop-in migration: `/v1/embeddings`, `/v1/chat/completions`, `/v1/completions`, `/v1/re
> L39: - Ships Kubernetes and Helm deployment configs for the load-balancing gateway, KEDA autoscaling, and Grafana dashbo

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3515 --> 3606
    line [3522, 3528, 3529, 3533, 3534, 3538, 3545, 3563, 3567, 3568, 3571, 3576, 3579, 3582, 3583, 3582, 3584, 3586, 3591, 3593, 3594, 3596, 3599, 3599]
```

2026-11-17 3,522 → 2026-12-16 3,599（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ee5c93b83899` · [字段定义](../../DATASET.md)*
